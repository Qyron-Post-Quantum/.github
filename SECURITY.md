# Security policy

QYRON is **experimental and unaudited**. Mainnet contracts hold real ETH under small immutable caps.

## Reporting a vulnerability

- Report privately with GitHub **private vulnerability reporting**: open the affected repository's **Security** tab and choose **Report a vulnerability**.
- Do not open public issues, discussions or pull requests for vulnerabilities.
- Include the affected repository, commit, contract address (if any), impact and reproduction steps.
- Never include real private keys, seeds or backup passwords. Use test keys.

We aim to acknowledge reports within **5 business days**. This is a best-effort target, not a guaranteed service level. There is currently no bug bounty.

**Primary channel:** GitHub private vulnerability reporting.

**Fallback:** if private reporting is unavailable to you, email **official@qyronpq.xyz** asking for a private channel. Do not put exploit details or any key material in the first email.

## Scope

| In scope | Out of scope |
|---|---|
| `qyron-contracts`: Treasury+, Quantum Vault, key registry, authorization encoding | Vendored Fireblocks verifier internals (report upstream as well) |
| `qyron-crypto`: ML-DSA-44 usage, encoding, key backup | Third-party wallets, RPC providers and Robinhood Chain itself |
| Deployed contracts listed in `qyron-contracts/deployments/4663.json` | Social engineering, denial of service against hosted services |

Known limitations are documented in [`qyron-docs/SECURITY_DISCLOSURES.md`](https://github.com/Qyron-Post-Quantum/qyron-docs/blob/main/SECURITY_DISCLOSURES.md). A report about a listed limitation is welcome if it shows a new impact.
