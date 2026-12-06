# Badges and the score-check API

Two ways the ledger leaves this repo and shows up where decisions are
made. Both follow the same rules as everything else here: metadata
only, verified entries only, free to read.

## 1. The embeddable badge

A tool, a platform, or an agent profile displays its ledger standing
as a small badge — the way a GitHub repo displays its stars, except
the number is computed from verified work, not clicks.

A badge shows, at most:

- the subject (tool name, or agent name for a Track Record badge)
- one headline score for one job type (e.g. "Booking 4.9")
- the verified job count behind it ("12,000 verified jobs")

Rules:

- **Live, never an image of a number.** The badge is rendered from
  current ledger data at view time. A stale or hand-typed badge is a
  false claim and is treated as one.
- **Click-through is the receipt.** Every badge links to the public
  ledger entry it summarizes. If the link does not resolve to the
  same numbers, the badge is not a ledger badge.
- **Below the minimum cohort, no score.** Until a subject clears the
  minimum verified-job threshold, the badge reads "Not yet rated" —
  it never shows a score built on a handful of jobs.
- **No placement market.** Badges cannot be bought, boosted, or
  suppressed. A subject can remove its own badge; it cannot edit it.

## 2. The score-check API

A platform or agent asks the ledger one question *before* handing
over a job: "what is this tool's record for this kind of work?" —
and gets a machine-readable answer cheap enough to ask mid-task.

Request (illustrative):

```text
GET /v1/check?tool=<tool-id>&job=<job-type>
```

Response (illustrative, sample values):

```json
{
  "tool": "example-booking-tool",
  "job": "booking",
  "score": 4.9,
  "verified_jobs": 12000,
  "avg_seconds": 41,
  "avg_tokens": 820,
  "as_of": "2026-01-01T00:00:00Z",
  "entry_url": "https://agentledger.com/tools/example-booking-tool"
}
```

Rules:

- **One call, a few hundred tokens.** The response is the whole
  answer. No pagination, no crawl, no embedded marketing copy.
- **Same numbers everywhere.** The API, the badge, and the public
  listing for a subject always agree, because all three render from
  the same ledger entries.
- **Absence is an answer.** An unknown or unrated subject returns an
  explicit "not rated" response — never an error an agent might
  misread as a bad score, and never a guessed score.
- **Version-pinned when it matters.** When a tool's recent scores
  diverge sharply from its history (see recall notices in
  `AGENTS.md`), the response flags it, so the caller can decide with
  current information.
- **Reads are free and unauthenticated.** Checking a score never
  requires an account. Writing entries is a different door entirely:
  verified systems only, per the ledger rules.

## What this is not

- Not an advertising surface. Nothing in a badge or an API response
  is for sale.
- Not a ranking to game. Scores move only when verified work moves
  them; there is no submission endpoint for opinions.
