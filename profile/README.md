<p align="center">
  <img src="./assets/qyron-hero.png" width="1600" alt="QYRON — The Sealed Layer for AI Agents. Official QYRON mark beside a metallic sealed treasury core and orbital particles.">
</p>

<p align="center">
  <a href="https://qyronpq.xyz">Website</a> &nbsp;·&nbsp;
  <a href="https://x.com/qyronpq">X</a> &nbsp;·&nbsp;
  <a href="https://github.com/Qyron-Post-Quantum/qyron-contracts">Contracts</a> &nbsp;·&nbsp;
  <a href="https://github.com/Qyron-Post-Quantum/qyron-crypto">Cryptography</a> &nbsp;·&nbsp;
  <a href="https://github.com/Qyron-Post-Quantum/qyron-docs">Documentation</a>
</p>

## About QYRON

QYRON is post-quantum treasury infrastructure for autonomous AI agents, combining dual-signature owner authorization, bounded spending and programmable capital.

**Live on Robinhood Chain mainnet · Chain ID 4663.** Owner keys stay on the owner's device. Agents receive explicit spending permissions, without unrestricted Treasury withdrawal authority.

## Core infrastructure

<p align="center">
  <img src="./assets/qyron-technology.webp" width="1600" alt="Three connected mechanisms: independent authorization keys, a sealed programmable treasury, and an agent inside a bounded spending perimeter.">
</p>

- **Treasury+** — Programmable ETH treasury with an immutable **0.001 ETH normal-deposit balance cap** per Treasury.
- **ECDSA + ML-DSA-44** — Both owner signatures authorize withdrawals and allowances, with ML-DSA-44 verified on-chain.
- **Bounded agent spending** — Agents sign with their own ECDSA key, within on-chain recipient restrictions, per-transaction, period and lifetime limits, and expiry. Each bounded spend does not require a fresh owner PQ signature.
- **Freeze and revocation** — Manual on-chain controls stop spending or permanently revoke an allowance.
- **Sentinel monitoring** — Off-chain visibility and recovery coordination while the service is awake. Monitoring and Guard policy evaluation are advisory; they cannot block direct contract calls. A gateway emergency stop does not freeze Treasury funds.

## Open-source repositories

<p align="center">
  <img src="./assets/qyron-developers.webp" width="1600" alt="Connected monochrome terminals, contract modules and compute infrastructure representing QYRON's open-source developer ecosystem.">
</p>

**[qyron-contracts](https://github.com/Qyron-Post-Quantum/qyron-contracts)**<br>
Smart contracts, Treasury+ infrastructure, Quantum Vault and mainnet deployment references.

**[qyron-crypto](https://github.com/Qyron-Post-Quantum/qyron-crypto)**<br>
ML-DSA-44 cryptographic library, authorization encoding and encrypted key backups.

**[qyron-docs](https://github.com/Qyron-Post-Quantum/qyron-docs)**<br>
Architecture, integration guidance and security documentation.

## Roadmap

- **MVP1 — Treasury Infrastructure:** Released.
- **MVP2 — Agent Execution & Utility Expansion:** Planned.
- **MVP3 — Verifiable Sealed Runtime:** Planned.

Exchange execution, public sandbox and hardware TEE are not live MVP1 capabilities.

## Security

**Public experimental mainnet. Unaudited. Not independently reviewed.** Use only amounts you can afford to lose. The normal-deposit cap is not a cumulative loss ceiling; force-sent ETH can exceed it. Losing either required owner key can permanently lock funds.

Read the [security policy](https://github.com/Qyron-Post-Quantum/.github/blob/main/SECURITY.md) and [known security disclosures](https://github.com/Qyron-Post-Quantum/qyron-docs/blob/main/SECURITY_DISCLOSURES.md).

Report vulnerabilities privately from the affected repository's **Security → Report a vulnerability** page: [contracts](https://github.com/Qyron-Post-Quantum/qyron-contracts/security) · [cryptography](https://github.com/Qyron-Post-Quantum/qyron-crypto/security). Do not include vulnerability details or key material in public issues. If private reporting is unavailable, follow the fallback channel in the security policy.
