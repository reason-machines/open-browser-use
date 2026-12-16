# Refresh semver to 7.8.6 for GHSA-rfgr-cjwv-66j6

Request (condensed): resolve GHSA-rfgr-cjwv-66j6 (CVE-2026-137201, moderate: ReDoS in semver range parsing), which OSV reports for semver 7.8.5. The lockfile pulled it in through `node-gyp` 13.2.0 (production dependency of `packages/open-browser-use-electron`) and `@electron/get` 5.1.0 (dev).

- **Change:** a targeted lockfile refresh with the pinned pnpm 8.15.9 (`pnpm update -r semver --depth Infinity`). Both parents already allow `^7`, so semver resolves to the fixed 7.8.6 patch release with no override and no other package movement.
- **Kept:** the root `undici: ^7.30.2` override is unchanged.
- Verified on Node 22.23.5: `pnpm install --frozen-lockfile`, `scripts/build-native.mjs` (node-gyp rebuild producing `build/Release/iab_peer.node`), workspace typecheck and JS tests pass. OSV reports no advisories for semver 7.8.6.
- npm users get the fix at the next `v*` release tag.

Files: `pnpm-lock.yaml`.
