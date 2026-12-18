# 11 Library messages

**Optional. Version 1.** A creator can publish a file once and let many games use that exact copy.
A game can also join without any library. [05 Asset library](05-asset-library.md) sets the trust and credit rules.
These messages are for publishing and reading public assets. A world never sends a player's passport to a library.

## A creator publishes a version

1. Make a manifest and fingerprint its exact bytes. Sign the asset ID. Keep the private key on the creator's device.
2. Submit the manifest, signature and files to a library. The library checks the package before showing it to a reviewer.
3. A different person approves or declines it. An approved version gets a separate library signature.
4. A world owner selects its ID. An update is another submission. A world stays on its chosen ID until the owner changes it.

### Bytes and limits

- **LIB-29 MUST** Use [ACC-1](10-account-messages.md) for keys, fingerprints, signatures, signed lines and times.
  Use a creator key, never a player credential. JSON is UTF-8 without a byte order mark. Reject repeated field names at
  every level, invalid Unicode, wrong types, missing required fields and unknown formats. Ignore additional descriptive
  fields. They cannot add files, permissions or requirements. Times, counts and byte lengths are nonnegative integers
  up to 9,007,199,254,740,991. Text limits count Unicode code points. Display as plain text.
- **LIB-30 MUST** The manifest is one JSON object of at most 65,536 bytes. Its ID is the SHA-256 fingerprint of
  the original bytes, including spaces. Inside a response, `manifest` is the JSON string containing that text. Decode
  the outer string once and encode its contents as UTF-8. Never sort, pretty-print or normalize it before checking.

| Field | Meaning |
|---|---|
| `format`, `name`, `kind` | `onewanko.asset.v1`, a title of 1-80 characters and one of `model`, `picture`, `sound` |
| `version`, `creator` | A display label of 1-32 characters and the creator public key. Only the ID selects bytes |
| `licence`, `credit` | A licence from LIB-16 and public attribution text of 1-1,024 characters including any required notices |
| `source`, `changes`, `madeWith` | Optional source HTTPS link, modification record and production notes, each up to 1,024 characters. Preserve all supplied notices and changes. Links are never fetched automatically |
| `replaces` | Optional ID of a predecessor. Verify the same creator key on both before presenting it as an update. Another creator's adaptation uses `source` and `changes` |
| `files` | 1-16 entries. Each has a unique `role`, unique `path`, positive `bytes` and `sha256` fingerprint |

- **LIB-31 MUST** A path is a label matching `[a-z0-9][a-z0-9_-]{0,62}\.(glb|png|jpg|mp3)` in full.
  Never use it as a filesystem path or URL. A picture or sound has one `main` file. A model has one `main` or
  `near` file and may add `far` and `collision`. Match extension, kind and actual decoded format. Reject external
  resources, scripts, unknown required extensions and embedded URLs that would cause a fetch. Allow only self-contained
  GLB data, including its textures, and static PNG or JPEG images or MP3 audio (LIB-1).
- **LIB-32 MUST** The first interchange limits are 32 MiB of files together, 4,096 pixels per image side,
  250,000 triangles and 2,000 nodes per package, and 128 MiB decoded together, including textures, buffers and audio.
  Count each texture's width x height x 4 at minimum. Check bounds before allocation and while decoding. Reject
  invalid sizes, overflow and unsupported data. Apply a separate aggregate memory budget to everything in use
  (SEC-6, SEC-12, SEC-28). A smaller reader may return "too large for this device". These are draft limits to measure.

### Submitting and checking progress

- **LIB-33 MUST** At a library accepting network submissions, send `POST /library/v1/submissions` over HTTPS
  with JSON fields `manifest`, `signature`, `rights` (must be true) and `files` (an object keyed by each distinct
  file fingerprint, with its raw bytes encoded as unpadded base64url). No extra file is accepted. Limit the uncompressed
  HTTP body to 48 MiB. Use `application/json` on requests and JSON responses. Both signatures follow ACC-1.
  The creator signs the three lines in LIB-10.
  Approval signs these three lines with the library approval key (GOV-14).

```text
onewanko.approve.v1
<asset ID>
<library public key>
```

- **LIB-34 MUST** Check all bytes, signatures, rights declaration and limits. A new valid submission gets HTTP 202
  with `{"id":"<asset ID>","status":"pending"}`. Repeating the same ID cannot create a second version, bypass a decline
  or restore a removal. Return the existing status with 200. Reject malformed submissions with 400, failed verification
  with 422, excess size with 413 and excess rate with 429. Publish limits and a way to appeal (GOV-11 to GOV-13).
