# 09 Messages for crossing a bridge

This file says exactly how a player goes from one world to another, and back. Two people who have never met should be able to
build an app and a world from it, and have them work together.

It is version `0.6` of the messages. What happens **inside** a world isn't here, because that is up to its owner (VIS-10).

## Two ways to join the network

| | What the owner does | What the world gets |
|---|---|---|
| **Simple world** | Offers a link, a description or a connected page (levels 0-2) | Entry without a server reservation. Only a connected page receives a greeting |
| **World with a server** | Also runs a server that speaks the messages below | Nobody gets in without a place. The same player is recognized when they return. Short breaks don't end a visit |

An app can begin here from any other world or from an address the player enters. A directory, account,
library, home world and central lobby are all optional. On a first visit there is no old connection to keep.
If entry fails, offer the choices in APP-24. Set home only after the first successful visit.

A level 3 world has `enter` in its `bridge.json`. Only this level uses the WebSocket messages below.
A simple world follows the entry and page rules appropriate to its level.

- **MSG-58 MUST** Offer a plain HTTPS link (level 0) only as a deliberate choice. Show the destination and unknown
  audience before opening it in the box. Grant no device permissions and send no greeting, ticket or passport. If the
  site prevents opening in the box, report failure and stay in the previous world when possible. Never fall back
  silently to a plain link when a description, server or account check fails.
- **MSG-59 MUST** For a described world without `enter`, check the description and device support before loading.
  A page that completes loading without `ready` can be used at level 1. An eligible `ready` from that page enables
  level 2. Send `hello` once per page, without a ticket. A simple page never reserves a place or confirms an account.
  If the old world is lost while a simple page loads, offer APP-24 immediately. Only a completed load from the chosen
  origin can finish that entry. Give up after 30 seconds of that screen or on a player's choice, whichever comes first.
  A level 0 page receives no identity even if it sends `ready`. An app that cannot verify a simple page's load
  offers explicit confirmation of entry inside its own controls before releasing the previous visit. A browser
  load notification alone cannot prove the game is usable.

## Words

- **Game page:** the web game at the world's address. The app shows it in a locked box (SEC-1).
- **World server:** the owner's computer that decides who gets in.
- **Visit:** one stay of one player in one world, from the reservation until it is closed.
- **Owner of a visit:** the one connection that may leave and keep the visit alive. See MSG-12.
- **Home:** the first world the player entered since the app was started.

## The whole visit

```text
 App                                      New world
  |     the player chooses a bridge          |
  |  1. GET /bridge.json  ---------------->  |
  |  <-----------------------  description   |
  |     the player says yes                  |
  |  2. connect, enter  ------------------>  |  server
  |  <--------------------------  prove it   |  server     account only
  |  3. passport  ------------------------>  |  server     account only
  |  <--------------------------  reserved   |  server     or refused
  |  4. open the frame, block game input     |
  |  <----------------------------- ready    |  game page
  |     hello + ticket ------------------->  |  game page
  |  <----------------------------  loaded   |  game page
  |  5. arrive  -------------------------->  |  server     repeat until an answer comes
  |  <---------------------------  arrived   |  server     or refused
  |  6. show the new world, leave the old    |
  |  7. ping, every 5 seconds  ----------->  |  server
  |  8. leaving, wait for left or timeout    |  game page
  |     leave ---------------------------->  |  server
```

### An exact guest example

[Guest crossing](examples/guest-crossing.json) starts in A and enters B. It gives the messages for a guest using
a direct address and three variations on the successful visit. Only the `value` of a step is its payload. A
`socket` value is sent as JSON text, a `page` value as a message object. The `http` values show the request and
the successful description. A `choice` is local input. The names and millisecond offsets are test labels. Keep
A alive with MSG-10 during delays. The trace shows only messages relevant to the crossing. A lost reply changes
all later steps that depended on that reply.

## The description

`bridge.json` is read from `/bridge.json` at the world's address. A level 3 world can advertise the following fields.

```json
{
  "name": "Red Hill",
  "description": "A small hill with a view.",
  "creator": "Example",
  "devices": ["computer", "phone"],
  "age": "everyone",
  "permissions": ["microphone"],
  "protocol": ["0.6"],
  "enter": "wss://red-hill.example/enter",
  "accepts": { "guests": true, "accounts": ["uYJgbVuJrbeGmhGhFJmfPE5d0LtDNAQXoLcdk0Tx0mI"] },
  "players": { "now": 12, "max": 50 }
}
```

`age` says who the world is for (SEC-24). `permissions` names what the world may ask for later, and is empty when that is
nothing. `accounts` names the account services whose players can come in, by their identity (ACC-2). It can be left out when there are
none. `players` can be left out too, and so can `now` inside it (WLD-20).
The required common fields are `name`, `devices`, `age` and `permissions` as in [02](02-worlds-and-servers.md).
For level 3 also require `enter`, a nonempty array `protocol` of distinct version strings and an `accepts` object
with a Boolean `guests`. If supplied, `accounts` is an array of distinct service fingerprints. In `players`, require
integer `max` greater than zero and optional integer `now` between zero and `max`. Both must fit the integer range
in MSG-7. Reject duplicate JSON names in the description. Unknown fields cannot relax these checks.
A computer matches `computer` or its listed desktop OS. A phone matches `phone` or its listed phone OS.
Apply WLD-10 to unknown names. A passport always uses the broader class. The crossing tests use apps
supporting only `0.6` unless stated otherwise. Never send the draft tag as a version.

- **MSG-1 MUST** The address in `enter` has the same host and port as the world's own address. `https://` goes with
  `wss://`, and a missing port means 443. `http://` goes with `ws://`, and a missing port means 80. That second pair is only
  allowed for `localhost`, `127.0.0.1` and `[::1]`, for testing. The address has no user name, no `?` and no `#`. The app
  refuses anything else.
- **MSG-2 MUST** The app reads at most 65,536 bytes, counted after unpacking, and needs the whole file within 5 seconds. It
  sends no cookies and no address of the page it comes from, and follows no redirects. Anything but a complete answer with
  status 200 and correct JSON in UTF-8, with the needed fields, counts as "this world is closed".
- **MSG-62 MUST** Before a public crossing, use a canonical world origin as in LST-1. The local exceptions of
  MSG-1 apply only in an explicitly selected test environment. Never treat an arbitrary path, opaque origin or
  replacement host as the described destination. For a plain game link, show the actual destination including its
  path. Do not put a credential or ticket in a link. Do not send identity to a redirect target. A server that
  retrieves public descriptions or pictures applies LST-5.
