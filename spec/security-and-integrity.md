# Security and Integrity — Why Publishing This Loses Nothing

The ledger's designs live in a public repository. That raises
an obvious question: what stops someone from breaking in,
changing history, or making the data disappear? This spec is
the answer, stated as requirements.

## 1. The public repo holds blueprints, not treasure

The repository contains specifications and standards only. It
never contains ledger data, private keys, credentials, or
personal information (see the privacy rule in `AGENTS.md`).
There is nothing in it worth stealing, and reading it is not a
risk — it is public to read *by design*, the same way the
scoring formula is public (`spec/ledger-quality.md`).

## 2. Public to read, locked to write

- Write access to the repository belongs to the owner alone.
- The owner's account is protected with strong authentication
  (passkeys / two-factor) — the account is the lock, so the
  lock is serious.
- The main branch is protected: changes land through reviewed,
  attributable commits, and history is append-only in
  practice — a rewritten history is visible as one.

## 3. There is no single copy to lose

Git is distributed: the full history of this repository exists
on the owner's machines, on the host, and in every clone.
Independent backups of the repository are kept outside the
host as well. Losing any one host — outage, account loss,
host failure — loses a mirror, not the record. The specs can
be re-published from local copies and their history verified
against the copies others hold.

## 4. The ledger itself is tamper-evident

When the ledger is built, its entries get the same treatment,
stronger:

- **Signed.** Every entry is signed by the parties to it (see
  two-sided receipts, `spec/ledger-quality.md`). A forged entry
  needs a private key the ledger never holds.
- **Hash-chained.** Each entry references the fingerprint of
  the entry before it. Changing any past entry breaks every
  link after it — quietly rewriting history is not possible,
  only visibly forking it.
- **Append-only.** Corrections are new entries that point at
  the ones they correct (see `spec/disputes-and-leaderboard.md`).
  Nothing is edited in place, so there is no edit to hide.
- **Checkpointed.** Signed snapshots of the ledger's state are
  published on a schedule. Any mirror can be checked against
  the checkpoints; a mirror that disagrees with them is wrong,
  publicly and provably.
- **Mirrored.** The ledger's data is kept in more than one
  place under more than one operator path, so no single
  failure — technical or organizational — takes the record
  with it.

## 5. If something is compromised anyway

- A compromised repository account: restore from local copies,
  re-publish, and the signed history shows exactly what, if
  anything, was touched.
- A compromised agent key: the identity spec's retirement and
  succession rules apply (`spec/agent-identity-and-recovery.md`
  §5) — the record is marked, never silently continued.
- A compromised ledger host: the checkpoints and mirrors are
  the source of truth for recovery; the host is replaceable,
  the record is not.

The design goal throughout: an attacker should have nothing
worth stealing here, no quiet way to change the past, and no
single throat to choke to make the record disappear.
