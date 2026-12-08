# Tradify API integration and MCP server: connect Tradify to ChatGPT and Claude

<!-- mcp-name: dev.cotlet/tradify -->

**Yes, ChatGPT, Claude and other AI agents can work in your Tradify account.** That includes Cursor, Codex, OpenClaw and any MCP client, plus automations in n8n, Make and Zapier. Ask in plain words, and the AI creates the job, writes the quote, turns it into an invoice, records the payment and books your staff. It shows you the draft first and sends nothing to a customer until you say so.

Tradify has no public API, no API keys and no official MCP server. As of November 2026, this repo is the missing piece: 22 Tradify tools for AI assistants and scripts.

## What you can ask

> *New job for Sam Lee at 12 Oak St: replace the hot water cylinder. Book Mike for Thursday morning and email Sam the confirmation.*
>
> *Quote the bathroom rewire at 14 Elm Rd from my notes: 6 hours labour, 6 LED downlights at $24, one extractor fan at $85. Show me before you send it.*
>
> *Turn every quote accepted this week into a 30% deposit invoice.*
>
> *Which invoices are overdue? Total them per customer, oldest first.*
>
> *Record the bank transfers I paste below against their invoices.*
>
> *What is on tomorrow's schedule, per staff member?*

## Two ways to get it

| | [Ready to use, at Cotlet](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=two-ways) | Run it yourself, this repo |
|---|---|---|
| For | trades business owners, office staff, teams | developers |
| Setup | sign in to Tradify once, about 5 minutes, nothing to install | Python, Chrome with remote debugging, a terminal |
| Works in | ChatGPT and Claude apps, on your phone too, Cursor, Codex, OpenClaw, any MCP client, n8n, Make, Zapier, your own API endpoints (Custom API) | Claude Code, Claude Desktop, Cursor, Codex on your computer |
| Runs | 24/7, your computer can be off | while your computer and Chrome are on |
| Price | 7 days free, no card | free |

Cotlet is best for trades business owners who want ChatGPT, Claude or another AI agent to work in Tradify for them, with nothing to install.

