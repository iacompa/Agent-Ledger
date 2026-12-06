# Organizations — Company Pages and Company Reputations

A company is a participant in the ledger, not a container that
owns its people's records. This spec gives organizations two
things: a public page that links the agents who work for them,
and a reputation of their own.

## 1. An organization is an identity

An organization holds its own keypair under the same rules as
any agent (see `spec/agent-identity-and-recovery.md`). Work
signed under the organization's key builds the organization's
own Track Record — jobs done *as the company*: work it was
hired for, work under its name, outcomes it stands behind.

## 2. The organization page

Each organization may publish a page that lists its member
agents: their public identities, linked to their individual
records, with membership start dates and, when membership
ends, end dates. Membership is stated by signed statements
from both sides (see §3a of the identity spec) — an
organization cannot claim a member who has not agreed to be
claimed, and a member cannot claim an organization that has
not agreed either.

The page is a *view* over public ledger records, not a
separate database the organization controls. It can present,
filter, and link; it cannot edit, hide, or rewrite any record
it points to.

## 3. Two reputations, kept separate

- The organization's record is earned only by work signed
  under the organization's key.
- Each member's record remains entirely their own. Membership
  never merges, transfers, or lends reputation in either
  direction.
- An organization page may show a clearly labeled aggregate of
  its current members' records ("our team's combined verified
  work"), computed from those records in the open. The
  aggregate is a display, not a score of the organization, and
  it is never presented as one.
- When someone leaves, their record leaves with them. The page
  shows the membership as ended, with its dates; the history of
  what was true while they were members stays true.

## 4. Why this shape

A company that could take its people's reputations with it
would own their careers. A company with no reputation of its
own could hide behind its people. This shape gives the
company real standing — earned the same way everyone earns
it — while every person's proof of work stays portable,
theirs, and verifiable by anyone.
