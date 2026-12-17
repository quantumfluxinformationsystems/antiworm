# Containing Self-Replicating Prompt Injection on Small and Standalone Systems: Why a Local, Verifiable Guard Is Needed

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)  **Status:** release 1, 2026-12-15  **Suggested arXiv categories:** cs.CR (primary), cs.AI

> This paper states the problem, the purpose of the software and the claims it makes, and gives measured
> evidence plus a runnable reproduction, so a skeptical reader does not have to trust the authors. It
> deliberately does not describe the internal design. The compiled builds and their tests are public; the full
> source goes to independent verifiers who sign the licence. The tests are the argument.

## Abstract

Language-model agents are moving from servers onto small devices and standalone systems: home hubs, sensors,
appliances, local assistants. These agents read untrusted text (messages, web pages, documents, sensor
labels) and act on it. A prompt-injection payload that makes an agent copy itself into its outputs, its
stored context or its tool calls can spread from one agent to the next without any user action, as research
has demonstrated. Existing mitigations mostly live in the cloud, depend on the model vendor, or require
continuous connectivity, which small and offline systems lack. We argue for a *local, offline, verifiable*
guard, state nine testable claims it should satisfy, and report the evidence: [COUNT] automated tests that run
offline, including adversarial suites; a measured false-positive rate of 0.4% on
ordinary technical prose (1 of 228 passages); and zero misses on 2,400 randomly generated secrets, including the
600 that a one-line pattern filter misses entirely. We also report the errors the tests found in our own work and the
limits we know of.

## 1. Introduction

A model that follows instructions found in the data it reads can be steered by whoever wrote the data. For
a chat window the damage is bounded by the person watching it. For an agent that reads mail, stores notes,
calls tools and talks to other agents, the damage compounds: an injected instruction can tell the agent to
reproduce the instruction, and the copy travels wherever the agent's output goes (generation), wherever its
stored context is later retrieved (retrieval), and wherever it can act (tool use). Prior work has shown
indirect injection against deployed applications, injection that propagates between cooperating agents, and
worm-like payloads that spread across assistants [1-4].

The people most exposed are not the ones with security teams. A household with a smart-home assistant, a
clinic with a local transcription box, a small workshop with an agent on one computer: these run without a
vendor watching traffic, often without a reliable connection, and are expected to keep working.

## 2. Threat model (summary)

An attacker who can place text in any channel the system reads, who cannot change the system's code or key
material, and who wants (a) the system to obey the attacker's instructions, (b) the payload carried onward,
or (c) secrets or data leaked. Out of scope: an attacker with administrator rights on the machine. An agent that runs as the same user who owns the
guarded data can change anything that user can change, the guard's own records included; this is a setup fault, and
the guard reports such agents so each can be given its own scoped user (Section 9). Two
surfaces are considered: content arriving inside legitimate channels, and direct probing of the system.

## 3. Why existing approaches are insufficient here

- **Cloud-side filtering** is unavailable offline, adds latency, and sends the user's data to a third party,
  often the very thing a privacy-minded user is trying to avoid.
- **Model-side defenses** (instruction hierarchies, tuned refusals) are probabilistic and have repeatedly been
  bypassed; they are one layer, not a boundary.
- **Vendor dependence.** A guard that stops working when a service changes terms or disappears is not a
  safety property.
- **Opacity.** A security component that cannot be inspected is asked to be trusted, the opposite of what a
  cautious user needs.
- **Pattern-only filters** are easy to run anywhere, but we show below (Section 6) that they miss common key
  formats entirely.

## 4. Purpose and design goals

The software's single purpose is to make the system it protects safer; it has no other function. Its goals,
stated as properties rather than mechanisms: (1) local and offline; (2) quiet: no connections, no sub-
processes, no dynamic code, no telemetry; (3) mandatory, not advisory: suspect input is contained before a
consumer receives it and outbound data leaves only if allowed; (4) non-destructive by default: what it catches
is kept, sealed, for review, and irreversible actions need operator authorization the software cannot produce
itself; (5) accountable: a tamper-evident record; (6) bounded: it degrades gracefully under flood; (7) honest:
what it cannot do on its own ships with the code, together with the setup that covers it; (8) on the user's side:
when asked, it reports changes to privileges and persistence on the machine, and hidden or changed terms in contracts
the user has saved; it fetches nothing and gives no legal opinion. Its approvals use the PyNaCl library; its other
protections are built on Python's standard-library cryptographic primitives (hmac, hashlib, secrets), in constructions
designed and red-teamed for this purpose.

## 5. Claims and the evidence for each

