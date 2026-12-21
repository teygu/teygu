# TEYGU

[TEYGU](https://teygu.com/en/) checks sensitive operations before they run. For example, when an AI agent requests a payment, Shield checks the amount and recipient against policy. Enforcer verifies the permit and uses the key in its vault. The agent never needs the signing key. A separate Witness can attest to the decision.

To enforce this boundary, restrict direct access to the destination and its credentials. Anyone who can bypass the gateway can also bypass its checks.

## Try it

- [Run 14 browser checks](https://teygu.com/en/trial) with synthetic data or write a custom rule. No signup is required.
- [Download the Linux x86_64 trial](https://teygu.com/en/plans#download) for ten offline checks and a signed report.
- [Change one byte in a sample file](https://teygu.com/en/#release-check) to see how Shield checks release integrity.
- [Plan an integration](https://teygu.com/en/integration) or read the [API reference](https://teygu.com/en/api-docs). Approved pilots can use the [Enforcer portal](https://api.teygu.com/api/customer/enforcer/portal?lang=en).

## Public repositories

| Repository | Scope |
| --- | --- |
| [teygu-connectors](https://github.com/teygu/teygu-connectors) | OpenAPI contract for 23 paths, a public trial script, and examples for Rust, Node.js, Java and Nginx. |
| [enforcer-mcp-profiles](https://github.com/teygu/enforcer-mcp-profiles) | Configuration examples and signed release metadata for the licensed Linux x86_64 pilot. |
| [`secp256k1-quantum-lean4`](https://github.com/teygu/secp256k1-quantum-lean4) | Sub-800 logical-qubit `secp256k1` resource estimates, high-noise GPU post-processing, 2-to-13-node coordinator simulation, preprint PDF, and `14/14` zero-axiom Lean 4.35.0 proofs. |

## Payment validation · 20 December 2026

[English report](https://teygu.com/en/validation) · [Türkçe sonuçlar](https://teygu.com/dogrulama) · [24 intervals (CSV)](validation/payments-2026-12-20.csv) · [Test report (PDF)](https://teygu.com/TEYGU-Payment-Test.pdf)

In a one-hour synthetic test, two gateways posted 49,800 approved payments to a local SQLite ledger. Balances matched after every interval. The target rejected all 24 requests whose amounts increased by one kuruş after approval. A separate concurrency test sent the same order through both gateways at once. It posted once in each of three runs.

The two gateways shared a process on one Mac. Approval and posting ran in separate processes. Each interval lasted 150 seconds. Response times cover HTTP dispatch through reading the response body, in microseconds. At the highest scheduled rate (32 requests/s), p99 was 168.638 ms. The highest interval p99 was 255.7 ms, rounded. Other builds ran on the host early in the test.

This internal run compressed a synthetic daily profile into one hour. A continuous 24-hour test, production capacity, physical HSMs and bank acceptance remain outside its scope.

## Other verification

- [Payment tests](https://teygu.com/en/solutions#banking-proof) passed 18 of 18 cases against TigerBeetle v0.18.1 in a controlled environment with synthetic payments.
- [Independent authorization prototype](https://teygu.com/en/shield#protection-scope) ran eight scenarios three times across three Linux virtual machines. The target ledgers recorded the nine authorized payments and no unauthorized or duplicate transfers in those runs. The prototype requires separate controls at the destination.
- On 21 December 2026, the engineering team ran 451 Rust tests (344 Shield and 107 Platform), 101 attack scenarios and nine Lean 4 proofs about the decision kernel. These results apply to the tested configurations and modeled properties.

## Security update · 21 December 2026

[Release 2026122102](https://github.com/teygu/enforcer-mcp-profiles#verify-a-pilot-download) requires single-use approval through a pending hold and binds the idempotency key to the signed digest. The Linux pilot includes both the gateway and the independent settlement service. A two-node synthetic test checked replay rejection and account risk propagation. A separate test interrupted the caller after authorization, checked for a single posting and submitted a new payment. Existing installations require an upgrade. Current v1 licenses, the production release manifest and website deployment permits use Ed25519. The hybrid verification tests cover a separate configuration.

## Research

- **Modular Quantum Controller IP (`Patent Application TR 2026/023744`):** Island-level error correction and selective pulse gating architecture between the syndrome decoder and pulse driver for neutral-atom (`AOD`), multi-zone trapped-ion (`QCCD` shuttle/laser), spin-photonic optical (`EOM/MZI`), and superconducting (`FPGA/microwave`) processors (`37/37` core software tests, `96/96` gating scenarios, `10/10` zero-axiom Lean 4 theorems, `208.57 ns` 4-island cycle mean; NDA co-design module adds `+6/6` zero-axiom Lean 4 theorems, `60%` fewer check gates, and `+45.17%` `QCCD` zone throughput; verified live on the Paris 24-mode `Quandela qpu:belenos` photonic QPU with `95.33%` optical visibility, `1,894 / 3,000` heralded photon-loss erasure capture, and `2.02 mHa` `H₂` dual-step phase accuracy; physical controller SDK shared under mutual NDA).

[Research notes](https://teygu.com/en/research) · [Contact](mailto:info@teygu.com)

Built in Ankara, Türkiye.
