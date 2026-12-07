# ChronoWeave Pro Releases

Official **binary-only** distribution channel and SHA256-verified installers for **ChronoWeave Pro & Team** (cw-pro).

- Website & Documentation: https://chronoweave.devry.online

- Open-Source Core (MIT): https://github.com/nhatai1995/ChronoWeave

- Support: contact@devry.online

## Install cw-pro

### Windows (PowerShell)

\powershell

irm https://chronoweave.devry.online/install-pro.ps1 | iex

\\n
### macOS & Linux

\sh

curl -fsSL https://chronoweave.devry.online/install-pro.sh | sh

\\n
## Activate Your Offline Ed25519 License

1. Save license.json from your purchase email to:

   - Windows: %LOCALAPPDATA%\\ChronoWeave\\pro\\license.json

   - macOS: ~/Library/Application Support/ChronoWeave/pro/license.json

   - Linux: ~/.local/share/ChronoWeave/pro/license.json

2. Verify & check status locally (100% offline):

\sh

cw-pro license verify path/to/license.json

cw-pro license status

\\n
See LICENSE-PROPRIETARY for licensing terms (DEVRY TECH CO., LTD).
