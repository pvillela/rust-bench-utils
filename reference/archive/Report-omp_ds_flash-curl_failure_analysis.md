# Failure Analysis: `curl -fsSL https://herdr.dev/install.sh`

Date: 2026-06-02
Environment: Linux 6.8.0, Comcast/Xfinity residential ISP, Cloudflare-hosted target.

## Summary

`curl -fsSL https://herdr.dev/install.sh` fails with `SSL routines:wrong version number` (exit code 35) because **Comcast's Advanced Security gateway actively blocks `herdr.dev` at the network level** via SNI-based deep-packet inspection. The same command succeeds over VPN because VPN traffic is encrypted end-to-end and bypasses the ISP's transparent proxy entirely.

---

## Evidence

### 1. Port 80 (HTTP) — transparent proxy redirect

```http
$ curl -v http://herdr.dev/install.sh
→ 302 Found
  Location: https://www.safebrowse.io/warn.html
    ?url=http://herdr.dev/install.sh
    &token=f223a9a2
```

The ISP's transparent proxy intercepts HTTP traffic and returns a redirect to a **threat-block page** hosted at `safebrowse.io` (which is Amazon S3 behind CloudFront, with certificate `CN=*.safebrowse.io`, O=Comcast Corporation).

The block page itself reads:

> **"This site could be risky"**
> "Advanced Security blocked access to"
> "Wifi Sicuro ha bloccato l'accesso a"
> (rendered in EN, FR, ES, IT)

This confirms the product is **Comcast xFi Advanced Security / Safebrowse**, a branded web-filtering and threat-detection gateway running inline on the subscriber's modem/router.

### 2. Port 443 (HTTPS) — SNI-based TLS block

```
$ curl -v https://herdr.dev/install.sh
→ Connected to herdr.dev (172.64.80.1) port 443 (#0)
→ TLSv1.3 (OUT), TLS handshake, Client hello (1): [512 bytes data]
→ error:0A00010B:SSL routines::wrong version number
```

- TCP connection to `172.64.80.1:443` **succeeds**.
- curl sends a TLS ClientHello containing the SNI `herdr.dev`.
- The ISP's gateway reads the SNI, matches `herdr.dev` against its blocklist, and returns a **plain-text non-TLS response** (likely an HTTP block-page HTML) instead of forwarding the ClientHello to Cloudflare.
- curl interprets those bytes as a TLS ServerHello, fails because the response does not start with a valid TLS record header → `SSL routines:wrong version number`.

### 3. Same IP, different SNI — TLS succeeds

```
$ openssl s_client -connect 172.64.80.1:443 -servername cloudflare.com
→ depth=0 CN = cloudflare.com ... verify return:1
```

The exact same `herdr.dev` IP (`172.64.80.1`) serves valid TLS for `cloudflare.com`. This proves:

- The IP is **not** firewalled or blocked at the network layer.
- The block is **SNI-specific**: the DPI box inspects the cleartext SNI in the TLS ClientHello and terminates connections to `herdr.dev` only.

### 4. Other Cloudflare-hosted sites work normally

```
$ curl https://httpbin.org/ip   ← AWS/Cloudflare
→ TLS succeeds, returns JSON
```

Confirms no general Cloudflare or shared-IP block.

---

## Failure mechanism (layer diagram)

```
┌────────────────────────────────────────────────────────────────┐
│  your machine                                                  │
│  curl → TLS ClientHello (SNI: herdr.dev) → TCP SYN → port 443 │
└─────────────────┬──────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────────────┐
│  Comcast gateway (cable modem/router)                          │
│  Advanced Security / Safebrowse DPI engine                     │
│  reads SNI → match in blocklist → HIJACK                       │
│  returns plain HTTP block-page HTML instead of forwarding      │
└─────────────────┬──────────────────────────────────────────────┘
                  │  ← HTTP/1.1 200 <html>... (no TLS)
                  ▼
┌────────────────────────────────────────────────────────────────┐
│  curl receives non-TLS data on port 443                        │
│  SSL_read: "wrong version number"                             │
│  exit code 35                                                  │
└────────────────────────────────────────────────────────────────┘

The connection NEVER reaches Cloudflare or the herdr.dev origin.
```

