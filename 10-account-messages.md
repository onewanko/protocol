# 10 Messages for accounts

This file says exactly how an app, an account service and a world work together. What an account is, and why it works this
way, is in [04 Identity](04-identity-and-signing.md). How a player enters a world with it is in
[09 Crossing](09-crossing-messages.md).

**This chapter defines the account profile. Guest-only implementations skip it.** The example data tests signatures.
Passing those examples does not establish that an operator has deployed recovery, transfer or backup services.

## The idea

- **The app** asks the service for only a few things: a new account, a confirmation for one world, and news.
- **The account service's own website** does everything that can change who has the account: adding a device, passkeys, the
  email address and recovery. Every app opens the same website, so a player can use any app.
- **A world** checks the signed entry locally against its trusted service identity and permission history. Missing
  history needs a separate check (ACC-4). No query about a particular player's entry is needed.

## Keys and text

- **ACC-1 MUST** Keys, signatures and fingerprints are made and written like this:
  - Keys are P-256. A public key is its 65 bytes (the uncompressed point), as 87 characters of base64url.
  - A signature is ECDSA with SHA-256, as its 64 bytes `r` and `s`, in 86 characters of base64url.
  - A fingerprint is SHA-256, as 43 characters of base64url. The fingerprint of a text is made from its UTF-8 bytes, and
    the fingerprint of a key from its 65 bytes.
  - base64url has no padding. Any other way of writing the same value is refused.
  - Signed lines are joined by one line feed, with none at the end. No line may be empty or hold a line feed.
  - Times in signed texts are whole seconds since 1 January 1970, UTC.

## Who runs a service

- **ACC-2 MUST** The **identity** of an account service is the permanent fingerprint of the four lines below.
  Use the first three distinct transfer keys in ascending ASCII order. Preserve them as generation zero even
  after a key change. Later sets authenticate the same identity through ACC-38. Never derive a new service
  fingerprint from a replacement set.

```text
onewanko.service.v1
<transfer key>
<transfer key>
<transfer key>
```

- **ACC-3 MUST** A **permission** lets one operator run the service (IDN-34, IDN-41). Two of the three transfer keys sign
  exactly these lines:

```text
onewanko.operator.v1
<identity of the service>
<number of this permission, starting at 1>
<fingerprint of the lines of the permission before it, or the word first>
<operator's public key>
<address of the service>
<start>
<end>
```

It is sent like this:

```json
{
  "transferKeys": ["<key>", "<key>", "<key>"],
  "number": 7,
  "before": "<fingerprint>",
  "operator": "<key>",
  "address": "https://accounts.example",
  "start": 1797379200,
  "end": 1798588800,
  "signatures": [{ "key": "<transfer key>", "signature": "<signature>" }, { "key": "<another one>", "signature": "<signature>" }]
}
```

- **ACC-4 MUST** Start with the expected ACC-2 identity. Require the three distinct `transferKeys` to match
  the verified generation for this permission under ACC-38, as a set. Check two distinct signatures from
  that set over ACC-3 with the expected identity. Require `start < end`, a duration of at most 14 days,
  `start <= now < end` for the current permission, a fresh ACC-40 check and no applicable stop under
  ACC-39. Apply ACC-38 to each record before counting it, even as evidence of a conflict. Remember the
  highest verified permission number and its fingerprint for each service:
  - A lower number is old, and is refused as current.
  - The same number with another fingerprint is a conflict unless settled under ACC-31 (IDN-36).
  - Begin with a trusted service identity and a verified checkpoint or the first permission. Advance only by one
    at a time, including when the proposed number is exactly the next one. Verify `before` against the fingerprint
    of the preceding signed lines, or `first` for permission 1.
  - To fill a gap, GET `/v1/permissions?service={identity}&after={n}` at a pinned ACC-29 source.
    Use the ACC-2 fingerprint and the last verified permission number, zero for a fresh history.
    A 200 response holds a JSON object with `permissions`, an ordered array of at most 100 consecutive ACC-3
    records starting at the next number. Repeat from the last verified number until the target is verified. An
    empty or incomplete result that leaves a gap means refusal. Check identity, signatures, numbering, predecessor
    and duration on **each** record. Only the current one needs to be valid now. Reject conflicting operators
    under IDN-36 and IDN-46. Never roll back the stored checkpoint or advance it on an unverified chain.
- **ACC-5 MUST** Verify the expected service identity and both signatures before any request to the address in a permission.
  Apply LST-5 to public server requests and refuse redirects. *Otherwise a
  stranger could make a world's server contact any address.*

### Finding and changing the operator

