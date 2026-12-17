# Security policy

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)

antiworm is a defensive library for IoT and standalone systems. It looks at what comes in and what goes out
of a program, contains what looks like a self-replicating prompt-injection worm, and keeps a tamper-evident
record. It is meant to make the system it protects safer, and nothing else.

## What it does not do
- It makes **no network connections**, runs **no other programs**, runs **no code it did not ship with**,
  and sends **no data anywhere** (no telemetry, no update checks). The tests bundled with each build check
  this: they fail on any network or process use, dynamic code execution, encoded blob or look-alike identifier.
- It never changes or deletes your data on its own. Contained items are sealed and kept. Destroying one
  needs your own signed approval.

## What to expect
- Dependencies: PyNaCl (libsodium), nothing else.
- Every claim has a test, and signed receipts of the test runs will be published at qfis.net/antiworm.
- Run it in a deployment where it is the only way out (own network namespace), and give every agent its own
  scoped user. See "Set up the machine around it" in `README.md`.

## Reporting a vulnerability
Please report privately before publishing, through this repository's Security tab ("Report a vulnerability"). Include what you
tried and a minimal reproduction; a failing test is the best report. We aim to acknowledge reports
promptly, fix confirmed issues, and credit reporters who want credit. Every report, by email or form, is kept
with its time and sha256, so each fix can be traced to the report that led to it.
