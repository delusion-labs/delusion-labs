# Delusion Labs

**Local-first Linux security, applied cryptography, and AI agent infrastructure in Rust.**  
Web: [buttersauce.dev](https://buttersauce.dev) · Support: `support@buttersauce.dev` · Security: `security@buttersauce.dev`

---

## Products & Open-Source Infrastructure

| Project | Role | Stack & License |
| --- | --- | --- |
| [**Buttersauce Vault**](https://buttersauce.dev) | Local-first Linux credential broker for AI agents, MCP servers, and CLI tools. Separate `_bsvault` UID custody, phantom-token proxy, single-repo GitHub App `ghs_` minting, streamed secret scrubbing, Ed25519 paired approvals, and SHA-256 audit chain. | Rust · Bubblewrap `>= 0.12.0` · Tauri 2 · `MIT OR Apache-2.0` |
| [**Buttersauce IDE**](https://github.com/delusion-labs/buttersauce) | Open-source local-first Linux AI coding workbench with Bubblewrap containment, fail-closed `LOCAL_ONLY=1`, Vision Firewall, and live 4-vector Burn Test (`57.3 MB` idle RSS, `100/100` module eval). | Rust · Tauri 2 · SQLite · `MIT OR Apache-2.0` |
| [**Technical & Security Dossier**](https://github.com/delusion-labs/technical-dossier) | Systems architecture, digital forensics (**CANONE**), and public smart-contract security audits (**ENS v2** ERC-7579/4337, **GMTrade `gmx-solana`**). | Applied Cryptography · Forensics · Auditing |

---

## Engineering Standards

- **Fail-closed OS boundaries:** Enforce isolation at the Unix UID, Bubblewrap namespace, and outbound TLS wire layer instead of relying on prompt rules.
- **Reproducible proof:** Ship offline containment drills (`bsv drill`, `buttersauce-ctl burn-test`), reproducible benchmarks, and explicit threat-model boundaries with every release.
- **Zero cloud custody:** No hosted secret vaults, no telemetry phone-home, and always-free encrypted vault export and restore.
