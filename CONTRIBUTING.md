# Contributing to QYRON

Thank you for your interest. QYRON is an experimental security project, so changes are reviewed conservatively.

- **Issues:** bug reports and documentation fixes are welcome. Security issues go through private reporting ([SECURITY.md](SECURITY.md)), never public issues.
- **Pull requests:** open an issue first for anything beyond a small fix. Keep changes focused, add tests, and run `forge test` (contracts) or `pnpm test && pnpm typecheck` (crypto).
- **Deployed sources:** files under `qyron-contracts/src/` match verified mainnet deployments. Changes to them cannot alter deployed contracts and need a new, versioned contract.
- **Vendored code:** do not edit `src/vendor/**`; it must stay byte-identical to the pinned upstream commit.
- **Claims:** do not describe QYRON as audited, reviewed or "quantum-proof", and label estimates as estimates.
- **Language:** English.

## Licensing

- Code (`qyron-contracts`, `qyron-crypto`): MIT.
- Documentation (`qyron-docs`, this repository): CC BY 4.0.
- Third-party code keeps its own license and notices, for example the vendored Fireblocks verifier (MIT, © 2026 Fireblocks Ltd.) and forge-std (MIT / Apache-2.0).
- The QYRON name and logo are not licensed for reuse.

By contributing you agree that your contribution is licensed under the license of the repository you contribute to.