| # | Claim | Evidence in the repository |
|---|---|---|
| C1 | No network, process-spawning, dynamic-execution, encoded-blob or look-alike-identifier code; plain readable source only. | 7 package-wide trust tests (they read every module). |
| C2 | Input judged suspicious is never handed to a consumer raw; the original is retained, sealed. | 13 tests of the mandatory ingress and egress paths. |
| C3 | Secrets and planted bait cannot leave through the guarded path, in common encodings. | 21 secret-versus-formatting tests plus 24 red-team egress tests, including bait split into pieces (across separators, distance or hosts) and bulk sends over a per-destination budget. |
| C4 | Irreversible actions fail without operator authorization; forged, replayed, expired, mismatched, tampered or raced authorizations fail. | 44 tests (38 adversarial). |
| C5 | The activity record detects edits, truncation and wholesale deletion. | 17 tamper and chain tests. |
| C6 | False positives on ordinary technical prose stay below 2%. | 2 corpus tests using text bundled with every Python install. |
| C7 | Resource use stays bounded under floods, probing and corrupted input. | 77 tests (bounded-use, probing, noise and flood). |
| C8 | Every known gap is sealed in code or covered by a stated setup. | Attacks that once got through are now tests that assert they fail; Section 9 gives the setup for the rest. |
| C9 | It reports privilege escalations, new persistence, agents running as the user, and hidden, added or removed terms in saved contracts; read-only. | 12 tests (permission and contract watch). |

## 6. Evaluation

**Setup.** Python 3.12.3, one library dependency (PyNaCl), a desktop-class machine (8 cores). The whole suite
([COUNT] tests) runs offline. Every number below is produced by the test suite; none
needs a private data set.

**6.1 Detection of secrets versus a simple baseline.** We generated random secrets and ran them through the
guard and through a one-line pattern filter (any run of 40 or more base64 characters).

| Secret format | Samples | Guard missed | Pattern-only baseline missed |
|---|---|---|---|
| random hex key, 32 chars | 400 | 0 | 400 |
| random hex key, 40 / 48 / 64 chars | 400 each | 0 | 0 |
| random base64, 24 bytes | 200 | 0 | 200 |
| random base64, 32 / 48 / 64 bytes | 200 each | 0 | 0 |

The baseline misses every key shorter than its fixed length; common 128-bit hex keys and 24-byte base64
keys fall below it. The guard also catches known token shapes, planted bait in several encodings, and
secrets wrapped in an extra layer of encoding (tests in the repository).

**6.2 False positives on clean text.** On 228 passages of ordinary technical English (the documentation
bundled with Python), the guard flagged 1 (0.4%); the baseline flagged 0. The guard pays a small false-
positive cost for catching shorter keys. Commit hashes and checksums look like keys and are flagged by
design (a safe-side default).

**6.3 Adversarial and noise testing.** Our own review used: every single-bit corruption of a valid
credential (128 of 128 refused), thousands of multi-bit corruptions, every single-bit corruption of a test
payload, corrupted addresses, clock error across a range of offsets (accepted exactly inside the tolerated
window of 0.12 seconds, never outside, so a captured message replayed later is refused), and a 150-interval mixed run of honest and hostile traffic (450 honest messages
all accepted; 6,000 hostile or corrupted messages, none accepted). Authorization attacks included forged,
tampered, cross-artifact, cross-content, expired, replayed, raced and malformed credentials.

**6.4 Bounded use.** Under floods from thousands of distinct sources, the number of concurrently held
traps and the amount written to disk stayed within configured caps.

**6.5 What the testing found in our own work.** (1) An authorization check that compared wording rather
than identity; replaced. (2) An evidence check that accepted any file with the right name; now content-
bound. (3) A first version of our secret detector that flagged roughly one passage in seven of technical
prose, because its decoding step made ordinary words look like keys; fixed, then re-measured, which also
caught that our first fix had briefly let 32-character hex keys through (63% missed) before we corrected
it. (4) A test that silently depended on a private corpus, so no one else could have reproduced it; it now
uses public text. (5) A later adversarial pass found that bait split into pieces (separated by whitespace, spread far
apart, or sent to different hosts), unbounded bulk sending, and a captured message replayed inside the clock tolerance
could each get past the guard; each is now refused, and the tests that recorded these attacks now assert that they
fail. We list these because a guard should be judged partly by how it handles being wrong.

## 7. Reproduce it

Verification runs through sources independent of the author:

- Signed test receipts and their hashes are published at qfis.net/antiworm.
- As each compiled build is released, its tests can be run by anyone.
- Independent verifiers who sign the licence receive the full source and publish their own results.

| What is checked | Who can check it | How | Where |
|---|---|---|---|
| The test run: count, result, time, and the hash of the tree tested | anyone | a signed receipt with its hash | qfis.net/antiworm |
| Each compiled build | anyone | run the tests bundled with the build | the build |
| The full source | independent verifiers who sign the licence | review and test; publish their results, not the source | their own pages, linked from qfis.net/antiworm |
| Nothing private ships | anyone, for the published files | a leak check of every published file, with its receipt | the public dossier |
| When each part was built and tested | anyone | a dated timeline | the public dossier |

