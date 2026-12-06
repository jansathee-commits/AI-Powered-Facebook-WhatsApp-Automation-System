# Facebook & WhatsApp AI Automation (n8n)

An AI agent built in **n8n** that answers customer messages on **Facebook Messenger** and **WhatsApp**, looks up products and FAQs, records orders, and logs support requests in **Google Sheets**, automatically and around the clock.

> বাংলা: এটি n8n দিয়ে তৈরি একটি AI এজেন্ট, যা Facebook Messenger ও WhatsApp-এ কাস্টমারের মেসেজের উত্তর দেয়, প্রোডাক্ট ও FAQ দেখে তথ্য জানায়, অর্ডার নেয় এবং সাপোর্ট রিকোয়েস্ট Google Sheets-এ সংরক্ষণ করে।

---

## Features

- Instant replies on Messenger and WhatsApp, 24/7
- AI agent (OpenAI Chat Model) with conversation memory
- Reads product list and FAQ from Google Sheets
- Saves new orders and support requests to Google Sheets
- Reads customer records for personalised replies
- Calculator tool for totals and quantities
- Webhook verification (GET) for the Facebook/Meta setup

## Workflow overview

**Flow 1: Facebook Messenger**

1. `Webhook` receives GET (verification) and POST (messages)
2. `If` → `Respond to Webhook` answers Meta's verification challenge
3. `Filter1` keeps only valid incoming messages
4. `AI Agent` processes the message using:
   - Chat model: OpenAI
   - Memory: Simple Memory
   - Tools: Product (read), FAQ (read), Order (append), Customer (read), Support (append), Calculator
5. `Wait1` → `HTTP Request` sends the reply through the Facebook Graph API

**Flow 2: WhatsApp**

1. `Webhook1` receives WhatsApp messages (POST)
2. `Filter` keeps only valid incoming messages
3. `AI Agent1` processes the message (OpenAI model, Simple Memory1, Calculator, and shared Google Sheets tools)
4. `Wait` → `HTTP Request1` sends the reply through the WhatsApp API provider

## Requirements

- n8n (cloud or self-hosted, with a public HTTPS URL for webhooks)
- OpenAI API key
- Google account with Google Sheets access (OAuth credentials in n8n)
- Meta developer app with a Facebook Page and Messenger webhook
- A WhatsApp API provider account (the workflow uses an HTTP Request to its send-message endpoint)

## Google Sheets structure

Create one spreadsheet with these sheets (column names are examples; adjust to your business):

| Sheet    | Used for                 | Suggested columns                              |
| -------- | ------------------------ | ---------------------------------------------- |
| Product  | Read product info        | name, price, stock, description                |
| FAQ      | Read common answers      | question, answer                               |
| Order    | Append new orders        | date, customer, product, quantity, total, status |
| Customer | Read customer records    | name, phone, address                           |
| Support  | Append support requests  | date, customer, issue, status                  |

## Setup

1. Import the workflow JSON into n8n.
2. Add credentials: OpenAI, Google Sheets.
3. Point each Google Sheets tool node to your spreadsheet and the matching sheet.
4. In the Meta developer dashboard, set the callback URL to the `Webhook` production URL and use your verify token (checked in the `If` node).
5. Put your Page access token in the Facebook `HTTP Request` node.
6. Set the WhatsApp provider's webhook to the `Webhook1` production URL, and add the provider API key in `HTTP Request1`.
7. Edit the AI Agent system prompts with your business name, tone, and rules.
8. Activate the workflow and send a test message on each channel.

## Customisation ideas

- Add payment links or order confirmation messages
- Send a Telegram or email alert for new orders and support tickets
- Add human handover when the customer asks for a person
- Support Bangla, English, or mixed replies in the system prompt

## Use cases

Online shops, restaurants and cafés, clinics and salons, coaching and education, real estate, travel and local services.

## Notes

- Never commit API keys or tokens. Use n8n credentials.
- Test with a small set of data before going live.

## Author

**Md. Jahangir Alom**: AI Automation Engineer, Dhaka, Bangladesh
