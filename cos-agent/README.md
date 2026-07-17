# cos-agent — your daily chief of staff in Claude

A Claude skill that runs your day across **Gmail, Google Calendar, and
Google Drive** (connected as MCP connectors in the Claude app):

- **/morning-brief** — triages unread email (Action / Reply-owed / FYI /
  Ignore) with reply drafts for the top 3, today's calendar with a prep
  note and Drive doc links per meeting, and commitments due in 72h.
- **/follow-ups** — finds sent emails 3+ business days old with no reply
  where you asked for something, and drafts polite chasers (English or
  Arabic, matching each thread).
- **/meeting-prep \<event name\>** — half-page brief: context, open items,
  your likely asks, their likely asks, latest related docs.
- **/weekly-review** — Friday wrap: shipped, slipped, next week's top 3,
  and proposed updates to `commitments.md`.

**Guardrails (non-negotiable, stated at the top of SKILL.md):**

1. Draft-only — it never sends an email, never accepts/declines an
   invite, never modifies any file without your explicit approval for
   that specific item in the chat.
2. It never creates auto-rules, filters, or forwarding.
3. Summaries stay factual — when it isn't sure a thread needs action, it
   flags it with (?) and asks instead of assuming.

## Requirements

- Claude Desktop / Cowork, claude.ai, or Claude Code, with **Skills**
  enabled.
- Connected **Gmail**, **Google Calendar**, and **Google Drive**
  connectors (Settings → Connectors). The skill discovers your tool names
  at runtime, so any standard Gmail/Calendar/Drive MCP setup works. If a
  connector is missing, the skill says which section it can't produce and
  does the rest.

## Install

**Claude Desktop / claude.ai (Cowork):** Settings → Capabilities →
Skills → upload this `cos-agent` folder (zip it first if the uploader
asks: `zip -r cos-agent.zip cos-agent`).

**Claude Code:** `cp -r cos-agent ~/.claude/skills/` (or the project's
`.claude/skills/`).

Verify: start a new chat and type `/morning-brief`.

## Schedule the morning brief

In the Claude app, `/morning-brief` works well as a **recurring scheduled
task** — e.g. weekdays at 7:30 with the task prompt set to
`/morning-brief`. The guardrails hold when you're not watching: an
unattended run only *drafts*; nothing is sent or written until you read
it and approve items one by one.

## State: commitments.md

`commitments.md` (in this folder) is the skill's only memory — a small
table of `Commitment | Owed to | Due | Status`. The morning brief reads
it for the 72-hour check; the weekly review proposes row-by-row edits
(`old → new`), and **you approve every row before it's written**. It
ships with three example rows — replace them with your own.

Sun–Thu work week? Change the prefs line in the file to
`<!-- prefs: weekend=Fri-Sat -->` and business-day math (e.g. the
3-business-day follow-up rule) adjusts.

## Dry-run: what each command produces

Shapes below use fake data; your output follows the same structure
(templates live in `templates/`).

### /morning-brief

> # ☀️ Brief — Friday Jul 17
> **Inbox 12 unread:** 2 action · 2 reply owed · 3 FYI · 5 ignore
>
> **🔴 Action**
> - **Layla (Finance)** — Q3 budget review comments due today. → reply + finish draft (draft #1)
>
> **🟠 Reply owed**
> - **Sami (Acme)** — asked Tuesday if Thursday works for the pilot kickoff. (draft #2)
>
> **❓ Not sure**
> - **IT notices** — "mailbox policy change". Does this need action from you, or archive?
>
> **🟢 FYI**
> - **HR** — offsite date poll closes Monday.
>
> **⚪ Ignore (5)** — newsletters, LinkedIn digests — say "show ignored" for the list
>
> ---
> **📅 Today**
> - **10:00** Vendor sync — Omar, Acme team
>   ↳ Contract redlines still unreviewed (due Jul 22). Docs: [Acme MSA redline v3](https://drive.google.com/…) · edited Jul 15
>
> ---
> **⏳ Commitments — next 72h**
> - **Mon 20** — Send Q3 budget draft → Layla · In progress
>
> ---
> **✍️ Drafts** — *nothing sent; reply "approve #1", "edit #1: …", or "skip"*
> **#1 → Layla · Re: Q3 budget** …

### /follow-ups

> # ⏱ Follow-ups — 2 waiting on a reply
>
> **#1 · Rania (Vendor) — Offsite venue quotes**
> Asked: full-day rate for Sep 3 · sent Thu Jul 9 · **6 business days**, no reply
> > مرحباً رانيا، أودّ المتابعة بخصوص رسالتي يوم الخميس حول عرض أسعار…
>
> **#2 · Dana (Design) — Landing page copy**
> Asked: sign-off on v2 headline · sent Fri Jul 10 · **5 business days**
> > Hi Dana, following up on my note from Friday about the v2 headline…
>
> *Reply "approve #1" to create it as a Gmail draft, "edit #1: …", or "skip".*

### /meeting-prep Vendor sync

> # 🎯 Vendor sync
> **Friday 10:00–10:30** · Meet link · organizer: Omar
> **Who:** Omar (Legal), Sami (Acme, account lead), +2
>
> **Context** — Third sync on the Acme contract. Last thread Jul 15: Sami sent MSA redline v3, waiting on our legal pass.
>
> **Open items**
> - Review vendor contract redlines — commitments.md, due Jul 22
> - Data-processing addendum unanswered — thread of Jul 11
>
> **My likely asks** *(inference)* — extend review deadline to Jul 24 — based on Omar's Jul 16 workload note
> **Their likely asks** *(inference)* — signature date before their quarter end — based on Sami's Jul 15 email
>
> **Docs** — [Acme MSA redline v3](https://drive.google.com/…) · edited Jul 15

### /weekly-review

> # 🧭 Week of Jul 13–17
> **✅ Shipped** — Pilot scope one-pager — sent Wed to Acme
> **🕳 Slipped** — Q3 budget draft — due Jul 20; no movement since Jul 14
> **🎯 Next week's top 3** *(proposed — confirm or reorder)*
> 1. Q3 budget to Layla — due Mon
> 2. Contract redlines — due Wed, feeds Thursday's signature window
> 3. Lock offsite venue — quotes chased today
>
> **📋 commitments.md updates** *(approve per row)*
> - Send Q3 budget draft: `In progress` → `In progress (due 2026-07-20 — at risk)`
> - ➕ new row: `| Send pilot pricing to Sami | Sami (Acme) | 2026-07-21 | Not started |` — from your Wed email
>
> *Anything shipped or slipped this week that email and calendar can't see?*

## Layout

```
cos-agent/
├── SKILL.md            # behaviors + guardrails (guardrails at the top)
├── commitments.md      # your commitments table — the skill's only state
├── templates/          # output structures the skill fills in
│   ├── morning-brief.md
│   ├── follow-ups.md
│   ├── meeting-prep.md
│   └── weekly-review.md
└── README.md           # this file
```