- **ACC-29 MUST** Choose an account service explicitly. A subscription pins the ACC-2 service identity, its
  first three keys, a verified starting permission and at least three independently administered HTTPS
  sources, separate from the games and operator (private pilot exception in IDN-47). Each serves
  the public history. Verify the
  service fingerprint independently on enrolment or restore. Never let a world, list or untrusted link replace it.
  Keep a non-secret copy of the service identity and discovery addresses with the player's recovery instructions.
  Discovering a service never requires an email address or a world name.
  Players, world owners and account operators may replace sources in their own settings. Independently
  check its address and custody, pin it to the same service and read it from zero. Check it against the
  retained history and require agreement with another pinned source under ACC-40. Keep at least three
  pins. Retain prior timing evidence, resolutions, stops, cursors for unchanged pins and deadlines.
  A replacement cannot attest to a listing by its predecessor. Restore past notice proofs from a
  verified checkpoint if needed.
- **ACC-30 MUST** Check ACC-38 to ACC-40 before trusting an operator. GET `/v1/operator?service={identity}`
  on a pinned source using the ACC-2 fingerprint. A 200 response contains `current`, an ACC-3 permission,
  and optionally `next`, a signed future permission. The source also serves ACC-4 history. A mirror can repeat these
  records. Validate them against the pinned identity using ACC-4 before contacting an operator. Maintain a verified
  pending record separately from the active one. A change of operator key or origin requires the prior public notice
  under IDN-35. Two ACC-40 sources listing that permission at least 1,209,600 seconds before its start
  prove the notice. Without reliable publication evidence on a previously pinned service, wait 14 days from
  first verified observation of the change. A routine renewal by the same operator needs no new notice.
  A change takes effect only when the previous authority has ended. A missing
  service or expired permission never authorizes a fallback signer.
- **ACC-31 MUST** For a proven operator conflict stop account entry on that service (IDN-46). Publish
  both permissions and a `resolution` event under ACC-40. Its record has `first`, `second`, `chosen`
  and `signatures`. Use the two conflicting permission fingerprints in ascending ASCII order and one
  of them as `chosen`. All three holders of the last undisputed transfer generation governing the
  conflict sign the following lines. Signature entries use ACC-3. Verify both conflicting permissions,
  the service and all three signatures. Keep the choice permanently for this service and disputed
  permission number. For overlapping grants on competing branches settle their first divergence.
  Ignore all further rivals for the settled number and reject the discarded branch. Check
  required successors from the chosen record before resuming. A resolution never extends a permission,
  clears a stop or revives an expired confirmation.

```text
onewanko.resolve.v1
<service identity>
<first fingerprint>
<second fingerprint>
<chosen fingerprint>
```

### Changing transfer keys

- **ACC-38 MUST** Keep an ordered, public chain from generation zero, separate from the operator permission
  numbers. A rotation has `service`, `generation`, `before`, `published`, `effective`, `keys`, `outgoing` and
  `incoming`. Use ACC-1. All new generation numbers, positions and times
  are integers from 0 to 9,007,199,254,740,991, in decimal without leading zeros. The two signature arrays
  use the entry format of ACC-3. The signed lines follow.

```text
onewanko.rotation.v1
<original service fingerprint>
<generation>
<before>
<published>
<effective>
<first key>
<second key>
<third key>
```

  Require positive consecutive generations and decimal integers with no leading zeros. For generation 1,
  `before` is the service fingerprint. Thereafter it is the fingerprint of the previous rotation's signed
  lines. Require three distinct keys in ascending ASCII order, at least one change, two distinct signatures
  from the previous set and one from each of the three proposed holders on the identical lines. A continuing
  holder can sign in both roles. No previously retired key can return. Check the independent custody rules
  of IDN-48. Never accept a game-supplied trust anchor.

  Publish the complete rotation under ACC-40 only once the preceding generation is in force. Require
  `published` no earlier than that generation's start. At least two distinct pinned sources must each
  show `published <= listed <= effective - 2592000` for this rotation. A new verifier can use that
  evidence immediately. The signed date alone proves no notice. Without proof refuse the rotation.
  Keep a verified future rotation pending. At `effective` only the incoming set controls new grants.
  Each permission starts within its signing generation and ends no later than the next cutover.
  Schedule the last old grant accordingly. Keep permission numbers and links continuous across changes.
  Never extend a grant or alter an account ID.

  At and after cutover, ignore a rotation, permission or stop from the outgoing set unless you verified
  that exact record before cutover or two distinct pinned sources each show `listed < effective` for
  it, using the cutover that retired the set. This applies on first use, replay and conflict checks.
  Signed dates cannot establish prior publication. Sources refuse late submissions. A source catching
  up may copy proven history but must give its own actual listing time. Keep verified records,
  evidence of when they were verified or listed and the highest generation. Reject gaps, rollback,
  skipped notice or missing approval.

  Two valid successors of the same predecessor suspend authority. Publish both rotations and a
  `resolution` event under ACC-40. Use ACC-31 with the rotation fingerprints, the domain line
  `onewanko.resolve-rotation.v1` and all three signatures from the last common set. Verify the same
  predecessor and generation for both candidates. The choice permanently settles that generation for
  this service. Ignore all further rivals for it. Retain both records and the decision. A rotation
  cannot settle a permission conflict. Without unanimous resolution account rights remain suspended.
  Guest access is independent.