- **LIB-35 MUST** A creator can check `GET /library/v1/submissions/{id}`. Return 200 with the same shape and status
  `pending`, `approved`, `declined` or `removed`, or 404 for unknown. Share no uploader identity, files or private
  reasoning through this endpoint. A library can also accept submissions through its own site. Only approved records
  enter the public catalogue. A library may include a private appeal channel on its site. Submission status is public
  to anyone with the ID. The library publishes the credit and the signed creator key on approval. A separate creator-hosted copy may lack approval under LIB-18 and LIB-19.

## Reading a pinned asset

- **LIB-36 MUST** Readers use configured HTTPS origins. A library's public identity is its approval key fingerprint.
  The reader gets the trusted key and allowed origins from its own settings or a deliberate choice by its operator.
  A mirror, manifest or game-supplied URL cannot silently install or replace a key. Trust a replacement only after
  a separate explicit update. A compromised key can be disabled locally. Never turn a key failure into automatic trust.

| Public GET under `/library/v1/` | A 200 response |
|---|---|
| `index/{n}.json` | One page of approved IDs in catalogue order (LIB-45) |
| `assets/{id}.json` | JSON `manifest` string, creator `signature`, optional `approvals` array of up to 16 objects with `key` and `signature` |
| `files/{sha256}` | Exact binary file, without a wrapper |
| `removals/{libraryKeyFingerprint}.json` | Signed removal snapshot as described below |

- **LIB-37 MUST** Substitute a decimal page number for `n` and the exact unpadded base64url value for every
  other placeholder above. Never treat a label
  or a manifest field as a download URL. Public reads allow cross-origin GET with `Access-Control-Allow-Origin: *`. Omit credentials and
  referrer, refuse redirects and non-200 results. A missing item returns 404. Count bytes after HTTP decoding. Allow
  512 KiB per asset record, the declared size per file and 8 MiB per removal response. Stop at the limit plus one byte
  or after 30 seconds per request. Fail over only to an allowed origin for the same ID. Never send account, world or
  visit data. A reader can search a library's own catalogue or take an ID from another creator. Search results and
  version labels never replace the pin.
- **LIB-45 MUST** Serve the full approved catalogue from `index/0.json`. Each page is a UTF-8 JSON object,
  for example `{"revision":1,"page":0,"ids":[],"next":null}` for an empty library. Use a positive integer
  revision that increases whenever the catalogue changes. Pages start at zero and use decimal numbers with
  no leading zeros. Return a matching integer `page`, an array of up to 1,000 distinct asset IDs in ascending
  ASCII order across the snapshot, and `next` equal to the next page number or JSON null on the last page.
  Only page zero of an empty library may be empty. Limit each page to 65,536 decoded bytes and a revision
  to 10,000 pages. Return 404 for absent pages. Apply the read and safety limits of LIB-37.
  Publish a consistent revision including every approved version once and excluding private submissions
  and removals. Read consecutive pages from the same source. Reject cycles, duplicates, invalid IDs and gaps.
  On revision change or missing page discard the partial result and offer a restart at zero. A catalogue is a
  discovery aid. It proves neither approval nor completeness to a reader. Check every selected ID under LIB-38.
- **LIB-38 MUST** Check the requested ID against the manifest, then the creator signature using the key inside it.
  Check trust policy, current removals and approval signatures before downloading files. Check length and fingerprint
  before decoding each file. Recheck removal policy before use, including cache hits. Cache by verified fingerprint,
  not address. Preserve credits even when two records use the same file. A failed check returns no usable file.
  A boxed game using a bundled copy must check at import and again when refreshing its public release. A reader can
  enforce revocation only for content it controls.

## A removal applies to copies too

- **LIB-44 MUST** Authorize one separate removal key for at most 30 days. The `delegation` object contains
  the library approval public key `library`, the delegate public key `key`, positive integer `serial`, integer
  `start` and `end`, and `signature` by the approval key. Use these ACC-1 signed lines in order, with
  decimal integers and no leading zeros:

```text
onewanko.removal-key.v1
<library public key>
<removal public key>
<serial>
<start>
<end>
```

  Verify the library fingerprint against the configured source and requested path, require different keys
  and `start <= now < end` with `end - start <= 2592000`. A delegate can only sign removal snapshots. It
  cannot grant approval, delegate again or replace the trusted library. For each renewal or replacement the
  library signs a higher `serial`. Replace a compromised key with a different key.
  Persist the highest verified serial and the fingerprint of its signed lines per library outside the asset cache.
  Reject lower serials, even after expiry. Two different valid delegations at that serial suspend the source
  until a higher valid delegation arrives. Compare signed lines, ignoring differences in signature bytes.
  A higher verified serial immediately retires all earlier delegations and their snapshots. Keep known safety
  blocks. Until a current snapshot under the new delegation verifies, apply LIB-40 for a missing snapshot.
  An offline reader may learn of a replacement only at refresh.
