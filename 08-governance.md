# 08 Governance

## Who decides what

| Question | Who decides |
|---|---|
| What happens inside a world | Its owner |
| Which worlds a list shows | Whoever runs the list |
| Which assets a library approves | Whoever runs the library |
| What a player sees and allows | The player |
| Who helps a player back into their account | The player, by choosing a recovery service |
| Who runs the account service | Any two of the three holders of its transfer keys (IDN-37) |
| Which changes become official protocol releases | The signing rules below |
| Which release a world or app adopts | Its own operator |

No one on this list can decide for the others. Someone who disagrees with a list or library can use another, or start one.

## Changing the protocol

- **GOV-1 MUST** Every change is written down in public before it is final, with the reason and what it breaks.
- **GOV-2 MUST** A released version has decimal major and minor components. A minor update preserves earlier
  behaviour. A major update may change it. Draft labels are separate. Crossings match exact advertised versions
  under MSG-20. A newer release that still supports an older wire version must advertise it explicitly.
- **GOV-3 SHOULD** Apps support the previous main version for at least 12 months after a new one. A version with a serious
  security problem can be dropped sooner.
- **GOV-4 MUST** Ignore unknown optional fields where the format permits extensions. Never use them to change
  a required check. Field names without a slash belong to the protocol. Private additions use a lower-case
  DNS domain controlled by the author, a slash and a nonempty local name, for example `example.com/mood`.
  Preserve any signed bytes. Closed formats remain closed. Decline an unsupported version and explain why.
- **GOV-5 SHOULD** A rule becomes final only when two separate programs follow it and work together.
- **GOV-6 MUST** There is a public set of tests, so that anyone can check whether their app or world follows the rules.

## Who can approve a release

Anyone can propose a rule, discuss it, implement it independently or maintain a different edition. Votes are separate
signatures on one proposal. Each seat has one vote. Tokens and currency carry no voting weight. No blockchain is required.

- **GOV-7 MUST** During private drafting the founder can approve changes alone with one dedicated offline key. A local
  Git label records a draft. It grants no signing rights. Before the first official public release, complete the
  handover below. Until then the project must describe itself as founder-led.
- **GOV-8 MUST** The first council has five independent people. The founder occupies one seat. Two people run different
  worlds, one develops an independent app and one represents players. The founder invites public nominations, publishes
  the proposed members, roles, affiliations and key fingerprints, and allows objections for 30 days. Each person must
  accept, control their own key and disclose conflicts. One person or organisation can control at most one seat.
  Publish a replacement slate and restart the notice if a nominee changes. Use the same process for successors. A
  departing founder's seat becomes a second player seat. The founder has one vote after handover, with no veto,
  master key or unilateral right to return.
- **GOV-9 MUST** These rules, their examples and their tests have a free licence, `CC-BY-4.0`. Anyone can copy and continue
  them, even if the founder stops or disagrees.
- **GOV-10 SHOULD** The name and logo are handled separately from the rules. People can copy the rules, but can't pretend to
  be the original.

### What a vote can do

| Action | Required approvals on the same text | Minimum public notice |
|---|---|---|
| First handover | Founder plus all five incoming members and all three recovery holders | 30 days |
| Ordinary protocol release | 3 of 5 council seats | 7 days |
| Change seats, keys, thresholds, voting rules or any governance power | 4 of 5 current seats plus acceptance by every new holder | 30 days |
| Freeze new approvals after suspected compromise | 2 of 3 independent recovery holders | Immediate |
| Propose recovery after losing a quorum | 2 of 3 recovery holders and all incoming council members | 30 days and explicit adoption |

- **GOV-20 MUST** A council can endorse a particular edition of these rules. It cannot install an update, edit a world,
  change a player's account or tell a library what to approve. Operators pick the releases they run and may remain on
  a compatible earlier release. A peer that can't connect explains the version mismatch (GOV-4). A world owner can
  share control of their own game on their own terms. Such access carries no protocol votes.
- **GOV-21 MUST** Give each seat a separate offline signing key. Generate fresh keys at handover, including for the
  founder's seat. The old founder key retires on handover. Keep signing keys separate from player logins, email recovery,
  account transfer keys, library keys and each other. Each holder keeps their own protected offline backup separately
  from the signing device. A copy never gives another vote. Neither proxies nor absences change the number required.
- **GOV-22 MUST** Before handover choose three independent recovery holders by the same nomination process. They must be
  outside the council and independent of one another. Their keys can only freeze approvals and recommend a replacement
  council. Changes to the recovery roster or its protections also need two current recovery signatures. No ordinary release can change
  governance directly or indirectly. Reject a proposal that uses a lower threshold by mislabelling the change.
  A change to the rules for voting must pass under the current rules before the new ones apply.

### Public record