### Stopping a compromised operator

- **ACC-39 MUST** Any two different current transfer holders can permanently stop one operator public key
  for their service. Publish `service`, `generation`, `operator`, `issued` and `signatures` (ACC-3 form).
  Sign these five lines using ACC-1:

```text
onewanko.stop.v1
<original service fingerprint>
<generation>
<operator public key>
<issued>
```

  Require the correct service, `issued <= now` and the stated generation in force at `issued`.
  Verify two distinct signatures of that generation.
  The outgoing set's last valid second is the one before cutover. Apply ACC-38's prior verification or
  listing rule to stops from retired sets. Require the key in a properly signed and dated permission chain
  for this service, even if expired. Check that history separately from live freshness. Apply a valid stop
  immediately on receipt from even one source. Keep it across refreshes, rotations and restores.
  Ignore duplicate copies. Never accept a later permission reusing that operator key. Keep stopped records
  for verifying history only. Stop issuing and accepting its confirmations and revoke affected active
  account visits with `expired` (APP-20). Replacement still requires a fresh key, verified permission chain,
  nonoverlapping terms and the IDN-35 notice. A stop gives no signing rights.

- **ACC-40 MUST** Apps, account operators and worlds check all pinned sources on first use, at least
  every 15 minutes while active, including during visits, and before resuming with stale data. For all
  pinned reads use ACC-32, LST-5 for servers and fresh HTTPS GETs without redirects, credentials,
  referrer or player or world identifiers. Every source response, including errors, carries
  `Access-Control-Allow-Origin: *` and `Cache-Control: no-store`. Web apps add no headers of their own.

  GET `/v1/authority?service={identity}&after={n}`. Keep a separate cursor for each service and source.
  Use the ACC-2 fingerprint and the last stored position, initially zero. HTTP 200 returns
  `{"events":[],"next":0,"more":false}` for an empty history. Each event has three fields:
  a `type` string, an integer `listed` (ACC-38 range) and the signed object `record`. Use `permission` (ACC-3),
  `rotation` (ACC-38), `stop` (ACC-39) or `resolution` (ACC-31 or ACC-38, according to the two referenced records).
  Keep all decisions and both candidates for every resolution. `listed` is the immutable UTC second
  this source first published the record. It cannot be in the future. It is outside the signed lines.
  Count each source only once per record and use its own listing time for every timing test.

  Each source appends only. Positions start at one. Return at most 100 events per page. Require `next`
  equal to `after` plus array length, a Boolean `more` and a nonempty page if more remain. Drain pages
  in order. Verify signatures and chains in dependency order, fetching missing records from pinned
  sources. Commit a source's cursor with its complete verified history only. Never roll it back.
  Preserve every verified stop even if the rest of the read fails. Keep unproven historical submissions
  out of the verified set. Never let an ineligible late record revive a conflict.

  Freshness requires any two distinct pinned sources in this check to agree on their complete histories,
  including retained prefixes and all previously agreed records. Compare sets of (type, fingerprint of
  signed lines), ignoring order, positions, signatures and `listed` differences after verification. Check
  sources independently. A third source cannot delay or veto a match. Still process its response and act
  on a verified stop or proven conflict from any source.
  Never discard established decisions or accept rollback. On first use replay from zero or use an
  independently verified checkpoint with all prior decisions, stops and timing evidence.

  Persist the time of last successful agreement. Failed checks never refresh it. Without an initial
  match, at 3,600 seconds since last agreement or immediately on proven unresolved conflict, suspend
  account rights, block changes and end affected visits under APP-20. Never use an unpinned source.
  An isolated verifier can miss a stop until it reconnects or rights expire. Signatures alone cannot
  detect two sources colluding to conceal a stop or lie about publication times.

See the [authority examples](examples/authority.json) for the exact line encodings and negative checks.

## Asking the service

The app sends HTTPS `POST` requests with JSON to the address in the newest permission. The service lets apps from every address
do that (`Access-Control-Allow-Origin: *`) and uses no cookies there.

