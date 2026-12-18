# 02 Worlds and servers

## Four ways to take part

A creator starts simple and adds more when they want it.

| Level | What the creator does | What players get |
|---|---|---|
| **0 Link** | Nothing. A web game with an https address | The game opens in a locked box. Some websites don't allow that |
| **1 Described** | Adds a `bridge.json` file | Name, picture and supported devices are shown |
| **2 Connected** | Uses the page messages in file 09, for example with a small helper script | The game knows the player's name, can apply a leaving rule and open bridges |
| **3 With a server** | Also runs a server that speaks the messages in file 09 | There is a place for you before you cross. A returning account can be recognized. Short breaks don't end a visit |

At every level the world is the owner's own game, made in the owner's own way, and shown in a locked box. These rules only say
how it joins the network. Levels 0 to 2 are called **simple worlds** in file 09.

Later there may also be **streamed worlds**, which the app draws itself from shared assets, so that a world can be very large
and needs no box. That needs a common way to describe what is in a world. It will be a separate, optional document, and no
world needs it to join. Where these files say "boxed world", they mean levels 0 to 3.

## Who runs what

- **WLD-1 MUST** Each world runs on a server its owner chooses. Several worlds may share a physical host or
  provider. Each world has its own address (WLD-8) and runs in isolation. A bridge points to the destination without
  giving either world the right to run code in the other. In version one, visitors neither host worlds nor relay traffic for others.
- **WLD-2 MUST** What a world says counts only in that world. No world can change an account, a save or an item anywhere
  else. How a world keeps its own game honest is up to its owner.
- **WLD-3 MUST** Each world controls any progress, items or money it saves. Only that world can restore them. A bridge
  makes no guarantee that a guest has a save, or that a world will stay online. A world may offer an export under
  its own rules. Version one provides no automatic migration of saves when a world closes.
- **WLD-4 MUST** The network carries no video. How a game is drawn is up to its owner.
- **WLD-5 SHOULD** A server checks every message, cuts it to size, and limits how often messages come.
- **WLD-6 MAY** A busy world can run several copies of itself side by side.
- **WLD-19 MUST** The owner of a world sets how many players fit in it. The protocol sets no number for this. When no place
  is left, the world says so and the player stays where they are.
- **WLD-20 MAY** A world says in its description how many players fit and how many are there now, for example `"players": {
  "now": 35, "max": 200 }`. The app shows this when available in the preview or after the player chooses to contact the world (MSG-4). It is the world's own claim, and can be out of
  date.

## Address

- **WLD-7 MUST** A world has an `https://` address. Plain `http://` is only allowed on the same computer, for building and
  testing.
