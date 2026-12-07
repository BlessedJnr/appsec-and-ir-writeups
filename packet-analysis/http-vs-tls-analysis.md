# Packet Analysis: Plaintext HTTP vs. TLS Handshake & Payload Visibility

> **Scope:** Isolated 2-VM Lab (`[KALI]` `192.168.56.102` → `[ROCKY]` `192.168.56.101`)  
> **Capture Tool:** `tcpdump` (BPF capture filter) + Wireshark (`Follow → TCP Stream`)

---

## 1. Objective & Capture Setup

To verify why unencrypted internal APIs leak credentials even on private subnets, identical requests carrying a test Bearer token (`Authorization: Bearer super-secret-password`) and response payload (`SECRET_TOKEN=Kalahari-Day7-Test`) were captured over two transports:

1. **Plaintext HTTP** served via `python3 -m http.server 8080`
2. **HTTPS / TLS** served via Python `ssl.SSLContext` (`PROTOCOL_TLS_SERVER`) with a 2048-bit RSA self-signed certificate (`/CN=rocky-target.lab`) on port `8443`

Packet capture command executed on `[KALI]` Adapter 2 (`eth1`):

```bash
sudo tcpdump -i eth1 -w ~/http_vs_tls.pcap 'host 192.168.56.101 and (port 8080 or port 8443)'
```

---

## 2. Findings: Plaintext HTTP (`8080/tcp`)

Filtering by `http` in Wireshark and selecting **Follow → TCP Stream** reconstructs the entire client-server exchange in cleartext:

- **Request Header Exposure:** `Authorization: Bearer super-secret-password` is directly readable in the packet payload.
- **Response Body Exposure:** `SECRET_TOKEN=Kalahari-Day7-Test` is returned unencrypted in the `200 OK` body.
- **Risk:** Any host able to observe subnet traffic (misconfigured switch span, ARP spoofing, or compromised jump host) recovers credentials and application data immediately.

---

## 3. Findings: HTTPS / TLS (`8443/tcp`)

Filtering by `tls` in Wireshark demonstrates the boundary between **visible handshake metadata** and **encrypted application traffic**:

- **Visible Metadata (Pre-Encryption):**
  - `Client Hello` / `Server Hello` negotiate the TLS protocol version and cipher suite.
  - Server certificate exchange exposes subject metadata (`CN=rocky-target.lab`) and public key parameters.
- **Protected Payload (`Application Data`):**
  - Selecting **Follow → TCP Stream** after the handshake yields only encrypted binary bytes.
  - Neither the `Authorization: Bearer` header nor `SECRET_TOKEN=Kalahari-Day7-Test` is recoverable from the wire.

---

## 4. Defensive Takeaways

1. **Encrypt east-west internal traffic too:** Even isolated LAN/management traffic (`Kalahari Compute`, internal REST APIs) must use TLS rather than assuming network isolation prevents sniffing.
2. **Account for leaked metadata:** TLS protects payloads, not traffic patterns, destination IPs/ports, or certificate `CN`/SAN fields—combine TLS with firewall least privilege (`firewalld` restricting exposed ports).
3. **Verify CA trust in production:** Self-signed certs (`curl -k`) protect against passive sniffing but remain vulnerable to active MitM unless clients validate a trusted CA or pin the certificate.
