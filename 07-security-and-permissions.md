# 07 Security and permissions

## The starting point

Nobody can check everyone's code, and the network doesn't depend on it. Every world is treated as if it might be harmful,
including reviewed ones. It runs in a box that limits what it can do.

Players shouldn't have to ask themselves at every bridge whether a world is safe. The app protects them by default.

## What a harmful world or person could try

| It tries to | What stops it | What remains |
|---|---|---|
| Read files or start programs | The box gives no access to either | A mistake in the box itself. Updates matter |
| Steal the player's identity | The key is never given to a world | Tricking the player into typing secrets |
| Take over an account by recovery | Guest play only, warnings, a 3-day wait and a second code | Someone who can read both codes, 3 days apart, and goes unnoticed |
| Use a stolen, unlocked phone | Changing a protected account needs a fingerprint, face or PIN | The thief can play as the owner until the phone is removed, and can take an account that was never protected |
| Use a device that was removed | A confirmation lasts at most an hour | Up to one hour |
| Crash or slow down the computer | In streamed worlds, limits on everything the app loads | In boxed worlds, only the browser's own limits |
| Use the computer to mine money | The same limits, and closing the world | Small amounts may go unnoticed |
| Listen through the microphone | Off until the player allows that world | Whatever the player says after allowing it |
| Learn where the player lives | Nothing in version 1 | The world sees the internet address, which shows roughly where the player is |
| Follow the player between worlds | Separate IDs and keys, server copies of avatars | A personalized bridge address, display name, avatar, internet address or timing can still link visits |
| Pretend to be another world or the app | Name and way out are drawn by the app | Look-alike names |
| Attack through a model or picture | Checks before loading | Unknown mistakes in the loaders |
| Cheat or harass other players | Server rules, blocking, reporting | It can't be fully prevented |

## Two kinds of worlds, two levels of protection

- **SEC-27 MUST** Before entering, the player sees which kind of world it is. The app never claims a protection that it
  can't enforce there.

| | Boxed world | Streamed world (`later`) |
|---|---|---|
| What it is | Someone's web game, shown in a locked box | A world drawn by the app itself |
| Can it read files or the player's key? | No | No |
| Can it contact other servers? | **Yes**, like any website | No |
| Can the app limit memory and downloads? | Hardly | Yes |
| Can the app hide a blocked player? | **No**, the game draws its own chat | Yes |
| Does it learn who the player is? | Only the name they typed. With a server and an account, also the player's ID for that world | The player's ID for that world |

## The box

