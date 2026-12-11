[← Home](Home) · [AI workflows](AI-Workflows) · [First session](First-Session)

# Choose your installation
Run WavePilot on **your own computer or server**, connected to your receiver. A phone or tablet can be the browser; the application needs a host that stays on while receiving or recording.

## Pick one complete guide

| Your setup | Installation guide | Receiver connection |
| --- | --- | --- |
| 64-bit Linux Raspberry Pi/CM4 or mini PC with USB RTL-SDR | [Linux / Raspberry Pi + USB](https://wavepilot.moesabbah.dev/install-linux.html) | USB receiver on the Linux host; Compose starts the driver and application |
| Existing RTL-TCP receiver on your network | [Network receiver + Docker](https://wavepilot.moesabbah.dev/install-network.html) | Keep the receiver running; connect WavePilot to its reachable RTL-TCP source |
| macOS or Windows, or Linux without Docker | [Native Python installation](https://wavepilot.moesabbah.dev/install-native.html) | Use the local/network source described in the host-specific guide |
| VPS or NAS | [Existing receiver + Docker](https://wavepilot.moesabbah.dev/install-network.html) | Your receiver must be reachable through your own private network/VPN; a VPS cannot access home USB by itself |
| No receiver; explore first | [Hosted browser demo](https://demo.wavepilot.moesabbah.dev/) or [local demo guide](https://wavepilot.moesabbah.dev/demo.html) | Simulated samples only |

**Start here for prerequisites and project download:** [Installation overview](https://wavepilot.moesabbah.dev/getting-started.html).

The dedicated Linux/USB path is the recommended starting path for a radio appliance. The original deployment used RTL-SDR Blog V4; the public package and individual device/OS combinations still require their own hardware validation. See [hardware guidance](https://wavepilot.moesabbah.dev/hardware.html) and [verification](https://github.com/2GSolution/2g-wavepilot-ai/blob/main/VERIFICATION.md).

## Installation milestones

1. Download the official project and install prerequisites for the chosen host.
2. Follow **one complete guide** through source configuration and startup. Docker defaults to a demo unless live mode is explicitly configured.
3. Open the dashboard and create your own administrator using the setup code from the application console.
4. Confirm receiver connection and test a known local broadcast with an appropriate antenna.
5. Continue to [your first session](First-Session).
6. Configure [ongoing operations](https://wavepilot.moesabbah.dev/install-operations.html): startup, logs, storage, updates, and recovery.
7. Add [AI/MCP](AI-Workflows) or [remote HTTPS access](https://wavepilot.moesabbah.dev/internet-access.html) after normal reception works.

## Use the maintained commands

Installation commands and environment settings live in the linked guides, not in a second Wiki copy. Run them on the computer hosting WavePilot, inside its project folder. Use SSH to that host for headless installations.

No author-operated radio endpoint, account, domain, or API key is required. Basic reception works without AI.

**Next:** [First session](First-Session) · [Troubleshooting and verification](Support-and-Verification)