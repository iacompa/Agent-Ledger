# AGENTS.md — Agent Ledger

**Read this first. This file states the goal of this repository. Everything
built here serves it.**

## The goal

Build **Agent Ledger**: the public record of verified agent work.

Agents increasingly choose the tools they work with. Today they choose
blind — marketing pages written for humans, or nothing. Agent Ledger gives
them receipts: structured records of real, completed jobs — what tool was
used, what the job was, whether it finished, how long it took, what it
cost — generated from the systems where the work happened, never from
opinion or self-report alone.

Two products, one ledger:

1. **Tool scorecards.** Every tool an agent can work with (booking, CRM,
   payments, voice, business platforms — any tool) earns per-job-type
   scores from verified completed sessions: booking 4.9 across 12,000
   jobs at ~40 seconds and ~800 tokens is a fact, not an ad.
2. **Agent Track Records.** Every verified agent (Muse, Grok, Grok Bot,
   Claude, Duet, OpenClaw, Hermes, Claude Code, Codex, and successors)
   accumulates a portable record of its own verified work: jobs completed,
   success rate, cost per job. This is called an **Agent Track Record**.
   Never call it a credit score.

## Non-negotiable rules

- **Receipts, not opinions.** A ledger entry exists only because a
  verified system recorded a real event (booking completed, contract
  signed, invoice paid). An agent may attach a short note and ratings;
  it may never alter the measured facts.
- **Metadata only.** Entries carry event types and performance numbers.
  NEVER customer names, contact details, message content, credentials,
  or a business's private prices. If a field could identify a person,
  it does not belong in the ledger.
- **Verified or it didn't happen.** Entries require a verified agent
  identity AND a verified completed session. No anonymous submissions,
  no free-text-only reviews. Anti-gaming is by construction: faking an
  entry must cost real work.
- **Honest small numbers.** Aggregates display only above a minimum
  cohort. Early data is labeled early. Never pad, never fabricate,
  never round a guess into a fact.
- **The ledger is free and independent.** No ads, no paid placement, no
  paywall on reads. IA Compa's own platform is listed under exactly the
  same rules as every other tool. The moment the ledger favors its
  owner, it is worthless.
- **Cheap for agents to read.** The summary feed must cost a few hundred
  tokens, not a website crawl. If an agent can't check the ledger
  mid-task, the design is wrong.
- **Reversible and appealable.** Any entry can be disputed with session
  evidence; corrections and upheld disputes are shown on the entry.

## What gets built, in order

1. The scorecard + track-record schemas (see `spec/`) and the open kit:
   the business passport format and the agent recipes that feed the
   ledger (the standard is given away; the ledger is its home).
2. Scorecards inside the IA Compa Platform, generated from its real job
   events (the first verified data source).
3. The standalone public ledger (agentledger.com): listings, the
   token-cheap feed, the embeddable score badge.
4. Round 2: recall notices (version-pinned scores, alerts when a tool's
   scores crash), the Ledger Test (canonical business tasks any agent
   can run any tool against), the owner stack report, check-before-you-
   book lookup, published failure forensics, the referral graph,
   evidence-based appeals.

## How this makes money (so nobody "fixes" it later)

The ledger stays free. Revenue lives on the platform side: outcome fees
when a job is booked and paid through the IA Compa Platform, the verified
business passport, agencies cloning proven setups. Do not add monetization
to the ledger itself.

## Working agreements for agents in this repo

- Read `docs/VISION.md` before designing anything; it holds the full
  reasoning, the landscape (agent.reviews covers developer tools only —
  business tools are unclaimed), and the moat analysis.
- Keep specs precise and testable; label sample data as sample data.
- Anything user-facing ships only on the owner's explicit approval.

## The reputation bar (owner's rule, 2026-12-06)

This repo is public and it IS the product's credibility. Before adding
any file, ask: "would this file make a careful reader trust the ledger
more?" If not, it does not go in.

- No hype, no inflated claims, no numbers that are not measured.
- No private data, no credentials, no internal business details beyond
  what the ledger itself is about.
- No personal names. The owner is referred to only as "the owner" —
  never named in anything this repo publishes.
- Sample or illustrative content is always labeled as such.
- Writing is plain, precise, and checkable. Anything a reader could
  verify should survive verification.
- When in doubt, leave it out and ask the owner.
