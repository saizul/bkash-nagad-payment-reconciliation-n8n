# bKash & Nagad Payment Reconciliation — Match Mobile-Money Payments to Orders Automatically

Bangladeshi shops confirm bKash and Nagad payments by reading SMS one by one and ticking orders in a sheet. This system parses the payment SMS (English or Bangla, Bangla digits too), catches duplicate TrxIDs, matches each payment to an order by reference, phone or amount, and writes the owner summary plus polite Bangla reminders for unpaid or underpaid orders.

**▶ Live demo:** https://n8n.saizul.com/form/demo-bkash-reconcile  
**📄 Case study:** https://saizul.com/project/?id=bkash-nagad-reconciliation

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Personal and merchant bKash or Nagad numbers receive dozens of payments a day. Customers forget the reference, pay a different amount or send the screenshot twice. Staff match them manually, mistakes cost money, and nobody follows up on the unpaid ones.

## Architecture

```mermaid
flowchart LR
  S0["Inputs<br/><small>payment SMS · order list</small>"]
  S1["SW1 · SMS parser<br/><small>rules · English + Bangla</small>"]
  S2["SW2 · Matcher<br/><small>TrxID · ref · phone · amount</small>"]
  S3["SW3 · Report<br/><small>AI · owner summary</small>"]
  S4["Bangla reminders<br/><small>unpaid / underpaid</small>"]
  S5["Sheet / ERP<br/><small>paid status updated</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Reconcile (public form) | Takes pasted SMS and the order list (pre-filled fake samples), validates them and renders the reconciliation board. |
| SW1 · Parse SMS | Regular expressions for bKash-style and Nagad-style messages, Bangla digit conversion, unparsed lines kept for review. |
| SW2 · Match payments to orders | Duplicate TrxID detection, then matching by order reference, sender phone and amount, with exact, underpaid, overpaid, unmatched and unpaid states. |
| SW3 · Summary + customer messages | Free LLM writes the owner summary in English and Bangla and a Bangla SMS for each unpaid or underpaid order. |

## Try the demo

1. Open the demo: SMS and orders are pre-filled with fake data containing typical problems.
2. Press Reconcile and read the board: duplicates, a short payment, a payment without reference and an unpaid order.
3. Edit the sample lines to test your own cases (fake numbers only).

## What it changes

- Hours of SMS checking become a one-click report
- Duplicate screenshots and wrong amounts are caught before the parcel ships
- Unpaid customers get a polite Bangla reminder automatically
- In production: SMS forwarded from the merchant phone, merchant statements or payment gateway webhooks

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-parse-bkash-nagad-sms-rules.json` — BD1 · Payment reconciliation · 1 Parse bKash/Nagad SMS (rules)
   - `workflows/sub-2-match-payments-to-orders-rules.json` — BD1 · Payment reconciliation · 2 Match payments to orders (rules)
   - `workflows/sub-3-summary-customer-messages-ai.json` — BD1 · Payment reconciliation · 3 Summary + customer messages (AI)
   - `workflows/main-bkash-nagad-reconciliation.json` — BD 1 · bKash & Nagad Payment Reconciliation (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Does this connect to my bKash account?**  
No. The demo only reads pasted sample text. In production it reads SMS forwarded from the merchant phone (for example with an SMS forwarder app), merchant statements or the payment gateway webhook, never your PIN.

**Are these the exact bKash and Nagad SMS formats?**  
The sample messages are illustrative. Real deployments tune the parser to the formats on your number and keep an AI fallback for unusual lines.

**Can it update WooCommerce orders?**  
Yes. Matched orders can be marked paid in WooCommerce, Shopify or a Google Sheet, and the courier step can start automatically.

**Does it work for Rocket and Upay too?**  
Yes. Each wallet is one more parser rule; the matching logic stays the same.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
