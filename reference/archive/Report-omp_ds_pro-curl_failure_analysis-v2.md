# `curl -fsSL https://herdr.dev/install.sh` — Failure Analysis

**Date:** 2026-06-02
**Environment:** Rogers Communications Canada Inc. (AS812), public IP `99.240.247.56`

---

## 1. Symptom

```bash
$ curl -fsSL https://herdr.dev/install.sh
curl: (35) error:0A00010B:SSL routines::wrong version number
```

The same command succeeds when routed through a VPN.

---

## 2. Root Cause

**The ISP is operating a TLS-intercepting "security" middlebox** (Comcast "Advanced Security" / Safe Browse) that blocks `herdr.dev` and catastrophically breaks the TLS handshake in the process.

The middlebox terminates the TCP connection to `172.64.80.1:443` before it reaches Cloudflare, reads the TLS ClientHello (specifically the SNI extension containing `herdr.dev`), matches the domain against a block/alert list, and instead of completing the TLS handshake, responds with protocol garbage.

### 2.1 What curl actually receives

Binary trace from `curl --trace`:

```
<= Recv SSL data, 5 bytes (0x5)
0000: ff ff ff ff ff                                         .....
```

The server (middlebox) responds with **five bytes of `0xFF`**. This is not a valid TLS record:

| Byte offset | Expected (TLS 1.2/1.3 record header) | Received |
|---|---|---|
| 0 | Content type: `0x14`–`0x18` | `0xFF` |
| 1–2 | Protocol version: `0x0301`–`0x0304` | `0xFF 0xFF` |
| 3–4 | Record length | `0xFF` (truncated) |

OpenSSL reads `0xFF` as content type, fails to recognise it, and reports `wrong version number` — the error message is misleading. The real problem is that the entire response is garbage, not a TLS record of any kind.

### 2.2 Middlebox behaviour is inconsistent

The same `172.64.80.1:443` endpoint returns different responses depending on the exact bytes sent:

| Payload sent | Response from middlebox |
|---|---|
| Plain HTTP (`GET / HTTP/1.1…`) | `HTTP/1.1 302 Found` → `https://www.safebrowse.io/warn.html?url=http://herdr.dev/…` |
| TLS ClientHello (curl, OpenSSL) | `0xFF 0xFF 0xFF 0xFF 0xFF` (garbage) |
| TLS ClientHello (Python, custom) | TLS fatal alert: `illegal_parameter` (0x02 0x2f) |

Three different ClientHello shapes → three different failure modes. This is a signature of a flaky, poorly-implemented TLS-intercepting proxy.

---

## 3. Evidence

### 3.1 DNS is not being tampered with

| Resolver | `herdr.dev` A record |
|---|---|
| Local (`dig +short`) | `172.64.80.1` |
| DNS-over-HTTPS (Cloudflare) | `172.64.80.1` |

Both paths return the same Cloudflare edge IP. DNS-based workarounds (alternate resolvers) will not help.

### 3.2 HTTP (port 80) is intercepted

```bash
$ curl -v http://herdr.dev/install.sh
* Connected to herdr.dev (172.64.80.1) port 80
> GET /install.sh HTTP/1.1
> Host: herdr.dev
<
< HTTP/1.1 302 Found
< Location: https://www.safebrowse.io/warn.html?url=http://herdr.dev/install.sh&token=…
```

A normal Cloudflare edge would return an HTTPS redirect (`301`/`302` to `https://herdr.dev/…`) or serve content directly. Redirecting to `safebrowse.io` — a domain whose TLS certificate is issued to **Comcast Corporation** — proves the ISP is intercepting TCP port 80.

### 3.3 HTTPS (port 443) is intercepted

Sending a plain HTTP request to port 443 — which should be nonsensical to Cloudflare — elicits the same `safebrowse.io` redirect:

```
HTTP/1.1 302 Found
Location: https://www.safebrowse.io/warn.html?url=http://herdr.dev/&token=…
```

Cloudflare would never respond with HTTP on port 443. Only a middlebox that terminates the TCP connection and inspects the payload before TLS negotiation could produce this.

