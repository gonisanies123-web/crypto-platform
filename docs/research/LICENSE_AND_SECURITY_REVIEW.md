# License and Security Review: Exodus OSS References

**Purpose:** Preliminary engineering/legal diligence for studying public Exodus repositories. This is not legal advice, a complete license scan, or a security audit. It does not grant permission to copy code.

## Executive summary

- `ExodusOSS/crypto` reports an MIT license, and its root `LICENSE` contains the MIT grant and Exodus Movement copyright. Any reuse must preserve the copyright and license notice and comply with third-party licenses.
- `ExodusOSS/hydra` repository metadata reviewed does not declare a repository-level license. Package-level declarations vary: inspected examples include `MIT` and `UNLICENSED`. The package license and included LICENSE file are decisive for a potential component, not the repository's public visibility.
- `ExodusOSS/assets` repository metadata reviewed does not declare a repository-level license. The README describes a broad multi-package workspace. Selected Bitcoin package manifests declare MIT and contain a package LICENSE; this does not establish a license for all assets or dependencies.
- No code was copied. This report recommends a path-specific review and SBOM before adopting any source or package.

## License findings by repository

### ExodusOSS/crypto

- Metadata identifies the MIT license; root `LICENSE` names Copyright (c) 2022 Exodus Movement.
- The package manifest also declares `"license": "MIT"` and lists runtime Noble dependencies.
- MIT generally requires preserving the copyright and permission notice in copies or substantial portions. Follow the actual included license text, not this summary.
- Third-party dependency licenses remain separate obligations; inspect the resolved lockfile and SBOM for the precise version chosen.
- Candidate code paths reviewed include `randomBytes.browser.js`, `randomBytes.native.js`, `hash.*`, `hmac.*`, `secp256k1.mjs`, and `keccak.mjs`. Review the whole package and tests before adoption.

### ExodusOSS/hydra

- Repository metadata showed no license value. No single root-level license conclusion is made here.
- `features/wallet/package.json` declares MIT; `features/tx-signer/package.json` declares MIT.
- `adapters/keystore-mobile/package.json` and `adapters/fetch-factory/package.json` declare MIT, and each directory contains a LICENSE file in the examined snapshot.
- `libraries/atoms/package.json` says `UNLICENSED`; `adapters/platform-info/package.json` also says `UNLICENSED`. Do not reuse these packages without separate explicit permission.
- The inspected package manifest for `adapters/storage-encrypted` indicates a local LICENSE file exists, but its exact package license text was not re-read and should not be presumed MIT. Treat as unresolved.
- A package license does not necessarily cover bundled artwork, trademarks, data, third-party vendored code or external dependencies; review each separately.

### ExodusOSS/assets

- Repository metadata showed no license value.
- `bitcoin/bitcoin-lib` and `bitcoin/bitcoin-api` manifests declare MIT and their package directories contain a LICENSE file at the examined snapshot. `bitcoin/bitcoin-meta` also has a package LICENSE.
- No blanket license applies to every asset package solely from those examples. Verify `solana/solana-plugin` and every candidate package's own manifest/LICENSE at the exact commit.
- Assets README says some private Exodus packages require Exodus credentials; do not configure this project to depend on unavailable private packages.

## Security findings and cautions

### Entropy and platform dispatch

The crypto README says React Native randomness requires a working `globalThis.crypto.getRandomValues` polyfill and Buffer support. `randomBytes.native.js` routes to the browser implementation, which calls `crypto.getRandomValues`. Integration must fail closed if the CSPRNG is unavailable; never fall back to `Math.random`, timestamps or server-provided entropy. Test bundler resolution and real platform builds rather than relying solely on Node tests.

### Secret ownership and persistence

Hydra's wallet README makes `seedStorage` an injected dependency and states that encryption is the storage layer's responsibility. This separation is useful, but a wallet app must prove that the configured storage encrypts locally, does not sync/backup unexpectedly, and does not leak through logs, telemetry, crash handling, browser persistence or support tooling. The mobile keystore README shows a platform adapter and authentication options; these do not by themselves guarantee secure configuration.

