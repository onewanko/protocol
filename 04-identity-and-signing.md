# 04 Identity and signing

## The idea

Think of a house. The **account** is the address, and it never changes. Each **device** has its own front-door key. The
**account service** keeps the device and world ID records. An optional recovery provider can verify mailbox
codes. Only the account service decides whether all required recovery checks passed.

The address stays the same when the keys change, so your progress is still there.

A player can start without an account form or a password. The player's device makes two matching keys:

- The **private key** stays on the device. It makes signatures.
- The **public key** can be shown to anyone. It checks signatures.

A world checks a signature and a current confirmation together to recognize a returning account. Neither proves a real name.

## How a device proves itself

1. The world sends a random one-time number, valid for 12 seconds.
2. The device signs that number together with the world's address, its public key, the confirmation and the passport. The exact
   lines are in [03 Bridges and the passport](03-bridges-and-passport.md).
3. The world checks the signature and the confirmation.

The technical choices are ECDSA with P-256 and SHA-256, a 64-byte signature, and base64url text without padding (ACC-1). Browsers
and most other systems have them built in.

## Player keys

- **IDN-1 MUST** The private key never leaves the device through the protocol. No world, list or library ever asks for it.
- **IDN-2 MUST** Every signature used to enter a world covers its purpose, that world's address and a one-time number, so
  that it can't be reused elsewhere. Signatures on assets and reviews are meant to be checked by anyone, at any time, so
  they have no address or number.
- **IDN-3 MUST** Each kind of signed text starts with its own name and version, such as `onewanko.enter.v1`. A signature
  made for one purpose can then never count for another.
- **IDN-4 MUST** Guests without a key can enter a world that allows them. The world decides what guests can't do.
- **IDN-5 MUST** Each world sees a different, permanent ID and a different key for the same player, so that worlds can't
  follow someone around by comparing IDs. A new device gets a new key, but the player keeps that world's ID. A name, an
  avatar, an internet address or the time of a visit can still give a player away. Tell the player that the
  account service sees the worlds it confirms and both it and whoever can decrypt the backup can link the
  saved world IDs to the account. A mapping does not prove that a visit finished.

## Accounts, devices and recovery

A key on one device isn't enough: whoever loses the device would lose everything that worlds kept for them. So a player has an
account, and the keys belong to it. The exact messages are in [10 Messages for accounts](10-account-messages.md).

### The account

- **IDN-17 MUST** A player has one account ID, made at random, that never changes. Worlds don't see it. Each world saves
  progress under the ID the player has in that world (IDN-5).
- **IDN-18 MUST** One **account service** looks after each account and puts its changes in order. Each change names the
  version before it, what it does, and who approved it. When two changes compete, one wins. The other has to be checked and
  approved again.
- **IDN-31 MUST** Anything public about an account holds only what is needed to check signatures. Names, email addresses,
  phone numbers, device names and the player's IDs in worlds stay private.
- **IDN-9 MUST** A player can start at once, without an email address. Until recovery is set up, the app says plainly that
  losing every device may lose the account.

### Devices

- **IDN-6 MUST** Each device makes its own key. A new device is approved on a device the player already has, or through
  recovery. A new device can play at once after approval, but can't approve changes to the account for 3 days. That wait
  doesn't apply to the first device of a new account.
- **IDN-38 MUST** An account with no passkey and no recovery address is called **unprotected**, and the app says so until
  that changes. The first passkey and address are added together where possible, from the first device or from one that has
  waited its 3 days. A thief with the unlocked device could do this too, so the app asks for it early.
- **IDN-43 MUST** An account with a confirmed address but no passkey adds its first passkey through the steps of a recovery:
  a code, 3 days, a second code. An unlocked game alone is not enough. Here the devices the player already has keep working.
- **IDN-27 MUST** After first setup (IDN-38 or IDN-43), changing the account needs a fresh approval with a passkey
  that was set up earlier, and the passkey has to
  ask for a fingerprint, face or PIN. That covers adding or removing a device, stopping a recovery, and changing recovery
  settings. The approval counts only for the exact change that was shown. An unlocked game is never enough. It happens on
  the account service's own website, so that it works from every app. A player without a passkey uses recovery.
- **IDN-7 MUST** A player can remove a lost or stolen device. The account service stops confirming it at once, even when the
  outside backup can't be reached. The app says "blocked" first, and "removed for good" when the backup has it. A world
  stops accepting it as soon as it hears of this, and after one hour at the latest.