- **GOV-23 MUST** Publish proposals and votes in a public record that independent operators can copy. Include a reason,
  affected versions, compatibility impact, the exact changes and how to object. Alert every holder on a separate
  previously agreed channel when a vote under their key appears. Anyone can report an unexpected vote (SEC-25).
  A signature proves key use. A copied key can go undetected. Never put private keys, personal contact details or
  account identifiers in the record. Use public signing identities.
- **GOV-24 MUST** Use the text and signatures in [ACC-1](10-account-messages.md). A proposal is a UTF-8 JSON object
  with distinct field names. All signers sign the same three lines below. Each published vote contains `key` and
  `signature`. Verify against the currently trusted roster. Count a distinct eligible key once per decision, including
  when votes appear on several mirrors. Incoming signatures demonstrate acceptance only.

```text
onewanko.governance.v1
<fingerprint of the exact proposal bytes>
<signer's public key>
```

| Required proposal field | Meaning |
|---|---|
| `action` | `handover`, `release`, `governance`, `freeze` or `recovery` |
| `number`, `previous` | Next positive integer and fingerprint of the last accepted proposal. The handover uses 1 and `first` |
| `issued`, `effective` | UTC seconds. The change cannot take effect before both approval and the notice period |
| `version`, `files` | Edition label and an object mapping each relative public file name to the fingerprint of its exact bytes, including the rules, tests and examples |
| `reason`, `impact`, `objections` | Public text explaining the proposal, effects and feedback route |
| `council`, `recovery` | Resulting rosters. Each entry has a stable public seat label `seat`, a `role` and a public `key`. Include unchanged seats too |

- **GOV-29 MUST** Exchange a record as one UTF-8 JSON object with `id` (proposal fingerprint), `text` (exact proposal
  string) and `votes` (at most 32 key and signature objects). Parse the outer string once. Hash its UTF-8 contents,
  including whitespace. Check that the result equals `id`. Never reserialize the proposal to verify a signature.
  Reject duplicate fields at every level, ambiguous values, invalid Unicode, extra proposal fields, unrecognized
  actions or a record above 1 MiB. A recovery alone adds the required field `freeze`. No proposal can execute code.
  Use positive sequential numbers and nonnegative integer seconds up to 9,007,199,254,740,991. One notice day
  means 86,400 seconds. A freeze uses its parent's number plus one without consuming that number in the main chain.
  Evaluate each action against the rules of the trusted parent. Ignore ineligible votes.
- **GOV-30 MUST** Roster entries contain exactly the three fields above, with unique public keys and stable distinct
  ASCII seat labels of 1-32 letters, digits or hyphens. Council roles are `founder`, `world`, `world`, `app`, `player`
  at handover. Recovery holders have role `guardian`. Keep the roles on replacement except for the departed founder
  seat in GOV-8. During recovery a returning founder must use a new key like every other holder. Verify independence and role eligibility publicly before accepting a roster. Keys alone cannot
  establish that people are independent. Publish the nomination record separately without private contact details.
  The founder's original key must be distinct from all incoming keys. Publish the handover record before a release.
- **GOV-31 MUST** The file map contains at least one entry. Names are case-sensitive forward-slash relative names,
  using ASCII letters, digits, dots, underscores and hyphens within each component. Reject empty components, dot
  segments and case-insensitive collisions. Use names as labels only. Include only public protocol material. Keep
  the signature record outside the material it authenticates. Verify every listed fingerprint before adoption.
  A handover identifies the starting text. A release may change ordinary rules. Governance edits need a governance
  vote even if packaged with ordinary edits. A freeze or recovery cannot edit the rules.
- **GOV-25 MUST** Obtain the initial founder fingerprint and handover record through independent trusted channels.
  Verify both outgoing approval and incoming acceptance before changing trust. Check the complete file set,
  signatures, roles, sequence and previous fingerprint. Reject a gap, stale record, duplicate seat or key, or a
  roster change attached to a release. The notice starts when the complete proposal is public. A reviewer without
  reliable evidence of publication counts from first seeing it. Changing any byte restarts notice and voting.
  Publish votes before activation. Each operator keeps its last accepted record outside the download cache.
  Handover establishes the first roster. The first official edition then needs its own release vote. Later changes
  to a seat need approval from the current council, never the founder acting alone. A public nomination cannot create
  signing authority. An operator can decline a change even after the required votes.
  No signer approves incompatible ordinary successors. If valid successors conflict, stop adopting changes, retain
  evidence of both and return to the last common trusted record for review. During a freeze, only the recovery
  procedure in GOV-27 can supersede the frozen branches. Two competing recoveries require GOV-28. Treat a replay
  of the same accepted freeze as old. Signatures alone cannot guarantee one history.

### When something goes wrong

