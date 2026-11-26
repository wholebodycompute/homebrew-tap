# Whole Body Compute — Official Homebrew Tap

Official Homebrew Formula (`body` CLI) and Apple-notarized macOS Cask (`Whole Body Compute.app` TCC broker) for [Whole Body Compute](https://wholebodycompute.com).

## Quick Install (macOS)

```bash
# 1. Add & trust the official tap (Homebrew 5+)
brew tap wholebodycompute/tap
brew trust wholebodycompute/tap

# 2. Install the `body` CLI & local <3ms AST context shield
brew install wholebodycompute/tap/whole-body-compute

# 3. Install the Apple-notarized macOS TCC broker (Eyes, Hands & Ears — zero Terminal TCC)
brew install --cask wholebodycompute/tap/whole-body-compute

# 4. Awaken in any coding workspace
body begin
```

## Security & Auditable Verification

- **Apple-Notarized & Stapled Universal Binary:** `Whole Body Compute.app` (`com.wholebodycompute.app`) is signed under Apple Developer ID Team `Y25SHBA3P5` with Hardened Runtime and strict Library Validation (`0` Python or third-party dylibs inside TCC).
- **Pinned SHA-256 Manifests:** Inspect both manifests directly before installing:
  ```bash
  brew cat --formula wholebodycompute/tap/whole-body-compute
  brew cat --cask wholebodycompute/tap/whole-body-compute
  ```
- **Security Architecture & Threat Model:** [https://wholebodycompute.com/security](https://wholebodycompute.com/security)