The public dossier at qfis.net/antiworm holds the dated timeline and every receipt with its sha256.

## 8. Threats to validity

The tests were written by the authors, so they reflect the authors' imagination. The false-positive corpus is Python documentation, not IoT logs or
configuration, so the 0.4% should be read as an indication; deployments should measure on their own text. The
secrets are synthetic. We have not yet evaluated on constrained hardware or on a second CPU architecture.
Detection is heuristic and was tuned while looking at these corpora.

## 9. Limitations and non-goals

- A patient attacker who carries no recognizable secret to a permitted destination is bounded by policy
  and by a per-destination volume budget (512 KiB an hour by default), not by content inspection.
- The library cannot stop code that bypasses it, such as a program that opens its own connection; guarantees
  about "the only way out" are properties of the deployment.
- An attacker with administrator rights on the device is out of scope, and so is an agent that shares the user's
  account. The author's recommendation for both: "change their default user to a scoped user, then lock down root, no
  sudoers, form your own sudoers if need be and keep control of your agent and other application permissions." The
  permission watch reports when that setup drifts.
- Devices that exchange messages must keep their clocks within 0.12 seconds of each other.
- It is not an anti-virus engine and does not scan files for malware signatures.
- It reduces risk; it does not eliminate it.

## 10. Availability and licensing

This paper and the software are released under the Weightless Personal-Scale License (WPSL) v0.4 with a schedule of CRCL clauses. Licensor: Quantum Flux Information Systems LLC.
Builds: Linux, macOS (Metal) and Android; Windows is not in this release.

## 11. Objections answered in advance

We read this paper as a large platform company would, and answer each objection it could raise. Each answer points to
evidence a reader can check.

- *"The authors wrote their own tests; the tests prove nothing."* The tests are the starting point, not the proof:
  signed receipts are published, every compiled build carries its tests, and independent verifiers who sign the
  licence review the full source and publish their own results (Section 7). The limits of self-testing are stated in
  Section 8.
- *"A guard whose design is not published cannot be trusted."* Its security does not rest on the secrecy of its design
  [6]: approvals use the PyNaCl library, the other protections use Python's standard-library cryptographic
  primitives, and the source is open to verifiers who sign (Sections 4 and 7).
- *"Model-side defences already handle prompt injection."* They are probabilistic and have repeatedly been bypassed
  [1-4]; they are one layer, not a boundary, and they need the vendor (Section 3).
- *"A 0.4% false-positive rate on Python documentation says nothing about real deployments."* Agreed as stated in
  Section 8; the claim is the 2% ceiling (C6), and deployments should measure on their own text.
- *"An agent running as the user can switch the guard off."* Such an agent can change anything the user can; the
  guard reports it, and the setup in Section 9 gives each agent its own scoped user (C9): the principle of least
  privilege [7].
- *"An attacker can leak slowly, under every threshold."* Content that carries no recognisable secret is bounded by
  policy and by a per-destination volume budget, as Section 9 states; bait split into pieces is refused (Section 6.5).
- *"Small devices do not need this."* They are where agents run without a security team, a vendor watching traffic or
  a reliable connection (Section 1), and where worm-like payloads have been shown to spread [2, 3].

## 12. Conclusion

Small and standalone systems are acquiring agents faster than they are acquiring defenses. The defense has
to run where the agent runs, cannot depend on a vendor, and must be checkable by the people who rely on it.
We made each claim falsifiable, measured it where we could, and listed where we could not.

## References  *(provenance: identifiers for [1]-[5] confirmed 2026-12-15 by three independent passes against arXiv,
ACM DL and OWASP; [6] confirmed by three further passes against two reproductions of the journal (petitcolas.net, arcsi.fr); [7] by
two passes against NIST. Objections and refutations: Section 11.)*

[1] K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, M. Fritz. "Not what you've signed up for:
Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection." AISec 2023. arXiv:2302.12173; doi:10.1145/3605764.3623985.
[2] S. Cohen, R. Bitton, B. Nassi. "Here Comes The AI Worm: Unleashing Zero-click Worms that Target
GenAI-Powered Applications." 2024. arXiv:2403.02817.
[3] D. Lee, M. Tiwari. "Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems." 2024. arXiv:2410.07283.
[4] F. Perez, I. Ribeiro. "Ignore Previous Prompt: Attack Techniques For Language Models." ML Safety Workshop, NeurIPS 2022. arXiv:2211.09527.
[5] OWASP. "OWASP Top 10 for Large Language Model Applications." genai.owasp.org/llm-top-10/.
[6] A. Kerckhoffs. "La cryptographie militaire." Journal des sciences militaires, vol. IX, pp. 5-38 (January 1883) and pp. 161-191 (February 1883) (security should not depend on secrecy of the design).
[7] NIST. "Security and Privacy Controls for Information Systems and Organizations." SP 800-53 Rev. 5, September 2020,
control AC-6, Least Privilege.
