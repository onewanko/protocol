# 05 Asset library

## The idea

A public collection of trees, rocks, houses, animals, characters, sounds and materials. Anyone can add to it, and any world
can reuse an allowed copy. Independent web games may download the same file separately. A shared cache across sites
is never required for entry.

Joining the network never requires the library. In a boxed game, a creator can select an exact version, check it and
ship a copy with the game. The creator's tools do the checks below in that workflow. If an app fetches an asset itself,
the app does them. The word **reader** covers both. An app can't inspect every private file used inside another site's
game. Shared runtime caching and the app drawing a streamed world are separate from publishing assets.

[11 Library messages](11-library-messages.md) gives the exact formats and a signed example for independent readers.

## What an asset is

An asset is a small manifest and the files it describes. This outline shows a model update. File 11 includes a
complete example with a real fingerprint. A creator can publish under a public credit name.

```json
{
  "format": "onewanko.asset.v1",
  "name": "Old oak",
  "kind": "model",
  "version": "1.2.0",
  "creator": "the creator's public key",
  "licence": "CC-BY-4.0",
  "credit": "Example Studio",
  "changes": "New leaf detail",
  "replaces": "ID of the version before this one",
  "files": [
    { "role": "near",      "path": "oak-near.glb", "bytes": 2400000, "sha256": "..." },
    { "role": "far",       "path": "oak-far.glb",  "bytes": 90000,   "sha256": "..." },
    { "role": "collision", "path": "oak-hit.glb",  "bytes": 4000,    "sha256": "..." }
  ],
  "madeWith": "modelled by hand"
}
```

- **LIB-1 MUST** 3D models are glTF 2.0 in one GLB file, in metres, with Y pointing up. Pictures are PNG or JPEG. Sounds are
  MP3. Other formats can be added in a later version.
- **LIB-2 MUST** An asset contains no code. A model may include animation data. Behaviour, such as how a
  wolf hunts, belongs to the game that uses it.
- **LIB-3 MUST** For a model, the optional `collision` file describes a simple shape. Its absence means none is supplied. A
  game's owner decides whether and how to use it.
- **LIB-4 SHOULD** Each 3D asset has at least two levels of detail, so that far-away things load fast.

## IDs and versions

- **LIB-5 MUST** An asset's ID is the fingerprint of the exact bytes of its manifest. The manifest holds the fingerprint of
  every file. Changing anything gives a different ID.
- **LIB-6 MUST** A published version never changes. An improvement is a new version with a new ID.
- **LIB-7 MUST** A world names the exact version it uses. Nothing updates by itself.
- **LIB-8 SHOULD** A library tells world owners when a newer version exists, and shows what changed. They choose.
- **LIB-9 MUST** A reader checks every file against its fingerprint before using it. The bytes may come from a library, an
  allowed mirror or the world's own server.

## Signatures

The creator signs these three lines, joined by a line feed:

```text
onewanko.asset.v1
<asset ID>
<creator's public key>
```

- **LIB-10 MUST** Every asset is signed by its creator.
- **LIB-11 MUST** A library that approves an asset adds its own signature, with its own purpose line `onewanko.approve.v1`.
  The approval covers one ID and speaks only for that library.
- **LIB-12 MUST** Signatures are kept beside the manifest, not inside it, so that adding one doesn't change the ID.

## Who can add something

- **LIB-13 MUST** Anyone with a creator key can submit an asset. New assets start as "not approved".
- **LIB-14 MUST** Check file sizes, formats, decoded resource limits and copies of known assets before review. File 11
  defines the first library limits. Avatar limits in SEC-12 are separate.
- **LIB-15 MUST** A person approves an asset before it gets the library's stamp. Creators with a good record can go faster,
  and can lose that again.
- **LIB-16 MUST** The creator declares the right to share the files under
  [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) or
  [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). The game or app using the library provides accessible credits.
  Carry the credit, supplied attribution notices, source, licence link and changes with every copy. The library requests
  credit for both. CC0 itself does not require attribution. A signature cannot establish ownership of the rights.
- **LIB-17 SHOULD** The creator says whether an asset was made with AI.

Automatic checks find exact copies, and some close ones. They can't prove that something isn't stolen.

## Which assets a world trusts

A creator signature identifies the publisher. A separate library signature records approval for one exact asset.
A game owner can also identify their own files by a creator key they control. A hosting address alone proves no
authorship. The policy below governs imports from other creators. Choose it before importing. World-supplied links
cannot change the app's trust settings.

| Rule | Meaning |
|---|---|
| `approved` | Only assets approved by the libraries I list. **This is the default** |
| `approved + creators` | Also assets from creators I name, even if nobody approved them |
| `own only` | Only the owner's own signed assets |

Approved-only is the starting policy for outside assets. A creator must deliberately select any additional artist
keys. The reader can require approval even for those keys. Under every policy a known safety block takes precedence.

- **LIB-18 MUST** The reader applies the same safety checks to every asset, approved or not.
- **LIB-19 MAY** A player can set a stricter rule for content the app handles. The app reports blocked assets (LIB-23).

## Removing something

Published versions never change, but some things have to go: stolen art, illegal content, or a file that attacks apps.

- **LIB-20 MUST** A library can stop offering an asset. The ID is never given to anything else.
- **LIB-21 MUST** Each library delegates daily removal signing to a separate limited key (LIB-44). Its lists give
  removed IDs, reasons and expiry times. Order lists for each library by delegation `serial`, then by list `number`.
  Restart `number` at 1 for each new serial. Refuse lower serials and keep known safety blocks across
  signer changes (LIB-40 and LIB-41). A mirror can repeat a list but cannot alter it or extend its lifetime.
- **LIB-28 MUST** The player's app decides whose safety removals it follows. A world can't add to that or turn it off. A
  safety removal counts even when another library still approves the asset.
- **LIB-22 MUST** Assets removed because they are dangerous or illegal are no longer loaded, including from the cache or
  from copies. This also covers the same file inside another asset. Assets removed for other reasons lose only that
  library's approval.
- **LIB-23 MUST** A reader reports a blocked or missing file without returning unverified bytes. The game decides how to
  handle the missing content. A streamed app can use a placeholder and tell the player when an area is unavailable.

Anyone who kept a copy still has it. Removing means that the libraries and the apps following them stop using it.

## Where it is kept

- **LIB-24 SHOULD** Publish the public manifests and their signatures in a form anyone can copy. Keep private submissions,
  reports and contact information out of the public collection. A website can offer search, upload and review.
- **LIB-25 MUST** Anyone can run a full or partial copy. Nothing needs the original address.
- **LIB-26 MUST** A world can list several libraries. A reader tries another configured source for the same pinned
  bytes on failure. Changing the download location never changes the required safety authorities (LIB-42).
- **LIB-27 MAY** A world owner can keep copies of the assets they use, as a backup.

A mirror can carry files and signed decisions. Copying a file never transfers the power to approve it or to extend a
removal list. A mirror needs a current signed list even if the original server is down. If a library permanently
closes, the reader can choose a replacement under LIB-42. The new library must make its own approval decisions.
