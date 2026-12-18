# 06 What every app must do

An app is the program a player uses to visit worlds. Anyone can make one: a website, a program for a computer, a phone app.
How it looks, what it costs and which extras it has is up to its maker. These rules hold for all of them, because worlds and
players depend on them.

Most of what an app must do is in the other files: crossing a bridge in [03](03-bridges-and-passport.md) and
[09](09-crossing-messages.md), keys in [04](04-identity-and-signing.md), the locked box and permissions in
[07](07-security-and-permissions.md). This file has the rest.

## Open to every app

- **APP-2 MUST** A world doesn't refuse an app because of who made it. Anyone can build an app that follows these rules.

## Safe for the player

- **APP-3 MUST** Opening a world or following a bridge never starts a program on the player's device outside the box.
- **APP-8 MUST** An app never loads anything from a world behind a bridge before the player decides to cross.
- **APP-14 MUST** An app that keeps copies of files never tells a world which ones it has. It doesn't promise that a world
  can't guess something from how fast things load.
- **APP-15 MUST** A boxed world's code runs only inside the box described in [07 Security](07-security-and-permissions.md).

## When the connection is bad

- **APP-18 MUST** For a level 3 visit the app tries to reconnect for up to 30 seconds from detecting a break (MSG-18).
  The world releases an inactive place 30 seconds after its last accepted message (MSG-17). These timers can end at
  different times. Reconnecting never extends a confirmation (IDN-33).
- **APP-24 MUST** Every app has a **connection-lost screen**. It says that the connection is lost and offers three things: try
  again, choose another world, or enter the address of a world. The app shows it as soon as it notices that the player has
  no world left to be in. During a crossing apply MSG-56 immediately. During an established visit use MSG-18 and MSG-19.
  No home world, directory or account is required. How the screen looks is up to the app's maker.
- **APP-25 MUST** That screen belongs to the app, not to a world. It is ready before the player enters the first world, so
  that it also works without internet and when a game freezes. No world can open, change or cover it.
- **APP-20 MUST** When a confirmation expires, an operator stop is verified or the authority check goes stale
  (ACC-39 and ACC-40), stop account play. If that world accepts guests, offer a separate
  temporary visit and wait for agreement (MSG-52). Otherwise explain that the world needs an account and offer the way
  out. A guest has no access to account saves.
