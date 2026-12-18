# 03 Bridges and the passport

## What the player sees

A bridge offers a destination. Players see its address and any available preview, then decide whether to enter.
They can leave at any time. Returning to an earlier world starts a new visit, subject to availability.

## Opening a bridge

- **BRG-1 MUST** A bridge shows where it leads before anyone crosses, and whether that world was reviewed.
- **BRG-2 MUST** Only the player decides to cross. A world can offer a bridge, but can't send anyone through it.
- **BRG-3 MAY** A world's owner can decide where bridges may be opened in their world, and which worlds they may lead to. It
  can't stop a player from leaving.
- **BRG-4 MAY** A world can offer the same bridge to several players. Each player decides and crosses
  separately (BRG-2). Version one has no group reservation.
- **BRG-5 MUST** For a described world the app checks device support before entry. For a plain link, support is unknown.

- **BRG-27 MUST** A bridge shows the description that came with a list the player chose (WLD-16). Showing it doesn't contact
  the world behind it, so that world doesn't learn who walks past. A world that is on no list shows only its address.

## Crossing into a world with a server

This part is for worlds with a server (level 3). The simpler levels follow MSG-58. The exact messages are in [09 Messages for crossing a bridge](09-crossing-messages.md).

```text
 App                                         New world
  |     the player sees a bridge and decides    |
  |  1. read bridge.json  ------------------->  |     no player details sent yet
  |     different from the preview? ask again   |
  |  2. "I want to enter", guest or account ->  |
  |  <------------------  one-time number       |     account only
  |  3. passport  --------------------------->  |     account: signed, with a confirmation
  |  <------------------  a place is reserved   |     or: no + the reason
  |  4. load the world's page                   |
  |  5. "I'm here"  ------------------------->  |     only now does it count
  |  <------------------  yes, or a reason      |     retry for at most 30 seconds
  |  6. show destination, close old visit       |     after its final page reply or timeout (MSG-14)
```

For an account, the confirmation comes from the player's account service (IDN-20), before step 3.

- **BRG-31 MUST** Every entry says whether it is a `guest` or an `account` entry.
  - **Guest:** the passport isn't signed, and there is no key and no confirmation. The world checks that it allows guests, and
    gives no rights to anything saved. A guest's name never proves anything.
  - **Account:** BRG-7, BRG-11, BRG-13, BRG-30 and IDN-39 apply. When a check fails, the entry is refused.
- **BRG-6 MUST** Before the player decides to cross, the app sends the new world nothing at all. Reading `bridge.json` after
  that shows the world an internet address. A browser also tells it which browser it is and which app asks. The app adds
  nothing about the player, and not which world they come from.
- **BRG-28 MUST** When the world's own description differs from the preview in its address, permissions or other important
  details, the player decides again.
- **BRG-7 MUST** For an account entry, the new world sends a fresh random number that works once, for one connection, and
  runs out after 12 seconds. The passport is signed together with that number and the new world's address. A passport copied
  from one world is then useless in another.
- **BRG-8 MUST** The old world's connection stays open until the new one confirms arrival, if the connection survives. If something fails before the arrival
  counts, the player is still where they were, as long as the old world is still there. The app directs input
  to at most one world. From step 4 through arrival or cancellation it sends input to neither. Apply MSG-48
  to gamepads that a game can read directly.
- **BRG-25 MUST** The new world first only reserves a place. It gives it a crossing number that can't be guessed and a time
  when it runs out. Nothing permanent happens before the app says the player has arrived. The world then records the arrival
  once, before it answers. The same message again gets the same answer and does nothing twice, also when the world runs on
  several servers. A first arrival that comes too late is refused.
- **BRG-32 MUST** When no answer comes, the app repeats the same crossing number for at most 30 seconds. The player can stop
  waiting sooner. Silence means "unknown", never "yes" or "no".
- **BRG-33 MUST** After that the app gives up this crossing. It sends nothing more to the new world except a goodbye, and
  ignores an answer that comes later. The player goes on in the old world when that is still there. Otherwise they get the
  connection-lost screen (APP-24). Trying again is a new crossing with a new number.
- **BRG-34 MUST** A world frees the place of a player who arrived but whose app has gone silent, 30 seconds after the last
  message it got. It does so at once when the app says goodbye. An old answer or an old number never opens a closed visit
  again. Arriving alone gives a guest no lasting reward.
- **BRG-26 MUST** The old world frees its slot on receipt of the owning connection's `leave` after the page
  farewell (MSG-14), or at its own inactivity deadline (MSG-17). No central service is involved.
- **BRG-9 MUST** A world can refuse a player. It gives a reason, and the app shows it in plain words.

The reasons, and what the player reads, are in [file 09](09-crossing-messages.md) under "Saying no".

- **BRG-29 MUST** The app never turns an account visit into a guest visit without asking.

## The passport

The passport is small, and the player's own device makes it. For an account entry the device also signs it.