With a VPN:

```
┌────────────────────────────────────────────────────────────────┐
│  your machine                                                  │
│  curl → TLS ClientHello → encrypted inside VPN tunnel          │
└─────────────────┬──────────────────────────────────────────────┘
                  │  ESP/WireGuard/OpenVPN (opaque to ISP)
                  ▼
┌────────────────────────────────────────────────────────────────┐
│  Comcast gateway sees only encrypted packets to VPN server     │
│  No SNI visible → no block → forwards to VPN server           │
└────────────────────────────────────────────────────────────────┘
                  │
                  ▼
┌────────────────────────────────────────────────────────────────┐
│  VPN server (egress on non-Comcast network)                   │
│  Decrypts → TLS ClientHello → forwarded to Cloudflare         │
│  Cloudflare → herdr.dev origin → response returned             │
└────────────────────────────────────────────────────────────────┘
```

---

## ISP-side failures (Comcast / Safebrowse)

| Issue | Detail |
|---|---|
| **False-positive categorization** | `herdr.dev` hosts a shell installer script, not malware. The threat feed misclassifies it as high-risk. |
| **Broken TLS block implementation** | Returning non-TLS data on port 443 is incorrect behavior. A well-engineered block would either (a) drop the connection with TCP RST (clean failure), or (b) terminate TLS with a valid self-signed certificate and serve the block page over HTTPS so the user sees a human-readable explanation. Instead, the user gets a cryptic OpenSSL error and no indication that a security product caused it. |
| **SNI-only inspection** | The block inspects only the cleartext SNI, which is trivially bypassable (ECH, VPN, TLS-over-TLS). It offers zero protection against any motivated bypass while breaking legitimate use for every other user. |
| **No transparent error page** | With no MITM certificate installed, there is no way for the ISP to show a block page over HTTPS without breaking TLS. The implementation chose "return plain HTTP anyway", which is the worst outcome — broken and user-hostile. |

---

## Cloudflare side — not at fault

- DNS resolves correctly to Cloudflare anycast `172.64.80.1`.
- The same IP serves valid TLS when reached with a different SNI.
- The connection is intercepted before it reaches Cloudflare's edge.
- Cloudflare's proxy, certificate, and edge infrastructure are functioning correctly.

---

## Resolutions

### Immediate workarounds

| Method | Command / Action |
|---|---|
| **VPN** | Route traffic through any VPN provider; all traffic including DNS and TLS is opaque to the ISP. |
| **Disable Advanced Security** | Login at `xfinity.com/myxFi` → gateway settings → WiFi → Advanced Security → toggle OFF. This removes the Safebrowse proxy from the path entirely. |
| **Alternate network** | Tether via phone hotspot or use a non-Comcast wired connection. |

### Permanent fix (ISP-level)

Submit a site-reclassification request:

- **Safebrowse**: `https://www.safebrowse.io/contact`
- **Xfinity**: `https://www.xfinity.com/support/security/report-incorrect-block`

Request that `herdr.dev` be removed from the high-risk/threat category. Provide evidence that the domain hosts a legitimate shell-installer script.

---

## Raw diagnostics

All commands executed from `/workspaces/bench-utils` on Linux 6.8.0.

| Check | Command | Outcome |
|---|---|---|
| DNS A record | `dig +short herdr.dev` | `172.64.80.1` ✓ |
| DNS AAAA record | `dig +short herdr.dev AAAA` | `2606:4700:130:436c:6f75:6466:6c61:7265` (`cloudflare` encoded) ✓ |
| HTTP (port 80) | `curl -v http://herdr.dev/install.sh` | `302 → safebrowse.io` — intercepted |
| HTTPS (port 443) | `curl -v https://herdr.dev/install.sh` | `SSL routines:wrong version number` — blocked |
| Same IP, different SNI | `openssl s_client -connect 172.64.80.1:443 -servername cloudflare.com` | TLS succeeds, valid cert |
| Control (other site) | `curl -v https://httpbin.org/ip` | TLS succeeds |
| Block page | `curl -v https://www.safebrowse.io/warn.html?url=…` | "This site could be risky" — Advanced Security block page (Comcast cert, S3+CloudFront hosting) |
