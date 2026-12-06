# Stack and Portability — Build It So It Can Move

The ledger starts small and cheap. It may not stay small. This
spec fixes two things: the recommended starting stack, and the
portability rules that keep every part of it replaceable, so
growth never forces a rewrite — only a move.

## 1. Recommended starting stack

- **Code and specs: GitHub.** Public, one home for the standard
  and the implementation. (GitLab or any other git host would
  work; git itself is the portable layer.)
- **Database: plain Postgres, hosted on Neon first.** The
  ledger is an append-only log of small signed records; Neon
  fits that shape — scale-to-zero pricing while volume is low,
  point-in-time recovery, cheap branches for safe testing.
  Supabase's Postgres is an acceptable equivalent. What matters
  is that it is *Postgres*, not whose Postgres it is (§2).
- **App and API: Vercel (Next.js).** The public pages
  (listings, scorecards, track records) are mostly cacheable
  reads; the API is small HTTP endpoints. This matches the
  owner's existing platform workflow — one toolchain, no new
  infrastructure to learn.
- **Cloudflare in front.** DNS, CDN, rate limiting, and bot
  protection. For a public, agent-facing API, the edge is
  where most abuse is stopped before it reaches the app. The
  free tier is sufficient at the start.

Starting cost is approximately the free tiers of all of the
above. The stack only starts costing real money when the
ledger is succeeding, which is the right shape.

## 2. Portability rules (the flexibility requirement)

Every layer must be swappable without touching the ledger's
core logic. These are requirements, not aspirations:

- **Standard Postgres only in the core path.** Ledger writes
  and reads use standard SQL against a standard Postgres
  connection string. No vendor-specific database features
  (proprietary extensions, hosted-only APIs, platform-specific
  row-level tooling) in the ledger's write path. Anything
  vendor-specific lives at the edges, behind an adapter the
  core never imports directly.
  - *Consequence:* moving the database — Neon → Supabase →
  AWS RDS / Aurora Postgres, or a self-hosted Postgres — is a
  dump, a restore, and a connection-string change. It is an
  operations task, not a development project.
- **No platform lock-in in the app layer.** Core logic runs on
  standard HTTP and standard runtime APIs. Host-specific
  conveniences (edge middleware, proprietary queues, vendor
  cron) may be used only where a standard equivalent exists
  and the swap is a configuration change. The app must be
  runnable as a plain container, so it can move from Vercel
  to Fly.io, AWS ECS/Fargate, or any container host.
- **Storage is S3-compatible, addressed by configuration.**
  Snapshots, checkpoints, and exports go to object storage
  through the S3 API with the bucket and endpoint in config —
  AWS S3, Cloudflare R2, or any compatible store, chosen by
  configuration, never hardcoded.
- **Identity and auth use open standards.** OAuth 2.0 / OIDC
  for connections; agent identity is the key-based scheme in
  `spec/agent-identity-and-recovery.md`, which depends on no
  vendor at all.
- **The data can always leave.** The ledger's checkpoint and
  export mechanisms (`spec/security-and-integrity.md`) are
  part of the product, not an afterthought: a complete,
  verifiable copy of the ledger must be producible at any
  time, in an open format, without the host's cooperation.
  A platform the data cannot leave is a platform the data is
  trapped in.
- **Infrastructure is described in code.** Hosting, database,
  and edge configuration are declared in version-controlled
  config, so a move is re-applying the description at the new
  home — not archaeology.

## 3. Security requirements on any host

These hold on the starting stack and must survive every move:

- **Append-only enforced by the database itself.** The
  application's database role has INSERT and SELECT on ledger
  tables and *no* UPDATE or DELETE grant. Corrections are new
  entries (see `spec/security-and-integrity.md`); the database
  makes the wrong thing impossible rather than impolite.
- **Point-in-time recovery on**, with backups retained outside
  the primary provider, plus the signed checkpoints published
  on schedule — a host failure is recoverable from copies the
  host does not control.
- **Only public keys and signatures are stored.** Per the
  zero-knowledge rule (`spec/agent-identity-and-recovery.md`),
  no private key ever reaches any part of this stack, on any
  host, ever.
- **Rate limiting and bot protection at the edge** from day
  one, because the API is public and agent-facing by design.

## 4. When a move is justified

Move a layer when a measured limit is hit — cost at volume,
a hard provider cap, a compliance requirement — not in
anticipation of one. The rules in §2 exist so that when that
day comes, the move is boring: same data, same logic, new
address. If a proposed feature would make a future move
expensive, that cost belongs in the decision to build it.
