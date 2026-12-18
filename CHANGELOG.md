# Protocol change history

The [current specification](README.md) defines the rules. Earlier entries describe the edition named in each row.
The former decision labels remain retired. Historical chapter references use the numbering of their own edition.

## Retired rules

These numbers are not used again.

| Rule | Why |
|---|---|
| IDN-19 | The account ID is now random. It doesn't have to be worked out from the first record |
| IDN-30 | Apps no longer carry the whole history of an account |
| IDN-32 | Playing without recovery is covered by IDN-9 |
| APP-4 to 7, 22 and 23 | How a world loads and what is in it is up to its owner (VIS-10) |
| APP-1, 9 to 13 and 19 | How an app stores files, warns about size and shows things is up to its maker (VIS-10) |
| APP-16, 17 and 21 | Scripts in streamed worlds belong in the separate document for those (Q-12) |
| BRG-10 | How fast a world loads is up to its owner |
| Q-11 | Which licence an app's code has is up to its maker |
| MSG-15, 16, 21, 27, 28, 32 to 35 and 40 | Walking, bumping into things and seeing others belong to a game |

## Changes

| Date | Version | What |
|---|---|---|
| 16 December 2026 | 0.1 | First draft |
| 16 December 2026 | 0.2 | Accounts and recovery added: IDN-17 to IDN-27 and GOV-18. IDN-6 to IDN-9, Q-1 and Q-2 reworded |
| 16 December 2026 | 0.3 | Accounts that outlive Onewanko: IDN-28 to IDN-32, and who a player depends on. Q-16 and Q-17 added |
| 16 December 2026 | 0.3.1 | First review results, and what a fingerprint can do: IDN-5, 17, 21, 24, 25 and APP-20. The rest of the review follows in 0.4 |
| 16 December 2026 | 0.4 | Result of three rounds of review. New account design with one account service, hourly confirmations, an outside backup and transfer keys. Crossing in two steps. No code from streamed worlds. Two levels of protection. Status `later` added. New: IDN-33 to 37, BRG-25 to 30, WLD-18, LIB-28, APP-21 to 23, SEC-27 and 28, GOV-19, Q-18 |
| 16 December 2026 | 0.4.1 | Different IDs confirmed by the owner. SEC-29 and SEC-30 added, Q-2 reworded |
| 16 December 2026 | 0.4.2 | Ten corrections from the final check, mostly in how keys, recoveries, conflicts and arrivals are checked. New: IDN-38 to 42, BRG-31 and 32, Q-19. The first building step is now for guests only |
| 16 December 2026 | 0.4.3 | Review of 0.4.2. A crossing now ends when no answer comes. First passkey, pausing a recovery, three fixed ways to recover, removing a device while the backup is down, conflicts between operators, and limits on sharing a location. New: BRG-33 and 34, IDN-43 to 46, SEC-31, Q-20 |
| 16 December 2026 | 0.5 | The exact messages, times and tests for the first building step: file 10, MSG-1 to 19. Reasons `gone` and `invalid` added. Q-19 reworded. Tests for later steps added |
| 16 December 2026 | 0.5.1 | Review of 0.5 covered which connection owns a visit, body size and walls, when a bridge asks, message limits, reading the description, and 35 tests. New: MSG-20 to 30. The messages themselves are still version `0.5` |
| 16 December 2026 | 0.5.2 | Second review of the first step: what counts as an answer, when a place is freed after a late retry, exact counting of messages, all reasons in one table, and the same start for every test. Now 40 tests. The owner of a world sets how many players fit. New: MSG-31 to 42, WLD-19 and 20 |
| 16 December 2026 | 0.5.3 | Three corrections. Silence only means something after the arrival, the first connection is never told that it was replaced by itself, and delays in tests 8 and 36 that the world doesn't cut off |
| 16 December 2026 | 0.5.4 | MSG-12 covers every case, `moved` always comes in `ended`, and tests 8 and 14 say which messages get lost |
| 16 December 2026 | 0.5.5 | The protocol covers the network, not what happens inside a world. Free licences chosen. Nothing waits for a lawyer or an outside holder. New: VIS-10, IDN-47, SEC-32. Q-8, 11, 18 and 20 reworded. Still to do: take out what belongs to a game |
| 16 December 2026 | 0.6 | Game rules taken out. File 10 is now only about crossing: entering, loading the world's own page with a ticket, arriving, coming back and leaving. File 11 is new: the exact messages for accounts, with examples to test. Streamed worlds moved to `later`. New: MSG-43 to 52, ACC-1 to 24, Q-22. Retired rules are listed above |
| 16 December 2026 | 0.7 | All basic rules of the network are written. File 12 is new: publishing, reading and removing assets, LIB-29 to 41. File 13 is new: lists of worlds, LST-1 to 15. File 05 now says what a game does itself. Renewing an account visit has its own proof. Clearer: when the app gives up, what counts as one place, and the description with `age` and `permissions`. New: MSG-53 to 55, WLD-21 to 23 |
| 16 December 2026 | 0.8 | Only what every builder needs. File 06 now has the rules for every app, and no longer describes one app. Taken out everywhere: how far one app's code is, with the words `built`, `part` and `planned`. SEC-8, 25 and 26, GOV-9 and WLD-15 reworded to fit every app. No message has changed |
| 16 December 2026 | 0.8.1 | What a player sees when every world is gone: the connection-lost screen. The app no longer waits first, and no longer sends a player home by itself. New: APP-24 and 25, MSG-56 and 57, tests 18a to 18d. BRG-21, 22 and 33, SEC-5 and MSG-19 fit this now |
| 16 December 2026 | 0.8.2 | Three review corrections. The connection-lost screen also comes when the old world is gone and the new page is slow or frozen. A refusal never takes that screen away. The app tells the player when a safety list couldn't be checked. MSG-56 and 57 and LIB-40 reworded, tests 18e to 18g added |
| 16 December 2026 | 0.9 | Version one decisions recorded. Added the public handover and recovery rules, separated guest and account tests, defined account backup contents, clarified direct entry, safety-list replacement and local search. New rules GOV-20 through GOV-28, IDN-48, MSG-58 through MSG-61, ACC-25 through ACC-28, LIB-42 and LIB-43, LST-16 and LST-17. Crossing messages remain at 0.6 |
| 16 December 2026 | 1.0-rc.1 | Private specification candidate. Added signed governance and guest examples, clarified authority and operator discovery, isolated game pages, retry timing and account lifecycle. New rules GOV-29 through GOV-31, SEC-33 and SEC-34, MSG-62 through MSG-64 and ACC-29 through ACC-37. Tests 32e through 32g and 56 through 60 added. No change to the crossing version |
| 16 December 2026 | 1.0-rc.2 | Moved the remaining chapter 09 decisions into their subject chapters, consolidated release checks in the README and separated the change history. Existing rule numbers, message formats and examples are unchanged |
| 16 December 2026 | 1.0-rc.3 | Renumbered chapters 10 through 13 as 09 through 12 and updated headings, links and references. Rule identifiers, message formats and test cases are unchanged |
| 16 December 2026 | 1.0-rc.4 | Defined browser isolation, page messaging, cancellation and time limits. Added account key rotation and operator stops, delegated removal signatures, library discovery and list contact links. Updated compatibility checks, examples and test coverage. Earlier private safety snapshots need reissuing under LIB-44. |
| 16 December 2026 | 1.0-rc.5 | Bounded the first game greeting, defined pending entry cancellation, input controls and optional test coverage. Added per-source authority history, publication evidence, conflict decisions and two-source agreement with at least three pins. Clarified pilot custody and recovery of safety lists across signer changes. |
| 17 December 2026 | 1.0-rc.5 | Corrected one renewal example. Its new operator starts while the old one still has time left. IDN-35, IDN-36 and IDN-41 make that a conflict, so a world refuses it at check 2. No rule or message changed |