- **IDN-26 MUST** Keys are made at random, never from a word or phrase that the player makes up. People choose phrases that
  can be guessed, and forgetting one would mean losing everything.

### Entering a world

- **IDN-20 MUST** The player's device signs the passport. The account service signs a separate **confirmation**: this device
  key belongs to this player in this world, until this time. It does so only when a device that is allowed right now asks
  for it.
- **IDN-39 MUST** The world checks all of these, and refuses when one fails: the confirmation comes from the current
  operator of the account service, names this world and hasn't run out. The passport is signed with **exactly the key named
  in the confirmation**, and covers the one-time number and the confirmation's fingerprint.
- **IDN-33 MUST** A confirmation lasts at most one hour. A world checks it when the player enters, reconnects or stays
  longer. The account's rights end when the confirmation runs out, or earlier when the world hears that the device was
  removed. Losing contact with the account service never adds time. After that only temporary play is possible (APP-20). A
  world may ask for a newer confirmation before something valuable, such as a trade.

The recovery service plays no part in this, so players can enter worlds while it is down.

### Recovery

- **IDN-8 MUST** A player can add one email address for recovery, and can change to another recovery service without losing
  the account. For email-only recovery, warn that anyone who reads both codes can take control. Offer a stronger
  check. It is then never skipped silently. The recovery provider only checks mailbox codes. The account
  service itself enforces enrolment, the wait, notifications, pauses, cancellation and the final decision.
  A provider cannot authorize a device, shorten the wait or remove another required proof.
- **IDN-21 MUST** When every device is lost, the player recovers in one of three ways. The way is fixed when the recovery
  starts, and can't become an easier one:
  - **Email:** one code at the start, 3 days, then a second, different code.
  - **Email and an extra check** that was set up earlier: no wait.
  - **The printed recovery key** (IDN-25): no wait.
- **IDN-40 MUST** Each recovery has its own number, and is tied to one new device key and to the account as it was at the
  start. A code works for a short time, once, only for that recovery, and with a limit on guesses. When the recovery is
  stopped or replaced, or when the account's keys or recovery settings change, it is dead. At the end the service checks
  everything in one step: the way that was chosen, the wait, the new key, and that nothing was stopped.
- **IDN-44 MUST** The old key isn't rebuilt. The new device makes a new one. A finished recovery ends all earlier device
  keys, passkeys, visits and other recoveries. The player sets up a new passkey as part of it, when the device allows it. An
  extra check that was just used stays valid. Stop issuing confirmations to revoked keys immediately. Worlds learn
  of revocation through ACC-14 or expiry under IDN-33. A signed confirmation already held by an offline world can
  remain usable until then.
- **IDN-23 MUST** When a recovery starts, every contact address and device of the account is told, and again shortly before
  it ends. A device that was offline shows the notice when it connects. The player can stop the recovery from a device they
  had before, with the check in IDN-27. A later request has to start again from the beginning.
- **IDN-45 MUST** A device that belonged to the account before the recovery can **pause** it, also without a passkey. A
  pause gives no access and approves nothing. Each pause adds 72 hours, up to three times per recovery. Notify the player.
  With all three pauses, the wait before the second email code is 12 days. A pause gives the player time to regain
  a stolen mailbox. A stolen phone could also cause a delay.
- **IDN-24 MUST** Throughout the wait, including pauses, the new device can play only as a guest with a separate
  temporary save. It cannot access or change the account. Existing devices keep working. Discard the temporary
  save when recovery ends. Only after the second code and all required checks pass does the new key replace
  the earlier keys in one step.
- **IDN-25 MAY** A player can keep a printed recovery key. It gets the account back at once, and works one time. Using it
  stops any other recovery, replaces the device keys and makes a new recovery key in the same step. The app keeps asking
  until the player has saved the new one.
- **IDN-22 MUST** Recovery contacts stay private. A player chooses their account service in any compatible app.
  At that service, a player who enrolled email can locate the account with the address alone, without an account
  number. Locating an account gives no rights. Never send the address to multiple services to search for a match.

### When the original operator is gone

An operator can start privately under IDN-47. Independent continuity requires a backup held by someone else and
a verified means of transferring service without the previous operator. An outage may still interrupt account play.

The **transfer keys** are offline and separate from daily operations. They sign only service authority records
including permissions, conflict resolutions, key changes and emergency stops. They never sign player confirmations.

- **IDN-28 MUST** An organisation other than the one running the service holds an encrypted backup and can open it when
  needed. Every change to an account's devices, passkeys, recovery or IDs in worlds counts only once the backup has it. That
  includes stopped recoveries and used recovery keys, so that a new operator can't bring them back to life. A new operator
  who can't show that the backup is complete pauses the accounts in doubt, and checks them again. The backup never contains
  a player's private keys, and can't confirm anyone.
