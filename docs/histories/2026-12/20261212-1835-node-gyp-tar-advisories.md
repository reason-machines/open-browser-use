# Bump node-gyp to 13.2.0 to move tar past open advisories

Request (condensed): resolve GHSA-7c32-79xj-j3jp and the other 21 node-tar advisories OSV reports for tar 7.5.24, which `packages/open-browser-use-electron` pulls in as a production dependency through `node-gyp` 12.4.0.

- **No fixed tar 7.x exists:** 7.5.24 is the last 7.x release and OSV's first fixed version is 8.0.2.
- **Why not a `tar` override:** forcing tar 8 under node-gyp 12.4.0 breaks it. `node-gyp install` fails with `TypeError: extract needs input or file` while extracting Node headers, because tar 8 changed the streaming `extract()` call node-gyp 12 uses.
- **node-gyp 13.2.0:** upstream moved to `tar ^8.0.2` and changed its download handling to match. The lockfile now resolves tar 8.1.8 (OSV clean), and tar 7's helper packages (`@isaacs/fs-minipass`, `chownr`, `minipass`, `minizlib`, `yallist`) drop out. The root `undici: ^7.30.2` override stays, so node-gyp keeps using undici 7.x as it did before (now 7.30.5).
- **Node floor:** node-gyp 13 declares `^22.22.2 || ^24.15.0 || >=26.0.0`, which is narrower than this package's `>=22`. CI runs Node 24. The package's own `engines` field is unchanged.
- Verified on Node 22.23.5: `node-gyp install` (header download and extract through tar 8) and `node-gyp rebuild` produce `build/Release/iab_peer.node`, `scripts/build-native.mjs` succeeds, the workspace typecheck passes, and the JS tests pass. OSV reports no advisories for any package in the new lockfile.

Files: `packages/open-browser-use-electron/package.json`, `pnpm-lock.yaml`.
