# 2G WavePilot AI
### Discover a signal. Understand the opportunity. Prepare the next action.

A self-hosted radio receiving workstation with a browser dashboard, Radio Scout discovery, audio/IQ recording, and optional AI assistance. A project by **MoeSabbah & 2G**.

[**Try the browser demo**](https://demo.wavepilot.moesabbah.dev/) · [**Project website**](https://wavepilot.moesabbah.dev/) · [**Source code**](https://github.com/2GSolution/2g-wavepilot-ai)

![WavePilot receiver dashboard — simulated demo](https://raw.githubusercontent.com/2GSolution/2g-wavepilot-ai/main/docs/assets/screenshots/receiver.jpg)
*Simulated demo interface; this image is not evidence of live reception.*

## Start with your goal

| I want to… | Start here |
| --- | --- |
| Understand what AI adds | [AI workflows](AI-Workflows) |
| Install on my own equipment | [Choose your installation](Installation) |
| Tune, listen, and record | [Your first session](First-Session) |
| Check hardware limits or solve a problem | [Support and verification](Support-and-Verification) |

## What can AI help with?

**Radio Scout advisor:** explain and prioritize reception opportunities from validated plans, with prepared tune/listen, audio/IQ recording, and schedule actions. Sources include CelesTrak, SatNOGS, and EiBi.

**MCP receiver tools:** let a compatible AI client inspect status, explore opportunities, tune, manage presets, and start recordings on the same server state as the dashboard. The original deployment connected through ChatGPT; other client verification boundaries are documented.

**AI is optional.** Browser radio operation and underlying discovery work without an AI key. The dashboard advisor uses your own OpenAI API key; MCP uses the connected client’s model service.

## Know the boundaries

- Receive-only on supported setups; no general control of arbitrary ham transceivers or transmission.
- A predicted pass or scheduled frequency does not prove that a signal is currently on air or receivable.
- No integrated satellite decoding or continuous Doppler correction.
- Original hardware deployment tested with RTL-SDR Blog V4; broader public installation paths still need independent hardware testing.
- The public demo uses temporary isolated sessions, simulated signals, and no physical receiver or live AI-provider calls.

## How this Wiki fits the documentation

This Wiki is a **guided entry point**. Device-specific commands, setup details, and troubleshooting remain in the existing documentation so there is one place to maintain each procedure.

[Full documentation](https://wavepilot.moesabbah.dev/) · [Versioned guides](https://github.com/2GSolution/2g-wavepilot-ai/tree/main/docs) · [Verification record](https://github.com/2GSolution/2g-wavepilot-ai/blob/main/VERIFICATION.md)

**License:** source-available under PolyForm Noncommercial 1.0.0, not OSI open source. See [licensing](https://wavepilot.moesabbah.dev/licensing.html).