# 0xlazorr

Systems security researcher and tooling engineer building host defense, network detection, cryptography, application security, and firmware verification tools in Rust, Python, C, and Bash.

## Cybersecurity Projects

### Detection, Monitoring, and Network Defense
- [warden-edr](https://github.com/0xlazorr/warden-edr): Linux endpoint monitor and `/proc` memory anomaly hunter in Rust with SHA-256 file integrity monitoring.
- [aegis-nids](https://github.com/0xlazorr/aegis-nids): Zero-copy network intrusion detection engine in Rust with TCP scan tracking, ARP spoofing detection, and DNS Shannon entropy analysis.
- [wids-sentinel](https://github.com/0xlazorr/wids-sentinel): 802.11 wireless intrusion detection system for rogue AP, evil twin, and deauth flood detection.
- [mini-siem](https://github.com/0xlazorr/mini-siem): Syslog collector, normalizer, SQLite event store, YAML detection rules, and search interface.
- [log-auto-blocker](https://github.com/0xlazorr/log-auto-blocker): Auth-log sliding-window intrusion blocker backed by nftables sets.
- [mini-dns-sinkhole](https://github.com/0xlazorr/mini-dns-sinkhole): Asyncio UDP/TCP DNS sinkhole with suffix blocklists and SQLite stats.
- [phantom-honeypot](https://github.com/0xlazorr/phantom-honeypot): Multi-protocol deception sensor for SSH, Redis, and HTTP exploit capture.
- [ssh-honeypot](https://github.com/0xlazorr/ssh-honeypot): Paramiko SSH decoy server logging authentication attempts to JSON lines.
- [spectre-pivot](https://github.com/0xlazorr/spectre-pivot): Asyncio subnet scanner, banner fingerprinter, and misconfiguration auditor.
- [umbra-tunnel](https://github.com/0xlazorr/umbra-tunnel): DPI-resistant TCP tunnel using synthetic TLS framing, ephemeral keys, and explicit FSMs.

### Applied Cryptography and Identity
- [secrets-vault](https://github.com/0xlazorr/secrets-vault): Encrypted secrets vault in Rust using Argon2id, ChaCha20-Poly1305, explicit vault FSM, and RAM zeroization.
- [e2e-encrypted-chat](https://github.com/0xlazorr/e2e-encrypted-chat): End-to-end encrypted TCP chat with X25519, Ed25519 TOFU, HKDF-SHA256, and ChaCha20-Poly1305.
- [password-vault](https://github.com/0xlazorr/password-vault): Encrypted CLI password vault using Argon2id and AES-256-GCM.
- [totp-authenticator](https://github.com/0xlazorr/totp-authenticator): RFC 4226 HOTP and RFC 6238 TOTP authenticator with encrypted storage.
- [shamir-secret-sharing](https://github.com/0xlazorr/shamir-secret-sharing): Threshold secret splitting and Lagrange reconstruction over GF(2^521 - 1).
- [oauth2-pkce](https://github.com/0xlazorr/oauth2-pkce): OAuth 2.0 Authorization Code with PKCE client and RS256 JWKS verifier.
- [login-rate-limiter](https://github.com/0xlazorr/login-rate-limiter): Argon2id login service with IPv6 /64 sliding-window backoff.
- [expiring-file-share](https://github.com/0xlazorr/expiring-file-share): Browser-encrypted expiring file-share service with atomic SQLite download limits.
- [tamper-evident-audit-log](https://github.com/0xlazorr/tamper-evident-audit-log): Hash-chained append-only audit log with file locking and Ed25519 checkpoints.
- [proximity-attendance](https://github.com/0xlazorr/proximity-attendance): Offline-first BLE cryptographic proximity attendance protocol (ATT1) using ECDSA P-256.

### Application, Binary, and Low-Level Security
- [custom-sast](https://github.com/0xlazorr/custom-sast): Python AST static security linter with alias resolution and `noqa` support.
- [git-secret-scanner](https://github.com/0xlazorr/git-secret-scanner): Working-tree, staged-index, and git-history secret scanner using regex and Shannon entropy.
- [dep-vuln-scanner](https://github.com/0xlazorr/dep-vuln-scanner): Python and npm lockfile vulnerability scanner backed by OSV.dev.
- [fuzz-ini-parser](https://github.com/0xlazorr/fuzz-ini-parser): Bounds-checked C INI parser tested with libFuzzer, AddressSanitizer, and UBSan.
- [constant-time-lab](https://github.com/0xlazorr/constant-time-lab): C timing side-channel measurement, byte-by-byte recovery, and constant-time comparison lab.
- [stack-smash-lab](https://github.com/0xlazorr/stack-smash-lab): Controlled x86-64 stack frame and exploit-mitigation observation lab.

### Embedded, Firmware, and Systems Security
- [toy-secure-boot](https://github.com/0xlazorr/toy-secure-boot): ARM Cortex-M secure bootloader verifier and Ed25519 firmware signing tool.
- [serial-firmware-updater](https://github.com/0xlazorr/serial-firmware-updater): Dual-slot A/B firmware updater with wear-leveled state pages and rollback.
- [authenticated-uart](https://github.com/0xlazorr/authenticated-uart): Authenticated serial framing protocol with byte-wise resync FSM and replay defense.
- [hardware-rng-tester](https://github.com/0xlazorr/hardware-rng-tester): Physical noise statistical test suite with von Neumann and SHA-256 entropy conditioning.
- [secure-iot-network](https://github.com/0xlazorr/secure-iot-network): TLS-authenticated MQTT sensor nodes, topic ACLs, and replay-safe collector.
- [home-device-inventory](https://github.com/0xlazorr/home-device-inventory): LAN ARP device tracker with OUI lookup and randomized-MAC detection.

## Core Stack

- Languages: Rust, Python, C, Bash
- Platforms and Tools: Linux, `/proc` internals, nftables, Wireshark, Burp Suite, libFuzzer, ASan/UBSan, Git

## Contact

- GitHub: [github.com/0xlazorr](https://github.com/0xlazorr)
- X: [x.com/0xlazorr](https://x.com/0xlazorr)
- Email: `107036465+0xlazorr@users.noreply.github.com`
