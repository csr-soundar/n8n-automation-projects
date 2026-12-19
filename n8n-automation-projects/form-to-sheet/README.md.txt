# Lead Capture Automation

## Problem
Website enquiries are often copied into a spreadsheet by hand, and the
sales team hears about new leads hours late.

## Solution
An HTML form posts to an n8n webhook. n8n saves each lead to Google
Sheets and sends an instant Telegram alert to the team.

## Workflow
Webhook → Google Sheets (append row) → Telegram

## Tools
n8n, webhooks, CORS, Google Sheets API (OAuth2), Telegram Bot API,
HTML/JavaScript (form.html)

## Result
Each submission is saved and alerted within seconds, with no manual
copying. Tested with sample leads.

## Reliability
- Retry On Fail on the Telegram node (network drops happened in testing)
- Failures reported by the separate Error Alert workflow

## Setup
1. Import workflow.json into n8n.
2. Create credentials for Google Sheets and Telegram.
3. Create a sheet with columns: Name, Email, Message, Date.
4. Replace YOUR_SHEET_ID and YOUR_CHAT_ID.
5. Publish, then set the Production URL in form.html.

## Possible upgrades
AI lead scoring (hot/warm/spam), auto-reply email, team group alerts.