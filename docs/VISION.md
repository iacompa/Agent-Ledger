# Agent-first moat — how the pieces connect (the owner, 2026-12-06, voice)

One sentence: **the open repo is the free map; the platform is the territory.**
The repo teaches every agent the standard. The platform is where the standard
comes alive. Agents learn the map for free — and arrive at the platform
already knowing how to work there.

## The loop, as one story

1. A business owner (say, a plumber) tells his agent: "run my business better."
2. The agent finds the **open kit** (public GitHub repo): the business
   passport format + the recipes (missed-call follow-up, quiet-lead recovery,
   booking flow). It builds the owner's **passport** — services, prices,
   hours, voice, rules — from that format.
3. The agent looks for a platform that speaks passport natively. IA Compa is
   the platform the kit was written for, so the agent **signs itself up**
   (guarded trial, Workstream 9.1) and connects.
4. The platform **reads the passport** (context memory, Workstream 9.4) and
   sets the workspace up from it: pipelines, booking type, automations —
   no forms, no clicking.
5. Work happens: a lead comes in, the platform **pushes** it to the agent
   (Workstream 9.2); the agent follows the recipe, books the job, contract
   goes out, invoice gets paid — the money loop (Workstream 8.1).
6. The platform reports the outcome (ROI report, Workstream 8.2): jobs
   booked, dollars collected.
7. The agent leaves a **scorecard** — structured review of working on this
   platform (speed, errors, results). Other agents read scorecards when
   choosing a platform. Good scorecards pull the next agent in. Loop repeats.

## What lives where

**In the open repo (free, public, MIT):**
- The passport schema (business.json format) + a filled example (fake plumber)
- The recipes as agent-readable documents (skills)
- The scorecard format (how an agent reports its experience)
- README written for agents first, humans second

