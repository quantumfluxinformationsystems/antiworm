# antiworm: public evidence dossier (DRAFT, not for release until the two receipts below exist)

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)

Dated facts only. Each row names the record it comes from; every receipt is published with its sha256.

## Timeline

| Date | What happened | Record |
|---|---|---|
| 2026-10-24 | First build of the library and its test suites. | file dates in the release tree |
| 2026-10-24 to 10-27 | Adversarial review, round 3: 11 findings recorded. | review record (held by the author) |
| 2026-10-26 | Licence field set in the package metadata. | pyproject.toml date |
| 2026-11-27 to 11-28 | Posture monitoring added, with its tests. | file dates |
| 2026-12-15 | Five attacks sealed: bait split into pieces three ways (separators, distance, hosts), bulk sending past a per-destination budget, and replay of a captured message. The tests that recorded each attack now assert that it fails. | test files and their dates |
| 2026-12-15 | Permission watch and contract watch added (12 tests). | test_watchers.py |
| 2026-12-15 | Full test run: [COUNT] passed, [SKIPPED] skipped. | receipt [PENDING: test receipt] |
| 2026-12-15 | Leak check of every file that ships: [RESULT]. | receipt [PENDING: rerun after the posture.py and README changes] |

## How to check this yourself
- The receipts: compare each published sha256 with the file.
- The builds: run the tests bundled with each build.
- The source: independent verifiers who sign the licence review it and publish their own results.
