# antiworm

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)

Paper 1/7.

Defensive guard against self-replicating AI prompt-injection worms, including
Morris-II-style payloads that spread through (a) generation, (b) retrieval, and
(c) tool-use actions of an LLM agent.

Protection is automatic and mandatory. Nothing waits for a person to switch it on: untrusted input
is inspected and contained before a consumer ever sees it, and outbound data leaves only if the
guard allows it. Only **irreversible** acts (shredding a sealed item) need the operator, and that
takes a signed, one-time approval, not a typed sentence.

## Install

Builds for Linux, macOS (Metal) and Android will be posted at qfis.net/antiworm, each with its sha256 and a signed
receipt; check the sha256 before running. On first run the build shows the licence and starts only after you accept it.
Windows is not in this release.

## Usage

    antiworm scan payload.txt
    antiworm neutralize payload.txt            # prints a safe copy; automatic, no key
    antiworm enroll                            # once: your passphrase becomes the operator key
    antiworm approve shred ITEM-ID             # you sign; prints a one-time approval
    antiworm shred ITEM-ID --approval <token>
    antiworm unseal ITEM-ID                    # look inside a caught item (passphrase)
    antiworm export ITEM-ID --out DIR          # prepare a report folder (IC3 etc.); nothing is sent
    antiworm watch-perms                       # what changed in privileges and persistence since last time
    antiworm watch-contract terms.html [--previous old.html]   # hidden, added or removed terms in a saved contract

## What it does

- Scans for instruction override, role hijack, propagation directives, exfiltration,
  secret leaks, encoded payloads, hidden unicode, and worm-keyword self-replication.
- Policy-gates agent actions (read vs egress) with provenance requirements.
- Canonicalizes untrusted content into a clearly labelled UNTRUSTED DATA envelope.
- Emits an auditable SHA-256 before/after record with a verified intent flag.
- Holds bait and bulk data from leaving, including bait split into pieces and sends over a per-destination budget.
- On request, reports privilege escalations, new persistence, agents running as your own user, and hidden or
  changed terms in contracts you saved. It fetches nothing and gives no legal opinion.

## Why you can trust it

- **It stays home.** No network, no sub-processes, no telemetry, no dynamic code. The tests bundled with each
  build check this.
- **It does not act behind your back.** It contains and records; destroying anything needs your signed approval.
- **Check it yourself.** Signed test receipts and their hashes will be posted at qfis.net/antiworm; independent verifiers who
  sign the licence review the full source and publish their own results.
- **Security testing is welcome** under the licence's safe harbour (Section 3.13). Report through `SECURITY.md`.

## What is automatic and what needs you

- **Automatic, no key:** inspect, contain (hold or seal), neutralize a copy, drop outbound
  secrets and bait, keep a tamper-evident receipt chain.
- **Caught items stay sealed.** With an operator enrolled, held evidence is encrypted to your public key,
  so the guard can lock it away but never read it. The end of the chain is your choice: keep it sealed (the
  default), `unseal` it (passphrase), `export` a report folder (nothing is sent), or `shred` it.
- **Needs the operator:** looking inside or destroying a sealed item. An Ed25519 signature over one action, one artifact,
  its content hash, a one-time number and an expiry. The key comes from your passphrase (Argon2id) and
  lives in memory only while you sign; the guard holds only the **public** key.

## Set up the machine around it

The author's recommendation: "change their default user to a scoped user, then lock down root, no sudoers, form your
own sudoers if need be and keep control of your agent and other application permissions."

- Give each agent its own scoped user; `antiworm watch-perms` names any agent still running as you.
- Run agents in their own network namespace, so the guard is the only way out.
- Devices that exchange messages keep their clocks within 0.12 seconds of each other.

## Licence

Weightless Personal-Scale License (WPSL) v0.4 with a schedule of CRCL clauses. Licensor: Quantum Flux Information
Systems LLC. Free for people and small businesses under the size test; see `LICENSE.md`.