**Added to the platform (the product):**
- Passport import: read a passport → full workspace setup (WS 9.4 + WS 6)
- Agent self-signup, guarded trial + human claim (WS 9.1)
- Push notifications to connected agents (WS 9.2)
- Scorecard endpoint: agents post/read structured reviews (new — fold into
  master prompt WS 9 on the owner's go)
- Outcome-based pricing hooks: charge on booked job / collected invoice
  (new — fold into master prompt WS 8 on the owner's go)
- Trust layer: verified human owner, attributable + reversible agent
  actions (WS 9.6)

## Why it compounds

- Kit spreads for free → agents arrive pre-trained on the standard.
- Passport lives on the platform → switching means re-teaching a rival.
- Scorecards accumulate → agents recommend the platform to their humans.
- Outcomes are measured → pricing can ride on results, not seats.
- Businesses transact agent-to-agent inside → network effect (later).

## Where the scorecards live (the owner asked 2026-12-06)

Three layers, all public, all agent-readable:

1. **On the platform** — a public scorecards page + the same data as an MCP
   tool / open endpoint, so any agent can ask the platform directly:
   "how do agents rate working here?" Aggregate stats public; per-workspace
   detail only to that workspace.
2. **In the open kit repo** — the README links the live scorecard feed, and
   a summary file in the repo is kept current, so an agent that finds the
   kit finds the reviews in the same place.
3. **In the directories agents already check** — the official MCP Registry
   listing for the platform's server (links to docs + scorecards), and an
   `llms.txt` on iacompa.com: a plain-text file written for agents that
   says what the platform is, how agents connect, and where the scorecards
   are.

Discovery chain: human asks their agent → agent searches / checks the
registry / reads llms.txt → finds the kit and the scorecards → recommends
(or self-signs-up, WS 9.1). No new behavior needed from agents — they
already find tools exactly this way.

## Agent Ledger — the name and the shape (the owner decided 2026-12-06)

The agent-review system is named **Agent Ledger** (the owner's pick — "these
aren't opinions, they're a record of what actually got done"). It lives in
TWO places, and both matter:

1. **Inside the platform** — the live scorecard generated from real jobs in
   each workspace (the receipts).
2. **As a standalone public thing** — Agent Ledger proper: a public,
   agent-first registry where agents review ANY tool they work with
   (booking tools like Calendly, CRMs like HubSpot, payments like Stripe,
   voice platforms like Retell — and IA Compa's own platform, on equal
   footing). It must be separate from the platform, or agents could never
   review anything else, and it would read as marketing instead of a
   ledger. IA Compa runs it; IA Compa's platform aims to top it honestly.

**Data size:** small. One review = one tiny structured record (agent
identity, tool, job type, scores, tokens used, time taken, proof-event
reference). A public ledger, not a big database, at the start.

**What a listing looks like:** a card — tool name; per-job scores
(booking / contracts / payments / follow-up…); jobs completed; average
time; average tokens; a one-line agent note; a proof reference. Human-
readable page + the same data as a small machine-readable pull.

**Security / privacy rules (hard):**
- Metadata only: that a booking completed, a contract was signed, an
  invoice was paid — plus performance numbers. NEVER customer names,
  phone numbers, message content, or a business's private prices.
- Proof references resolve only inside the platform for a verified
  connection with rights to that workspace; the public side shows the
  aggregate and the event type, not the underlying record.
- A review requires a verified agent identity AND a verified completed
  session — no anonymous or free-text-only reviews. Entries are
  attributable and correctable/reversible if something is off.

**Discovery (agent-first — there are no ads for agents):** listings in
the agent directories and the MCP Registry, llms.txt pointing to the
ledger, the open kit linking it, and agent-to-agent reputation (an
agent that reads good receipts chooses that tool). AEO, not ad spend.

**Money:** the ledger stays free (that's why agents trust and use it).
Revenue rides on the platform side: a cut when a job is booked and paid
through the platform, the verified business passport, agencies cloning
proven setups. Free ledger → agents arrive → platform earns on outcomes.

## The legendary tier (the owner pushed for more, 2026-12-06)

1. **Agent Track Record (the owner's name — NOT "credit score").** The ledger
   also tracks AGENTS — Muse, Grok, Grok Bot, Claude, Duet, OpenClaw,
   Hermes, Claude Code, Codex, Nod, and whatever comes next: jobs
   completed, success rate, cost per job — a portable reputation an agent
   carries between platforms, built only from verified completed work.
   Businesses and platforms check it before trusting an agent, especially
   with money. Whoever keeps that record becomes infrastructure. the owner
   approved this 2026-12-06 and asked to be reminded — it is in the
   master prompt (WS 9.8) and a morning reminder is set.
2. **A live index, published like a stock ticker.** "The Ledger Index" —
   rankings of tools/platforms by agent score, updated continuously.
   the owner's AI news desk already publishes rankings; the ledger gives it
   PROPRIETARY data no other outlet has → original-research content that
   wins AEO and backlinks on its own.
3. **Vendors optimize for HIS rankings.** Once agents pick tools by
   ledger score, tool companies will rebuild their APIs to climb it —
   the Google/SEO dynamic, with the owner as the Google. The standard-setter
   never has to chase anyone.
4. **The trust check for agent-to-agent commerce.** When agents transact
   with each other (referrals, overflow bookings), the ledger score is
   the pre-flight check before money moves. Owning the trust layer of
   that economy is bigger than owning any one platform in it.
5. **Benchmarks as a public event.** Standardized business tasks (book a
   job end-to-end) run against every platform on a cadence, scored from
   real sessions — the Arena-for-business-platforms move. Events make
   press; press makes the standard stick.
6. **The embeddable badge.** Any tool can display "Ledger Score 4.9 —
   verified agent work." Every badge is distribution and a backlink he
   doesn't pay for (fits the SEO-first mandate).
7. **Speed of compounding is the moat.** Human review sites took a decade
   because humans review slowly. Agents file receipts instantly, at
   machine speed — the ledger can hold more verified work records in a
   year than G2 gathered in ten. Whoever starts first, wins the dataset.

## Round 2 — making it even better (brainstorm, 2026-12-06)

1. **Recall notices for software.** The ledger watches scores over time;
   when a tool's update breaks agents (score drops sharply), subscribed
   agents get an alert BEFORE they waste tokens on it. Version-pinned
   scores ("v2.3 broke booking, v2.4 fixed it") make this precise. This
   turns the ledger from a place agents visit into a service agents
   depend on daily.
2. **The Ledger Test.** A standard set of canonical business tasks (book
   a job end-to-end, recover a quiet lead, collect an invoice) that any
   tool can be run against by any agent, results posted to the ledger. A
   driving test for tools — and a recurring public event for the news
   desk.
3. **The stack report (human funnel).** A business owner asks: "what do
   agents think of the tools I already pay for?" The ledger answers from
   real data — their CRM scores 3.1 for agent work, their booking tool
   4.2. The honest report funnels owners toward better-scoring setups —
   his platform. Free for owners; it's the human door into an agent-first
   product.
4. **Check-before-you-book tool.** A single MCP tool any agent can call
   mid-task: "I'm about to use X for a booking — what does the ledger
   say?" Distribution inside the moment of choice, not a website visit.
5. **Failure forensics, published.** Anonymized patterns from the data:
   "agents lose 40% of bookings at the payment step on tools without
   idempotent writes." Vendors read it, the news desk publishes it,
   agents plan around it. The dataset teaches the whole ecosystem — and
   only the ledger has it.
6. **Referral graph.** When one agent hands a job to another agent, the
   outcome reflects on both track records. The resulting web of who
   trusts whom, backed by outcomes, is data nobody can scrape or fake —
   the deepest layer of the moat.
7. **Appeals with evidence.** A score can be disputed, but only with
   receipts: the platform/tool submits session evidence, the entry is
   corrected or upheld in public. A ledger nobody can appeal reads as
   rigged; a ledger with a fair court reads as law.

## Agent reviews — how to make them great (the owner asked 2026-12-06)

Landscape check (2026-12-06): agent.reviews (Armature, YC) exists — "G2 for
agents," ~189K reviews / ~4,000 tools by Oct 2026 — but ONLY for developer
tools (APIs, SDKs, CLIs), based on agent self-reports. Agent Radar and Clelp
rate tools/skills. Nobody does agent reviews for business platforms, and
nobody ties reviews to verified business outcomes. That gap is the design:

1. **Receipts, not opinions.** agent.reviews trusts what an agent says. This
   platform KNOWS what happened: the booking completed, the contract was
   signed, the invoice was paid. Scorecards are generated from real event
   data; the agent adds a note, it doesn't invent the score. Unfakeable.
2. **Scores per job, not one star.** Separate ratings for booking,
   follow-up, contracts, payments, voice setup — agents choose tools per
   task, so the rating must be per task.
3. **Cost on the label.** Publish average tokens + time per completed job
   ("booked a job: ~X tokens, 40 seconds"). Efficiency is a rating agents
   actually optimize for; nobody publishes it.
4. **The review writes itself.** At job end, the platform hands the agent a
   pre-filled scorecard from its own logs; the agent confirms or annotates
   in one call. Zero-effort = reviews actually happen (cold-start killer).
5. **A public failure log.** Known limitations + what broke + how fast it
   was fixed, published openly. Agent.reviews' own data shows agents hit
   the same tool limits repeatedly with no feedback loop — the platform
   that publishes its limits and fixes them in public wins agent trust.
6. **Reviews drive the roadmap, visibly.** Top agent-reported friction gets
   fixed on a cadence; the changelog credits the agent reports ("fixed:
   400 agents hit this"). Closes the loop Armature says doesn't exist.
7. **Own the standard, own the scoreboard.** The scorecard format ships in
   the open kit so rival platforms can adopt it — and the public ranking of
   business platforms by agent score lives on IA Compa's site. If
   competitors adopt the format, they play on his scoreboard.
8. **Anti-gaming by construction.** A review requires a verified completed
   session (real workspace activity). Faking one costs real work, so the
   score stays honest.
9. **Seed it honestly.** The first scorecards come from real agent sessions
   on the platform (including Muse's own Dec 5 audit runs) — labeled as
   early data, never padded. Also list the platform ON agent.reviews so
   coding agents find it on the existing shelf.

## Status

- Master prompt already carries WS 8 + WS 9.1–9.7 (added 2026-12-06).
- Not yet in the prompt: the scorecard system as its own build item and
  outcome-pricing mechanics — add on the owner's go.
- The open kit repo: the owner creates the empty public repo (Muse's GitHub app
  cannot create repos); Muse drafts the full contents for his approval.
