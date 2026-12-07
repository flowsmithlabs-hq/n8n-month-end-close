# AI month-end close assistant for n8n

A free n8n workflow that runs your **month-end close checklist** for you: it reminds owners, escalates late tasks, lets the controller **chat with the checklist**, and asks the CFO to sign off by email once everything is done.

Built from native n8n nodes (Data Tables, Forms, AI Agent, Send Email), so every step is visible on the canvas.

## What it does

- **Chat with your close.** The controller asks the Close assistant (an AI agent with memory) things like *"What is still open?"*, *"Bank rec is done"* or *"Email AP about the supplier invoices"*. It reads and updates the tasks table through tools and only emails someone after you confirm.
- **Owners tick off their own tasks** in an n8n form: Done, Blocked or Not needed. A blocked task alerts the controller straight away.
- **Every weekday at 08:30** it adds the month's tasks once, reminds owners of tasks due soon, and escalates tasks that are 2+ workdays late with an AI-written email (controller in copy).
- **Daily summary** for the controller, written by AI, with a plain fallback if the AI call fails.
- **CFO sign-off.** When every task is closed, the CFO gets one email with a form to approve the close or send it back with a comment. The decision is logged in a sign-offs table and the team is told.

Deadlines are in workdays relative to month-end (`-2` = two workdays before, `3` = third workday after). Weekends and your holidays are skipped.

## Setup (15 minutes)

1. In n8n: **Create workflow → ⋯ → Import from File** and pick [`month-end-close-ai-assistant.json`](month-end-close-ai-assistant.json).
2. Add SMTP credentials to the email nodes and an OpenAI credential to the model nodes.
3. In the **Settings** node, fill in `email_from`, `people` (controller, AP, AR, CFO), `holidays` and your `tasks`.
4. **Publish** the workflow, copy the form's production URL into `form_url`, and open the chat from **Ask the close assistant**.

Both data tables (**Month-end close tasks** and **Month-end close sign-offs**) are created on the first run.

## Testing

Set `as_of` in Settings (for example `2026-12-03`) to run the workflow as if it were that day. It was tested on n8n 2.49 in 14 scenarios: first run, chat lookups and updates, chat memory, the owner form, escalations, AI outages, the CFO sending the close back, re-asking, approval, and a quiet run after sign-off.

## Requirements

- n8n 2.x with Data Tables (self-hosted or n8n Cloud)
- An SMTP account and an OpenAI API key

Don't have n8n yet? [Start with n8n Cloud](https://n8n.io/pricing/) or self-host it for free.

## More workflows

From [Flowsmith Labs](https://flowsmithlabs.com/?utm_source=github&utm_medium=readme&utm_campaign=month-end-close): tested n8n workflow packs for sales, marketing, finance, support, IT, ops, HR and legal.

- [Finance workflow pack](https://flowsmithlabs.com/packs/finance?utm_source=github&utm_medium=readme&utm_campaign=month-end-close): more ready-made n8n workflows for finance teams
- [Free Sampler Pack](https://flowsmithlabs.com/free-sampler?utm_source=github&utm_medium=readme&utm_campaign=month-end-close): nine workflows, one from each department pack
- [Weekly n8n health audit](https://github.com/flowsmithlabs-hq/n8n-workflow-health-audit) and [AI error triage](https://github.com/flowsmithlabs-hq/n8n-ai-error-triage)

## Licence

MIT. Use it, change it, share it.