- **WLD-8 MUST** Each world has its own origin. Two paths on one origin count as one world. A web app must
  occupy a different site from every world it opens (SEC-33). Unrelated owners must also use separate sites
  for their worlds. Only worlds under one owner or in a local test may share a host on distinct ports.
  Ports do not isolate [cookies](https://www.rfc-editor.org/rfc/rfc6265#section-8.5). Never use them as a trust boundary.
- **WLD-18 MUST** In version 1, a world **is** its address. Permissions, saves and player IDs belong to that address. The
  live connection uses the same host and port. The owner can move servers while keeping the same origin. A new
  origin is a different world. Account links, permissions, badges and saves do not transfer automatically.
- **WLD-9 SHOULD** `later` A world also has a key of its own, so that it can move to another address without losing its
  bridges, reviews or players.

Until WLD-9 exists, whoever takes over a lost domain also takes the world's place. Owners have to look after their domain.

## The world's description

Every world above level 0 serves `/bridge.json` at its origin. The entry page for a described world is `/`.
A direct link to an ordinary game (level 0) is a separate, explicit choice (MSG-58).

```json
{
  "name": "My World",
  "description": "One or two sentences.",
  "creator": "Your name",
  "devices": ["computer", "phone"],
  "age": "everyone",
  "permissions": [],
  "cover": "cover.png",
  "color": "#e2683c"
}
```

| Field | Rule |
|---|---|
| `name` | Required. 1-40 characters |
| `description` | At most 160 characters |
| `creator` | At most 40 characters. Not proven, see IDN-12 |
| `devices` | Required. A nonempty array of distinct names, each 1 to 40 ASCII letters, digits or hyphens. Known names are `computer`, `phone`, `windows`, `mac`, `linux`, `android`, `ios` |
| `age`, `permissions` | Both required. Audience label (1-40 characters) and up to 16 distinct permission names (1-40 characters each) |
| `cover` | Optional relative PNG or JPEG path at the world's origin. Apply LST-5 and LST-8 limits to list copies |
| `color` | Six-digit color code |

For a world with a server, [09 Messages for crossing a bridge](09-crossing-messages.md) defines the full entry description.
Here is an example of the extra fields on a world that also uses an optional library and list. Worlds with a description
state their audience in `age` under SEC-24. List their permissions in `permissions` (empty if none). Add `lists` only
when seeking publication. A list entry can never replace the live description.

```json
{
  "protocol": ["0.6"],
  "enter": "wss://world.example/enter",
  "libraries": ["https://library.example"],
  "lists": ["https://list.example"],
  "accepts": { "guests": true, "accounts": [] }
}
```

The optional `libraries` field names sources of public assets, up to 16 distinct HTTPS origins. It cannot add a trusted
key, mandate a download or authorize a permission. See [05 Asset library](05-asset-library.md). The optional `lists` field
is for publishers who want to submit a world to a list (WLD-22). Neither field is needed to cross a bridge.

- **WLD-10 MUST** Validate the original description before displaying anything (MSG-2). Count Unicode code points.
  Reject a missing required field or an out-of-range value. Ignore unknown fields. Display text as plain text, remove
  hidden characters for display and shorten labels only for layout. Never rewrite addresses, keys or permission names.
  For device matching, compare exact names. Ignore well-formed unknown names. If none of the known names
  fits, explain that the device is unsupported and stop before opening a connection. A list may still show
  the world to players on other devices. Malformed entries invalidate the description.
- **WLD-11 MUST** A server world lists each crossing version it accepts, including any older versions it
  still supports. Select a common version under MSG-20 before sending any passport.
- **WLD-12 MUST** A world lists every permission it may ask for. The app refuses any that isn't listed.

## Being online

- **WLD-13 MUST** After an entry attempt times out, the app reports the failure. The player stays in the old world if
  available. If neither world is available, use APP-24 and MSG-56. A bridge preview never probes a world.
- **WLD-14 MAY** `later` A world can offer an offline mode, made from what is already on the player's device.

A world lives as long as someone keeps it running. The network can't promise more than that.

## Finding worlds

- **WLD-15 MUST** Anyone can run a list of worlds. Players choose which lists their app uses, and can add or remove them.
- **WLD-16 MUST** A list holds descriptions, addresses and small cover pictures, never the worlds themselves. It serves the
  pictures itself, and the app keeps copies.
- **WLD-17 MUST** A player can enter a world that is on no list, by its address. It is shown as not reviewed.

### Who can find a world

A list is a directory a player chooses. It can be as small as one club's catalogue. A creator can submit a world to
several lists or just share its address. Players can use another list even if the first one disappears.

- **WLD-21 MUST** An app treats one world origin as one destination, even if ten lists mention it. The app shows which list
  made each claim, keeps different opinions separate and labels paid placement. No list grants a permission, proves who owns
  a name or decides who may play.
- **WLD-22 MAY** A creator may request inclusion by naming a list in `bridge.json` and submitting the world's address. A
  list can decline, with a reason and a way to object. Removal from a list removes only that listing.
- **WLD-23 MUST** Browsing a list contacts no listed world. Covers come from the list. On selection the app checks the real
  destination and asks again for a material change (BRG-28). A world that no longer answers must never be replaced silently
  with a different one.

[12 World lists](12-world-lists.md) gives the exact publication, browse, update and withdrawal steps.