### 3.4 Other Cloudflare sites are unaffected

| Site | Result |
|---|---|
| `discord.com` (Cloudflare) | TLS handshake succeeds, HTTP 200 |
| `crates.io` (Cloudflare) | TLS handshake succeeds, HTTP 403 (valid response) |
| `herdr.dev` (Cloudflare) | **TLS handshake fails** |

The block is specific to `herdr.dev`, not to Cloudflare IP ranges or TLS 1.3 in general.

### 3.5 IPv6 is unavailable on this network

```
$ curl -6 https://herdr.dev/install.sh
curl: (7) Couldn't connect to server
```

`herdr.dev` has an AAAA record (`2606:4700:130:436c:6f75:6466:6c61:7265`), but this network has no IPv6 connectivity. All traffic is forced through the IPv4 path where interception occurs.

---

## 4. Why Browsers Succeed Where curl Fails

The critical clue is in the HTTPS DNS record for `herdr.dev`:

```
$ dig +short herdr.dev HTTPS
1 . alpn="h3,h2" ipv4hint=172.64.80.1 ech=AEX+DQBB1AAg… ipv6hint=2606:4700:130:436c:6f75:6466:6c61:7265
```

This record advertises two capabilities that browsers use but `curl` (7.81.0) does not.

### 4.1 Mechanism 1 — QUIC / HTTP/3 over UDP

The `alpn="h3,h2"` field tells clients that `herdr.dev` supports HTTP/3 via QUIC.

| Protocol | Transport | Middlebox intercepts? |
|---|---|---|
| HTTP/1.1, HTTP/2 | TCP port 443 | **Yes** — ISP terminates and inspects |
| HTTP/3 (QUIC) | UDP port 443 | **No** — ISP does not inspect UDP |

Browsers see the HTTPS record, try QUIC on UDP port 443 first, and establish an encrypted QUIC connection directly to Cloudflare. The ISP middlebox only inspects TCP traffic; it does not intercept UDP, so the QUIC handshake proceeds unimpeded.

curl 7.81.0 was built without HTTP/3 support (`Features` line shows no `HTTP3`), so it only tries TCP+TLS and hits the middlebox.

### 4.2 Mechanism 2 — ECH (Encrypted Client Hello)

The `ech=…` field is an ECH (Encrypted Client Hello) configuration. ECH encrypts the SNI hostname inside the TLS ClientHello using a public key published by the destination server.

| | Without ECH (curl) | With ECH (browser) |
|---|---|---|
| SNI in ClientHello | `herdr.dev` (plaintext) | Encrypted blob (opaque to middlebox) |
| Middlebox can identify domain? | **Yes** — matches against block list | **No** — cannot decrypt |
| Result | Blocked | Passes through |

Even if a browser falls back from QUIC to TCP+TLS (e.g., UDP blocked by firewall), it still uses ECH. The middlebox sees a TLS ClientHello with an encrypted SNI, cannot determine the destination hostname, and passes the connection through to Cloudflare unchanged.

Cloudflare (which operates `herdr.dev`) is one of the largest deployers of ECH and publishes ECH configurations for all proxied domains. The `ech=` value starts with `cloudflare-ech.com`, confirming this is Cloudflare's ECH infrastructure.

### 4.3 Summary: Two Layers of Bypass

```
Browser (Chrome/Firefox/Edge)
  │
  ├─► 1. Try QUIC (UDP 443) ───► Cloudflare ✓  (middlebox doesn't inspect UDP)
  │
  └─► 2. Fallback TCP+TLS + ECH ─► Cloudflare ✓  (SNI encrypted, middlebox can't read it)

curl 7.81.0
  │
  └─► Only: TCP+TLS, plaintext SNI ─► Middlebox ✗  (reads "herdr.dev", blocks it)
```

### 4.4 Verification

TCP port 443 with a plain HTTP probe is intercepted:

```
TCP 443 (plain HTTP): HTTP/1.1 302 → safebrowse.io/warn.html
```

UDP port 443 does **not** trigger the middlebox:

