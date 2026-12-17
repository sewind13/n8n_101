# n8n_101

JSON exports of n8n workflows built while learning n8n: chat bots on Telegram, LINE and Facebook Messenger driven by an OpenAI agent, with Google Sheets as the data store.

Status: learning sandbox — last commit 2026-09-17. All six exports are saved with `active: false`.

## Workflows (`backup_flow/`)

| File | What it does |
|---|---|
| `l1_telegram_bot.json` | Every 20 min: fetch a Thai gold-price page, parse it in a Python code node (lxml), append new rows to Google Sheets, send a Telegram photo message. Sticky notes cover Telegram bot setup and Google OAuth setup (including moving the Google Cloud app to Production so the refresh token stops expiring after 7 days). |
| `l2_line_chat.json` | LINE webhook → AI Agent (OpenAI + simple memory) as a reimbursement assistant → reply through the LINE Messaging API |
| `l3_reimbursement.json` | LINE reimbursement bot: the agent turns a message into JSON (structured output parser) → row in Google Sheets → LINE reply |
| `l4_facebook_chat.json` | Facebook Messenger webhook (verify handshake) → AI Agent → reply through the Graph API |
| `l5_facebook_bot_karb.json` | Messenger sales bot for a bookshop: agent with a Google Sheets "Get Books" tool and a structured output for orders |
| `l6_trail.json` | Cut-down trial of l5 (webhook → agent → Sheets tool) |

A larger rewrite of l3 (route text / image / postback, upload slips to Drive, confirm which claim a slip belongs to, plus an `l3b_reimbursement_expiry` flow and notes) was committed and then reverted. It is still in history: `git show 22bd7bc`.

## Using a workflow

1. In n8n: Workflows → Import from File → pick a JSON file.
2. The exports carry credential references only. Create and attach your own: Telegram API, Google Sheets OAuth2, OpenAI, and HTTP Header Auth for the LINE / Facebook tokens.
3. Replace the hard-coded Google Sheet URLs, Telegram chat ID, Facebook page ID and webhook verify token with your own.
