# The Onewanko protocol

**Version 1.0, release candidate 5 · 16 December 2026 · Public draft for testing**

This is the written specification for independent testing. It has no public release signatures or live credentials.
The saved edition is labelled `protocol-1.0-rc.5`. Preliminary labels include a suffix. An official release follows
[the public handover](08-governance.md#who-can-approve-a-release).

Each chapter defines the scope of its subject. See the [release checks](#what-still-needs-to-be-proved)
and [change history](CHANGELOG.md) for testing requirements and past editions.
[Governance](08-governance.md) explains how the founder hands approval to independent signers before an official
public release. No council, key or live service is created by this document.

Onewanko is an open network of game worlds. You stand in one world, and a bridge leads from there into someone else's world.
Its creator chooses the host and the game's rules. You can always leave and try another address. The program you use for this is
called an app. It is to worlds what a web browser is to web pages, and anyone can make one.

This folder holds the rules that make that possible, so that worlds built by strangers work together safely. They
hold only what everyone needs who builds an app, a world or a service for the network. What one game or one app does in its own
way isn't here.

## Start here

| Building or checking | Read first | Evidence |
|---|---|---|
| A world or app | [Entry levels](02-worlds-and-servers.md), [bridges](03-bridges-and-passport.md), [app controls](06-apps.md), [isolation](07-security-and-permissions.md) | [Guest trace](examples/guest-crossing.json) and [crossing matrix](09-crossing-messages.md#how-two-teams-show-that-it-works) |
| An account service | [Identity](04-identity-and-signing.md), [messages](10-account-messages.md) | [Entry and renewal](examples/account-entry.json), [authority checks](examples/authority.json), recovery and handover trials |
| An optional library or directory | [Asset policy](05-asset-library.md), [library](11-library-messages.md), [lists](12-world-lists.md) | [Signed asset](11-library-messages.md#reproducible-example) and [signed listing](12-world-lists.md#example-and-acceptance-checks) |
| A release reviewer | [Governance](08-governance.md), [release checks](#what-still-needs-to-be-proved), [change history](CHANGELOG.md) | [Public test signatures](examples/governance.json) |

A game can join by address alone. A server offering guest visits does not need an account provider, library,
directory or connection to a central lobby. Use the controls appropriate to the level each destination actually
supports. An unsupported feature must never silently weaken consent, isolation or identity checks.

## Read in this order

| File | What it answers | Rules |
|---|---|---|
| [01 Vision](01-vision.md) | What are we building, and what must stay true? | VIS |
| [02 Worlds and servers](02-worlds-and-servers.md) | What is a world, and who runs it? | WLD |
| [03 Bridges and the passport](03-bridges-and-passport.md) | What happens when a player crosses? | BRG |
| [04 Identity and signing](04-identity-and-signing.md) | How does a world know who you are, and what if you lose your device? | IDN |
| [05 Asset library](05-asset-library.md) | How do worlds share trees, houses, animals and characters? | LIB |
| [06 Apps](06-apps.md) | What must every app do, whoever makes it? | APP |
| [07 Security and permissions](07-security-and-permissions.md) | What can a harmful world do to you? | SEC |
| [08 Governance](08-governance.md) | Who decides, and who can change the rules? | GOV |
| [09 Messages for crossing a bridge](09-crossing-messages.md) | What exactly do an app and a world say to each other? | MSG |
| [10 Messages for accounts](10-account-messages.md) | How exactly is an account made, used and recovered? | ACC |
| [11 Library messages](11-library-messages.md) | How exactly is an asset published, found, checked and removed? | LIB |
| [12 World lists](12-world-lists.md) | How exactly does a world get on a list, and how does an app read one? | LST |

## How to read a rule

> **WLD-3 MUST** The rule itself.

- The numbered rules and their field tables define behaviour. A diagram, example or history entry cannot override
  a rule. Apply each requirement to the role and feature it names. Version one excludes everything marked
  `later`. When two required checks cannot both pass, decline the affected operation and explain why.
- **The number** never changes and is never used again, even if the rule is removed. Use it when you comment.
- **MUST** means a world or app that breaks the rule is not compatible.
- **SHOULD** means do it unless there is a good reason not to, and know what you give up.
- **MAY** means it is allowed, and nobody can count on it.
- **`later`** after the word means that the rule isn't part of version 1. It is written down so that version 1 doesn't make it
  impossible.

## Words

| Word | Meaning |
|---|---|
| **App** | The program the player uses to visit worlds. Anyone can make one that follows these rules |
| **World** | A place you can enter. A small game is also a world |
| **World server** | A server chosen by a world owner. Several worlds can share one machine |
| **Bridge** | A doorway from one world to another. Players see a bridge. Other projects say "portal" |
| **Account** | The player's permanent ID. It stays the same when devices change |
| **Account service** | Knows which devices belong to an account right now, and confirms it to worlds. It can be handed to another operator |
| **Confirmation** | A signed note from the account service that a device belongs to a player. It lasts at most an hour |
| **Recovery service** | Checks mailbox codes for an enrolled recovery. The account service enforces the full policy |
| **Passport** | The small message that travels with the player. With an account, the player's device signs it |
| **Home world** | The first world the player entered. The app always offers the way back to it |
| **Library** | A public collection of 3D models, sounds and other parts that any world can use |
| **Asset** | One item in a library |
| **Manifest** | A small text file that describes a world or an asset |
| **Fingerprint** | The SHA-256 digest of the exact bytes, encoded under ACC-1 |
| **List** | A collection of worlds that people can browse. Anyone can run one |

## The whole idea in one picture

```text
        PLAYER'S DEVICE
  +---------------------------+
  |  App                      |       1. passport + confirmation
  |   - the player's key      | ------------------------------------> WORLD SERVER
  |   - shows the world's game| <------------------------------------ (the owner's)
  |   - the way out           |       2. "Yes, there is a place for you"
  |   - sandbox for each world|
  +-------------+-------------+       3. the game itself, the owner's own way
                |
                |  asks for assets by fingerprint
                v
     LIBRARY, or any copy of it
```

The drawing shows an account visit. Guests enter without a signature or account service. Worlds can share a host.
An optional library can supply assets to a game creator or reader. An app never needs a central directory to enter.
Each world controls its own saves.

## What still needs to be proved

Start with the [guest test matrix](09-crossing-messages.md#how-two-teams-show-that-it-works). The edition label tracks
the written rules. Crossing messages use `0.6`, library and list formats use `v1`. A version label is not a test result.
Use this edition at both ends. Earlier private editions differ in authority history, source selection and
safety snapshot ordering. Re-establish trust from verified records before using older data. Never downgrade
or discard a known stop or safety block.
Simulations and example signatures cover only parts of the rules. Real independent apps, worlds and services still
have to pass their respective checks. Only a separately verified public handover activates council authority.

| Profile | Required evidence before claiming compatibility |
|---|---|
| Guest crossing | 62 cases, 224 to 232 required runs depending on guest limits and avatar support. Test both directions with two independent apps and separately hosted worlds, a frozen page, exit controls and direct visits while the directory and original operator are offline |
| Account crossing | 16 cases across 64 runs in addition to guest support when offered |
| Account service | 26 service cases, signed examples and live enrolment, revocation, recovery and restore trials. Verify two-source agreement with at least three pins, key changes, stops, source replacement and stable world IDs |
| Optional library or directory | Run the relevant acceptance checks with independent publishers and readers. Include untrusted input, conflicting snapshots, substitution, outages, expiry and removals |
| Governance | Check the public voting examples and separately verify real custody, notices, handover and recovery |

For 32o and 32q only, record absent features as `not offered` per destination. Mark every other unrun check
as untested. Record failures separately. Passing one profile makes no claim about another.
The guest tests require no accounts, library or directory. A simulation cannot prove that a real app can leave a frozen game.

Before an official public release, complete the [council handover](08-governance.md#who-can-approve-a-release),
rehearse key loss and publish the independent test results, the optional services that passed and the security
reporting routes. Disclose any dependence on the original account operator until independent custody and a
[restore without that operator](10-account-messages.md#the-outside-backup) have been demonstrated under IDN-29.

Check each proposed rule against an independent implementation. Report an incompatibility with the rule number,
a reproducible example and the expected result. Keep private reports outside the specification.

## Public material

The specification, examples and conformance tests are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
under GOV-9. Credit the Onewanko protocol contributors, identify the edition and indicate changes. This grant covers
the protocol materials only. Keep private operator records, account data, signing secrets, implementation code
and unrelated working notes outside the public specification package.
