# 01 Vision

## The problem

People can now build games quickly, often with AI. Getting them played is the hard part. Stores have gatekeepers, and the
large platforms own the players, the rules and much of the money. A world built there can't leave.

## The idea

Worlds should connect the way web pages do. Anyone can make one, host it anywhere, and link it to others. The link is a
bridge you walk through with your own character.

| The web | Onewanko |
|---|---|
| Web page | World |
| Link | Bridge |
| Browser | App |
| Web host | World server |
| Search engine | List of worlds |

## What must stay true

- **VIS-1 MUST** No single server, website or company is needed for the network to work. Two independent worlds can accept
  guests by address even when the original operator, lists and libraries are offline. A world may depend on services it
  chooses. An account that still depends on the original operator is subject to IDN-47.
- **VIS-2 MUST** The protocol is open. Anyone can write an app, run a world, run a list or copy a library without asking.
- **VIS-3 MUST** A world belongs to its creator. They choose its rules, appearance and host. They can change hosts while
  keeping the same public address (WLD-18). A change of address creates a new world in this version.
- **VIS-4 MUST** A player's identity belongs to the player. A recovery service can help them get back in, but they can
  switch to another one and take their account along.
- **VIS-5 MUST** A player can always leave a world. A world can apply its own rule for leaving early, such as a lost run,
  but can't hold the player.
- **VIS-6 MUST** Entering a world is as easy as walking. Players don't install each world, and don't need to understand
  keys, servers or fingerprints.
- **VIS-7 SHOULD** Making a world is possible for someone who isn't technical, including with the help of AI. These rules
  are written so that an AI can follow them.
- **VIS-8 MUST** Nothing is ever called "guaranteed safe". A review covers one exact version and says so.
- **VIS-9 SHOULD** The same world works on a computer and a phone where its creator says it does. Worlds say which devices
  they support.
- **VIS-10 MUST** These rules are only about the network: how worlds connect, how a player crosses, accounts and recovery,
  the shared library, and lists of worlds. What happens inside a world is up to its owner: how people move, fight, trade or
  talk there. The owner is also responsible for it. How an app looks and works is up to its maker, as long as it follows
  these rules.

## What happens when a player crosses

A host is the computer or service that makes a game available. Two creators can rent space on the same computer.
Each can also run a game somewhere else. If a player follows a bridge from the first game to the second, the player's
app connects directly to the second game's address. The first game has no duty to carry its traffic or run its code.
Once the crossing succeeds, the first game gives up the player's place (BRG-26).

## Scope

- The app opens the owner's game in an isolated space. An installed game needs a compatible entry point to participate.
- Signatures and fingerprints work without a blockchain or a coin.
- Each world decides what it saves. A bridge alone transfers no money, items or rights.

## The hard part

The technology has been shown to work in pieces elsewhere. Getting people to build worlds worth visiting is harder. When a
rule makes things safer or neater but makes building a world much harder, that cost has to be weighed.