- **SEC-1 MUST** A world can't read files, start programs, or see the app, other worlds or other websites.
- **SEC-2 MUST** A world can't open windows or cover the way out.
- **SEC-33 MUST** Isolate games from app storage, signing, trusted controls, native bridges and each other.
  A web app runs on a different site from each game. Compare registrable domains using the public suffix
  list including private suffixes. Changing only the scheme, port or subdomain is insufficient. For an IP
  literal or local host name compare the canonical hosts. For local tests use `localhost` for the app and
  `127.0.0.1` for worlds on distinct ports (WLD-8). The app's own documents must refuse framing.
  Use exactly `sandbox="allow-scripts allow-same-origin allow-forms allow-pointer-lock"` on game frames.
  Games must work within those permissions. Keep popups, top navigation, automatic downloads and external
  launches blocked. Never grant a device permission through the sandbox flags. Apply a separate feature
  policy under SEC-34. Limit navigation to the selected origin, and never expose an app-origin document
  inside a game frame. Follow the [HTML sandbox rules](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#attr-iframe-sandbox).
  Native apps provide equivalent isolation. Decline entry if isolation cannot be enforced.
  A distinct site alone cannot demonstrate [process isolation](https://www.chromium.org/Home/chromium-security/site-isolation/).
  Keep recovery and exit controls in a process independent of the game. Claim test 18d only on browser and
  platform combinations where that boundary and responsive controls have been demonstrated.
- **SEC-34 MUST** A page cannot acquire a device permission through a child frame, another origin, a new document
  or a navigation. Deny privileged features by default, restrict any grant to the selected origin and current
  visit, and remove the grant on exit. Keep a way to dismiss the world outside its event loop. Test a page that
  never yields control, a replaced frame, and consent revoked while the game is loading.
- **SEC-3 MUST** `later` A streamed world can talk only to its own server and, through the app, to the libraries it lists.
- **SEC-4 MUST** `later` In a streamed world the app limits memory, processor time, storage and downloads. When a world goes
  over a limit, it is slowed down first and then closed.
- **SEC-5 MUST** Keep the way out usable during a freeze. During a crossing follow MSG-56 and MSG-57. On loss of an
  established connection, allow reconnection under MSG-18 before closing the failed visit (MSG-19).
- **SEC-6 MUST** Installed apps load files from strangers in a separate process with as few rights as possible. A mistake in
  the loader alone then isn't enough to reach the computer.
- **SEC-7 MUST** Installed apps get security updates quickly, and the updates are signed.

## Permissions

- **SEC-8 MUST** Camera, microphone, location, payments and reading the clipboard are off for every world. In this version a
  player can allow only the microphone and the camera (SEC-9).
- **SEC-9 MUST** An active game requests one declared feature at a time via MSG-65. A trusted app prompt
  names the game, its verified origin and the feature. Require a fresh choice for this world and document.
  For permission and bridge prompts, discard approval input for the first 500 milliseconds after the
  prompt is visible. Require a new press that begins after that interval. Never carry a held key or a
  click from the game into a decision. Dismissal and exit work immediately. Attribute game text to its
  origin and render it without markup or clickable links. Never present it as app instructions.
- **SEC-10 MUST** While the microphone or camera is on, the app shows it all the time with the world's name. One press turns
  it off. Windows and macOS show only that the app is using it, not which world.
- **SEC-11 MUST** Permission ends when the player leaves. Stop capture in a hidden, loading or disconnected world.
  No permission follows a bridge. Resuming capture after a return requires the player's choice.

## Files from strangers

- **SEC-12 MUST** Every model is checked before it is drawn. The limits for avatars are below. The ones for library assets
  are in LIB-32.

| Limit for avatars | |
|---|---|
| File | 25,000,000 bytes, one GLB or VRM with everything inside |
| Triangles | 120,000 |
| Pictures | PNG or JPEG, at most 4,096 pixels on a side |
| Materials | 60 |
| Parts | 2,000 nodes |
| Decoded memory per avatar | 128 MiB total counting geometry, audio and at least four bytes per image pixel |

- **SEC-28 MUST** Limits also cover the size after unpacking, and everything a world has loaded together. Sixty small
  picture files can fill almost 4 GB of memory once opened. The limits apply to approved and cached assets too.
- **SEC-13 MUST** A model can't load anything from another address.

## Privacy

- **SEC-14 MUST** Version one connects directly. Tell players the world sees their internet address. Explain which
  other details it receives, including their display name, optional avatar and any ID for that world.
- **SEC-15 SHOULD** `later` Connections go through a relay, so that a world doesn't see the player's internet address. The
  player can choose the relay.
- **SEC-16 MUST** `later` A relay can't read or change what passes through it.
- **SEC-17 MUST** The app sends no visit history. Explain that the account service sees each world it
  confirms and the service and backup holder can infer destinations from saved ID mappings (IDN-5).

- **SEC-29 MUST** Version one has no network-wide presence broadcasts, location sharing, cross-world friends or
  cross-world messaging. The world itself, players in it and the account service for an account visit can see
  the visit. Any future sharing must be off by default. Players must be able to grant and revoke access per friend.
- **SEC-31 MUST** Turning sharing off, blocking or removing a friend stops it at once, also for news that hasn't been
  delivered yet. A shared location runs out by itself, and an app without a connection doesn't show an old one. It gives a
  friend no right to enter that world. What a friend has already seen can't be taken back. Before adding sharing,
  test that a friend who reconnects after consent is withdrawn cannot receive a queued location.
- **SEC-30 MUST** A world doesn't give its player IDs, or lists of who was there and when, to other worlds or to the public.
  The app can't force a world to obey this. Different IDs are what makes such lists hard to match.

## Badges

| Badge | What it means |
|---|---|
| **Reviewed by ...** | This list looked at these exact files, on this date |
| **Visited by ...** | Someone from this list tried the world on this date. It can have changed since |
| **Not reviewed** | The lists this player uses have no review of it. This is normal for new worlds |
| **Changed** | It was reviewed, but it is different now |
| **Reported** | Several people reported a problem. The app asks before entering |

- **SEC-18 MUST** A review covers one exact version, by fingerprint. After any change the badge goes away.
- **SEC-19 MUST** The badge says who reviewed it and when. A review from a list the player didn't choose is shown as that
  list's opinion.
- **SEC-20 MUST** A world on someone else's server can be changed at any time, and its server code can't be seen. It can get
  "Visited by", but not "Reviewed by", unless the app can verify the exact files. Apply
  [LST-13](12-world-lists.md#what-a-player-downloads) to dated visits, changed releases and unverified listings.

## People

- **SEC-21 MUST** The app lets a player report a world, and never offer bridges to it again. Muting and blocking other
  players inside a world is up to that world. In streamed worlds, the app will do it.
- **SEC-22 MUST** A world can ban a player from itself. No world can ban anyone from the whole network.
- **SEC-23 MUST** A list or library can remove a harmful world or creator, gives a reason, and offers a way to object.
- **SEC-24 MUST** Described worlds state their audience in `age`. The app shows it before entry. For a plain link show
  that the audience is unknown. A label neither proves age nor grants permissions.
- **SEC-32 MUST** The owner of a world decides whether players can chat or talk there, and is responsible for what happens
  in that world, as for a website of their own. Whatever the owner chooses, the microphone is off until the player turns it
  on for that world, and the player can always leave. Each operator remains responsible for the data and features it handles.

## Finding mistakes

- **SEC-25 MUST** Whoever offers an app, an account service, a library or a list has a private way to report a security
  problem, and says how fast it is answered.
- **SEC-26 SHOULD** Someone who didn't build it examines an app's box and sign-in before many people use that app.