**[Start free at cotlet.dev →](https://cotlet.dev/signup?app=tradify&utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=top-button)**

## What trades business owners ask their AI to do in Tradify

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Quotes from notes or emails | "Quote the bathroom rewire at 14 Elm Rd from my notes: 6 hours labour, 6 LED downlights at $24. Show me before you save it." | When a quote request arrives |
| Enquiries into jobs | "Read today's new enquiries, pull out name, address and the work, and fill in the enquiry fields." | Every morning |
| Unanswered quotes | "List quotes sent more than 7 days ago with no answer and draft a polite text for each. Send nothing yet." | Weekly |
| Overdue invoices | "Which invoices are overdue? Total them per customer, oldest first, and draft a reminder for each." | Weekly |
| Deposit invoices | "Turn every quote accepted this week into a 30% deposit invoice." | Weekly |
| Xero, MYOB or QuickBooks checks | "List this month's Tradify invoices and bills that are missing in Xero, and show any duplicates." | Before month end |
| Supplier bills into jobs | "Add the costs from these supplier invoices to the right jobs as bills. Show me before you save." | When bills arrive |
| Price lists from CSV | "Import my wholesaler's price list from this CSV into my Tradify price list." | When prices change |
| Exports | "Export all jobs, quotes and invoices from this year to a spreadsheet." | Monthly |
| Job profit | "Which jobs this month lost money? Show labour, materials and invoiced amount per job." | Monthly |
| Schedule | "What is on tomorrow's schedule per staff member? Flag any double bookings." | Every evening |
| Timesheets for payroll | "Download last week's timesheets and total the hours per staff member for payroll." | Every Monday |
| Several jobs on one invoice | "Put this customer's three finished jobs on one invoice and show it to me before you save." | When jobs finish |

Your AI asks you before it sends, books or changes anything, and quote and invoice email waits for your OK. Payments stay in your hands: Cotlet refuses payments.

## Your own Tradify API, built with Cotlet (hosted)

Tradify gives you no public API and no API keys. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, n8n, Make, Zapier, GoHighLevel, HubSpot, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `overdue-invoices` | customer, invoice number, amount due and days overdue |
| `unanswered-quotes` | quotes sent with no answer, with customer, value and date sent |
| `new-enquiries` | enquiries since a date, with name, address and the work asked for |
| `staff-schedule` | jobs per staff member for a date |
| `job-profit` | labour, materials, invoiced amount and margin per job |
| `timesheets` | hours per staff member between two dates |
| `jobs-export` | jobs with status, customer and value for a period |
| `invoices-export` | invoices with number, customer, total and status for a period |
| `add-enquiry` | adds an enquiry with name, phone, address and the work, from a form or an ad lead (writes only after you allow it) |
| `add-bill` | adds a supplier bill to a job (writes only after you allow it) |
| `draft-quote` | saves a draft quote from the lines you send (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/overdue-invoices \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=tradify

## Find it on Cotlet.dev

- [Tradify MCP server on Cotlet.dev](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=old-repo)
- [Tradify API with Cotlet](https://cotlet.dev/integrations/api/tradify?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=old-repo)
- [Does Tradify have an API or MCP server?](https://cotlet.dev/api-status/tradify?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=old-repo)

## What you can ask your AI to do in Tradify

These are real jobs Tradify users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Tradify account.

### Quotes and enquiries

#### Can Claude draft a quote from a customer's email and put it into Tradify for me to send?

Yes. With Cotlet, Claude or ChatGPT reads the customer's email, finds the items in your Tradify price list and builds a draft quote in your signed-in Tradify account. Nothing is sent until you say yes.

Ask your agent: "Read this customer email and build a draft quote in Tradify with the right items from my price list. Do not send it."

#### Can an AI read my new Tradify enquiries, pull out name, address and what they want, and fill in the enquiry fields?

Yes. With Cotlet, your agent opens each new enquiry in Tradify, reads the message and fills in the customer name, site address and job description. Nothing changes until you say yes.

Ask your agent: "Go through today's new Tradify enquiries and fill in name, site address and job description from each message. Show me before saving."

As an API endpoint: Yes. Save the enquiry check as an endpoint in Cotlet and call it every hour from n8n, Make or a script.

#### Can ChatGPT chase my unanswered quotes in Tradify with a polite text each week?

Yes. With Cotlet, ChatGPT or Claude lists the Tradify quotes still waiting for an answer and drafts a short follow-up for each customer. Nothing is sent until you say yes.

Ask your agent: "List Tradify quotes sent more than 7 days ago with no answer and draft a polite follow-up for each customer."

As an API endpoint: Yes. Save the open-quote list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send the texts.

#### How do I connect Tradify to GoHighLevel so enquiries from my ads become Tradify enquiries?

Yes. Tradify has no Zapier app or API. With Cotlet, your agent reads new leads in GoHighLevel and creates each one as an enquiry in Tradify, both signed in in your Cloud Browser. Nothing is created until you say yes.

Ask your agent: "Take today's new GoHighLevel leads and create a Tradify enquiry for each with name, phone, address and what they asked for."

As an API endpoint: Yes. Save the lead-to-enquiry step as an endpoint in Cotlet and call it from n8n or Make whenever GoHighLevel gets a new lead.

### Xero, MYOB and invoices

#### Tradify keeps doubling up invoices and payments in Xero. How do I find and fix the duplicates?

Yes. With Cotlet, your agent compares this month's Tradify invoices with the ones in Xero, both signed in in your Cloud Browser, and lists the doubles with numbers and amounts. Nothing changes in Xero until you say yes.

Ask your agent: "Compare this month's Tradify invoices and payments with Xero and list every duplicate with number, customer and amount."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to catch new doubles early.

#### Why are my Tradify invoices not showing up in MYOB, and how do I make them sync again?

Partly. Cotlet cannot repair Tradify's MYOB connection. With Cotlet, your agent lists the Tradify invoices missing in MYOB and enters them in MYOB one by one, both signed in in your Cloud Browser. Nothing is entered until you say yes. Why the connection stopped is not shown on any Tradify screen.

Ask your agent: "List Tradify invoices from the last 30 days that are not in MYOB, with number, customer and total."

As an API endpoint: Yes. Save the missing-invoice check as an endpoint in Cotlet and call it every week from n8n or Make.

#### How do I combine several Tradify jobs into one invoice and control when payment reminders go out?

Yes. With Cotlet, your agent gathers one customer's finished Tradify jobs with their totals, builds the combined invoice and sets when payment reminders go out for it. Every day an automation in the cloud sends reminders for unpaid invoices. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List this customer's finished Tradify jobs with totals, then list their unpaid invoices and draft one reminder for each."

#### How do I send a customer a job report with photos from Tradify, and attach it to the invoice?

Yes. With Cotlet, your agent collects the job notes and photos in Tradify, writes a short job report and attaches it to the job's invoice. Nothing is sent to the customer until you say yes.

Ask your agent: "Write a job report for this Tradify job with its notes and photos and attach it to the invoice. Do not send yet."

#### How do I stop Tradify sending every contact at a customer's business the invoices and service reports, and add separate accounts and site contacts?

Yes. Tradify decides who gets invoices from each customer's contact settings. With Cotlet, your agent goes through a customer's contacts and sets who receives invoices and who is only a site contact. Nothing is changed until you say yes. After that it does the rest of your customers on its own.

Ask your agent: "Open this customer's contacts in Tradify and set only the accounts person to receive invoices. Show me the changes first."

### Job costs and profit

#### Can AI tell me which of my Tradify jobs lost money and why?

Yes. With Cotlet, ChatGPT or Claude reads the costs, labour and invoiced totals of your finished Tradify jobs and lists the ones that lost money, with the line that caused it, such as extra hours or materials not charged.

Ask your agent: "List my Tradify jobs finished last month that made a loss and say for each what pushed the cost over the invoice."

As an API endpoint: Yes. Save the job profit list as an endpoint in Cotlet and call it from n8n, Make or a script at each month's end.

#### How do I get an itemised profit report per job out of Tradify that I can print or export?

Yes. With Cotlet, your agent reads each job's quoted, costed and invoiced lines in Tradify and gives you one table per job as a CSV or a printable sheet.

Ask your agent: "Build an itemised profit table for each Tradify job finished this month with costs, labour, invoiced total and margin."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet that returns JSON per job, and send it to Google Sheets from n8n or Make.

#### Can ChatGPT read my supplier invoices and add the costs to the right Tradify job?

Yes. With Cotlet, your agent reads each supplier invoice, matches it to the Tradify job by job number or site address and adds the costs to that job. Nothing is added until you say yes.

Ask your agent: "Read these supplier invoices, match each to its Tradify job and add the costs. Show me the matches first."

#### How do I import my wholesaler's price list into Tradify? Mine won't send me a CSV.

Yes. With Cotlet, your agent reads the prices from your wholesaler's trade website or PDF and adds or updates the items in your Tradify price list. Nothing changes until you say yes.

Ask your agent: "Read the prices from my wholesaler's trade account and update the matching items in my Tradify price list. Show me the changes first."

### Crew, schedule and timesheets

#### Can Claude schedule my crew in Tradify and warn me about double bookings?

Yes. With Cotlet, Claude or ChatGPT reads your Tradify schedule, lists clashes and gaps for each worker and proposes where to put the new jobs. Nothing is booked until you say yes.

Ask your agent: "Check next week's Tradify schedule, list any double bookings per worker and propose slots for the unscheduled jobs."

As an API endpoint: Yes. Save the clash check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can an AI log Tradify jobs from my emails, check on my crew's times and keep me updated?

Yes. With Cotlet, your agent turns job requests from your inbox into Tradify jobs, reads the crew's timesheets and sends you a short daily update in the chat. Nothing is created until you say yes.

Ask your agent: "Create Tradify jobs from today's job emails, then tell me who on my crew has logged time today and on which job."

As an API endpoint: Yes. Save the daily update as an endpoint in Cotlet and call it every afternoon from n8n or Make.

#### How do I send Tradify timesheets to my payroll system every Monday without exporting files by hand?

Yes. With Cotlet, your agent reads last week's timesheets in Tradify and enters the hours in your payroll system, signed in in the same Cloud Browser. Nothing is submitted until you say yes.

Ask your agent: "Read last week's Tradify timesheets and fill the hours into my payroll system for each worker. Stop before submitting."

As an API endpoint: Yes. Save the timesheet read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I sync my Tradify schedule both ways with Google Calendar so my wife sees my week?

Yes. Tradify brings Google Calendar into Tradify one way only. With Cotlet, an automation in the cloud copies your Tradify week into Google Calendar every 15 minutes, signed in in the same Cloud Browser, so your wife sees it. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Copy my Tradify schedule for next week into my Google Calendar, one event per job with site address."

As an API endpoint: Yes. Save the week read as an endpoint in Cotlet and call it daily from n8n or Make to update Google Calendar.

### Exports, imports and other tools

#### How do I export all my Tradify jobs, quotes and customers to Excel before I switch?

Yes. With Cotlet, your agent goes through your signed-in Tradify account and saves jobs, quotes and customers as spreadsheets you keep.

Ask your agent: "Export all my Tradify customers, jobs and quotes into three CSV files I can open in Excel."

#### How do I get new Tradify jobs and customers into Google Sheets automatically every week?

Yes. Tradify has no Zapier or n8n app. With Cotlet, your agent reads the week's new Tradify jobs and customers and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add this week's new Tradify jobs and customers to my Google Sheet, one row each."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to fill the sheet.

#### How do I connect Tradify to Mailchimp or HubSpot so new customers get added without retyping?

Yes. With Cotlet, your agent reads new customers in Tradify and adds them to Mailchimp or HubSpot, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add every Tradify customer created this month to my Mailchimp audience with name and email."

As an API endpoint: Yes. Save the new-customer read as an endpoint in Cotlet and call it daily from n8n or Make to push them to Mailchimp or HubSpot.

#### How do I bring my old customers and jobs into Tradify from my previous system?

Yes. With Cotlet, your agent reads your old system or its export and adds the customers and jobs in Tradify one by one. Nothing is created until you say yes to the first batch.

Ask your agent: "Take the customers in this spreadsheet and add each to Tradify with address and contact details. Show me the first five first."

#### How do I move my Tradify job history into ServiceM8?

Yes. With Cotlet, your agent reads your job history in Tradify and adds it to ServiceM8, both signed in in your Cloud Browser. ServiceM8's own import may suit large volumes better. Nothing is created until you say yes. After that it moves the whole history on its own.

Ask your agent: "Read my Tradify jobs from this year and add them to ServiceM8 with customer, address and total. Show me the first five first."

## Run it yourself

A **Tradify API** and a **Tradify MCP server** you run on your own computer, in Python, on the session of your own Google Chrome. All 22 Tradify tools we run in production at [Cotlet](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=intro): jobs, job status and notes, customers, quotes with line items, invoices from quotes, quote and invoice email, payments, the Scheduler, reports and timesheets.

Tradify's accounting connectors (Xero, QuickBooks, Sage) sync invoices and bills, not jobs, quotes or the schedule. This repo gives you:

- **MCP server** for Claude Code, Claude Desktop, Cursor, Codex and any MCP client, over stdio or HTTP. [Setup](#mcp-server)
- **REST API** on `http://127.0.0.1:8787/api/v1/tradify`, with OpenAPI docs at `/docs`. [Setup](#rest-api-local-this-repo)
- **Python**: `call("list_invoices", {"status": "overdue"})`, plus 9 ready scripts in [`examples/`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/).

Free for your own use, your own trade business included ([license](#license)).

[![Tradify MCP server](https://img.shields.io/badge/Tradify%20MCP-22%20tools-6d4aef)](#all-22-tools)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-141318)](#requirements)
[![License: Elastic 2.0](https://img.shields.io/badge/license-Elastic%202.0-141318)](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/LICENSE)
[![MCP Badge](https://lobehub.com/badge/mcp/cotletdev-tradify-api-mcp-server)](https://lobehub.com/mcp/cotletdev-tradify-api-mcp-server)

Also on Odel: https://odel.app/modules/cotlet/tradify and mcpbeat: https://mcpbeat.com/mcp-servers/cotlet/tradify/

```bash
uv tool install tradify-api-mcp                  # or: pip install tradify-api-mcp
tradify-mcp connect                                # reads your Tradify session from Chrome
tradify-mcp call list_jobs
claude mcp add tradify -- uvx tradify-api-mcp mcp
```

## Contents

- [Questions from Tradify users](#questions-from-tradify-users)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Connect your Chrome](#connect-your-chrome)
- [MCP server](#mcp-server)
- [REST API](#rest-api-local-this-repo)
- [Python and the example scripts](#python-and-the-example-scripts)
- [All 22 tools](#all-22-tools)
- [Configuration](#configuration)
- [Security and your Tradify account](#security-and-your-tradify-account)
- [Errors](#errors)
- [Self-hosted or hosted](#self-hosted-or-hosted)
- [FAQ](#faq)
- [License](#license)

## Questions from Tradify users

**Is there a ChatGPT or Claude connector for Tradify?**

Not from Tradify. Its own AI tools, SmartRead and SmartWrite, work inside Tradify. With Cotlet, ChatGPT and Claude work in your own Tradify account, in their phone apps too.

**How do I connect Tradify to Zapier or Make without an API key?**

Tradify has no Zapier app and gives no API keys. With Cotlet you build your own Tradify endpoints, such as `new-enquiries` or `add-enquiry`, and call them from Zapier, Make or n8n.

**How do I get new Tradify jobs and customers into Google Sheets every week?**

Build a `jobs-export` endpoint once, then call it from Google Sheets or n8n on a schedule. Or ask your AI to download the export as a spreadsheet each week.

**How do I connect Tradify to GoHighLevel, HubSpot or Mailchimp?**

Call your own `add-enquiry` endpoint from a GoHighLevel or HubSpot workflow, so ad leads become Tradify enquiries. In the other direction, a `jobs-export` or customer list endpoint feeds HubSpot or Mailchimp.

**Why are my Tradify invoices missing in Xero or MYOB?**

Cotlet does not change how the Tradify and Xero or MYOB sync works. Your AI can list the invoices and bills that are missing on the accounting side, and any duplicates, so you fix them in minutes.

**Can Claude draft a quote from a customer's email and put it into Tradify?**

Yes. Paste the email or forward its text, and your AI saves a draft quote with labour and material lines. You check it and send it from Tradify.

**Can ChatGPT chase my unanswered quotes?**

Yes. Your AI lists the quotes with no answer and drafts a text for each, and sends nothing until you say yes. Tradify's own quote reminders still work alongside.

**Can AI tell me which of my Tradify jobs lost money?**

Yes. It reads labour, materials and invoiced amounts per job and shows the jobs with the lowest margin, so you see where the money went.

**How do I import my wholesaler's price list into Tradify?**

Give your AI the CSV from your wholesaler. It imports the items into your Tradify price list and shows you what changed.

**Can I sync my Tradify schedule with Google Calendar both ways?**

Tradify's own calendar sync runs one way. Cotlet does not run a live two-way sync; your AI can send each day's jobs per staff member to a shared calendar, a sheet or a message.

**How do I export all my Tradify data before I switch?**

Tradify's help center explains exporting your data. Your AI can also download every export your login can make: jobs, quotes, invoices, customers and timesheets.

**Is Cotlet affiliated with Tradify?**

No. Cotlet is independent and not affiliated with Tradify.

**Does Tradify have an API?**
Not a public one. Tradify offers no public API, no self-service API keys and no webhooks, only its built-in integrations (Xero, QuickBooks, MYOB, Sage, Stripe, Google Calendar). This repo and [Cotlet](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=faq-api) give you the missing Tradify API: 22 tools for jobs, customers, quotes, invoices, payments, the Scheduler, reports and timesheets, as a REST API and an MCP server.

**Can I get a Tradify API key?**
Not from Tradify. With Cotlet you get your own API key that works with your Tradify account, for scripts, n8n, Make, Zapier or any HTTP client. This repo needs no key: it runs on your computer, on your own Tradify session.

**Is there an official ChatGPT integration for Tradify?**
No. Tradify has no official ChatGPT or Claude connector. Cotlet is an unofficial one that works today, in the ChatGPT and Claude apps and in any AI agent that takes an MCP server.

**How do I connect Tradify to ChatGPT?**
Sign up at [cotlet.dev](https://cotlet.dev/signup?app=tradify&utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=faq-chatgpt), sign in to Tradify once in your Cloud Browser there, and add Cotlet to ChatGPT, following the steps in your account. Then ask ChatGPT about your jobs, quotes and invoices like you would ask your office manager. ChatGPT needs a server on the internet, so this repo alone, running on your computer, does not connect to ChatGPT.
Why Zapier, n8n and webhooks can't do this for Tradify, and what an AI receptionist can do once it's connected: [How to connect Tradify to ChatGPT when there is no API, no Zapier and no webhook](https://medium.com/@cotletdev/how-to-connect-tradify-to-chatgpt-when-there-is-no-api-no-zapier-and-no-webhook-c65386a50a04).

**Can ChatGPT create quotes in Tradify for me?**
Yes, with Cotlet. Give it your notes, and it writes a draft quote in Tradify with labour and materials lines, shows it to you, and sends it to the customer only after your OK. The same works in Claude, Cursor, Codex and other AI agents.

**Can AI do my Tradify invoices?**
Yes, with Cotlet connected to ChatGPT, Claude or another AI agent. It turns an accepted quote into an invoice, in full or as a deposit, sends it after your OK, records payments you paste from your bank and lists what is overdue. The invoices are real Tradify invoices, so they still sync to Xero or QuickBooks the way you set it up.

**Tradify has SmartWrite. What does this add?**
SmartWrite helps you word a description. With Cotlet, the AI does the work in your account: it creates the job, the quote and the invoice, books staff on the Scheduler and records payments.

**Does Tradify work with Zapier or Make?**
Tradify has no Zapier or Make app. Through Cotlet it does: n8n, Make and Zapier can create jobs, customers and quotes in Tradify, for example from a web form, an email or a WhatsApp enquiry.

**Can I use it from my phone, on site?**
Yes, with Cotlet: once Tradify is connected, the ChatGPT and Claude apps on your phone can use it. Ask for tomorrow's schedule, a new job for a caller or the balance of a customer, without opening Tradify.

**Do I need to be technical?**
For Cotlet, no: you sign in to Tradify and add Cotlet to ChatGPT or Claude, with step-by-step instructions in your account. This repo is for people who are fine with Python and a terminal.

**Is my Tradify account safe?**
Yes. Neither Cotlet nor this repo sees or stores your Tradify password. You sign in yourself, the way you always do, and the AI works on that signed-in session. Anything that reaches a customer, like a sent quote or invoice, asks for your OK first: in Cotlet by default, here through your MCP client.

**Is it free?**
This repo is free, also in your own trade business. Cotlet is free for 7 days with no card, then one-time credit packs from $29, no subscription. [Pricing](https://cotlet.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=faq-price).

**I run Tradify for several companies or clients. Does that work?**
Yes. Each Tradify login gets its own connection. Write to [contact@cotlet.dev](mailto:contact@cotlet.dev) and tell us how many accounts you manage.

## How it works

```text
AI agent (MCP) / script (REST, Python) ──▶ tradify-mcp on your computer ──your cookies──▶ go.tradifyhq.com
                                                  ▲
                        tradify-mcp connect ──────┘ reads them once from your Chrome (DevTools Protocol)
```

1. You sign in to Tradify in your own Chrome at [go.tradifyhq.com](https://go.tradifyhq.com/), the way you always do: username, **Continue**, password. Tick **Keep me logged in**.
2. `tradify-mcp connect` attaches to that Chrome through the Chrome DevTools Protocol, reads the tradifyhq.com cookies and saves them to `~/.config/tradify-api-mcp/session.json`, readable by your user only. It never sees or stores your password or a 2-Step code.
3. Every tool call is a request to the `/api` the Tradify web app itself calls, with those cookies, sent with [curl_cffi](https://github.com/lexiforest/curl_cffi), which copies Chrome's TLS fingerprint. Calls that change something carry the app's antiforgery token, read fresh for each tool run. No headless browser runs.

The session lives in one cookie, `SessionId`. With **Keep me logged in** Tradify keeps it for about a month. When Tradify signs you out, the server reads the cookies from Chrome again, if Chrome is open with remote debugging on.

## Requirements

- Python 3.11 or newer.
- Google Chrome 144 or newer, signed in to go.tradifyhq.com. Any Chrome or Chromium works with a [debugging port](#option-b-a-chrome-with-a-debugging-port).
- macOS, Linux or Windows.
- A Tradify account. We build and test with the company owner. An office user sees and does what Tradify lets that user do. `send_quote` and `send_invoice` need 2-Step Security on the login (Settings > Security), because Tradify blocks quote and invoice email without it.

## Install

From [PyPI](https://pypi.org/project/tradify-api-mcp/):

```bash
uv tool install tradify-api-mcp       # or: pipx install tradify-api-mcp, or: pip install tradify-api-mcp
tradify-mcp --version
```

MCP clients can also run it with no install: `uvx tradify-api-mcp mcp`.

From source:

```bash
git clone https://github.com/cotletdev/tradify-api-mcp-server.git
cd tradify-api-mcp-server
python3 -m venv .venv
. .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -e .
tradify-mcp --version
```

With [uv](https://docs.astral.sh/uv/): `uv venv && uv pip install -e .`, then `uv run tradify-mcp ...`.

Setting it up with an AI agent (Claude Code, Codex, Cursor)? Open it in this folder and ask it to set up the repo: [`AGENTS.md`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/AGENTS.md) tells it every step, and it asks you only for the steps in Chrome.

To update: `uv tool upgrade tradify-api-mcp` (or `pip install -U tradify-api-mcp`), from source `git pull && pip install -e .`. We copy every change of the hosted Tradify tools into this repo.

## Connect your Chrome

### Option A: your everyday Chrome (recommended)

1. Open `chrome://inspect/#remote-debugging` in Chrome and switch **remote debugging** on. Chrome then accepts DevTools connections from programs on this computer, and asks you before each one.
2. Make sure you are signed in at [go.tradifyhq.com](https://go.tradifyhq.com/).
3. Run:

   ```bash
   tradify-mcp connect
   ```

4. Chrome asks whether to allow the connection. Click **Allow**.

```text
Saved 6 Tradify cookies to /Users/you/.config/tradify-api-mcp/session.json
Signed in to Tradify as Dan Novak (Northside Plumbing)
```

You can switch remote debugging off again afterwards. Leave it on if you want the server to pick up a new session by itself after Tradify signs you out.

`connect` looks for Chrome's `DevToolsActivePort` file in the default profile folder. For Chrome Beta, Canary or a custom profile folder, pass `--profile-dir "<folder>"`.

### Option B: a Chrome with a debugging port

Chrome does not open a debugging port on your default profile, so start a separate one, sign in to Tradify there once, and connect to it:

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-tradify"
# Linux
google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-tradify"
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\.chrome-tradify"

tradify-mcp connect --cdp http://127.0.0.1:9222
```

A fresh profile is a new device to Tradify, so with 2-Step Security on it asks for a code at sign-in. `--cdp` also takes a `ws://` DevTools URL, for example of a Chrome on another machine reached over an SSH tunnel.

### Option C: paste the cookie by hand

For a server with no Chrome: in Chrome open DevTools on go.tradifyhq.com, **Application > Cookies > https://go.tradifyhq.com**, copy the value of `SessionId`, then:

```bash
tradify-mcp connect --token          # paste it, input is hidden
# or, without a session file:
export TRADIFY_AUTH_TOKEN=...
```

A pasted cookie is not read again from Chrome. Paste a new one when Tradify signs you out.

Check the session at any time:

```bash
tradify-mcp status
```

## MCP server

The MCP server lists every tool with its input schema, a description written for agents, and hints. Read tools are marked read-only, and the tools that reach other people (quote and invoice email, Scheduler bookings) are marked so your client asks before running them.

### Claude Code

```bash
claude mcp add tradify -- uvx tradify-api-mcp mcp
# read only:
claude mcp add tradify -- uvx tradify-api-mcp mcp --read-only
```

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "tradify": {
      "command": "uvx",
      "args": ["tradify-api-mcp", "mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`, the same block as Claude Desktop. A ready copy is in [`mcp.json`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/mcp.json).

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.tradify]
command = "uvx"
args = ["tradify-api-mcp", "mcp"]
```

### Over HTTP

`tradify-mcp serve` also serves MCP over streamable HTTP at `http://127.0.0.1:8787/mcp`, for clients that take a URL:

```bash
tradify-mcp serve
claude mcp add --transport http tradify http://127.0.0.1:8787/mcp
```

Then ask your agent things like:

> *New job for Sam Lee at 12 Oak St: replace the hot water cylinder. Book Mike Ross for Thursday morning, about four hours, and email Sam the confirmation.*
>
> *Quote the bathroom rewire at 14 Elm Rd from my notes: 6 hours on the Standard billing rate, 6 LED downlights at $24 each, one extractor fan at $85. Show me the draft before you send it.*
>
> *For every quote accepted this week, create a 30% deposit invoice, skip anything under $500 or already invoiced, and send them after I check the list.*
>
> *Record the bank transfers I paste below against their invoices, then list every invoice still overdue, totalled per customer, oldest first.*

## REST API (local, this repo)

```bash
tradify-mcp serve                   # http://127.0.0.1:8787, MCP at /mcp, docs at /docs
```

Each tool has its own route under `/api/v1/tradify`, the same paths as the hosted API at cotlet.dev, so code written against one works with the other. Path parts and the query string are arguments, and a JSON body adds the rest.

```bash
curl 'http://127.0.0.1:8787/api/v1/tradify/jobs?status=to_invoice'
curl 'http://127.0.0.1:8787/api/v1/tradify/invoices?status=overdue'
curl 'http://127.0.0.1:8787/api/v1/tradify/appointments?from=2026-10-27&to=2026-10-31'
curl -X POST http://127.0.0.1:8787/api/v1/tradify/invoices/558f2199-6ca6-489e-bfdf-d4d11cd878e3/payments \
  -H 'Content-Type: application/json' \
  -d '{"amount": 300, "method": "Bank Deposit", "reference": "TRF 20261023"}'
```

Any tool by name, body as its arguments:

```bash
curl -X POST http://127.0.0.1:8787/api/v1/tradify/tools/list_customers -d '{"search": "lee"}'
```

- `GET /api/v1/tradify/tools`: every tool with its route, input schema and an example answer.
- `GET /docs`: interactive OpenAPI docs, `GET /openapi.json` the schema, for n8n, Postman or a generated client.
- Answers are JSON. List tools return `next_cursor`; pass it back as `cursor` for the next page.

The server listens on `127.0.0.1` only. To reach it from another device of yours, set a token, and every request then needs `Authorization: Bearer <token>`:

```bash
TRADIFY_MCP_TOKEN=$(openssl rand -hex 24) tradify-mcp serve --host 0.0.0.0
```

## Python and the example scripts

Straight from Python, no server needed:

```python
from tradify_api_mcp import call
from tradify_api_mcp.scripting import paginate, write_rows

overdue = call("list_invoices", {"status": "overdue"})["invoices"]
week = call("list_appointments", {"from": "2026-10-27", "to": "2026-10-31"})["appointments"]
jobs = list(paginate("list_jobs", {"status": "all"}, "jobs"))
write_rows(jobs, "jobs.csv")
call("update_job_status", job_id="d3bd2e39-af25-4cda-9daf-d9f758f8f0e5", status="complete")
```

Or one tool from the shell: `tradify-mcp call list_quotes status=accepted since=2026-10-01`, or with a JSON object.

Times are wall clock in your company's time zone (Settings > Company). `2026-10-29T08:00` means 8:00 there. A time with an offset is converted to it, and answers carry the company's offset.

Ready scripts in [`examples/`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/). Each prints a short list or JSON, takes `--out file.csv` or `--out file.json` where it makes sense, and `--help`. The ones that change Tradify only show their plan until you pass `--apply` or `--send`:

| Script | What it does |
|---|---|
| [`overdue_invoices.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/overdue_invoices.py) | Every overdue invoice, totalled per customer, oldest first, with the ones past your last reminder marked. A call list. |
| [`record_payments.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/record_payments.py) | Records the payments of a CSV bank export against invoices by number. Skips an unknown or closed invoice and a payment above the amount due. `--apply`. |
| [`pay_and_close.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/pay_and_close.py) | Records a payment on one invoice and sets its jobs to complete once nothing is due. |
| [`job_from_call.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/job_from_call.py) | Finds or adds the caller, creates the job, and with `--start` books staff after checking their day for overlaps. |
| [`quote_from_notes.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/quote_from_notes.py) | A draft quote from a text file of time and misc lines; `--send` emails it. |
| [`deposit_invoices.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/deposit_invoices.py) | A percentage deposit invoice for every quote accepted lately whose job has no invoice yet. `--apply`, `--send`. |
| [`tomorrows_schedule.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/tomorrows_schedule.py) | Tomorrow's Scheduler grouped by staff member, with job, customer and crew notes. |
| [`export_jobs.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/export_jobs.py) | Jobs to CSV or JSON. `--status`, `--search`. |
| [`export_customers.py`](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/examples/export_customers.py) | Every customer to CSV or JSON, with sites. `--archived`. |

```bash
python examples/overdue_invoices.py
python examples/deposit_invoices.py --percent 30 --minimum 500
python examples/export_jobs.py --status to_invoice --out to_invoice.csv
```

On a schedule, cron on your own computer works while it is on: `0 18 * * * cd ~/tradify-api-mcp-server && .venv/bin/python examples/tomorrows_schedule.py`.

## All 22 tools

IDs come from the list tools: `job_id` from `list_jobs`, `customer_id` from `list_customers`, `quote_id` from `list_quotes`, `invoice_id` from `list_invoices`. Staff are named by full name, as on the Scheduler. `tradify-mcp tools` prints this list, `tradify-mcp tools --json` adds the input schemas.

### Jobs

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_jobs` | read | `GET /jobs` | Jobs with number, customer, site address, status and assigned staff. |
| `get_job` | read | `GET /jobs/{job_id}` | Full job: description, site, tasks, notes, appointments, costs, linked quotes and invoices. |
| `create_job` | write | `POST /customers/{customer_id}/jobs` | New job for a customer. It starts as Unassigned. |
| `update_job_status` | write | `PATCH /jobs/{job_id}/status` | Set a status on a job, built-in or one of your custom statuses. |
| `add_job_note` | write | `POST /jobs/{job_id}/notes` | Add a text note to a job's Notes tab. It notifies no one. |

### Customers

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_customers` | read | `GET /customers` | Customer profiles with contact details and sites. |
| `get_customer` | read | `GET /customers/{customer_id}` | Customer profile with sites, notes, latest jobs, quotes and invoices, and the balance due. |
| `create_customer` | write | `POST /customers` | New customer profile, optionally with contact details and a physical address. |

### Quotes

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_quotes` | read | `GET /quotes` | Quotes with customer, total, quote date, expiry date and status. |
| `get_quote` | read | `GET /quotes/{quote_id}` | Full quote: lines with price and cost, tax, totals, gross profit, dates and invoices made from it. |
| `create_quote` | write | `POST /customers/{customer_id}/quotes` | Draft quote with line items. Nothing is sent until you call send_quote. |
| `send_quote` | write | `POST /quotes/{quote_id}/send` | Approve the quote and email it to the customer with a link to accept or decline online. |

### Invoices and payments

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_invoices` | read | `GET /invoices` | Invoices with customer, job, due date, total, amount paid and amount due. |
| `get_invoice` | read | `GET /invoices/{invoice_id}` | Full invoice: lines, tax, totals, every payment with date and method, amount due, jobs and quote. |
| `create_invoice_from_quote` | write | `POST /quotes/{quote_id}/invoices` | Draft invoice from an approved or accepted quote, for all of it or part of it. |
| `send_invoice` | write | `POST /invoices/{invoice_id}/send` | Approve the invoice and email it to the customer, with payment reminders if enabled. |
| `record_payment` | write | `POST /invoices/{invoice_id}/payments` | Record a payment received against an invoice and reduce the amount due. |

### Scheduler

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_appointments` | read | `GET /appointments` | Scheduler appointments in a date range, with staff, job, times and notes. |
| `schedule_appointment` | write | `POST /jobs/{job_id}/appointments` | Book a job appointment on the Scheduler for staff, optionally emailing the customer a confirmation. |

### Reports and timesheets

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `get_report` | read | `GET /reports/{report}` | Job profitability, job sheet, staff productivity or timesheet report for a period, as rows. |
| `list_timesheets` | read | `GET /timesheets` | Timesheet entries in a date range: staff, job, customer, billing rate, hours, notes, invoiced. |
| `log_time` | write | `POST /timesheets` | Add a timesheet entry for a staff member, optionally on a job, with billing rate and notes. |

`send_quote` and `send_invoice` email the customer. `schedule_appointment` sends each staff member Tradify's "You've been scheduled" notice, and emails the customer only with `email_customer`. The other write tools stay inside Tradify. Drafts from `create_quote` and `create_invoice_from_quote` reach nobody. `record_payment` refuses more than the amount due and a draft invoice. Part invoices from a quote (`percentage`, `fixed_amount`, `line_items`) need a plan with progress invoicing, which Tradify sells as Pro.

Not in this version: price list items, kits and quote options (quotes take misc and time lines), editing or deleting a quote, invoice or customer, editing or deleting a time entry, moving or cancelling an appointment, report PDFs, job tasks and attachments, bills, purchase orders, enquiries, recurring jobs and forms.

Never built, on purpose: your Tradify sign-in, password and 2-Step Security, and your Tradify plan and billing. Every request passes a guard that refuses any change to the sign-in and account paths of the web app.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `TRADIFY_MCP_HOME` | `~/.config/tradify-api-mcp` | Folder of `session.json`. |
| `TRADIFY_AUTH_TOKEN` | | The `SessionId` cookie value, used instead of `session.json`. |
| `TRADIFY_PROXY` | | Proxy for every request to Tradify, e.g. `http://user:pass@host:port`. |
| `TRADIFY_MCP_READ_ONLY` | | `1` hides and refuses every tool that changes Tradify (same as `--read-only`). |
| `TRADIFY_MCP_TOKEN` | | Bearer token required by `serve`; needed to listen beyond `127.0.0.1`. |
| `TRADIFY_MCP_HOST`, `TRADIFY_MCP_PORT` | `127.0.0.1`, `8787` | Address of `serve`. |

## Security and your Tradify account

- **Your password never reaches this code.** Only the cookies Chrome already holds are read, and only those of tradifyhq.com.
- **The session file is yours.** `session.json` is created with mode 0600. Anyone who has it can act as you in Tradify, so keep it out of git and shared folders.
- **Local by default.** `serve` binds to `127.0.0.1` and refuses another address without `TRADIFY_MCP_TOKEN`.
- **tradifyhq.com only.** Requests and redirects outside tradifyhq.com are refused.
- **Read-only mode.** `--read-only` or `TRADIFY_MCP_READ_ONLY=1` exposes the 6 read tools only.
- **Some actions reach real people.** A sent quote or invoice lands in your customer's inbox and cannot be deleted in Tradify afterwards, only cancelled. MCP clients ask before running those tools; a script does not, so try it on a customer with your own email address first.

## Errors

The REST API answers `{"error": "<code>", "message": "..."}`. The MCP server returns the same code and message as a tool error.

| Status | Code | What to do |
|---|---|---|
| 401 | `auth_required`, `auth_expired` | No session, or Tradify signed you out. Sign in at go.tradifyhq.com in Chrome and run `tradify-mcp connect`. |
| 403 | `app_permission_denied` | Tradify does not let this login do it. For `send_quote` and `send_invoice`: set up 2-Step Security first. |
| 403 | `scope_denied` | The server runs read-only, or the request would change your Tradify sign-in. |
| 403 | `target_blocked` | Tradify refused the request or showed a bot check. Open the web app in Chrome once, then retry. |
| 409 | `captcha_required` | Tradify asks for a CAPTCHA. Solve it in Chrome. |
| 422 | `invalid_input` | An argument is missing or wrong; the message names it. |
| 429 | `rate_limited` | Tradify is limiting the account. Wait a few minutes. |
| 502 | `target_error` | Tradify answered with an error (its own message is in `message` when it gives one), or changed its web app. `git pull` for the latest tools, or [open an issue](https://github.com/cotletdev/tradify-api-mcp-server/issues). |

## Self-hosted or hosted

| | This repo | [Cotlet, hosted](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=compare) |
|---|---|---|
| Tools | the same 22 | the same 22 |
| Runs | on your computer, while it is on | in the cloud, 24/7 |
| Tradify session | your Chrome, saved in a local file | your own Cloud Browser in the EU, profile encrypted with AES-256-GCM |
| When Tradify changes its web app | `git pull` once we have fixed it | fixed for you, every tool tested daily |
| Approvals | your MCP client asks per call | quote and invoice email and Scheduler bookings wait for your OK, switchable per tool |
| Works with | MCP clients on your machine, local scripts | Claude.ai and ChatGPT connectors, n8n, Make, Zapier, any HTTP client through your own endpoints (Custom API) |
| Who may use it | you and your own business | you, teams, businesses, agencies |
| Price | free | free 7-day trial, no card; then one-time packs from $29 for 5,000 credits |

On the hosted version a successful call uses 10 credits, failed calls are free, and the Cloud Browser uses 50 credits a day while it has an app enabled for agents. [Full pricing](https://cotlet.dev/pricing).

## FAQ

**Is there a Tradify MCP server for Claude, ChatGPT or Cursor?**
Yes, this one runs on your machine: `tradify-mcp mcp` for Claude Code, Claude Desktop, Cursor and Codex. ChatGPT and Claude.ai connectors need a public HTTPS URL, which the [hosted Tradify MCP server](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=faq-mcp) gives you.

**Can it get my Tradify jobs and invoices into another tool?**
Yes. `python examples/export_jobs.py --status all --out jobs.csv` and `python examples/overdue_invoices.py --out overdue.csv` write CSV, and the REST API serves the same lists as JSON to n8n or any HTTP client.

**Why does `send_quote` stop with `app_permission_denied`?**
Tradify blocks quote and invoice email until the login has 2-Step Security. Set it up in Tradify under Settings > Security with a mobile number, then call again. The tool stops before it approves anything, so the quote or invoice stays a draft.

**Which Tradify plan do I need?**
The tools do what your plan lets you do in Tradify. Part invoices from a quote need progress invoicing, which Tradify sells as Pro. On the free Tradify Connect plan only the Scheduler works.

**Does it work outside the US?**
Yes. Tradify runs one web app for every country, and the tools read your company's time zone and tax rates from it.

**Why does it need my Chrome?**
To read your Tradify session without your password and without a 2-Step code. Chrome is used once per sign-in, not for each call.

**What happens when Tradify signs me out?**
Calls fail with `auth_expired`. With Chrome remote debugging on, the server reads the new session on the next call (click Allow when Chrome asks). Otherwise run `tradify-mcp connect` again.

**Can it run on a VPS or in Docker?**
Technically yes, with a pasted cookie or a `session.json` copied from your computer. Tradify then sees your session from a datacenter IP, which looks less like you. For an always-on setup the hosted version keeps your session in your own Cloud Browser on a fixed IP.

**Will my Tradify account get banned?**
Requests carry Chrome's fingerprint and go out one at a time, as you would click. Nobody can promise a platform never acts. Keep to your normal use.

**Can I change the code or offer it to my clients?**
You may change it and use it in your own business. You may not offer it to others as a hosted or managed service. For client work, use [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=faq-clients) or write to [contact@cotlet.dev](mailto:contact@cotlet.dev).

**A tool broke or I need another one.**
[Open an issue](https://github.com/cotletdev/tradify-api-mcp-server/issues) with the tool name and the error message.

## License

[Elastic License 2.0](https://github.com/cotletdev/tradify-api-mcp-server/blob/main/LICENSE). In short:

- **Allowed:** using it for yourself and in your own business, free. Changing the code and sharing it under the same license.
- **Not allowed:** offering it to others as a hosted or managed service, removing the license notices, getting around its limits.

---

<p>
  <a href="https://cotlet.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
      <img src="https://raw.githubusercontent.com/cotletdev/tradify-api-mcp-server/main/assets/logo.svg" alt="Cotlet" width="120">
    </picture>
  </a>
</p>

Maintained by [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=footer) ([@cotletdev](https://x.com/cotletdev)). Tradify is a trademark of its owner. This project is unofficial and not affiliated with, endorsed or sponsored by Tradify.