- **IDN-34 MUST** The first three transfer keys define the permanent service identity (ACC-2). The current
  holders grant an operator at most 14 days at a time. A confirmation never outlives that permission.
  A verified emergency stop ends that operator's authority immediately wherever received (ACC-39).
- **IDN-37 MUST** Three independent people or organisations each hold one transfer key. Any two can grant
  a permission or stop an operator. Changing the set also requires all incoming holders (ACC-38).
  Resolving a conflict requires all three relevant holders (IDN-46).
- **IDN-41 MUST** Each permission names the account service, the fingerprint of the permission before it, its own number,
  the operator's key, a start and an end. Two holders sign exactly the same text. Before signing, each holder checks the
  earlier permissions, which are public, and never signs two that overlap for different operators. Anyone can check the
  whole chain. A gap or a wrong signature means refusal. Any two current holders can jointly stop a
  compromised operator key. A stop cannot appoint its successor or shorten the notice for a replacement.
  Verify the signing generation and the evidence of publication before accepting records from retired
  keys (ACC-38 and ACC-39). A date supplied by a signer alone is insufficient.
- **IDN-35 MUST** A transfer is a public, signed announcement that names the new operator and the date, at least 14 days
  ahead. The old permission ends before the new one starts. Players keep their IDs and saves in every world.