For this project, recovery phrases, seed material and private keys must remain client-side. Backend, database, Redis, ROOT ADMIN, analytics and observability must never receive them. Do not collect production phrases as test fixtures.

### Signing and transaction semantics

The tx-signer documentation shows delegation to software and hardware wallet signers but does not, by itself, prove correct transaction decoding, chain-domain separation or human-readable review. Before adoption or independent implementation, validate that the exact bytes reviewed are the bytes signed; enforce network/chain IDs; handle nonce, fee, memo and token approval semantics; and test against independently sourced vectors.

### Network/RPC boundaries

Asset API modules are networking-capable and can contact RPC or other provider endpoints. Treat their responses as untrusted. Validate schemas, chain identity, amount ranges and finality; isolate provider credentials; guard against replay, stale quotes, malformed data and SSRF in server-side RPC configuration. Public addresses/history may be sensitive even though they are not private keys.

### Dependencies and supply chain

- Pin direct and transitive dependencies with a committed lockfile.
- Review package origin, release integrity, install scripts, native modules and license metadata.
- Generate an SBOM for production artifacts.
- Add dependency and secret scanning that can run on GitHub Actions without paid products or credentials.
- Do not import Exodus internal workspace dependency syntax as if it were a public npm package guarantee.
- Verify exact current versions; the inspected snapshots are pinned for research but are not a claim that those are the latest releases.

### UI and brand

Only use original project branding, layout details and assets. Do not copy Exodus marks, logo, illustrations, proprietary artwork, screenshots or closed-source code. Functional patterns and publicly documented standards can inform independent design, but legal review should assess any close visual imitation or data redistribution.

## Review evidence and limits

The findings link to pinned revisions in the companion report [`EXODUS_REPOSITORY_ANALYSIS.md`](./EXODUS_REPOSITORY_ANALYSIS.md) and candidate matrix in [`REUSABLE_COMPONENTS.md`](./REUSABLE_COMPONENTS.md). Reviewers should reopen those source paths, package manifests and license texts before approving a dependency. This research did not run Exodus tests, perform a vulnerability scan, test packages in an application, or review every file and dependency.

## Required gate before adopting any upstream code

1. Record exact path, commit, version, authorship, license and copyright notices.
2. Confirm license applies to the specific source and all included assets/data.
3. Review all runtime and transitive dependency licenses, vulnerabilities and provenance.
4. Build an SBOM and document required notices.
5. Review implementation and tests for the precise feature; no package-name-based assumptions.
6. Validate on all target runtimes and test failure behavior (especially RNG and secure storage).
7. Perform independent wallet security review and test vectors for cryptography/signing.
8. Obtain legal approval and maintain a source attribution record.
9. Preserve required license notices and comply with upstream terms in distributions.
10. Record the decision in the project's ADR and component inventory.

## Pinned primary sources

- [Crypto LICENSE](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/LICENSE)
- [Crypto manifest](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/package.json)
- [Crypto runtime requirements](https://github.com/ExodusOSS/crypto/blob/256ab25e70585ae035a3e98683607d429521dddc/README.md)
- [Hydra wallet manifest](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/features/wallet/package.json)
- [Hydra wallet README](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/features/wallet/README.md)
- [Hydra keystore manifest](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/adapters/keystore-mobile/package.json)
- [Hydra atoms manifest](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/libraries/atoms/package.json)
- [Hydra platform-info manifest](https://github.com/ExodusOSS/hydra/blob/e550f650f968c3abf2d9a00c03ac22b2d1898ec3/adapters/platform-info/package.json)
- [Assets Bitcoin library manifest](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/bitcoin/bitcoin-lib/package.json)
- [Assets Bitcoin API manifest](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/bitcoin/bitcoin-api/package.json)
- [Assets package structure documentation](https://github.com/ExodusOSS/assets/blob/de40e45db8438cee1c166f9367a930bc5ad5b295/docs/asset-packages.md)