- **LIB-39 MUST** A snapshot contains `delegation`, `key`, `text` and `signature`. Check LIB-44 and require
  `key` to be the delegated key. The delegate signs five lines in order: `onewanko.removals.v1`, the requested
  library fingerprint, the fingerprint of the delegation's signed lines, the fingerprint of the exact UTF-8
  contents of `text`, and the delegate public key. Require `start <= issued < expires <= end`. Parse `text`
  as one object with a positive integer `number`, `issued`, `expires` and `entries`. For each delegation the
  library starts `number` at 1 and increases it for each new snapshot. A reader can start at any
  valid number without fetching earlier lists. Enforce the LIB-29 count limit on both `number` and `serial`.
  Each entry has one asset `id`, a `reason` of `dangerous`, `illegal` or `withdrawn`, and a
  `files` array of affected file fingerprints. Use one entry per ID and no repeated fingerprint in an entry. For a safety removal include
  every unsafe file, even when the original manifest is no longer available.
- **LIB-40 MUST** A snapshot is complete for its library. Require `issued <= now < expires` and a lifetime
  at most 86,400 seconds. Order verified snapshots for each library by `serial` first, then by `number`.
  Persist the highest accepted pair and the fingerprint of its `text` outside the asset cache. Reject a lower
  pair. A higher serial wins even if the old number was 9,007,199,254,740,991 and the new one is 1.
  At the same pair, identical text is a repeat. Different valid signed texts suspend the source until a higher
  valid pair arrives. A delegation conflict still requires a higher serial (LIB-44). Remember conflicts across
  restarts. A missing or invalid mirror response alone cannot displace a still-current copy.
  Refresh before expiry. With no current snapshot or while the source is suspended, disregard its approvals.
  Keep known safety blocks. For a required safety source pause shared assets until a current snapshot
  can be trusted. When a required safety list expires and no current copy is available, the app must tell
  the player which library couldn't be checked, explain that shared assets are paused, and offer retry.
  Give the same warning during suspension or when changing signers without a valid replacement list.
- **LIB-41 MUST** A withdrawal invalidates that library's approval for the ID. A dangerous or illegal entry from a
  safety source selected under LIB-28 blocks the ID and every named file across versions, mirrors, caches and labels.
  The library carries forward active safety blocks at every change of serial. The reader keeps a known block
  even if the first snapshot it sees under a new serial omits it. Only a complete snapshot from the same library with
  the same serial and a strictly higher number than the last accepted pair may lift a block by omission.
  Removing an approval does not erase an existing copy or rewrite its licence.

- **LIB-42 MUST** Distinguish a missing mirror from loss of a safety authority. Try configured mirrors for a
  current snapshot for the same library first. Once a required list expires, pause shared assets under LIB-40 and
  keep unrelated play available where possible. The reader must offer a way to choose a replacement source.
  Only the player or the operator of a creator's tool can explicitly replace a required source, after seeing both
  fingerprints and the consequences. A world, list or mirror cannot make that choice. A timeout alone never
  changes trust.
- **LIB-43 MUST** Before resuming, verify a fresh complete list from the replacement key, keep all earlier safety
  blocks including file fingerprints, and recheck every remaining required source, asset and approval under the
  selected policy. An approval by a closed source cannot transfer. For approved-only imports obtain a valid approval
  for the same ID from a currently selected library. A permanent closure cannot clear an existing safety block.
  Neither a lost library nor a failed replacement disables unrelated direct world entry.

## Reproducible example

The following small picture is a format test only. The keys are test keys, never trust anchors. Use a test clock of
1,800,000,100 seconds. The file bytes are base64url below. Its asset ID is `oNdXkdRZNkbjWKdYWUAdgTuDRP-ApSWp2_Ej3i4Z2bk`.

```text
iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNk-A8AAQUBAScY42YAAAAASUVORK5CYII
```

Asset response, with the signed manifest stored as a string.

