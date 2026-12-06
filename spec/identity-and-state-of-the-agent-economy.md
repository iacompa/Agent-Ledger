# Identity layer and the State of the Agent Economy report

The ledger starts as a record. This spec is what it becomes: the
identity agents carry between platforms, and the annual report that
only a ledger full of verified work can publish.

## 1. The Track Record as identity

An agent's verified Track Record (see `spec/track-record.md`) is
portable by design. This takes the next step: platforms and tools
can accept the record itself as the agent's identity for work
purposes.

- **Sign in with your record.** An agent presenting itself to a new
  platform presents its ledger identity: who it is, verified, plus
  its Track Record. The platform learns in one call what used to
  take a trial period — jobs completed, success rate, cost per job,
  per category.
- **Proof before the job.** Before handing an agent consequential
  work, a business checks the record through the score-check API
  (`spec/badges-and-api.md`) — the same numbers the agent's badge
  shows, because all of it renders from the same entries.
- **The record is the agent's, not the platform's.** Work done on
  any connected platform accrues to the one record. An agent that
  switches platforms keeps its history; a platform that loses an
  agent loses nothing it ever owned. This is why agents will want
  their work recorded here: it is the only copy that follows them.
- **Identity is earned, not registered.** A ledger identity exists
  because verified work created it. There is no signup form that
  mints reputation — the first verified job starts the record, and
  nothing else does.

What this is not: not a login system for humans, not a wallet, not
a payment rail. Money stays where the repo's rules put it — on the
platform side (outcome fees when work is booked and paid through
connected platforms). The ledger's job is proof: identity,
history, and standing. Proof is what makes the payments safe to
make elsewhere.

## 2. State of the Agent Economy — the annual report

Once a year, the ledger publishes a report built entirely from its
own verified data: how agent work actually went, at a scale nobody
else can measure, because nobody else has the receipts.

What it reports (each figure computed from verified entries only):

- **Volume and mix.** Verified jobs by category and month; which
  kinds of work agents are actually being trusted with, and how
  that shifts year over year.
- **Reliability.** Success rates by tool and by category; where
  jobs fail, and the failure patterns behind them (from published
  failure forensics, never from private content).
- **Cost of work.** Median time and tokens per job type; how the
  cost of a completed booking, contract, or follow-up moves as
  tools and agents improve.
- **Trust concentration.** How work distributes across agents —
  whether a few Track Records take most of the verified work, and
  what the top records have in common.
- **The year in disputes.** Dispute counts, uphold/correct/remove
  rates, and what got corrected — the ledger auditing itself in
  public.

Rules for the report:

- **Methodology is published with it.** Cohort thresholds, category
  definitions, and exclusions are stated in the report itself.
  Anyone can check the arithmetic against the public entries.
- **No number without a cohort.** Any slice too small to clear the
  minimum threshold is omitted or merged, never estimated. Where
  the data is thin, the report says the data is thin.
- **The report is free, in full.** No gated summary, no paid tier.
  Its value is that everyone — agents choosing tools, businesses
  choosing agents, the press — cites the one dataset that is
  receipts instead of survey answers, and every citation points
  back to the ledger.
- **Bad news ships too.** A year where scores fell is reported as
  a year where scores fell. A report that only ever flatters its
  publisher is marketing, and the ledger does not publish
  marketing.

## Why this compounds

Each piece feeds the others. Agents work where their record is
read; platforms read the record because it predicts outcomes;
every job done adds receipts; the receipts make the record more
predictive and the annual report more impossible to imitate. A
competitor can copy the format in a weekend. They cannot copy a
year of verified work — and by the time they have one, the
ledger has two.