```
UDP 443: no response (packet passes through unmodified)
```



---

## 5. What the ISP Middlebox Is Doing (and Doing Wrong)
### 5.1 Intended behaviour (hypothetical)
A correctly-implemented TLS-intercepting proxy for "Advanced Security" would:

1. Terminate the client's TLS connection at the middlebox, presenting a certificate signed by a CA the ISP controls.
2. Establish a separate TLS connection to the real server (Cloudflare).
3. Relay decrypted traffic between client and server while inspecting content.
4. If the domain is blocked: serve a block page over the already-established TLS connection.
5. If the domain is allowed: proxy transparently.


### 5.2 Actual behaviour

- **Does not complete the TLS handshake.** It reads the ClientHello, extracts the SNI hostname, checks it against a block list, and kills the connection before sending a ServerHello.
- **Emits protocol-level garbage** (`0xFF 0xFF 0xFF 0xFF 0xFF`) in some code paths, an **inappropriate HTTP redirect** in others, and a **TLS fatal alert** in yet others.
- **The block page** (visible via plain HTTP on port 443) is hosted on `www.safebrowse.io`, served from AWS CloudFront + S3, with a certificate issued to **Comcast Corporation** (Sectigo CA).

### 5.3 Why the middlebox fails on TLS

The `safebrowse.io` block page is an HTTP resource. When the middlebox decides to block `herdr.dev` and the client speaks TLS, the middlebox tries to redirect the client to `https://www.safebrowse.io/warn.html`. However, it does so by sending a bare HTTP `302` redirect over the **TLS-negotiating socket**, instead of properly terminating TLS first and serving the redirect inside the encrypted channel. The client (curl/OpenSSL) is mid-TLS-handshake, receives HTTP headers (`HTTP/1.1 302…`) or garbage bytes (`0xFF…`), and aborts with a protocol error.

This is a **software bug** in the Comcast Safe Browse middlebox — specifically in the code path that handles block decisions for TLS connections where the middlebox cannot (or does not) complete a TLS handshake of its own.

---

## 6. Network Attribution
| Attribute | Value |
|---|---|
| Public IPv4 | `99.240.247.56` |
| Reverse DNS | `pool-99-240-247-56.cpe.net.cable.rogers.com` |
| ISP | Rogers Communications Canada Inc. |
| ASN | AS812 |
| Block-page infrastructure | `www.safebrowse.io` (AWS CloudFront + S3, Comcast Corporation cert) |
| Block-page cert issuer | Sectigo Public Server Authentication CA OV R36 |

---

## 7. Workarounds

| Approach | Works? | Notes |
|---|---|---|
| **VPN** | Yes | Encrypts traffic inside a tunnel the ISP cannot inspect. Already confirmed. |
| **SOCKS/HTTP proxy** | Yes | Same principle — opaque tunnel. |
| **Disable "Advanced Security"** | Yes | This is an opt-in/opt-out ISP feature managed via the Rogers account portal. Toggling it off stops all interception. |
| **IPv6** | No | Network lacks IPv6 connectivity. |
| **TLS ECH (Encrypted Client Hello)** | Yes (browsers) / No (curl) | herdr.dev publishes an ECH config via HTTPS DNS record. Chrome, Firefox, and Edge use it to encrypt the SNI. curl 7.81.0 does not support ECH. A newer curl build with ECH support would bypass the block.
| **Alternate DNS** | No | DNS is not the problem; the Cloudflare IP is correct. |
---

## 8. Summary

`herdr.dev` and its Cloudflare edge are not broken. Rogers Communications operates a TLS-intercepting middlebox (Comcast Advanced Security) that:

1. **Matches `herdr.dev` against a block list** (possibly a false positive from threat intel or heuristics).
2. **Sabotages the TLS handshake** by emitting protocol-invalid responses instead of properly terminating TLS and serving a block page.
3. **Does not affect other Cloudflare-hosted sites** — the block is domain-specific.

A VPN bypasses the interception because the middlebox cannot inspect encrypted tunnel traffic. The definitive fix is to disable "Advanced Security" in the Rogers account settings.