Only `/v1/number` is unsigned among these POST requests. Every other one uses a fresh number and a device signature.

```json
{
  "body": "{\"world\":\"https://red-hill.example\",\"key\":\"<key>\"}",
  "key": "<the device's public key>",
  "number": "<one-time number>",
  "signature": "<signature>"
}
```

```text
onewanko.account.v1
<address of the service>
<path, such as /v1/confirm>
<one-time number>
<the device's public key>
<fingerprint of the exact text in body>
```

| Path | Body | Answer | Meaning |
|---|---|---|---|
| `/v1/number` | None, and not signed | `{ "number": "...", "seconds": 60 }` | A one-time number for the next request |
| `/v1/create` | `{ "device": "Windows computer" }` | `{ "account": "..." }` | Makes a new account with this device |
| `/v1/confirm` | `{ "world": "...", "key": "..." }` | `{ "confirmation": "...", "permission": {}, "player": "...", "until": 1797382800 }` | Confirms the player for one world |
| `/v1/open` | `{ "for": "add", "device": "Phone" }` | `{ "page": "...", "request": "...", "code": "K7MQ-2XPD", "until": 1797379800 }` | Opens the service's website for one job |
| `/v1/result` | `{ "request": "..." }` | `{ "state": "waiting", "until": 1797379800 }` | How that job is going |
| `/v1/news` | `{}` | `{ "protected": false, "news": [] }` | Warnings, and whether recovery is set up |
| `/v1/pause` | `{ "recovery": "..." }` | `{ "until": 1797638400 }` | Pauses a recovery (IDN-45) |

- **ACC-6 MUST** A one-time number works once and for 60 seconds. The exact UTF-8 contents of `body` hold at most
  4,096 bytes. Bind the signature to those bytes. Consume a valid number atomically with checking the signature and
  applying the request. Concurrent copies can succeed at most once. Retrying a lost request uses a fresh number.
- **ACC-32 MUST** Use UTF-8 JSON objects, unpadded base64url in ACC-1 and integer seconds. Reject duplicate fields,
  invalid strings, wrong types, credentials in URLs, redirects and unexpected origins. Send no cookies or referrer.
  Allow browser preflight for the listed methods and JSON content type. A POST succeeds with HTTP 200. Accept up
  to 32 KiB per envelope and 512 KiB per response after decoding. Stop each HTTP exchange after 10 seconds. A
  failed request gives no new right. A timeout on a change means the result is unknown. Check its status before
  starting another job.
- **ACC-33 MUST** Use independently generated 32-byte random values for `account`, challenge `number`, job
  `request`, `recovery` and confirmation `jti`. Device display labels have 1-64 Unicode code points. A new
  device key can call `create`, open an `add` or `recover` job and read its own result. Require a current device for
  other signed operations. In a confirmation response `player` equals the signed `sub` and `until` equals `exp`.
  Reject any mismatch. An error is an object with a string `error` from the table, with a positive integer `wait`
  in seconds for `slow`. Do not display server error text as a prompt for secrets.
- **ACC-7 MUST** The app makes a **device key** for the account, and a **separate key for each world** (IDN-5). It never
  shows the device key to a world, and never uses one world's key in another.
- **ACC-8 MUST** Retrying `/v1/create` with a fresh number and the same still-authorized device key gives the same account.
  Never reactivate a removed key by retrying creation. *So a lost answer doesn't leave
  a second, empty account behind.*

When something is wrong, the answer has an HTTP status of 400 or higher and one of these:

| `error` | Meaning | What the app does |
|---|---|---|
| `number` | The one-time number is used up or too old | Asks for a new one and tries once more |
| `signature` | The signature or the body is wrong | Says that something went wrong |
| `device` | This device doesn't belong to an account, or not any more | Says so, and offers to add it or to recover |
| `request` | This job doesn't exist or has run out | Starts again |
| `slow` | Too many requests | Waits for the seconds in `wait` |
| `later` | The service cannot complete this yet | Retry later. Offer separate guest play only if the world allows it and the player agrees |

## The confirmation

It is a signed JWT (RFC 7519, compact form). The operator's key signs it with ES256.

```json
{ "typ": "onewanko-confirm+jwt", "alg": "ES256" }
```
```json
{
  "iss": "<identity of the service>",
  "permission": 7,
  "sub": "<the player's ID in this world>",
  "aud": "https://red-hill.example",
  "key": "<fingerprint of the key for this world>",
  "iat": 1797379200,
  "exp": 1797382800,
  "jti": "<random number of this confirmation>"
}
```

- **ACC-9 MUST** The service confirms only when the device belongs to the account right now. `exp` is at most 3,600 seconds
  after `iat`, and not after the `end` of the permission.
