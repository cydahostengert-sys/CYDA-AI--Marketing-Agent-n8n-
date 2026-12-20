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

## Setup

You need an n8n instance that Telegram can reach over HTTPS, and accounts for Telegram (a bot), Anthropic, Airtable and Google (Drive and Slides). The chat assistant needs OpenAI and SerpApi instead.

1. Import the workflow's JSON file into n8n.
2. Connect your own credentials on each node that needs them.
3. Select your Airtable base and table on the four Airtable nodes.
4. Set your Google Slides template on the `Copy file` node.
5. Test the workflow, then activate it.

The `Replace text in a presentation` node is not connected to anything and can be deleted.

### Airtable table

One row per Telegram chat, with these fields:

`chat_id`, `company_name`, `industry`, `product_service`, `target_audience`, `brand_voice`, `policies`, `Notes`, `last_updated`

### Google Slides template

Put placeholders in square brackets where text should go, such as `[DECK_TITLE]` or `[COMPANY_NAME]`. The full list of names is in the system message of the `AI Agent2` node.

## Placeholders

These exports contain no API keys or tokens. Credential IDs, webhook IDs, and Airtable and Google file IDs were replaced with values starting with `YOUR_`. Do not commit an export from your own n8n instance without checking it for private details first.