- **GOV-26 MUST** Report a missing device or an unrecognized vote immediately. Verify the report with the holder over
  an independent channel. A suspected key is excluded from any repair vote without lowering the threshold. Four
  unaffected council members can replace one key through a governance proposal. Retired keys have no future vote.
  A report alone cannot appoint anyone. Local operators can pause adoption immediately.
- **GOV-27 MUST** If voting is blocked or enough keys may be compromised to approve a release, two recovery holders
  can sign a freeze against the last trusted record. A freeze is a separate alert, with the same files, version and
  rosters as its parent. It takes effect immediately even if a release is pending. It grants no new authority.
  Stop adopting descendants of that record and inspect any already installed changes. A recovery proposal names
  the same trusted parent and the freeze fingerprint in `freeze`, retains the parent's files and recovery holders,
  and replaces only the council. Treat the freeze as an alert outside the release sequence. The recovery proposal
  takes the next number after the parent. The freeze ends locally only when the operator independently checks the
  replacement fingerprints and explicitly accepts the recovery. The new council must vote separately on any release.
- **GOV-28 MUST** If the recovery group also loses trust or its quorum, no signature-only reset exists. Remain on the
  last independently verified rules or suspend connections. A replacement requires a new trust decision by each
  operator through independent channels. No automatic update, founder override or player account can bypass this.
  A compromised majority could publish a false release before detection. A freeze cannot undo actions already taken.

Use the [Update Framework's guidance on key changes](https://theupdateframework.github.io/specification/latest/#update-root)
as background. The thresholds and notice periods above are specific to this protocol.

### Checks before a public release

[Governance examples](examples/governance.json) contain public test keys only. Never use them for real trust.
The wrapper supplies the initial key in `founder`, sample file contents in `files` and named records in `records`.
Use `sample.md` as the content of the proposal's `example.md` through rotation. The update uses `next.md` and the
competing update uses `alternative.md`. Freeze and recovery refer back to the rotation. Assume publication at
`issued` for this fixture and evaluate at `effective`. Repeat one second earlier to check the notice boundary.

1. Verify `handover`, `release` and `rotation` in sequence. Each is eligible after the right notice. Omitting the
   outgoing founder's acceptance at handover or the replacement member's acceptance at rotation must fail.
2. From the rotation, check `update` and `competing` separately. Both have valid votes. Seeing both is a conflict,
   even if one arrived first. Keep the rotation as the last common record. Do not choose by timestamp or download order.
3. Verify `freeze` against the rotation, followed by `recovery`. Explicit local acceptance is required. Once accepted,
   record the rejected branch fingerprints, retain the freeze evidence and reject a replay of either abandoned
   successor. A recovery cannot certify an edition of its own.
4. Tamper with one proposal byte or example file. A changed proposal fails the signature check even if the attacker
   recalculates its ID. A changed example file fails the file check.

| Trial | Expected result |
|---|---|
| Founder alone publishes after handover, or a player account signs | No approval |
| One council key signs three copies, or only two members vote | No release |
| Three valid members sign the same ordinary proposal | Eligible after notice. Adoption remains local |
| Three votes change a threshold or four replace a key without incoming acceptance | Refuse both |
| Four unaffected members replace one key after notice and the successor accepts | New key works, old key no longer votes |
| Two incompatible releases have enough signatures | Suspend adoption at the shared parent |
| Recovery holders sign an ordinary release or propose a replacement without local acceptance | No change |
| Two council keys are unavailable | Ordinary votes remain possible. Membership changes require recovery |
| Two recovery holders freeze, then the new council accepts a recovery | No forced install. Verify independently before resuming |

## Running a library, list or recovery service

- **GOV-11 MUST** A library or list publishes its rules, who runs it, and how to object to a decision.
- **GOV-12 MUST** It publishes which worlds, assets and creators it removed, and why, apart from details that the law or
  safety requires it to keep private.
- **GOV-13 MUST** Reviewers don't approve their own work.
- **GOV-18 MUST** A recovery service lets a player move to another one, without a fee or a reason. If it closes, it
  announces that at least 90 days ahead.
- **GOV-19 MUST** The holders of the transfer keys are named in public, don't work for the operator, and practise a transfer
  at least once a year.
- **GOV-14 MUST** Keep the library approval key offline or under joint control. Use a separate time-limited
  key for routine removal snapshots (LIB-44). Rehearse replacing both keys. A change to the trusted approval
  key requires a fresh trust decision under LIB-36.

## Money

The protocol is free to use. Anyone can earn money with services around it, for example hosting worlds, creator tools,
or a marketplace.

- **GOV-15 MUST** No fee is needed to enter the network, run a world, or write an app.
- **GOV-16 MUST** When a list shows a world because someone paid, it says so.
- **GOV-17 MAY** A world can have its own currency. It stays inside that world.

A shared currency was discussed, but it is **not part of this protocol**. It would be optional. Nothing in
these rules may depend on it.
