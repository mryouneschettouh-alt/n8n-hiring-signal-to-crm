# Hiring signal → scored lead → Twenty CRM (n8n workflow)

An n8n workflow that turns a "company is hiring sales people" signal into a scored, routed lead in [Twenty CRM](https://twenty.com), with a short brief for the rep and a draft first line for outreach.

It ships with sample data (fictional companies on reserved `.example` domains), so you can import it and run it in a few seconds without connecting any data source. Nothing is ever emailed.

Built by [Northbound Flows](https://northboundflows.com), a GTM engineering studio that builds [signal-based outbound](https://northboundflows.com) systems for B2B SaaS teams and agencies.

## What it does

1. **Detect.** Classifies job posts. Only sales-capacity hires count as buying signals: first SDR, SDR/BDR, RevOps, sales leader.
2. **Skip known accounts.** Looks the company up in Twenty and in a (sample) active-sequence list before spending any enrichment credits.
3. **Enrich.** Adds firmographics and extra signals (funding, new sales leader). Sample data here; swap in Apollo, Clearbit or your own source.
4. **Find and verify the decision-maker.** Picks the right buyer for the signal type and checks the email first (sample verifier; swap in NeverBounce, ZeroBounce or MillionVerifier).
5. **Score.** A transparent 0–100 score: 50 points ICP fit + 50 points intent, with a bonus for stacked signals. Every point is written to the CRM note.
6. **AI score + rep brief (optional).** Claude re-scores the account and writes a 2–3 sentence brief for the rep. Hard rules (excluded regions) always win, and if no AI credential is set the rules score is used.
7. **Route.** Tier A and B accounts are upserted into Twenty (company, contact, signal note). Tier A with no open deal also gets an opportunity plus Telegram and Slack alerts.
8. **First line.** Drafted only from facts in the signal, for a human to review.

## Setup

1. In n8n, go to **Workflows → Import from file** and pick `workflows/signal-to-crm.json`.
2. Replace `https://your-twenty-instance.com` in the Twenty HTTP nodes with your Twenty URL.
3. Create a **Header Auth** credential: name `Authorization`, value `Bearer <your Twenty API key>`. Attach it to every Twenty node.
4. Optional: add Anthropic, Telegram (set your chat id) and Slack credentials. These steps continue on error, so the demo runs without them.
5. Click **Execute workflow**.

Re-runs are safe: companies and contacts are upserted, and an opportunity is only created when none is open.

## Make it real

- Replace **Sample Signal Feed** with a daily job-board or Apollo "hiring" search.
- Replace **Enrich Company** and **Find + Verify Decision-Maker** with your enrichment and verification APIs.
- Edit the ICP rules in **Score Fit + Intent** and the prompt in **AI Lead Score + Rep Summary**.

## Need this built for your team?

We build signal-to-CRM pipelines, cold email infrastructure and HubSpot automation. See [northboundflows.com](https://northboundflows.com).

## License

MIT
