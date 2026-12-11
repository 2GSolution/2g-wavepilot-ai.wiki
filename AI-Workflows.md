[← Home](Home) · [Installation](Installation) · [First session](First-Session)

# AI workflows
## Two ways to turn radio information into action

| Workflow | What it helps with | What supplies the model? |
| --- | --- | --- |
| Radio Scout advisor in the dashboard | Explain and prioritize available reception plans; prepare tuning and recording actions | Your own OpenAI API key, with provider billing |
| MCP tools in a compatible AI client | Inspect and operate the same supported receiver used by the browser | The connected AI client’s model service |

## Discover → understand → review → act

1. Open **Radio Scout** and configure the actual antenna site and range.
2. Browse the available opportunities. Check source status, timestamps, frequency, mode, and pass or schedule information.
3. Optionally ask the advisor to prioritize the available plans for your equipment and interests.
4. Review a card and choose **Tune and listen**, **Record audio/IQ**, or **Schedule capture**. A schedule is reviewed before saving.
5. Confirm receiver state and actual reception; a catalogue entry or prediction is not a detection.

The server prepares and validates action plans; the advisor prioritizes and explains them. Generating an analysis does not automatically run its actions.

![Radio Scout opportunity cards — simulated demo](https://raw.githubusercontent.com/2GSolution/2g-wavepilot-ai/main/docs/assets/screenshots/ready-opportunities.jpg)
*Demo scenarios, not a live orbital prediction, observed reception, or live AI-provider response.*

**Continue in the maintained guide:** [Radio Scout, advisor setup, and data handling](https://wavepilot.moesabbah.dev/ai-scout.html).

## Operate through an MCP client

Start with a working receiver and your own WavePilot account. Then follow the [MCP connection guide](https://wavepilot.moesabbah.dev/chatgpt-mcp.html) for authentication, endpoint configuration, client requirements, and verification boundaries.

Example requests after connecting:

> Using my saved antenna location, list predicted satellite passes in the next three hours.

> Tune 145.500 MHz in NFM and start reception.

> Record 60 seconds of audio, then give me the completed file’s download link.

The original deployment connected through **ChatGPT**. Other clients have documented protocol checks and integration targets; do not interpret those as proof of an end-to-end session in every provider account. Check the guide’s current support table.

## Privacy and operator control

Automatic advisor context includes receiver settings, relative levels, public opportunities, and antenna description/range. It excludes exact saved coordinates, credentials, accounts, and recording contents. **Your typed question is sent to the provider**, so do not put secrets into it. The key stays server-side; provider terms and retention controls apply.

**No AI key is needed to tune and listen normally.** No API key is required by WavePilot merely to expose MCP tools; model access belongs to your connected client.

## Keep expectations grounded

Predicted passes, scheduled broadcasts, detected energy, and demo scenarios mean different things. WavePilot does not provide transmission, general arbitrary transceiver control, integrated satellite decoding, or continuous Doppler correction.

[Full AI guide](https://wavepilot.moesabbah.dev/ai-scout.html) · [MCP guide](https://wavepilot.moesabbah.dev/chatgpt-mcp.html) · [Verification](https://github.com/2GSolution/2g-wavepilot-ai/blob/main/VERIFICATION.md)