- **MSG-3 MUST** From level 1 up, allow any app to read `bridge.json` (`Access-Control-Allow-Origin: *`)
  and frame the game at `/`. Omit `X-Frame-Options` and any [frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
  restriction that excludes a compatible app. Allow WebSocket entry from every app for level 3. Ignore
  cookies added by the browser. The embeddable game page must never rely on the embedding site for authority.
- **MSG-4 MUST** Coming near a bridge reads nothing from the world behind it. The app reads the description when the player
  chooses the bridge. When the player has seen only an address so far, or something important has changed, the app asks once
  more.
- **MSG-20 MUST** Before connecting, match the world's `protocol` entries to supported crossing versions
  by exact text. Each version is two unsigned decimal integers separated by a dot, no leading zeros except
  zero itself, each at most 2,147,483,647. Select the numerically greatest common pair, major first, then
  minor. Use it in the passport for entry and renewal. A world checks it against its accepted set.
  Never infer support from a higher version. Without a match, a suitable device or an accepted entry mode,
  explain why and stop before sending player data. Show `age` and `permissions` before approval. Ask again
  when the name, devices, audience or permissions differ from the preview (BRG-28, LST-15).
- **MSG-53 MUST** The names in `permissions` are `microphone` and `camera` in this version. Naming one gives no right. The
  app still asks the player when it is needed (SEC-9). A permission that isn't named, or that the app doesn't know, stays
  off.

## How messages look

- **MSG-5 MUST** The connection is a WebSocket. Each message is one JSON object in UTF-8, sent as text, with a `type`. Every
  field shown in a message is needed unless explicitly optional. A structured value belongs only in a field
  that allows it. Every known message has a string `type`. Unknown string types follow MSG-36.
- **MSG-6 MUST** A message holds at most 8,192 bytes, in both directions. The bytes of the whole JSON text count, with
  spaces, before any compression and after joining its parts. Exactly that many is still allowed.
- **MSG-31 MUST** An app sends at most 10 messages in any rolling second on each socket. Each game page
  follows the same sending limit toward the app. To allow for delivery bursts, the receiver starts each
  incoming connection or game frame with 30 credits, adding 10 per elapsed second, capped at 30. Deduct one
  per message before dispatch, even for unknown or malformed messages. If fewer than one remain, apply
  MSG-22 to the socket or MSG-60 to the page. Count sockets and frames separately.
- **MSG-36 MUST** A receiver ignores a message of a type it doesn't know. Such a message doesn't count as a sign of life. In
  a type it does know, it ignores only the fields it doesn't know.
- **MSG-22 MUST** These are **broken messages**: too big, too many, not JSON, a needed field that is missing or has a wrong
  value, or a known type that doesn't belong at that moment. The world answers with the reason `invalid` and closes that
  connection. When it was the owner of a visit, the visit is over too. On any other connection, no visit changes.
- **MSG-37 MAY** A world closes a connection without an answer when one message is over 65,536 bytes.
- **MSG-38 MUST** An app that receives a broken message leaves, and says that something went wrong.
- **MSG-23 MUST** A sender never writes the same field twice in one object. Refuse repeated names after JSON escape
  decoding in the entire entry or renewal message, passport, permission, confirmation header and claims (BRG-30).
  Treat other duplicate fields as malformed. Reject arrays in place of objects, invalid UTF-8, unpaired surrogates,
  non-finite numbers and incorrect field types. Unknown fields never change a known field's meaning.
- **MSG-7 MUST** Verify signatures on the original bytes. For display only, show plain text, strip control and
  bidirectional override characters, then truncate names to 20 Unicode code points. An empty display name becomes
  "Guest". Never alter signed bytes, keys, crossing numbers, tickets or addresses to make verification succeed.

| Value | Rule |
|---|---|
| `attempt` | A whole number from 1 to 9,007,199,254,740,991 |
| Crossing number, ticket, one-time number | 32 random bytes, written as 43 characters of base64url without padding |
| Name of a player | At most 20 characters, counted as Unicode code points |
| Address of a world | `https://`, the host, and the port when it isn't 443. At most 200 characters, with no `/` at the end. For tests also the `http://` addresses in MSG-1 |
| Time | Seconds |

## Asking to enter

### As a guest

```json
{ "type": "enter", "kind": "guest", "passport": "{\"protocol\":\"0.6\",\"name\":\"Robin\",\"device\":\"computer\"}" }
```

The passport is text that holds one JSON object. An account signs exactly that text, so it stays text. The fields are in
[03 Bridges](03-bridges-and-passport.md). A guest has no permission, confirmation, signature or account key.
A guest entry cannot be upgraded to an account on that visit. Start a separate confirmed crossing to change mode.

### With an account

```json
{ "type": "enter", "kind": "account" }
```
```json
{ "type": "prove", "number": "Yk3vC0m0bq2y4T1sWq8uJr7pE5hLx9aZcN6dKfGiVtA" }
```
```json
{
  "type": "passport",
  "passport": "{\"protocol\":\"0.6\",\"name\":\"Robin\",\"device\":\"computer\"}",
  "confirmation": "eyJ0eXAiOiJvbmV3YW5rbytjb25maXJtIn0.e30.c2lnbmF0dXJl",
  "permission": {},
  "key": "BNer2u2y2FWiTMolDEccw1m5PTb1Jlwesr3xTjDBjrv51sB2vyeLn4KT-vE34osW2DZqRJq0eDHVd5VXN2R6AhE",
  "signature": "P0DvSoq7s8TYQyqlo6JmIfDD2iNexLIei65orhFpMAHNZ_UZoCNmJdCntkHjxqiAEtovXhpTVxi6OFzqV1fQLA"
}
```

The account example above shows the field layout only. Its shortened confirmation, permission and signature are
deliberately unusable. For valid signed bytes and expected refusals use [the account fixtures](examples/account-entry.json)
and [10 Accounts](10-account-messages.md) (ACC-3 and ACC-24).

- **MSG-43 MUST** `prove` gives a one-time number. It works once, only on this connection, and for 12 seconds (BRG-7).
- **MSG-44 MUST** The device signs the six lines in file 03 with the key it uses for this world. The world then checks
  everything in IDN-39 and ACC-13. When one check fails, it answers `refused` with `account`, and doesn't say which one.
- **MSG-45 MUST** The app never goes on as a guest by itself when an account is refused (BRG-29).

## A place

```json
{ "type": "reserved", "crossing": "q0Zt3mJt5m1yq3l0Jx9T4wq0Zt3mJt5m1yq3l0Jx9T4", "ticket": "T1cK3tT1cK3tT1cK3tT1cK3tT1cK3tT1cK3tT1cK3t0", "seconds": 60 }
```

- **MSG-39 MUST** Each reservation takes one place until it expires or closes. The same place covers
  loading, arrival, disconnection and retries on every server. Count it once in `now`. Check and allocate
  atomically under MSG-26. Refuse with `full` when capacity runs out. For one verified (`iss`, `sub`) in
  this world, allow at most one live visit plus one pending reservation. Each needs a place. Refuse a
  second pending reservation with `full`. Only successful arrival replaces the old visit (ACC-15).
- **MSG-66 SHOULD** Limit concurrent guest places and new reservations by source network address across
  all replicas. Count pending and active places, use the actual connection or a trusted proxy, and refuse
  excess requests with `full`. Allow for shared networks, expire counters on release and never treat an
  address as player identity. Reserve no extra place for a retry.
- **MSG-8 MUST** The crossing number is a secret between the app and the world server. It opens the visit, so it is never
  given to the game page, shown to anyone or written in a log. Make each crossing number and page ticket independently
  with a secure random generator. Bind both to one visit and discard them on closure. A ticket never authorizes
  account changes, a connection takeover or an early reward.
- **MSG-9 MUST** A reservation lasts `seconds` on the world's clock. The world chooses a number from 30 to 300, so that a
  large game has time to load. A **first** `arrive` that comes at that moment or later is too late. The world frees the
  place without a message, and answers a later `arrive` with `gone`. Once the player has arrived, this clock doesn't matter
  any more. The world answers `gone` for every number that has run out, is closed or is unknown, without saying which.

## The game page

The app and the game page talk with the browser's `postMessage`. Every message has `"onewanko": 1`. A small
helper script can do this for the owner.

| Message | From | Other fields | Meaning |
|---|---|---|---|
| `ready` | Game | | I understand these messages |
| `hello` | App | `player`, `device`, `ticket` | Who comes in. `ticket` only for a world with a server |
| `loaded` | Game | | Loading is done. The player can be shown in |
| `leaving` | App | | The player is going. Apply your rule now |
| `left` | Game | `message` | One last sentence for the player |
| `open-bridge` | Game | `to` | Offer the player a bridge to this address |
| `finished` | Game | `message` | The game is over. Offer a return home |
| `ask` | Game | `id`, `permission` | Request one declared feature |
| `answer` | App | `id`, `permission`, `allowed` | Decision for this request and document only |

- **MSG-46 MUST** Use a distinct frame per visit and install the app listener before opening the game.
  In [web messaging](https://html.spec.whatwg.org/multipage/web-messaging.html) the game first listens for
  `hello`, then sends only `{"onewanko":1,"type":"ready"}` to its immediate parent with target `*`.
  A level 3 page sends this greeting before large downloads. It reports completion separately with `loaded`.
  This public greeting is the sole wildcard exception. The app checks source window, exact expected origin
  and phase on every message. It targets that exact origin for every reply. After a valid `ready` from a
  described game, send one `hello`. The game accepts the first valid `hello` only from its parent, pins
  that non-opaque HTTPS origin (MSG-1 permits local testing) and checks and targets it for all later traffic.
  Accept `loaded` only after `hello`. Ignore wrong, opaque, stale or replaced senders. On navigation cancel
  pending requests, clear grants and restart the handshake. Never put a ticket in a link or send it to a
  different origin. A parent message alone never authenticates a player.
  Give the game a fresh handshake after a verified same-origin reload. If a verified frame identity
  cannot be established, withhold the greeting and fail the load. Never send a wildcard reply.
- **MSG-60 MUST** Page messages are JSON-compatible objects with numeric `onewanko` equal to 1 and a
  string `type`. Apply MSG-6 to the UTF-8 bytes of compact `JSON.stringify` with no replacer. Allow only
  plain JSON data, no transfers or cycles. Bound processing before decoding deeply nested or oversized
  data. Meter all traffic from the game frame under MSG-31, including messages outside the current phase.
  Keep the counter across reloads. Use a bounded queue separate from trusted controls. On a size or rate
  breach, discard queued work, close the offending frame, revoke grants and release its visit if possible.
  Report the failure without disabling exit or closing another visit. Ignore other malformed page messages.
  `player` is the MSG-7 display name, `device` the passport class and `to` a world origin. For a valid
  string `message`, strip control and bidirectional override characters and keep its first 160 Unicode code
  points. A longer sentence alone never invalidates a reply within the byte limit. Attribute the text to the
  world and show its address with no active links. Only the visible, active game can send an actionable
  `open-bridge`, `finished` or `ask`. Treat `finished` as an offer to return home or leave (BRG-2).
- **MSG-65 MUST** After `hello`, an active page may send
  `{"onewanko":1,"type":"ask","id":1,"permission":"microphone"}`. Use increasing positive integer
  IDs starting at 1 for each document (MSG-7 range), one outstanding request. Respond once to a valid
  request with `{"onewanko":1,"type":"answer","id":1,"permission":"microphone","allowed":false}`,
  echoing the ID and name. Ignore stale requests and unmatched replies. Deny unknown, undeclared,
  unsupported or refused features. Only `microphone` and `camera` can be granted, separately. Require
  SEC-9 consent and enforce SEC-34 through [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy)
  or equivalent controls. A true answer allows a request to the platform. It cannot bypass platform consent.
  If a reload is needed, answer false first and offer a player-controlled reload. The new document must
  handshake and ask again. If that platform cannot isolate the grant, keep it off. On navigation, loss of
  active status or exit, dismiss the prompt and revoke access. Never deliver a pending reply to a new page.
- **MSG-47 MUST** The ticket says which visit this page belongs to. The page gives it to its own server, in whatever way the
  owner likes. The world accepts it as long as the visit is open, also after the page is loaded again. It can't be used in
  place of the crossing number.
- **MSG-48 MUST** At step 4, stop forwarding input to either game. Keep the destination at its full
  viewport size, on screen behind an app-owned loading layer. Never hide it with `display:none`, move it
  off-screen or suspend rendering. Keep cancel and exit usable. Release pointer lock and withhold keyboard
  and pointer input from both games until success or cancellation (BRG-8). Withhold gamepad input per frame
  where supported. If that is impossible, the app may deny [gamepad access](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/gamepad)
  for the whole visit. Direct gamepad reads that the platform cannot suspend per frame are outside this
  temporary input rule. The app must still stop forwarding its own gamepad events.
  If needed, hide the old frame to release pointer lock (MSG-10). Keep the destination visible behind the
  loading layer.
- **MSG-49 MUST** The game page of a world with a server sends `loaded` after `hello`. A simple page enters when a
  permitted load succeeds (MSG-58 and MSG-59).
- **MSG-50 MUST** Only offer the validated destination in app controls. Coalesce repeated offers while
  a prompt is open. Show its origin and apply the fresh-press and 500 ms rules of SEC-9 (BRG-2).
- **MSG-29 MUST** How a bridge looks and where it stands is up to the world that shows it. Only the player's own choice in
  the app starts a crossing.

## Arriving

```json
{ "type": "arrive", "crossing": "q0Zt3mJt5m1yq3l0Jx9T4wq0Zt3mJt5m1yq3l0Jx9T4", "attempt": 1 }
```
```json
{ "type": "arrived", "crossing": "q0Zt3mJt5m1yq3l0Jx9T4wq0Zt3mJt5m1yq3l0Jx9T4" }
```

- **MSG-63 MUST** Send the first `arrive` only after this visit's game has sent `loaded`. Keep the original connection
  if it is available. A lost connection during loading never authorizes early arrival. When the page is ready, start
  MSG-13 even if no connection exists. Count only actual sends in `attempt`. After a failed connection attempt
  retry after one second. For every opening attempt including the initial one, close a socket that has not
  opened within 5 seconds or by the applicable deadline, whichever is earlier. Ignore late opens. Before
  `reserved`, use the initial failure rule below. During recovery close the failed attempt before retrying.
  A transport loss during an established visit uses MSG-18. Only a new player choice starts a new visit.
- **MSG-11 MUST** After an unanswered `arrive`, open a new connection to the same world at 3 seconds. After a
  transport break, wait 1 second before connecting again. Send `arrive` with the same crossing number first on
  the replacement. Neither condition bypasses MSG-63's page readiness check for a first arrival.
- **MSG-41 MUST** Only `arrived`, `refused` and `ended` are answers to `arrive`. Nothing else proves that the player has
  arrived, and nothing else stops the 3 seconds.
- **MSG-12 MUST** `attempt` starts at 1 and goes up by one for each `arrive` of a visit. First the connection that got
  `reserved` owns the visit. After that, the connection with the highest attempt that the world has seen owns it. *Without
  this, an old `arrive` that reaches the world late pulls the visit back to a dead connection.*

| The world receives `arrive` with | What it does |
|---|---|
| A higher attempt than before. The first one to come in may be 2 or more | This connection now owns the visit, and gets `arrived`. If a different connection owned it until now, that one gets `ended` with `moved` |
| The same or a lower attempt, on the connection that owns the visit | It sends `arrived` again. Nothing else changes |
| The same or a lower attempt, on another connection | That connection gets `ended` with `moved`. The visit doesn't change |

- **MSG-24 MUST** Only the owner of a visit can leave or keep the visit alive. Nothing that happens on another connection
  changes the visit, also not when that connection closes or sends something broken.
- **MSG-42 MUST** Coming back changes nothing for the player. It is the same visit, with the same ticket. The world counts
  one arrival for each visit, however many times `arrive` comes in.
- **MSG-25 MUST** Track the newest connection for each of the old visit and the pending crossing separately. For each
  ignore all messages from superseded connections, including `ended`. An `arrived` must match the crossing number
  expected on that connection. An old-world reply can restore only the old visit.
- **MSG-10 MUST** The old world stays open, out of sight, until the player has arrived. The app keeps sending `ping` there.
  When a phone has too little memory for two games, the app may close the old page first. It tells the player before that
  going back then means loading again.
- **MSG-13 MUST** The app gives up 30 seconds after it **first tried** to send `arrive`, or sooner when the player wants to.
  The clock also starts when there is no connection to send it on, for example because the world stopped while the page was
  loading. Trying again or a new connection doesn't start this clock again. The app sends `leave` if it can, and closes the
  page and every connection of that crossing.
- **MSG-14 MUST** After `arrived`, show the new world immediately. For the old admitted visit, send
  `leaving` to its connected game page. Keep its ticket and connection live for the final save. The game
  finishes saving before replying `left`. Send `leave` to the old server only at the first valid `left`
  or 1.2 seconds after `leaving`, whichever comes first. Close the old frame and ignore late responses.
  The same order applies to an explicit exit. Skip the wait without a connected page and skip the server
  message without an owning socket. Cancelling an uncommitted crossing releases it immediately (MSG-13).
  Never disclose the other world's address.
- **MSG-26 MUST** A world that runs on several servers keeps one shared record for each crossing: its number, whether the
  player has arrived, the highest attempt, the owner, and when it ends. Checking and changing that record, and taking a
  place, is one step that nothing can come between.

| What happens | What the app does |
|---|---|
| `refused` or `ended` | Stops trying, shows the reason, and the player is back in the old world. When that one is gone, the connection-lost screen stays (MSG-57) |
| No `reserved` within 10 seconds of starting to connect | Abandon that initial connection and show that the world is closed. A 12-second challenge cannot extend this deadline |
| The connection closes before `reserved` | The same |
| The player cancels after `enter` but before `reserved` | Send `leave` on the entry socket if open. Stop the crossing immediately and ignore late answers |
| The page fails to load, misses the MSG-61 greeting deadline or the player cancels while it loads | Send `leave` on the owning socket if available, close the attempted page and stop retrying. Stay in the old world if available. Otherwise offer APP-24. The server frees the place on receipt or at expiry |
| The connection closes after `reserved` | Goes on loading, and sends `arrive` as in MSG-11. The reservation stays until it runs out |
| The old world disappears during the crossing | Goes on with the crossing. While the new page isn't loaded yet, the connection-lost screen is in front (MSG-56) |
| Both worlds are gone | Shows the connection-lost screen at once (MSG-56) |

- **MSG-56 MUST** When the old world is gone during a crossing (MSG-18) and the player can't be in the new one yet, the app
  shows the connection-lost screen **at once** (APP-24). That is so in each of these cases:
  - The new page isn't loaded yet. It makes no difference whether it is slow or frozen, because the app can't tell. The
    screen says that the new world is still loading.
  - The connection to the new world is closed.
  - An `arrive` got no answer within 3 seconds.

  Behind that screen the crossing goes on. The page may finish loading until the reservation runs out, and then the app
  gives up. When the new world has no working connection either, the app tries both for at most 30 seconds from that moment.
  When the clock of MSG-13 is already running, that one counts.
- **MSG-57 MUST** For a server visit, only `arrived` takes that screen away before the player has chosen. A simple
  page uses MSG-59. From the new world an `arrived` means that the
  player is there. From the old world it means that the player is back there, and the crossing goes on as usual until its
  clock runs out. A `refused` or `ended` **never** takes the screen away. The app adds the reason, stops trying that world,
  and goes on trying the other one as long as its own time lasts. When the player chooses first, the app stops trying, sends
  `leave` where it can, and ignores later answers. Otherwise the screen stays until the player chooses. Trying again is a
  new crossing with a new number.
- **MSG-61 MUST** While the old world is available, a level 3 destination must deliver a valid `ready`
  (MSG-46) before 30 seconds have elapsed from opening its frame at step 4. Measure from the first
  navigation request. At 30 seconds without a valid greeting, fail the load and stay in the old world.
  A [browser load event](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe#error_and_load_event_behavior)
  cannot substitute for the greeting. Ignore wrong senders and late greetings. A replacement document
  during loading needs its own greeting within the original limit. If the old world returns while
  awaiting `ready`, check the original deadline.
  After a valid greeting, while the old world remains available, wait for `loaded`, cancellation or load
  failure even beyond the reservation. The server always expires the place under MSG-9 and answers a late
  first `arrive` with `gone`. When the old world is gone (MSG-56), or on a first visit without an old world,
  use the advertised reservation duration from receipt of `reserved` as the local loading limit and show
  APP-24 on failure. Simple pages follow MSG-58 and MSG-59. MSG-13 governs once arrival is attempted.
  Losing both connections adds a joint 30-second ceiling. Use the earliest applicable deadline. Navigation,
  retries and screen changes cannot restart a clock.
  A confirmed return to the old world ends retries for that visit. A confirmed arrival in the new world ends retries
  for both. If the old world recovers first, a pending destination may still finish within its remaining time.
  If both successes are available together, prefer the live destination. Check the player's choice and deadlines first.
  A visitor's cancellation or an expired deadline takes priority over replies at the same instant. Close superseded
  attempts and ignore late success. Offer retry or another destination even when no directory is reachable.

## During the visit

```json
{ "type": "ping" }
```
```json
{ "type": "pong" }
```
```json
{ "type": "leave" }
```

- **MSG-64 MUST** Before `arrived`, a permitted `ping` gets `pong` without extending a reservation. Only a valid
  message permitted in the current phase counts as activity. An unrecognized type never restarts a timer. A
  duplicate `arrive` with the same or a smaller attempt can repeat the answer but cannot extend the visit.
  A closed transport alone never frees an unexpired slot. A valid owning `leave` does.
- **MSG-17 MUST** After `arrived`, the app sends `ping` every 5 seconds, and the world answers each one with `pong`. The
  world closes a visit directly after `leave`, or 30 seconds after the last activity under MSG-64, on the
  world's clock. At exactly 30 seconds the visit is already closed. A closed visit never opens again. Before `arrived`
  the reservation clock controls inactivity (MSG-9). A valid `leave` closes a reservation too.
  Schedule heartbeats independently of game rendering and throttled background page timers. If the platform
  suspends the app, check elapsed time on resume before accepting input. Apply MSG-18 using the missed
  deadline, never send a burst of delayed pings or assume a suspended visit is still valid.
- **MSG-18 MUST** After `arrived`, the app treats the connection as broken when it closes, or when it has heard nothing for
  12 seconds. It then comes back as in MSG-11, with the next `attempt`, for at most 30 seconds. That clock starts when the
  app notices the break, also when no `arrive` can be sent. A `refused` or `ended` stops this at once. The game page stays
  open meanwhile.
- **MSG-19 MUST** When coming back fails, the app shows the connection-lost screen (APP-24). When home is another world, going
  home is one more choice there. After `ended`, the app offers the same choices and shows the reason.
- **MSG-30 MUST** Once the player has left home, the app always offers the way home. Going home is a crossing like any
  other, with a new visit. When home is full or closed, the player stays where they are.

### Staying longer with an account

A confirmation lasts at most an hour. Someone who plays longer proves who they are again, in the same way as at the entrance:

```text
 App                                      World server
  |  renew  ----------------------------->  |
  |  <-----------------------------  prove  |     a new one-time number
  |  passport  -------------------------->  |     new confirmation, newest permission, signed again
  |  <---------------------------  renewed  |     or ended
```

```json
{ "type": "renew" }
```
```json
{ "type": "renewed" }
```

- **MSG-51 MUST** The app starts this well before the confirmation runs out (ACC-11), on the connection that owns the visit.
  `passport` holds the same passport text. The first signed line becomes `onewanko.renew.v1`. Sign the new
  challenge and the new confirmation fingerprint in the corresponding lines of BRG-30. *So what was signed for entering can never be used for renewing, and the other way round.*
- **MSG-54 MUST** The world checks everything in ACC-13 again, with the new one-time number. It also checks that the service
  (`iss`), the player (`sub`) and the key are the same as when the visit began. A new operator of the same service is fine,
  with a right and newer permission. When everything is right, the end of the new confirmation counts from then on, and the
  world sends `renewed`. When one check fails, it ends the visit with `account`.
- **MSG-55 MUST** A new `renew` or a replacement owning connection makes an earlier one-time number worthless. Without an answer within 3
  seconds, the app treats the connection as broken (MSG-18) and starts again with `renew` after coming back. Until
  `renewed`, the end of the old confirmation still counts.
- **MSG-52 MUST** When a confirmation runs out without a new one, the world ends the visit with `expired`. The app then
  follows APP-20. Only an explicit choice and a world that accepts guests can begin a new guest visit.

## When each message is allowed

| Moment | The app may send |
|---|---|
| A new connection | `enter` or `arrive` first. If neither arrives before 10 seconds from opening, the world closes that connection. An invalid first message follows MSG-22 |
| After `enter`, before `reserved` | `leave` cancels this pending entry, including while a proof is being checked |
| After an entry `prove` | `leave` remains valid. The app may also send `passport` once for that challenge |
| After `reserved` | `arrive`, `ping`, `leave` |
| After `arrived` | `ping`, `renew`, `leave`, and `arrive` with the same crossing number. `passport` only after a `prove` |

On receipt of an entry cancellation, the server cancels pending work on that socket, invalidates its
challenge and closes the socket. Serialize cancellation with reservation (MSG-26). If cancellation wins,
never create a place later. If reservation wins, apply the owning `leave` and release it (MSG-24).
Neither case affects an earlier visit or permits a late reply to restart the crossing.

## Saying no

```json
{ "type": "refused", "reason": "full" }
```
```json
{ "type": "ended", "reason": "closed" }
```

Until the world has sent `arrived` on a connection, it says no with `refused`. After that it uses `ended`. There is one
exception: `moved` always comes in `ended`, also on a connection that never got `arrived`. Both are the last message, and the
world then closes the connection. The app treats them the same.

| Reason | When | What the player reads |
|---|---|---|
| `full` | Before `reserved` | This world is full right now. |
| `version` | Before `reserved` | This app and world share no supported crossing version. |
| `feature` | Before `reserved` | This app can't show this world yet. |
| `guest` | Before `reserved` | This world needs an account. Guests can't enter. |
| `account` | Before `reserved`, or while renewing | Your account could not be confirmed. Try again. |
| `avatar` | Before `reserved` | This world can't show your character. Choose another one to enter. |
| `banned` | Always | This world doesn't let you in. |
| `closed` | Always | This world is closed right now. |
| `gone` | After `arrive` | That took too long. Try crossing again. |
| `expired` | After `arrived` | Your account confirmation ended. Sign in again. |
| `invalid` | After a broken message | Something went wrong between this app and this world. |
| `moved` | A newer connection owns the visit | Nothing. The app goes on with the newer connection |
| `elsewhere` | The same account came in on another device | You are in this world on another device now. |

For a reason it doesn't know, the app says "This world doesn't let you in right now."
For `account` and `expired`, offer a separate guest visit only if the current description permits guests
and the player explicitly chooses it (APP-20). Never switch modes on a retry.

## Why a place can stay taken for more than a minute

The app gives up after 30 seconds. Its last `arrive` may still be on its way then, and closing a connection doesn't call it
back. When the player had already arrived, that late message keeps the visit alive once more:

| Seconds after the first `arrive` | What happens |
|---|---|
| 0 to 24 | The world gets every `arrive`. All its answers get lost |
| 27 | The app sends its last `arrive`, and it gets held up |
| 30 | The app gives up. The player is back in the old world. The `leave` gets lost |
| 35 | The last `arrive` reaches the world. The visit stays open |
| 65 | The world has heard nothing for 30 seconds and frees the place |

This is allowed. The player isn't in two worlds, because the app sends nothing more to the new one.

## All the times in one place

| What | Time |
|---|---|
| Reading `bridge.json` | 5 seconds |
| Opening a socket | At most 5 seconds, within the current deadline |
| From starting to connect until `reserved` | 10 seconds total |
| The first message on a new connection | 10 seconds |
| A one-time number | 12 seconds |
| Server reservation | 30 to 300 seconds. Bounds local loading only under MSG-61 |
| Opening the level 3 frame to valid `ready` while the old world is available | Less than 30 seconds. This limit does not apply to `loaded` |
| Waiting for one answer to `arrive` | 3 seconds |
| Waiting after a break | 1 second |
| Trying to arrive, from the first try, also without a connection | 30 seconds |
| Trying to come back, from the moment the break is noticed | 30 seconds |
| `ping`, after `arrived` | Every 5 seconds |
| The app hears nothing after `arrived`: broken | 12 seconds |
| The world hears nothing from the owner after `arrived`: closed | 30 seconds |
| `leaving`, until the page is closed | 1.2 seconds (BRG-20) |

## Tests

- There are two worlds with a server, A and B, at two different addresses. Each has a page that sends `loaded` after 1 second,
  and a server that counts arrivals, visits and places. The reservation is 60 seconds.
- Every test starts fresh, with the player in A, going to B. A is home. Unless specified otherwise, use 50 places
  for these tests. Each owner sets the actual capacity of their world (WLD-19).
- Measurements of real network events allow a one-second observation tolerance. Deadline comparisons use an injected
  clock for boundary tests. Do not grant extra validity at the exact expiry time.
- Unless the test changes it, server state survives a transport outage. Closing a socket alone keeps the reservation or
  visit under MSG-9 and MSG-17. A restarted server that lost the record replies `gone`.

### Crossing

| # | What goes wrong | What must happen |
|---|---|---|
| 1 | Nothing | To B and home again. Each old place is free within a second after the old world gets `leave` |
| 2 | B is full | The player reads why, and is back in A |
| 3 | B no longer speaks the version in its description | Refused with `version` |
| 4 | The first `arrive` gets lost | The player arrives, once |
| 5 | The first `arrived` gets lost | The app tries again after 3 seconds, and arrives. B counts one arrival |
| 6 | Every answer after `reserved` gets lost, and `leave` too. B gets every `arrive` at once | The player is back in A 30 seconds after the first `arrive`. B frees the place 30 seconds after the last `arrive`, so before second 60 |
| 7a | Cancel after `enter` while B is processing it. Repeat with `reserved` in flight, then while the page loads | Stay in A in each case. B accepts `leave`, cancels pending work or frees the reserved place on receipt. Check within one second. Late replies do nothing |
| 7b | Every `arrived` gets lost, and the player stops after 5 seconds | Return to A immediately. Send `leave` if possible. B frees the visit on receipt or at expiry |
| 8 | The first `arrive` gets lost. The second takes 8 seconds, so it comes after the third | The third connection gets `arrived` and keeps the visit. The second gets `ended` with `moved`, and the app ignores that. One arrival |
| 9 | A stays connected. B reserves 60 seconds, sends `ready` promptly and sends `loaded` at second 61 with its socket open | Send the first `arrive` then. B has freed the slot and refuses with `gone`. Stay in A |
| 10 | The app crashes without `leave` | The world frees the place 30 seconds after the last message, not sooner |
| 11 | The connection breaks after `arrived`, and nothing gets through for 2 seconds | The same visit and the same ticket. The page stays open. B counts one arrival |
| 12 | A stops while B is loading. Delay B's arrival confirmation by one second | The screen appears immediately, says loading while needed and stays until B confirms arrival |
| 13 | B's server goes silent during a visit. No answers come on new connections either, and nothing is closed | The app shows the connection-lost screen 42 seconds after the last message, with home as one more choice |
| 14 | B runs on two servers. The first server gets the first `arrive`, but its `arrived` gets lost. The second `arrive` reaches the other server | The other server sends `arrived`. If the first connection is still open, it gets `ended` with `moved`. One arrival, one place |
| 15 | An old `arrived` comes after the player has crossed to a third world | It is ignored |
| 16 | A test client queues `leave` on the first socket. Process it only after a higher `attempt` owns the visit | The new connection keeps the same visit and place |
| 17 | Only the third `arrive` reaches the world | The player arrives, once |
| 18a | Both worlds close their connections after `reserved`. The already downloaded page still sends `loaded` at one second. No server connection succeeds | The connection-lost screen is there within a second. The app stops trying 30 seconds later. The screen stays |
| 18b | As in 18a, but A retained the visit and confirms reconnection after 10 seconds. The player has chosen nothing | The screen goes away. When the crossing is given up, the player is in A |
| 18c | As in 18a, but after 5 seconds the player chooses a third world | The player arrives there. Nothing that A or B sends later changes that |
| 18d | Freeze B's game page for at least four seconds while its server stays up. Disconnect A during the freeze | App controls remain responsive. The connection-lost screen appears within one second and accepts a choice during the freeze |
| 18e | B sends `ready`, receives `hello` and freezes before `loaded`. B's socket stays open. Then A stops | The connection-lost screen appears within one second. The app gives up B at reservation expiry. The screen stays |
| 18f | As in 18a, but B is back after 5 seconds and answers `arrive` with `gone` | The screen never goes away, and now shows the reason |
| 18g | As in 18f, and A is back 5 seconds after that, while the app is still trying it | The player is in A, and the screen goes away |
| 18h | First arrival sent at second 0. Suppress all confirmations until both worlds become unavailable at second 12. Deliver a held success at second 30 | Give up at second 30. Neither connection can revive the abandoned crossing |
| 18i | A is gone. B loads at second 10, then receives a cancellation just as its confirmation reaches the app | The player's choice wins. Close B and ignore its reply |
| 19 | The player is in B and goes home, but A is full | The player reads why, and stays in B |
| 20 | As in 6, but the last `arrive`, sent at second 27, takes 8 seconds | Back in A at second 30. B frees the place at second 65, and counts one arrival |
| 21a | One place is left in B, and two apps ask for it at the same time | One gets in. The other reads that B is full |
| 21b | B has one place. Its player loses the connection, and another player asks to enter before they are back | The other reads that B is full. The first one comes back |

### Messages, pages and descriptions

| # | What is sent | What must happen |
|---|---|---|
| 22 | A `ping` with an extra field, 8,192 bytes in total, and then one with 8,193 | The first works. After the second, `ended` with `invalid` |
| 23 | 100 `ping` in one second | `ended` with `invalid` |
| 24 | A message of an unknown type | Ignored. The visit goes on |
| 25 | `ping` as the first message on a new connection | `refused` with `invalid` |
| 25a | Open a socket and send no message for 10 seconds | The server closes it at the deadline. No place was taken |
| 26 | A description with `enter` on another host or port | The app refuses, and opens no connection |
| 27 | `enter` with port 443 written out | Works like the address without it |
| 28 | A redirect, a file that is too big, or one that stops halfway | "This world is closed", within 5 seconds. Each is tested by itself |
| 29 | The player passes a bridge without choosing it | The other world receives nothing |
| 30 | B's page sends the app to another site while it loads | That site gets no `hello` and no ticket |
| 31 | B's page sends `open-bridge` ten times | The player is asked, and nothing opens by itself |
| 32 | The page is loaded again during the visit | It gets the same ticket, and its server knows the player |
| 32a | An explicit plain link, then a broken server description in a separate run | First opens without identity, permissions or a ticket. Second fails without a fallback |
| 32b | A hidden page sends a bridge offer. Another frame from the same origin claims to be ready | Ignore both. No ticket leaks |
| 32c | A simple described page loads without a greeting, then a second page sends valid `ready` | First receives nothing. Second receives one `hello` with no ticket |
| 32d | The chosen directory becomes unreachable and the operator of the original network is offline | Either independent guest world is reachable by direct address |
| 32e | On a first visit the destination refuses entry | Show the reason and the app's choices without assuming a home exists |
| 32f | Restore A's visit and deliver both reconnection to A and arrival in B in the same processing turn before the deadline | Commit B once, stop A and ignore stale replies |
| 32g | A disconnects during loading. The test client sends `ping` on B's reservation socket one second before expiry, before any `arrive` | B answers `pong`. The reservation still expires at its original boundary |
| 32h | Use a described game with no configured app origin. A sibling sends a fake greeting first | Only the parent and intended frame finish MSG-46. Only the public `ready` uses a wildcard |
| 32i | Open a level 2 form game with a pointer-lock control behind the loading screen | Embedding works with a full viewport, SEC-33 flags and input handling under MSG-48. After entry the player can submit the form, request pointer lock and always exit |
| 32j | While reconnecting an established visit, stall the first socket opening. Let the next open immediately | Close the first at second 5 of that attempt. Start another one second later within MSG-18. Ignore the late open |
| 32k | Exit a live visit. The old page saves, then replies at 1 second with 161 printable code points. On the next exit withhold `left` | First save succeeds before `leave`. Show 160 points with origin, no active links. Second `leave` at 1.2 seconds |
| 32l | Have the active frame deliver 31 small unknown messages at one instant with a full bucket. Re-enter and send an 8,193-byte object | Each violation closes just that page. Exit stays usable. No popup or inherited grant |
| 32m | A computer reads devices `["headset","computer"]`, then `["headset"]` alone. Check version selection separately with supported and advertised `1.9`, `1.10` in reversed orders | First device set matches and second does not. Pick `1.10` by numeric order. No implicit match between `1.0` alone and `1.1` alone |
| 32n | Active level 2 page asks for undeclared camera, then declared microphone. Press approve at 0.2 seconds, decline at 0.6. Reload and replay the answer | Two matched denials, no capture. Early press and stale answer have no effect |
| 32o | Limit a guest source to two places. Open one visit and reserve another from that source. Try a third, then cancel the second | Third refused as full. Retry of the first takes no new place. Cancellation restores capacity |
| 32p | Deliver a bridge prompt under a held key. After 500 ms release it and make a new press. Delay `loaded` | Only the new press confirms. Check input under MSG-48 and record the gamepad policy. App exit always works |
| 32q | Offer the same valid avatar URL to two viewers from an empty world cache, then offer a different file with a bad digest | One fetch from the world for the valid file. Neither viewer contacts the supplied host. Bad content uses the fallback |
| 32r | Keep the app running in a background tab for 20 seconds, then simulate suspension past the entire reconnect deadline | Regular five-second pings while running. After suspension, no burst or revived visit. Show recovery choices |
| 32s | Keep A connected. B reserves 60 seconds but forbids framing and never sends `ready`. In a fresh attempt block the socket opening | First, fail at 30 seconds from frame opening, send `leave` and stay in A without fallback. Second, close the unopened socket after 5 seconds |

### Accounts

| # | What is tried | What must happen |
|---|---|---|
| 33 | A good passport and confirmation. On fresh connections cancel after `prove` and while the server checks `passport` | The first entry preserves the ID. For each cancellation, accept `leave`, invalidate the challenge and keep no place on that connection |
| 34 | The same passport again, on a new connection | Refused with `account` |
| 35 | A passport made for A, sent to B | Refused with `account` |
| 36 | One letter of the name is changed on the way | Refused with `account` |
| 37 | A confirmation for another key, with a signature by the connecting device's own key | Refused with `account` |
| 38 | A confirmation that has run out, or one from a service that B doesn't name | Refused with `account` |
| 39a | `renew`, and then everything right | `renewed`. The visit goes on past the end of the first confirmation, with the same ID |
| 39b | `renew`, and then the `passport` message from the entrance or from an earlier `renew` again | `ended` with `account` |
| 39c | `renew` after a new operator took over, with the new permission | `renewed`, with the same ID. With the old permission after that: `ended` with `account` |
| 39d | `renew` with the good confirmation and key of another player | `ended` with `account` |
| 39e | `renew` with the right player but another key | `ended` with `account` |
| 39f | `renew` on a connection that was replaced | Nothing changes for the visit |
| 39g | The connection breaks between `prove` and `passport` | After coming back, the app starts again with `renew`. The old number doesn't work |
| 40 | Confirmation expires without renewal on a guest-enabled world | `ended` with `expired`. Offer separate guest play, never enter automatically |
| 40a | The world trusts both services in the [authority example](examples/authority.json). Substitute its second permission for the valid account example | Refuse with `account` even though the operator and permission number match |
| 40b | On an accounts-only world, keep a live visit and one pending reservation for that same player. Ask for another, then cancel the first reservation and let the visit expire | Excess reservation refused with `full`. Active visit survives until expiry. No guest offer |

## How two teams show that it works

Use the same saved edition and independent implementations. Each team builds one app and one world from the
written rules without sharing implementation code. Run the first stage with two apps, two level 3 worlds on
separate servers and a bridge usable in both directions. Each accepts guests. Enter directly without a directory,
account service or library. A small test relay drops, delays or reorders only the named messages. For each test with
letters run **every** applicable letter separately. A range includes its endpoints.

| Stage | Tests | Required runs |
|---|---|---|
| Guests | 1 to 20 and 29 to 32s | Each app starting in each world, four combinations per case subject to the 32o and 32q exclusions below |
| Guests | 21a and 21b | Both apps together, once per destination |
| Guests | 22 to 25a | Test sender against each world |
| Guests | 26 to 28 | Test server against each app. Run all three variations of 28 separately |
| Accounts | 33 to 40b | Each app starting in each world, including every renewal case |
| Accounts | 41 to 66 and the handover checks in [10](10-account-messages.md) | Run separately against the account implementation |

The guest matrix has 62 cases and at most 232 runs. The four-way group contributes up to 208 runs, the two
capacity cases four, the sender checks ten and the description checks ten. Assess 32o and 32q separately for
each destination. Run 32o only where the world implements the MSG-66 guest source limit and 32q only where it
uses BRG-14 avatars. For an absent feature mark its two app combinations `not offered` and subtract those two
from the required total. This gives 224 to 232 required runs. Do not count an omission as a pass or failure.
A feature offered but untested still blocks the stage. The account crossing stage adds 16 cases across 64 runs.
These counts describe planned checks. Only observed results count towards passing.

A and B name roles. Swap them when reversing direction. Use a second server for B with shared visit state for 14.
For 15 and 18c use a temporary third destination at another origin. For 32a and 32c provide the simple pages as
fixtures. For 32e start with a new app session with no home, targeting the named destination in each direction.
For 18d use a real game page and record the app and game sites, process isolation, browser, platform and measured
delay. A simulated timeout cannot pass. Test a same-site URL separately and verify refusal before framing.
For 7a pause admission before allocation, then use the relay to delay `reserved` in the second substep.
For 16 and 32g use a test client alongside each app and destination combination. It controls the test sockets
and originates the named message. The relay never invents messages. For 16, queue the old socket's
`leave` at the server before processing the replacement `arrive`. Defer handling that `leave` until the
new owner is installed. Check the successor with a `ping`. For 32g, hold `loaded` back and verify the
server's place count at expiry. Production apps need no test-only behaviour.
For 32h through 32s run each applicable substep with a fresh visit. Use a separate fixture for level 2.
For applicable 32o runs provide three clients and a two-place source limit. For applicable 32q runs instrument
the avatar host, world and two viewers. For 32s use the MSG-61 `ready` deadline even if the browser reports
a normal load. No browser error event is required.
Use the clock in the authority example for 40a with both services independently trusted.

Measure loading, lost replies, cancellation and recovery on fast and slow connections. Use the deadlines in MSG-9,
MSG-11, MSG-13, MSG-17, MSG-18, MSG-56 and MSG-61. Changing a deadline requires a new draft.

Record the draft label, app and world versions, conditions, measured times and result of each case. Omit player data,
tickets, crossing numbers and confirmations. Record `not offered` only for the exclusions above. Mark other
unrun cases as untested. A stage passes only after every required combination passes. The guest stage stands
alone. It does not certify accounts, libraries or lists.

Earlier drafts were exercised in simulations. Independent real-world interoperability remains to be demonstrated.
