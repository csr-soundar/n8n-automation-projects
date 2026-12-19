# Chennai Weather Alert

## Problem
Checking the weather every morning is a repetitive manual task. This
project shows how any daily report can be automated end to end.

## Solution
An n8n workflow runs every day at 7:00 AM (Asia/Kolkata), fetches live
weather from the free Open-Meteo API, builds a readable message, and
sends it to Telegram.

## Workflow
Schedule Trigger → HTTP Request → Edit Fields → Telegram

## Tools
n8n, REST API (Open-Meteo), JSON, expressions, Telegram Bot API

## Result
A daily message such as "Chennai now: 27.8°C, wind 9.9 km/h" arrives
automatically with no manual steps.

## Setup
1. Import workflow.json into n8n.
2. Create a Telegram bot with @BotFather and add the credential.
3. Replace YOUR_CHAT_ID in the Telegram node.
4. Set the workflow timezone to Asia/Kolkata and publish.