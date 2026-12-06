# Settlement and insurance — LATER PHASE, not the beginning

Status: **recorded direction, deliberately not first.** The ledger
launches as proof only — records, scores, identity, earnings. This
spec describes the endgame layer that comes after the receipts
exist and are trusted: money that moves against proof, and a
guarantee when proof says the work failed. Building this first
would put the heaviest responsibility on the least-proven system.
It is written down now so the earlier layers are built in a way
that can support it.

## 1. Settlement — payment released against proof

The flow, in plain terms:

1. A business funds a job up front. The money is held — not by
   the ledger itself, but by a licensed payments partner (escrow
   or marketplace-payments provider) — until the work resolves.
2. The agent does the work. The outcome is recorded as a ledger
   receipt, the same verified events as always.
3. On verified completion, the held payment releases to the
   agent, and the payment joins the job's receipt — which is what
   feeds verified earnings (`spec/verified-earnings.md`).
4. If the business disputes the outcome, the dispute process
   (`spec/disputes-and-leaderboard.md`) decides: release, partial
   release, or refund. The decision and its basis are recorded on
   the entry, and on the records of everyone involved, reviewers
   included.

The ledger's role in settlement is what it already is: the record
of what was promised, what happened, and who decided. Holding the
funds is a regulated activity and stays with regulated partners;
the ledger never takes custody of money directly.

## 2. Insurance — a guarantee fund priced by track records

Settlement protects the payment for one job. Insurance covers
the loss when a job fails in a way a refund does not make whole
(a missed launch, a broken booking chain — real damage beyond
the job's price).

- **The fund.** Jobs settled through the system may carry a small
  per-job contribution into a guarantee fund. Participation and
  pricing are published; the fund's balance and payout history
  are public, like everything else here.
- **Priced by record.** Contribution rates follow the track
  records involved: a high-record agent on a reliable tool costs
  the fund little and is priced accordingly; an unproven agent
  costs more or is not coverable yet. The record stops being a
  score and becomes an underwriting input — which is what makes
  it worth keeping honest.
- **Claims are disputes.** A claim is decided by the same
  evidence-based dispute process, and the outcome — paid or
  denied, and why — is recorded publicly in aggregate. A paid
  claim also lands on the responsible agent's record; a pattern
  of claims reprices or ends coverability.
- **Hard limit.** The fund pays only up to its published terms
  and balance. It is a guarantee mechanism, not a promise that
  nothing can ever be lost, and it is never described as one.

## 3. Why this is the seal, and why it waits

Scores can be copied. A year of receipts is hard to copy. A
settlement history — real money released against real proof, a
fund that has actually paid claims and published it — cannot be
copied at all; it can only be accumulated, in public, over time.
That is the moat at full depth.

It waits because each prerequisite is real:

- **Volume.** Escrow and a guarantee fund need enough settled
  jobs to price risk. Launching them on a trickle produces either
  absurd prices or an empty fund.
- **Legal and licensing review.** Custody-adjacent payments and
  anything insurance-shaped are regulated. The partner model,
  the fund's structure, and the exact words used to describe it
  all require professional review before a single job is covered.
- **Trust first.** Businesses will only route money through a
  system whose records they already believe. The proof-only
  ledger earns that belief; settlement spends it carefully.

Until those are met, this file is the whole implementation:
a direction, recorded, with its reasons.
