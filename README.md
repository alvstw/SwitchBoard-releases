# SwitchBoard Releases

Signed macOS release archives and update channel metadata for SwitchBoard.

- **Releases:** Immutable `v<version>` GitHub Releases carry `switchboard-<version>-osx-arm64.zip`, `switchboard-<version>-osx-x64.zip`, `release-manifest.json`, `release-manifest.sig`, and `SHA256SUMS.txt`.
- **Channel feeds:** Signed `channels/{stable,beta,alpha}.json` and detached `.sig` companions are served from GitHub Pages at `https://alvstw.github.io/SwitchBoard-releases/channels/`.
- **Verification:** All release and channel documents are signed with ECDSA P-384 / SHA-384 (IEEE P1363) and verified against the public key compiled into SwitchBoard.
