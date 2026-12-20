# CYDA AI Marketing Agent (n8n)

A Telegram bot, built in n8n, that writes marketing proposals. It remembers each company's profile in Airtable, checks every finished proposal against the company's brand voice and policies, and sends it back as a text file. On request, it also sends a PowerPoint deck.

## Workflows

| File | Purpose |
|---|---|
| `DBFL2gL2x14C86dl-marketing_test_agent.json` | The marketing agent described below |
| `R8IfibDmo6CUmHl2-My_workflow.json` | A separate chat assistant: an OpenAI model with memory and Google search through SerpApi |
| `mhdn0x0UYDyojfnm-FIRST_AUTOMATION.json` | An empty workflow, with no steps yet |

## How the marketing agent works

1. **Message:** a user writes to the Telegram bot.
2. **Conversation:** the AI agent looks up the company's profile in Airtable. If there is none, it asks for the details and saves them. Ordinary replies go straight back to Telegram.
3. **Review:** when the proposal is complete, a second AI agent checks it against the saved profile, brand voice and policies, and corrects whatever does not comply.
4. **Proposal:** the reviewed proposal is sent to the user as a text file.
5. **Presentation, if requested:** a third AI agent turns the proposal into slide text. The workflow copies a Google Slides template, fills it in, exports it as `.pptx` and sends it to the user.

The review is done by AI. No person approves a proposal before it is sent to the user.

## Placeholders

These exports contain no API keys or tokens. Credential IDs, webhook IDs, and Airtable and Google file IDs were replaced with values starting with `YOUR_`. Do not commit an export from your own n8n instance without checking it for private details first.
