[← Home](Home) · [Installation](Installation) · [First session](First-Session)

# Support and verification
## Find the right answer

| Question | Maintained reference |
| --- | --- |
| Receiver compatibility or antenna choice | [Hardware and antennas](https://wavepilot.moesabbah.dev/hardware.html) |
| Connection, audio, or authentication problems | [Troubleshooting](https://wavepilot.moesabbah.dev/troubleshooting.html) |
| Startup, logs, storage, updates, or recovery | [Installation operations](https://wavepilot.moesabbah.dev/install-operations.html) |
| HTTPS or remote browser access | [Internet access](https://wavepilot.moesabbah.dev/internet-access.html) |
| AI context, provider key, or advisor behaviour | [Radio Scout and AI](https://wavepilot.moesabbah.dev/ai-scout.html) |
| MCP client connection or OAuth | [MCP guide and client support table](https://wavepilot.moesabbah.dev/chatgpt-mcp.html) |
| What has actually been tested? | [VERIFICATION.md](https://github.com/2GSolution/2g-wavepilot-ai/blob/main/VERIFICATION.md) |

## What the evidence means

The original hardware deployment was tested with **RTL-SDR Blog V4**. Public packaging and individual installation paths need their own independent hardware validation. A documented installation option is not proof that every host/OS combination has been tested.

| Evidence | What it establishes |
| --- | --- |
| Simulated demo | Interface and workflow exploration with generated samples |
| Automated or protocol checks | The specific code paths and contracts exercised |
| Container build | A package can build; not proof of USB reception |
| Physical receiver session | Behaviour on the stated receiver, antenna, host, and network |
| External AI-client session | Behaviour in that specific provider/client account |

Use the linked verification record for the current details rather than a second copied checklist here.

## Report a reproducible problem

[Open a GitHub issue](https://github.com/2GSolution/2g-wavepilot-ai/issues/new/choose) and include:

- What you expected and what happened instead.
- Receiver model, host/OS, installation path, and application revision.
- Live or demo mode; USB/local RTL-TCP/network source.
- Minimal steps to reproduce, relevant timestamps, and sanitized error output.
- Whether ordinary browser reception works before adding AI or MCP.

Do not post credentials, API keys, OAuth grants, exact station coordinates, or private recordings. For a suspected vulnerability, follow the repository’s [security policy](https://github.com/2GSolution/2g-wavepilot-ai/blob/main/SECURITY.md) rather than disclosing sensitive details in a public issue.

## Project and licence

Created by **Moe Sabbah (MoeSabbah)** with support from **2G Solution LLC**. Optional paid setup assistance and voluntary support are described on the [support page](https://wavepilot.moesabbah.dev/support.html).

The code is **source-available under PolyForm Noncommercial 1.0.0**, not OSI open source. Read the [licensing guide](https://wavepilot.moesabbah.dev/licensing.html) and the repository licence for the applicable terms.

[Full documentation](https://wavepilot.moesabbah.dev/) · [Source repository](https://github.com/2GSolution/2g-wavepilot-ai)