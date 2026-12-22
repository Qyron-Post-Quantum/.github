<p align="center">
  <img src="qyron-mark.svg" width="72" height="72" alt="QYRON">
</p>

<h1 align="center">QYRON</h1>
<p align="center"><b>The Sealed Layer for AI Agents.</b></p>
<p align="center">Post-quantum authorization and programmable capital boundaries for autonomous agents on Robinhood Chain.</p>
<p align="center"><a href="https://qyronpq.xyz">qyronpq.xyz</a> · <a href="https://x.com/qyronpq">@qyronpq</a> · Robinhood Chain · chain ID 4663</p>

---

Owner keys stay on the owner's device. Agents receive bounded, revocable permissions that the contract enforces.

- **Treasury+**: an ETH treasury on Robinhood Chain mainnet. Owner withdrawals and allowance changes require **ECDSA + ML-DSA-44 (NIST FIPS 204)**, with ML-DSA-44 verified on-chain.
- **Bounded agents**: agents spend with their own key inside per-transaction, period and lifetime caps, an expiry and a recipient allow-list. Owners and guardians can freeze or revoke at any time.

| Status | |
|---|---|
| **Live** (public experimental mainnet) | ETH-only Treasury+ with an immutable 0.001 ETH normal-deposit cap per Treasury · V1 Quantum Vault |
| **Experimental services** | Guard, Sentinel, Radar, MCP agent interface (limited scope, hosted by QYRON) |
| **Simulated** | Paper trading |
| **Planned** | Exchange execution, sandbox, hardware TEE, token support, cross-chain |

> **Experimental. Unaudited. Not independently reviewed.** Use only amounts you can afford to lose. QYRON is not "quantum-proof".

### Repositories

| Repository | |
|---|---|
| [qyron-contracts](https://github.com/Qyron-Post-Quantum/qyron-contracts) | Treasury+ and Quantum Vault Solidity contracts, ABIs, mainnet deployments |
| [qyron-crypto](https://github.com/Qyron-Post-Quantum/qyron-crypto) | ML-DSA-44 engine: keys, authorization encoding, encrypted backup |
| [qyron-docs](https://github.com/Qyron-Post-Quantum/qyron-docs) | Architecture, Treasury+, integration and security disclosures |

Security reports: use private vulnerability reporting on the affected repository; see [SECURITY.md](https://github.com/Qyron-Post-Quantum/.github/blob/main/SECURITY.md). Other contact: official@qyronpq.xyz.