- **IDN-29 MUST** Demonstrate account use and recovery without the original operator, its website, servers or staff. This
  is tested with another app, the outside backup, another operator and the recovery that players really use, without the old
  website that their passkeys belong to. **Until that test has passed, the app doesn't promise it.** The required
  recovery data and restore checks are in [10 Accounts](10-account-messages.md#the-outside-backup).

- **IDN-47 MAY** A private pilot with disposable accounts may put the backup, three transfer roles and
  at least three distinct source endpoints under one operator. Disclose that dependency to participants.
  Defer only the organisational independence of custody, successors and sources under IDN-28, IDN-37,
  IDN-48, GOV-19 and ACC-29. Keep separate keys, protected stores and successor roles, and keep every
  signature, quorum, refresh, notice and recovery check. The council never shares these keys. For public
  accounts use a fresh service identity, independent holders, successors, backup and sources. Never present
  shared pilot keys as independently controlled. Claim independent continuity only after IDN-29 passes.

When an operator stops without warning, account play can be out for 14 days **or longer**. The notice takes 14 days, and a new
operator has to be found and the backup restored. Progress stays on the worlds' servers, and guests can still play in worlds
that allow it.

### When two versions disagree

- **IDN-36 MUST** An old version never undoes a newer one, and is simply ignored. Copies, changes that follow each other,
  and ordinary renewals aren't conflicts. Neither are two requests that still wait for approval. A conflict is two
  **final**, properly signed decisions that can't both be true: two different decisions that follow the same one before, or
  two operators whose permissions overlap. The higher number doesn't win by itself. For public authority
  records, first apply ACC-38. Disregard ineligible records and later rivals to a choice already settled by
  ACC-31 or ACC-38. Keep that decision with both original candidates when restoring history.
- **IDN-42 MUST** Whoever reports a conflict has to show both decisions. The account service settles conflicts inside an
  account. Worlds check only conflicts about operators and about their own players, because they never see the account
  itself. Only the rights in doubt are suspended. A device whose own right is in doubt can't settle it. Lists of devices are
  never merged automatically.
- **IDN-46 MUST** An operator or key succession conflict requires all three holders of the last
  undisputed set governing that conflict to sign a choice. It identifies both records and the one to keep.
  Until resolution under ACC-31 or ACC-38, suspend account play for the affected service. An app may
  offer guest play when the world accepts it (APP-20).
- **IDN-48 MUST** Keep the three account transfer keys separate from the protocol council. Each holder appoints an
  independent successor in advance and keeps a protected offline continuity copy under separate custody. Rehearse
  recovery annually without giving one person control of two seats. With secure custody a successor may
  retain the same key. For loss or suspected compromise, verify the remaining holders independently, suspend
  disputed rights and rotate under ACC-38. Two reliable current keys plus every incoming holder can
  authorize that change after public notice. Never reuse a compromised key. Preserve the original service
  identity, world IDs and saves. A rotation cannot resolve a conflict or reduce the three signatures needed
  to do so. Without a trustworthy chain, keep affected rights suspended.

### Who a player depends on

| Who | For what | If they disappear |
|---|---|---|
| The player's own devices | Everything, every day | Another device, the recovery key or the recovery service |
| The account service | Confirming devices, at least every hour | Another operator takes over, after 14 days or longer |
| Holders of the transfer keys | Choosing the operator | Two can approve a routine transfer. Resolving a conflict requires all three (IDN-48) |
| Holder of the backup | Starting again after a sudden end | Pause changes requiring backup until a verified copy exists with a replacement holder |
| The recovery service | Only when every device is lost | Switch to another one, while a device or the recovery key still works |
| The email provider | Delivering the recovery code | Change the address while a device still works |
| Apple, Google or Microsoft | Only if they keep the player's passkey | Email, or the recovery key |
| Each world's server | The progress made in that world | No automatic recovery. The world may offer an export under [WLD-3](02-worlds-and-servers.md#who-runs-what) |

### What a fingerprint can and can't do

A fingerprint, face or PIN only unlocks a key that is already on a device. The fingerprint never leaves that device, so a
new phone has no way to know whose finger it is.

| Situation | How the player gets in |
|---|---|
| New phone, and an old device is still there | Approve the new phone on the old device with a fingerprint, face or PIN. No waiting to play |
| New phone, old one lost, and a passkey was synced by Apple, Google or another service | Sign in to that service on the new phone. The passkey comes back. If it was set up as the extra check, it counts next to the email code, without waiting |
| Every device lost, with a printed recovery key | Use the recovery key. No waiting |
| Every device lost, with only email | Email code, 3 days as a guest, then a second, different code |
| Every device lost, and no recovery was set up | The account is lost |

A fingerprint alone never recovers an account on a new phone. A device key never leaves its device,
so nobody syncs it.

### What this doesn't solve

- **The app must be trusted too.** It handles keys, displays the destination and collects approval.
  A compromised app can misrepresent what the player is signing.
- **The account service has to be trusted.** It could confirm the wrong person, by mistake or on purpose, and it can see which
  worlds a player visits.
- **The holders of the transfer keys have to be trusted.** Two of them together could appoint a dishonest operator. One
  dishonest holder could show different people a different operator. That can only be noticed when both versions are seen,
  and it interrupts account play.
- **Some losses are final.** If every device is gone and no recovery was set up, the account can't be recovered.
- **A thief with an unlocked phone can play as the owner** until that phone is removed. They can't change the
  account, unless nothing was set up to protect it (IDN-38).
- **Whoever can read both email codes, 3 days apart, can take the account,** if nobody stops it. The app
  says this when an email address is added, and offers an extra check. Text messages can be hijacked too, and cost money to
  send.

## Names

- **IDN-10 MUST** Names are not unique and prove nothing. A profile can distinguish players with a short label local
  to its world. Never display a permanent account ID. Guests have no verified account label.
- **IDN-11 MUST** Names are cleaned of hidden characters that make one name look like another.

## Creators and worlds

- **IDN-12 MUST** A creator's signature proves only that they hold a key. A name is shown as proven only when someone the
  app trusts has confirmed that the name and the key belong together, and the app says who.
- **IDN-13 SHOULD** A creator's key is separate from the key they play with, and is stored more carefully. Losing it means
  losing the right to publish updates.
- **IDN-14 MAY** A creator can link their key to a web domain or a public profile, so that people recognize them.

## Who signs what

| Thing | Signed by | What that proves |
|---|---|---|
| Account passport | The player's device using this world's key | This device wants to enter this world, now. Guest passports are unsigned |
| Confirmation | The account service | This device key belongs to this player in this world, for at most an hour |
| Permission to run an account service | Two of the three transfer keys | Who is the operator, for at most 14 days |
| Change to an account | The account service checks device approval or the enrolled recovery proofs | This precise change passed the required checks |
| Transfer key change | Two current holders and all three incoming holders | The same service can continue under the new set after notice |
| Operator stop | Two current holders | This operator key must no longer authorize visits |
| Asset | Its creator | Who published it, and that it is unchanged |
| Approval of an asset | A library | This library checked this exact version |
| Review of a world | A list | This list looked at this exact version |
| Item or achievement (later) | The world that gave it | That world gave it to this player |

- **IDN-15 MUST** A signature is shown to players only for what it proves. "Signed" is never shown as "safe".

## Changing the technology

- **IDN-16 MUST** Each signed text has a version, so a stronger kind of key can be added later. Apps and worlds accept the
  old and the new kind during an announced period.
