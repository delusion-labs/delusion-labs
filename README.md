# Delusion Labs

**Local-first Linux security, applied cryptography, and AI agent infrastructure in Rust.**  
Maintained by **Frederico Fernando Murino Nogueira** · Italy · `delusionlaboratories@gmail.com`

---

## Flagship Projects

| Project | Role | Stack & License |
| --- | --- | --- |
| [**Buttersauce**](https://github.com/delusion-labs/buttersauce) | Open-source local-first Linux AI coding workbench with Bubblewrap containment, fail-closed `LOCAL_ONLY=1`, Vision Firewall, and live 4-vector Burn Test (`57.3 MB` idle RSS, `100/100` module eval). | Rust · Tauri 2 · SQLite · `MIT OR Apache-2.0` |
| [**Buttersauce Vault**](https://delusion-labs.github.io/buttersauce-vault-site/) | Local-first Linux credential broker for AI agents, MCP servers, and CLI tools: `_bsvault` separate-UID custody, phantom-token proxy, single-repo GitHub App `ghs_` minting, streamed secret scrubbing, Ed25519 paired approvals, and SHA-256 audit chain. | Rust · Bubblewrap `>= 0.12.0` · Tauri 2 · `MIT OR Apache-2.0` |
| [**Technical & Forensics Dossier**](https://github.com/delusion-labs/technical-dossier) | Systems architecture, digital forensics (**CANONE** — *Legge 48/2008*, *ISO/IEC 27037* chain-of-custody), and public smart-contract security audits (**ENS v2** ERC-7579/4337, **GMTrade `gmx-solana`**, **dGoods**). | Applied Cryptography · Forensics · Auditing |

---

## Security & Engineering Principles

- **Zero theater, fail closed:** Enforce boundaries at the OS and wire layer (Unix UID separation, `bwrap --unshare-net`, canonicalized paths, single-repository GitHub App tokens) instead of prompt-level promises.
- **Reproducible proof over marketing copy:** Publish real verification scripts, burn tests, live-daemon behavior, and explicit threat-model limits alongside every tool.
- **Local-only custody:** Zero hosted vaults, zero telemetry phone-home, and always-free encrypted vault export/restore.

## Contact & Security Disclosures

- **Security advisories:** Use GitHub Private Vulnerability Reporting on the relevant repository or email `delusionlaboratories@gmail.com` (72-hour acknowledgment target).
- **Website & live Vault preview:** [delusion-labs.github.io/buttersauce-vault-site](https://delusion-labs.github.io/buttersauce-vault-site/)
