# Error Alert Workflow

## Problem
When an automation fails silently, nobody notices until a customer
complains.

## Solution
A dedicated workflow using n8n's Error Trigger. Other workflows point
to it in their settings, and any failure sends a Telegram message with
the workflow name, the failed node, and the error text.

## Workflow
Error Trigger → Telegram

## Tools
n8n Error Trigger, Telegram Bot API, expressions

## Result
Failures are reported immediately, so problems are fixed before they
affect the business.

## Setup
1. Import workflow.json and publish it.
2. In each other workflow: Settings → Error Workflow → Error Alert.
3. Replace YOUR_CHAT_ID.