| Field | Needed | Meaning |
|---|---|---|
| `protocol` | Yes | Negotiated crossing message version, currently `0.6` |
| `name` | Yes | What the player wants to be called. At most 20 characters. Not unique and not proven |
| `device` | Yes | `computer` or `phone` |
| `avatar` | No | Fingerprint and address of the avatar file |
| `language` | No | A language tag, 1-35 ASCII letters, digits or hyphens. A world may ignore it |

- **BRG-11 MUST** In an account entry, the whole passport is covered by the signature.
- **BRG-12 MUST** The app sends only the listed passport fields. It never adds the player's age, email address,
  legal name, private key, account ID, cross-world player ID or visit history. Tell the player their chosen
  display name and optional avatar can identify them across worlds.
- **BRG-13 MUST** A world treats everything in a passport as a claim by a stranger. Only the confirmation says which player
  this is. The world saves progress under the account service's permanent identity and the player's ID there, taken
  together. The operator's key can change, so it isn't used for this.

The signed text has six lines, joined by a line feed, with none at the end:

```text
onewanko.enter.v1
<address of the new world>
<one-time number>
<public key>
<fingerprint of the exact confirmation>
<fingerprint of the exact passport bytes>
```

To stay longer than one confirmation lasts, the device signs the same lines again with a new number. The first line is then
`onewanko.renew.v1` (MSG-51).

- **BRG-30 MUST** There is one exact way to write everything that is signed:
  - The passport is UTF-8 JSON. A field that appears twice means refusal. Fingerprints are made from the exact bytes
    received.
  - Keys, signatures and binary values are written as in [10 Messages for accounts](10-account-messages.md) (ACC-1).
  - The address is the standard web origin: scheme, host, and the port only when it isn't the usual one.
  - The confirmation is a signed JWT with a fixed type and one fixed kind of signature (ES256). It holds the account service,
    the player's ID, the world's address, the times, and the fingerprint of the device key.
  - The protocol comes with examples that must be accepted and examples that must be refused, and with maximum sizes.

The confirmation uses existing web standards where they fit: the JWT format, the key binding from DPoP and the idea of a
separate ID per site from OpenID Connect. It doesn't need a full OpenID Connect login.

## Your character in another world

- **BRG-14 MAY** A player can offer an avatar as an object with `sha256` (ACC-1) and `url` (a public HTTPS file URL).
  A URL is at most 2,048 characters and carries no user information, query or fragment. The app warns that
  reusing an avatar can link visits across worlds. The receiving world may ignore it. Otherwise its server
  fetches the file once per fingerprint on a cache miss, combining simultaneous requests. Follow LST-5, send
  no credentials or referrer, refuse redirects and stop after 30 seconds or the file size limit. Verify the
  fingerprint and SEC-12 before serving a self-contained copy from the world's own origin. Never forward the
  supplied URL to viewers or have their devices fetch it. Use a local fallback on failure or without a server.
- **BRG-15 MAY** A world can use its own characters instead, for example in a game with a fixed story.
- **BRG-16 MUST** Avatars are GLB or VRM files with everything inside, and pass the checks in SEC-12.

## Items

- **BRG-17 MUST** Nothing from one world works in another by itself. The new world decides what it accepts, and what it does
  there.
- **BRG-18 MAY** `later` A world can sign an item, for example "this player won the tower on this date". Another world can
  check the signature and show it, or ignore it.

Version one provides no shared item ledger, transfer of ownership or guarantee of rarity. Each world decides its own
rewards. Even a signed item can be copied.

## Going back

- **BRG-19 MUST** The app always shows a way out, outside the world's control.
- **BRG-20 MUST** When a player leaves, a connected game has up to 1.2 seconds to finish saving and send
  one last sentence (MSG-14). The player can use the app's controls throughout.
- **BRG-21 MUST** The app always offers a direct return to the first world entered in this session (home).
  When it doesn't answer, the player stays where they are, or gets the connection-lost screen when they have no world left.
- **BRG-22 MUST** When a world crashes, freezes or disconnects, the app first tries to reconnect for up to 30 seconds
  (APP-18). Then the player chooses where to go (MSG-19). The player can leave at once without waiting.

Going back is a new visit. The app can't promise that another world still has the player's exact place, or any free place.
That world is run by someone else.

## The game page

The app and the game page talk too: the game says that it is ready, the app tells it the player's name, and before the player
leaves the game gets a moment to apply its rule. The exact messages are in [file 09](09-crossing-messages.md) under "The game
page".

- **BRG-23 MUST** A game page receives only the player's name and kind of device, and at level 3 a ticket that its own
  server knows (MSG-47). It never gets a key or the crossing number.
- **BRG-24 MUST** Check the sending frame, origin and phase. Display at most 160 Unicode code points of
  a game's `message` as attributed plain text. Apply MSG-60 before showing it.
