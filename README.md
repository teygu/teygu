# TEYGU

**The independent safety lock for every autonomous system.** Built in Ankara, Türkiye.

Software applications, AI agents, and remotely operated autonomous or robotic systems should not hold raw signing keys or decide on their own when money moves, production code changes, or physical actuators run. TEYGU places a standalone Pure Rust verification layer outside the executing system. Sensitive commands require a content-bound, single-use permit backed by dual signatures (`Ed25519 + NIST FIPS 204 ML-DSA-65`) and an independent audit server (`teygu-witness`). Without a valid permit, the protected action does not run.

## Public Repositories

| Repository | Scope |
| --- | --- |
| [`secp256k1-quantum-lean4`](https://github.com/teygu/secp256k1-quantum-lean4) | Sub-800 logical-qubit `secp256k1` resource estimates, high-noise GPU post-processing, 2-to-13-node coordinator simulation, preprint PDF, and `14/14` zero-axiom Lean 4.35.0 proofs. |
| [`teygu-connectors`](https://github.com/teygu/teygu-connectors) | Zero-dependency Pure Rust (`Axum` & `robotics_teleop_enforcer.rs`), `Node.js` (`Express` + built-in single-chunk BLAKE3 & Ed25519), `Java 17` (`Spring Boot`), and `Nginx` Shadow Mode templates plus the 21-route OpenAPI 3.1 contract (`15` live scenarios including `iso20022`). |
| [`enforcer-mcp-profiles`](https://github.com/teygu/enforcer-mcp-profiles) | Ed25519 release-signature verification for `teygu-enforcer` (`macOS arm64`, `Linux x86_64`, `Windows x86_64`), reference `mcp-wrap` firewall profiles, and synthetic attack vectors. |

## Core Architecture

- **Keyless Execution Gateway & Zero-Code Financial Proxy (`teygu-enforcer`):** Wraps local MCP servers (`Claude Desktop`, `Cursor`, `Windsurf`, `Antigravity`) in one command (`teygu-enforcer mcp-wrap`), runs as a zero-code REST JSON & `ISO 20022 XML (pain.001 / pacs.008)` financial reverse-proxy (`teygu-enforcer gateway` in `shadow` or `enforce` mode) with active-active HA cluster synchronization (`teygu-enforcer coordinator`) and offline 4-Eyes `Ed25519 + NIST FIPS 204 ML-DSA-65` holds (`approve-hold-sign`), or serves as an enterprise HTTP/MCP/vault-signer gateway. Every self-hosted binary requires pilot approval plus a TEYGU Ed25519-signed time-locked `license.json` enforced alongside a persistent SQLite monotonic clock-rollback ratchet. Unwraps root keys from `0600` keyfiles or external OpenSSL/PKCS#11/KMS commands (`CommandKmsKeyBackend`), seals persistent hybrid PQ identities with `ChaCha20-Poly1305`, wipes buffers via `Zeroize`, and scrubs leaked tokens from outputs (verified `15/15` end-to-end against open-source `TigerBeetle v0.18.1` double-entry accounting).
- **Multi-Agent Transitive Taint & Edge Robotics Lock:** Tracks taint across separate agents via `trace_id` (such as a reader or vision agent poisoning an execution or actuator agent), compiles to a `<16 MB` zero-panic Pure Rust edge binary (`20/20` `#![forbid(unsafe_code)]` crates, `190` workspace tests) with 24/7 firmware Merkle sealing (`LiveSentinel`), and enforces hard parameter caps (`robotics.teleop_actuate`, `torque_nm <= 40`) before actuation.
- **Finance, Payments & Institutional Crypto Controls:** Combines `Z3` independent balance reconciliation, cumulative sliding-window velocity caps (anti-smurfing), pre-sign raw EVM transaction X-Ray decoding (`1.83 us`), and scoped single-account quarantine that halts only the breached flow while clean traffic continues.
- **Linear Single-Use Permits & Air-Gapped Witness (`teygu-shield` + `teygu-witness`):** Every permit is bound to actor, session, payload hash, audience, and expiry, dual-signed with `Ed25519 + NIST FIPS 204 ML-DSA-65` by both Shield and the detached Witness, and consumed atomically once in SQLite (`verify_and_consume_once_hybrid`). Air-gapped deployments run completely offline with zero external telemetry, root log-deletion detection on the independent Witness server, and standard `CEF` SIEM alert streaming.
- **End-to-End Post-Quantum Cryptography (`require_pq_strict`):** Single-use execution permits (`ExecutionPermit`), detached witness receipts (`WitnessReceipt`), release and firmware seals (`seal-release --pq-pubkey-b64`), human `Step-Up` approvals, offline `unlock` / `mode-downgrade` / `hold-release` overrides, execution receipts, and single-use teleop or partner envelopes combine classical `Ed25519` / `X25519` with `NIST FIPS 204 ML-DSA-65` and `NIST FIPS 203 ML-KEM-768`. Setting `require_pq_strict: true` rejects classical-only fallback across every surface (verified by the `101/101` `D1-D19` attack gauntlet).
- **Machine-Checked Proofs:** Both the decision-kernel invariants (`8/8` kernel theorems) and the public quantum control and `secp256k1` resource models are checked mechanically in Lean 4.35.0 with zero axioms (`0 sorryAx`, `0 Classical.choice`, `0 propext`, `0 Quot.sound`).
- **Modular Quantum Controller IP (`Patent Application TR 2026/023744`):** Island-level error correction and selective pulse gating architecture between the syndrome decoder and pulse driver for neutral-atom (`AOD`), multi-zone trapped-ion (`QCCD` shuttle/laser), spin-photonic optical (`EOM/MZI`), and superconducting (`FPGA/microwave`) processors (`37/37` core software tests, `96/96` gating scenarios, `10/10` zero-axiom Lean 4 theorems, `208.57 ns` 4-island cycle mean; NDA co-design module adds `+6/6` zero-axiom Lean 4 theorems, `60%` fewer check gates, and `+45.17%` `QCCD` zone throughput; verified live on the Paris 24-mode `Quandela qpu:belenos` photonic QPU with `95.33%` optical visibility, `1,894 / 3,000` heralded photon-loss erasure capture, and `2.02 mHa` `H₂` dual-step phase accuracy; physical controller SDK shared under mutual NDA).

## Links

- Website: [teygu.com/en](https://teygu.com/en/)
- Live Browser Sandbox (`15` scenarios including `ISO 20022`, no signup): [teygu.com/en/trial](https://teygu.com/en/trial)
- Open-Source Core Banking (`TigerBeetle v0.18.1` `15/15`) Scorecard: [teygu.com/en/solutions#banking-proof](https://teygu.com/en/solutions#banking-proof)
- Quantum Control IP (OEM & Investors): [teygu.com/en/quantum](https://teygu.com/en/quantum)
- Security Research: [teygu.com/en/research](https://teygu.com/en/research)
- Pilot-Gated Enforcer Portal: [api.teygu.com/api/customer/enforcer/portal?lang=en](https://api.teygu.com/api/customer/enforcer/portal?lang=en)
- Contact: `info@teygu.com`
