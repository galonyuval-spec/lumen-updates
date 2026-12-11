# lumen-updates

Signed update packages for Lumen. `release/` is published by `.github/workflows/publish.yml` as the latest release; the Lumen updater reads `releases/latest/download/manifest.json` and checks its ed25519 signature.