- **ACC-10 MUST** `sub` is 32 random bytes as base64url, made the first time the player enters that world. Bind
  the value to the account and canonical world origin. Reuse it on every device for that account and origin.
  Distinct origins get independent random values. The service gives it out only once the backup has it (IDN-28).
  The service can link those values internally. Unrelated worlds cannot do that from the IDs alone.
- **ACC-11 MUST** The app asks for a confirmation only after the player has decided to enter that world. It asks again when
  three quarters of the time have passed, and then renews the visit with it (MSG-51).
- **ACC-12 MUST** The message `passport` in file 09 has the field `permission`, as in ACC-3. A world missing part
  of the public permission history follows ACC-4. Never send a passport or player identifier to fetch history.

### What a world checks

- **ACC-13 MUST** At the entrance and at every renewal, the world refuses when one of these fails, in this order:
  1. The owner of the world accepts the identity in `iss`.
  2. The permission validates under ACC-4 for exactly the service identity in `iss` and has the number in
     `permission`. Select the pinned chain by `iss` even when several accepted services use the same operator.
  3. `typ` and `alg` are exactly as above. The signature is right with the `operator` key. *The world never lets a
     confirmation choose another kind of signature.*
  4. `aud` is exactly this world's address.
  5. Times are integers. Require `start <= iat < exp <= end`, `iat <= now + 60`, `now < exp` and
     `exp - iat <= 3600`. At expiry the confirmation has ended. Require a valid ACC-10 subject and a distinct random
     `jti` per confirmation. Reject duplicate names in the signed objects. See [JWT time claims](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.4)
     and [JWT validation](https://www.rfc-editor.org/rfc/rfc8725#section-3).
  6. `key` is the fingerprint of the key in the message.
  7. The signature in the message is right for the six lines in file 03, with the newest one-time number of this connection.
     The first line is `onewanko.enter.v1` at the entrance and `onewanko.renew.v1` for a renewal.
  8. The confirmation wasn't taken back (ACC-14).
- **ACC-14 SHOULD** A world asks `/v1/removed?after=<number>` at the service once a minute. The answer is `{ "next": 512,
  "removed": ["<jti>"] }`, with confirmations that were taken back and haven't run out. The world ends those visits with
  `expired`. *A world that doesn't ask finds out within an hour (IDN-7).* The list names no players and no worlds.
  Start with cursor zero and GET from the verified service origin. A 200 response contains a monotone integer
  `next` cursor and up to 1,000 revoked confirmation IDs newer than the input cursor. Advance only through the
  returned range. Drain full pages before the next scheduled check. Retain revoked IDs until their original expiry
  or one hour after receiving them. A failure never clears revocations or extends authorizations. Removing
  one device can revoke several confirmations together. Timing and grouping may link visits across worlds.
  Never include a device identifier or grouping field. Limit retention to the checking period.
- **ACC-15 MUST** A world saves progress under `iss` and `sub` together, never under the key or the name (BRG-13). A player
  can be there only once. Only the new visit's first accepted `arrive` ends an older visit with the same `iss` and
  `sub` using `elsewhere`. Reserving, cancelling or retrying a visit cannot eject the existing player.

## Jobs on the service's website

`for` says what the player wants:

| `for` | What happens on the website | Who can ask |
|---|---|---|
| `add` | Adds this new device to an account that already exists | A device without an account |
| `recover` | Gets an account back when every device is lost | A device without an account |
| `manage` | Passkeys, email address, printed key, removing devices, stopping a recovery, moving to another recovery service | A device of the account |

- **ACC-16 MUST** `page` is at the service's own address. The app opens it in the player's normal browser, never inside the
  box of a world. The website is the only place where a player types a code or an email address, or uses a passkey.
- **ACC-17 MUST** The address of `page` gives no rights by itself. Someone who sees it can't do anything without the
  passkey, the codes or the recovery key. A comparison code for pairing on its own is never proof of account ownership.
- **ACC-18 MUST** `code` is eight uppercase ASCII letters or digits displayed as two groups of four separated by a
  hyphen. This pairing value gives no authority. It is shown on the new device. The website shows the same code and the name of
  the device before the player approves. It says: "Only go on if you see this code on your own new device right now."
- **ACC-19 MUST** A job runs out after 10 minutes, except a pending recovery or a change awaiting backup.
  If backup confirmation cannot be obtained within 24 hours of final proof, refuse the job. Keep emergency blocks.
  The job belongs to the device key that
  asked. Only that device can ask for the result, and only that device gets the account.

| `state` | Meaning |
|---|---|
| `waiting` | The player isn't done on the website |
| `pending` | A recovery is running. It can finish at `until` (IDN-21) |
| `done` | Done. For `add` and `recover`, this device now belongs to the account |
| `refused` | The player said no, the job ran out, or the recovery was stopped |

- **ACC-34 MUST** Accept a job result only for the requesting key and matching job. Return `state` and `until`
  while waiting or pending. For terminal states return `state` and include `account` only for a completed add or
  recovery. Keep a terminal result available to its requester for 24 hours, then answer with error `request`.
  A job that has expired can never be approved. A previously enrolled device cannot be reattached to another
  account through an unapproved job. Distinguish account recovery from an email-only first passkey setup under
  IDN-43. That setup leaves valid devices enrolled.
- **ACC-35 MUST** Account changes use the service's trusted site. Bind the job to the requested action, account
  version, requesting key and a distinct challenge. Require fresh user verification for the exact displayed action.
  A new device in IDN-6's waiting period may receive alerts and pause an eligible recovery, but cannot approve any
  change. The first credential on an unprotected account requires fresh local user verification where available.
  Follow IDN-43 if an email address already exists. Recheck eligibility and the revision at commit time. Only
  one of two conflicting actions based on the same revision may commit.

### Adding a device, step by step

1. The new device makes a key and asks `/v1/open` with `add`. It shows the code, and the page as a link and as a picture to scan.
2. The player opens the page on a device where their passkey works, and approves with a fingerprint, face or PIN (IDN-27).
3. The service adds the new key, waits until the backup has it, and tells every other device.
4. The new device asks `/v1/result` every 3 seconds, and gets `done`. It can play at once. For 3 days it can't approve
   changes (IDN-6).

### Getting an account back, step by step

The account service owns the recovery state machine. An external email provider may verify a code only
for the specific job, stage, address and replacement key. Accept results only through the configured
authenticated channel. Reject replay and cross-job use. The account service enforces the timer, proofs,
notifications, pauses, cancellation and final atomic change even when the provider requests completion.

1. The new device asks `/v1/open` with `recover` and opens the page.
2. Choose one previously enrolled method. With the printed key, verify it and replace it in the same completed
   change (IDN-25). No email is needed. For email methods, give the same response whether the address is known or not.
3. Verify the first code. If a required extra check was enrolled, require it too. With both proofs no wait is needed.
   Never switch a failed extra check to email alone. Only the enrolled email-only path enters `pending` for 72 hours.
   It allows separate guest play alone (IDN-24).
4. Notify existing contacts and devices when recovery starts, on every pause and on completion or cancellation.
   For a waiting recovery repeat the reminder 24 hours before its current deadline. Each accepted pause extends it
   by 72 hours, at most three times. Update `until`, invalidate older codes and reschedule the reminder.
5. At or after that deadline require a second distinct code. Expiry of the wait alone never proves ownership. Bind
   each code to the job, stage, account version and new device. Use single-use random codes, expire after 10 minutes,
   allow at most five failed guesses per stage across reissues and limit requests per account and source. A pending
   job expires 24 hours after its adjusted deadline if unfinished.
6. Before `done`, atomically recheck the authorized method and all required proofs, pauses and cancellations.
   Apply IDN-40 and IDN-44 and confirm backup. A pause or cancellation accepted before completion must win. If
   the backup is unavailable report `waiting`, preserve emergency blocks and never report a partial success.

### Printed recovery key and a change of recovery provider

- **ACC-36 MUST** Generate a printed recovery secret with at least 256 random bits on the player's device. Give the
  player a private offline copy with the service identity and a random lookup handle. Store a separate verifier and
  generation at the service. Use the secret only on the verified account site. Never put it in a URL, send it to
  a world, include it in account news or log it. Require proof of possession and bind the replacement to one new
  device. Replace the verifier, invalidate the old generation and cancel other pending recoveries in the same durable
  change before reporting success. Confirm the replacement copy is saved.
- **ACC-37 MUST** To move recovery, start a `manage` job, verify the existing policy, confirm control with the
  new provider and present the old and new provider names before approval. Atomically change the active provider,
  invalidate outstanding recovery jobs and notify enrolled devices and contacts. Until completion only the old
  provider is active. Never silently switch to a weaker method. Service-specific website forms stay outside the
  app-to-service API.

## News

```json
{ "protected": true, "news": [{ "id": "n31", "kind": "recovery", "time": 1797379200, "until": 1797638400, "recovery": "t97iR1je6f0oeHiI2DdG-PFdcZVC7YcYxTRZ8EQkdYY" }] }
```

- **ACC-20 MUST** The app asks for news when it starts and once an hour, and shows it until the player has seen it. `kind`
  is `recovery`, `device-added`, `device-removed`, `email-changed`, `passkey-changed` or `moving` (a new operator, IDN-35).
  For a kind that it doesn't know, the app says "Something changed in your account" and offers `manage`.
- **ACC-21 MUST** With `recovery`, the app offers "This wasn't me". That opens `manage` to stop it. A device
  already registered before the request can also use `/v1/pause` during an email-only wait, even without a passkey.
  A disabled or removed device and the device seeking recovery cannot pause it.

## What the service keeps

- **ACC-22 MUST** The service keeps only: the account, its device keys and their names, passkeys, recovery settings, the
  player's ID for each world, changes and when they were made, active job and revocation state, outstanding notices
  and unexpired confirmations. Never log confirmations, codes, one-time numbers or a visit timeline.
  The saved world-to-ID mappings still reveal which worlds the account has requested entry to. Tell
  players the operator and anyone who can decrypt the backup can see these links (IDN-5).
- **ACC-23 MUST** A passkey is scoped to its [WebAuthn relying party ID](https://www.w3.org/TR/webauthn-3/#rp-id).
  Check the expected origin and relying party. A replacement operator cannot assume that old passkeys will work.
  Before a planned move, offer re-enrolment with the existing proof. If the old credential cannot be used, follow
  the enrolled recovery policy without weakening it. Warn before migration that an account with no working proof
  may become inaccessible.

## The outside backup

- **ACC-25 MUST** The operator keeps an encrypted continuity copy with the holder defined in IDN-28. During the
  disclosed IDN-47 bootstrap period use a separate protected store under the operator's control and disclose the
  shared failure risk. A backup is never a signing authority. Neither the protocol council nor a world can read it.
- **ACC-26 MUST** Use a versioned private export. The decrypted UTF-8 JSON object has `format` equal to
  `onewanko.backup.v1`, `service` (ACC-2), increasing integer `sequence` starting at 1, `previous` (fingerprint of
  the preceding exact export bytes or `first`), `created` (UTC seconds), `permission` (ACC-3) and an `accounts` array.
  Keep verified permissions, rotations, stops, resolutions, timing evidence and source pins available for restore.
  The decrypted `worlds` mappings reveal linked destinations to the backup holder. Restrict access and
  disclose this before enrolment. Each account record has these fields.

| Field | Restore requirement |
|---|---|
| `id`, `version` | Permanent random account ID and monotonically increasing account revision |
| `devices` | Public keys, display labels, activation and approval times, blocks and revocations |
| `passkeys` | Relying party IDs, credential IDs, verification keys, counters, state and enrolment times |
| `recovery` | Enrolled policy, provider, protected contact reference, recovery key verifier, generation and invalidated generations |
| `worlds` | Existing origin to `sub` mappings. Keep the same service identity and pairwise IDs on restore |
| `jobs` | Job IDs, new public keys, method, revision, stage, pause count, deadlines and cancellation or completion markers |
| `events` | Ordered changes with approval references, outstanding warnings and unexpired revocation IDs |

  Use arrays for devices, passkeys, jobs and events and objects for recovery and worlds. Include an empty collection
  when none exists. Provider-specific verifier data needs a documented import procedure and a tested reader before
  handover. Keep authentication secrets out of the export. Never include private keys, raw printed keys, email codes,
  live session tokens, visit history, passwords, game saves or payment data.
- **ACC-27 MUST** Encrypt and authenticate exports in transit and at rest. Bind the service, sequence and fingerprint
  to each authenticated acknowledgement. Acknowledge only durable writes. A checkpoint plus ordered changes is
  acceptable if it reproduces the complete state. Each holder keeps its highest acknowledged sequence and digest
  independently. Never finalize a protected change before acknowledgement. A local emergency block stays in force
  even when a backup write fails (IDN-7).
- **ACC-28 MUST** Restore only for a verified successor under IDN-35 and ACC-4. Match service, history and latest
  acknowledged state. Reject rollback, gaps, duplicate account IDs, conflicting records and mismatched fingerprints.
  Keep doubtful accounts suspended. Invalidate outstanding challenges, unfinished jobs, sessions and email codes.
  Preserve stops, device bans, consumed key generations and the stricter recovery policy. Require fresh proof.
  A usable confirmation already held by a world remains subject to ACC-14, ACC-39, ACC-40 and expiry.
  Never issue a replacement
  identity just because a record is missing.

### Handover checks

1. Restore with the old operator offline. On the same service, two worlds keep different IDs for one player. Returning
   to either world recovers the original ID there. A removed device and a consumed spare key both fail.
2. Present an older backup, a corrupt export and a missing change separately. Each leaves affected accounts suspended.
3. Interrupt a device change before acknowledgement. The caller never sees `done`. A later retry cannot add it twice.
4. Compete a cancellation against completion. Only one commits. A missing passkey under the new relying party never
   turns an extra-check account into email-only recovery.
5. Test a 72-hour wait plus three pauses. A fourth pause fails. No old code works, even if the deadline has passed.
6. Present two conflicting valid operator decisions. Reject account entry until a resolution signed by all three
   holders is verified. An old unconflicted copy never forces this state.

## Examples to test with

[examples/account-entry.json](examples/account-entry.json) has entries and renewals that a world must accept, and others that it
must refuse, each with the reason. The keys are test fixtures only. Treat the first valid permission in the
entry fixture as an independently verified checkpoint for that test. Use each case's stated prior record where
supplied. For these isolated signature checks assume fresh matching sources, generation zero and no stops
unless stated. The fixtures do not test downloading missing history. In [the two-service check](examples/authority.json),
pin both identities and checkpoints. Replace only the first valid entry's permission with the second one.
The number and operator still match. ACC-13 step 2 must reject the mixed entry.

- **ACC-24 MUST** A world that takes accounts gives the right answer for every example in that file.

## Tests

The numbers go on from file 09.

| # | What is tried | What must happen |
|---|---|---|
| 41 | Retry `/v1/create` with a fresh one-time number after a lost answer | One account |
| 42 | The same signed request twice | The second gets `number` |
| 43 | A request signed for one service, sent to another | Refused with `signature` |
| 44 | The same player in worlds A and B | A different `sub` and a different key in each. Neither world can match them |
| 45 | The player comes back to A from a second device | The same `sub` as before |
| 46 | A device is removed while it is in a world | That world ends the visit within about a minute, or within an hour when it doesn't ask |
| 47 | A removed device asks for a confirmation | Refused with `device` |
| 48 | A stranger has the link of an `add` job, but no passkey | They can do nothing |
| 49 | The permission has only one signature, or the same one twice | Refused |
| 50 | An older permission after a newer one | Refused |
| 51 | A new operator takes over, with another key and address | Each world sees its original `sub` for that player. Different worlds still see different values |
| 52 | Email only. Reach the deadline without a second code, then submit a valid fresh one | Remain pending until the second proof. Then commit once and revoke earlier devices |
| 53 | The player stops that recovery from an old device | `refused`. The second code never works |
| 54 | The backup can't be reached while a device is added | `waiting`, and then `done` later or `refused`. Never `done` without the backup |
| 55 | The same account enters a world twice, from two devices | The older visit gets `ended` with `elsewhere` only when the new arrival is accepted |
| 56 | An email-only account sets its first passkey on an unlocked device | Require both codes and the full wait. Keep enrolled devices |
| 57 | Present an operator with a correct signature on a record that skips its predecessor | No account rights until the chain is verified |
| 58 | Transfer recovery to another provider during a pending recovery | Only the confirmed provider works. An earlier code and job cannot complete |
| 59 | Use a printed key twice concurrently | Commit one replacement. Refuse reuse of the retired key |
| 60 | Restore a copy missing a completed revocation or with a different digest for the same sequence | Refuse activation of affected accounts |
| 61 | Start fresh with two listings exactly 30 days before cutover. Repeat with one a second late. Try a post-cutover grant with old keys and backdated grants, rotations and stops first seen at cutover | Only two timely listings prove notice. Keep service and world IDs. Only incoming keys grant now. Ignore late old records without prior proof |
| 62 | Omit an incoming signature, skip a generation, then supply two valid competing successors. Repeat for competing operator permissions. Replay the resolution from history and add a third rival | Reject incomplete chains. Suspend on conflict until all three common holders resolve it. The choice survives replay and settles only its number |
| 63 | During a visit one source alone shows a valid two-holder stop just before cutover. Replay after cutover, then try the outgoing keys at cutover | End affected rights on receipt. A stale mirror, renewal, rotation or restore never clears the stop. Reject the new attempt |
| 64 | Lose one of three sources. The others list events in different orders and seconds. Replace the lost source, then lose agreement for 3,600 seconds and replay a lower cursor | Check at least every 15 minutes. Two matching sets suffice. Replay the replacement from zero. No rollback or freshness on failure. Suspend at the deadline. Guest visits stay independent |
| 65 | A recovery provider reports success before the wait ends or after cancellation | The account service refuses both attempts regardless of provider claims |
| 66 | From a web app fetch operators, permissions and authority for two services on one source. Both use the same operator and permission number. Swap their permissions | Reads select by service, with no custom headers. Check wildcard origin and no-store on success and error. Refuse the mixed entry and renewal at ACC-13 step 2 |