```json
{
  "manifest": "{\"format\":\"onewanko.asset.v1\",\"name\":\"Dot\",\"kind\":\"picture\",\"version\":\"1.0.0\",\"creator\":\"BNN9QtJ3r4ty10EubrgC1pEkxbIJfeFkBo0W0v2w3ieJCYANolMSQsBMlxtd-IDZNP7wB_2gteHFPy2l0SzVE-c\",\"licence\":\"CC0-1.0\",\"credit\":\"Example Studio\",\"files\":[{\"role\":\"main\",\"path\":\"dot.png\",\"bytes\":68,\"sha256\":\"QxztaRaiohoVbjhwGv5Vu9f4iWn7v8Vtf-CZ1H8mVGA\"}]}",
  "signature": "CsEADuU5YwutQpPx5p0-Qi6wBlyZH6oXF0ios24YMakbi6LMYRcFSRoy7IJQKX1jIrENVAeq8Uupg57PPIDvIA",
  "approvals": [
    {
      "key": "BHUjuuELtgmctxHQtfaa28UvJFqk7UQ4OfDI4DZdLduWnwZBCRoMU5xvyjhZbY2fF9movHKOarSybK2z6e9Z3Kc",
      "signature": "M01z0SR4_pT6CQ-lmhAHvuFylCVq3udztMoxMGUaFt5SjpuYbYBP0SsM6XncNwhYVX_IBDK4flEQEstZiJpgdg"
    }
  ]
}
```

Removal response for library `aj6m4J8AGMDlalON1n4oMjMCQKpuYDciIeiTDmOvfu4`. The reader joins at snapshot 8 of serial 1.

```json
{
  "delegation": {
    "library": "BHUjuuELtgmctxHQtfaa28UvJFqk7UQ4OfDI4DZdLduWnwZBCRoMU5xvyjhZbY2fF9movHKOarSybK2z6e9Z3Kc",
    "key": "BIvPLg-_boZZpBlJ0wt8jQTASKsqjgmqhV5siR4MgJtRGyyuqJaGkVxacW_ceSHUeegvtpkZyybSU-rooZai5Jc",
    "serial": 1,
    "start": 1799999900,
    "end": 1802000000,
    "signature": "iFFErm4uI9YsV4pmIX-sTp4YLD-GN7vbyUOMh4p3YjYVd_esCZBku9oJ2bPFMCwwd_2xiOLeanWYb0eCkO1R1g"
  },
  "key": "BIvPLg-_boZZpBlJ0wt8jQTASKsqjgmqhV5siR4MgJtRGyyuqJaGkVxacW_ceSHUeegvtpkZyybSU-rooZai5Jc",
  "text": "{\"number\":8,\"issued\":1800000000,\"expires\":1800086400,\"entries\":[]}",
  "signature": "IwHRy3ie1D2EEXz_DGL6gSC7GRQ0nmmuAJTXy6H2kDfejSlUK2OywX76PK2KmhZY8SRRmIwc_iVrjixqjlzx0w"
}
```

| Independent check | Expected outcome |
|---|---|
| Use the sample library key for approval and safety, with the example clock | Verify both records and return the picture with credit |
| Add one space inside the manifest string, or change one file byte | Reject the altered item |
| A second mirror provides the same verified file | Reuse it under the same pin |
| A higher signed safety snapshot names that file under a different asset | Block the cached picture too |
| Replay snapshot 8 after accepting 9 under the same serial | Reject 8 and keep 9 while current |
| Let every required safety snapshot expire | Keep known blocks and pause shared assets. Name the unavailable library, explain the pause and offer retry |
| Submit the identical package twice, then submit an edit | One original ID. The edit requires a new ID and signature |
| Let a required authority close permanently. Offer an unsigned mirror or a replacement chosen by a world | Refuse the substitution. Keep known blocks and offer the user a choice |
| Choose a new authority with a current list but no approval for an outside asset | Approved-only mode still refuses that ID |
| Verify a replacement and a new approval for the same safe ID | Resume for that ID. A renamed copy of a previously blocked file still fails |
| Substitute the approval key as daily signer, change the authorized key or outlive its delegation | Reject even a correctly signed snapshot from an unauthorized signer |
| Under serial 1 accept number 9,007,199,254,740,991 with a blocked file. Replace the signer at serial 2 and publish number 1 | Accept (2, 1). Keep the file blocked even if omitted. Reject every replay from serial 1, including after restart |
| Verify the new delegation but receive a bad snapshot | No fallback to the old signer. Keep blocks and pause shared assets if the source is required until a valid new list arrives |
| Receive different valid texts at (2, 1), then a repeat, then (2, 2) | Suspend on conflict. Only the higher pair restores the source |
| Receive two different valid delegations at serial 2, then a higher number under one of them | Stay suspended until a higher verified serial and a current snapshot under it arrive |
| See a new serial first at number 8, with an earlier safety block omitted. Replay 8, then receive a complete 9 from the same library and serial still omitting it | Accept 8 without fetching 1. Keep the block through the repeat. Only 9 lifts it |
| Read two index pages. Then repeat with a revision change, duplicate ID or cyclic next pointer | Only the consistent run succeeds. No catalogue result counts as an approval |
