# Telegram AI Assistant (n8n)

A personal assistant on Telegram. Send it a text or voice message and it answers questions or adds events to Google Calendar.

## How it works
1. A Telegram trigger receives the message.
2. Voice notes are transcribed with Google Gemini.
3. An AI agent (Gemini Flash-Lite) reads the request, with a short memory of the chat.
4. It creates a calendar event if needed and replies on Telegram.

## Built with
n8n, Telegram Bot API, Google Gemini, Google Calendar

## Setup
1. Create a bot with @BotFather and copy its token.
2. Import `workflow.json` into n8n.
3. Add your Telegram, Google Gemini and Google Calendar credentials to the nodes.
4. In the calendar node, choose your calendar.
5. In the Telegram Trigger, set **Restrict to Chat IDs** to your own ID, so strangers cannot use your bot.
6. Activate the workflow and message your bot.

## Current limits
It creates calendar events only. It does not yet read your schedule or manage Google Tasks.
