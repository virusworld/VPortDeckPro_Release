# VPortDeck Pro Releases

Official signed release artifacts and update manifests for **VPortDeck** by CodeCore Technologies.

## Update Feed URL

VPortDeck checks for signed updates automatically from:

`
https://github.com/virusworld/VPortDeckPro_Release/releases/latest/download/latest.json
`

Each release includes:
- portdeck.exe — signed single-binary Windows executable
- VPortDeck-Setup-<version>.exe — Windows installer (when built with Inno Setup)
- latest.json — release metadata and SHA-256 checksum
- latest.json.sig — Ed25519 signature verified by VPortDeck before installing
