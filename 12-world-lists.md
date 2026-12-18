# 12 World lists

**Optional. Version 1.** Anyone can run a directory, called a **list**. The list publishes a catalogue.
It does not serve games, issue passports, grant permission or decide who enters. A world can belong to several
lists or none. A player can always try an address directly (WLD-17).

## Joining a list

1. A creator chooses a list, reads its public policy and adds its HTTPS origin to `lists` in the world's
   `/bridge.json`. A request for one list is no permission for a second list.
2. The creator sends the world's address. The operator checks the live public description and decides whether to
   list the world. The list copies its own small cover image. The game stays on the creator's server.
3. Players fetch the list. Only when a player chooses a bridge does their app contact that world (APP-8).
4. The creator can remove a list from `lists`. That list withdraws the entry. Other lists make their own decisions.

### Addresses and submissions

- **LST-1 MUST** Public addresses use a canonical HTTPS origin as in [file 09](09-crossing-messages.md).
  Use the ASCII host and effective port, omit the default port, and include no user information, path, trailing slash,
  query or fragment. Use the [URL Standard origin](https://url.spec.whatwg.org/#origin). Reject noncanonical wire
  addresses. The loopback exception in MSG-1 is for private tests only. A public list never publishes local targets.
- **LST-2 MUST** `lists` is an optional array of at most 32 distinct list origins. Submit with HTTPS
  `POST /worlds/v1/submissions` at the selected list, with one UTF-8 JSON object of at most 1,024 bytes.
  The only required field is `address`. Use `application/json` for JSON requests and responses. No login to the
  game or player account is needed.

```json
{ "address": "https://hill.example" }
```

- **LST-3 MUST** Return 202 for a queued check, 200 for an existing submission, 400 for a bad address or message,
  413 for excess bytes or 429 for excess rate. A 200 or 202 body contains `address` and `status`, one of
  `pending`, `listed`, `declined` or `withdrawn`. A repeat for the same origin returns its status and may queue
  revalidation. It never creates a second entry. A request alone cannot add, edit or remove a listing.
- **LST-4 MUST** Only the operator's isolated checker reads the submitted origin. Fetch the public description under
  MSG-2 with no credentials, referrer or redirects. Check the list's own origin is present in `lists`. This proves
  control of the description at check time, never the legal name of the creator. Require a supported device,
  `age`, a title and a valid description for the chosen level. A plain level 0 link without a description remains
  available by direct address. Do not fetch a submitted game page or run its code as part of this automated check.
- **LST-5 MUST** For server fetches, permit public network destinations only. Check every resolved address and the
  actual connection destination, including IPv6. Isolate the checker from private networks and credentials.
  Reject redirects and recheck on every new connection. Use the same protection for covers. A checker unable to
  enforce this must decline the fetch. See [OWASP guidance on server-side requests](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).
- **LST-6 MUST** Revalidate before renewing a listing, at least daily. After a valid description withdraws consent,
  omit the entry in the next snapshot. Do not renew unreachable or invalid entries. A new origin requires a new
  submission and carries over no reviews, permissions or visits. Serve `GET /worlds/v1/policy` under LST-8
  with HTTP 200 and UTF-8 JSON up to 16,384 bytes. Require three distinct links, each a canonical absolute
  HTTPS URL on the list's own origin with a path, no user info, query or fragment, at most 2,048 ASCII
  characters. No redirects. For example:

```json
{"policy":"https://list.example/rules","report":"https://list.example/report","appeal":"https://list.example/appeal"}
```

  The policy explains limits, paid placement and reasons for decisions. The other links lead to private
  reporting and appeal channels (GOV-11 through GOV-13, GOV-16, SEC-23). Open only by explicit choice
  outside the game, without player data or referrer. A missing or invalid response makes those actions
  unavailable. Never guess a contact or send a report automatically. A list cannot remove another list's entry.

- **LST-16 MUST** Publish submission limits in the policy. Enforce limits on pending requests by source and origin,
  merge repeat requests for one origin, and return HTTP 429 with a retry interval when over limit. Keep a review queue
  separate from the signed public catalogue. Submission volume buys no position or badge.
- **LST-17 MUST** An app that shows lists gives players a local name search and a choice of list.
  Default to the selected list's order.
  When displaying several lists together, group them in the player's chosen order and use LST-12 for duplicate origins.
  Paid results remain labelled. Search and ranking never require sending a visit history or adopting a central list.

## What a player downloads

- **LST-7 MUST** A subscription consists of a list origin and a trusted public signing key. A player can select or
  remove sources. A new source shows its origin and key fingerprint before acceptance. A game cannot subscribe a
  player, replace a key or install its own badges. On first use the key can come from an existing trusted subscription
  link or the first HTTPS index. In the second case expose that the key is first seen and allow checking the fingerprint
  independently. Pin the chosen origin and key before displaying any claims. A replacement key requires a separate trusted update or fresh
  explicit approval. A list signature authenticates one list's statements only.
- **LST-8 MUST** Use [ACC-1](10-account-messages.md) for keys, signatures, times and fingerprints. GET the paths below
  at the chosen list origin. Return 200 with the indicated bytes or 404 if absent. Public reads permit
  `Access-Control-Allow-Origin: *`. Omit credentials and referrer. Refuse redirects. Stop after 10 seconds per
  object or the decoded HTTP body limit, whichever comes first. Use UTF-8 JSON without a byte order mark. Reject
  duplicate names, invalid Unicode and wrong field types. Ignore optional unknown fields without acting on them.
  Show labels as plain text under WLD-10. Lengths count Unicode code points.

| Path | Content | Maximum bytes |
|---|---|---:|
| `/worlds/v1/policy` | Links to policy, reporting and appeals (LST-6) | 16,384 |
| `/worlds/v1/index.json` | Signed snapshot index | 262,144 |
| `/worlds/v1/pages/{fingerprint}.json` | One page of listings | 262,144 |
| `/worlds/v1/covers/{fingerprint}` | Static PNG or JPEG, at most 512 pixels on a side | 131,072 |

- **LST-9 MUST** The index has `key`, `text` and `signature`. Require the subscription key, and verify these three
  signed lines. Fingerprint the decoded string's exact UTF-8 contents. Reformatting the inner JSON changes the signature.

```text
onewanko.worlds.v1
<fingerprint of text>
<list public key>
```

- **LST-10 MUST** The text is one object with `origin` equal to the chosen list, `number` starting at 1, `issued`,
  `expires` and `pages`, an ordered array of up to 1,000 distinct page fingerprints. Empty means no entries.
  Use integer values from 0 to 9,007,199,254,740,991 for numbers and times. Require `issued <= now < expires` and
  a lifetime of at most 86,400 seconds. Numbers increase with every new snapshot. Remember the highest accepted
  number and text fingerprint per subscription outside the cache. Never move backwards or let a conflicting text at
  the same number replace it. On a signed conflict suspend badges until a higher valid index arrives.
- **LST-11 MUST** A page is an object with `worlds`, an array of 1-100 entries. Check the fingerprint of the exact
  page body against the active index before reading it. Only display entries from verified pages of that index.
  Unavailable pages make results incomplete. Retry or skip them without mixing revisions. Drop pages no longer
  named. A failed refresh can use a previous unexpired index. An expired index provides no listings or badges.
  A saved address still works as an unreviewed direct link. A missing cover uses a local placeholder.

### One entry

| Field | Rule |
|---|---|
| `address` | One world origin under LST-1, at most 200 characters. One entry per origin per list |
| `name`, `description` | 1-40 and 0-160 characters. A missing description is empty |
| `devices`, `age` | Nonempty array of device names under WLD-10, including valid unknown names, and an audience label of 1-40 characters |
| `permissions` | Up to 16 distinct permission names of 1-40 characters. Empty means none declared |
| `paid` | Boolean. True means a paid listing or placement, displayed as paid wherever shown |
| `badge` | `none`, `visited`, `reported` or `reviewed`. A claim other than `none` requires `date` in UTC seconds no later than issue time |
| `version` | Required for `reviewed`. Fingerprint of the exact reviewed single-file release, never a hash of the description |
| `cover` | Optional fingerprint of a small picture served by the list itself. Never a remote picture URL |

- **LST-12 MUST** Reject a malformed entry. In one list, the earliest valid occurrence in index and page order wins.
  Combine identical origins across chosen lists into one destination. Keep the source, date, paid label and opinion
  of each visible claim. A list may choose its own ranking. The app can search and filter downloaded pages locally.
  Do not send search terms, player identities, friend data or visit histories as part of list reads.
- **LST-13 MUST** A review claim is signed through the index and page hash. Under SEC-18 to SEC-20, show "Reviewed by"
  only when the app independently checks the exact release bytes before use. A mutable web game or a release with
  unverified dependencies can show a dated visit only if separately documented. Otherwise show "Not reviewed".
  A proven mismatch shows "Changed". Reported entries require a warning. Never infer a trust badge from being listed.
- **LST-14 MUST** While browsing, the app never contacts a listed destination for its assets, analytics or covers. Fetch covers only
  from the chosen list and check their fingerprints and image limits. A list may also run a world, so
  its list origin must be separate from the game origin. The list can see page or cover requests.
  The player can disable remote covers. A selected world can see the subsequent connection.
- **LST-15 MUST** At selection compare the actual origin, identity shown, devices, audience and permissions with the
  preview. Use the current description for compatibility and consent. Ask again on a material change and apply MSG-20
  to server worlds. Never silently switch address or send a passport on an unresolved mismatch. A report, expired page or paid result
  cannot bypass a local block. A level 0 direct link offers no server identity exchange.

## Example and acceptance checks

Use the public test key below only in this example, with a test clock of 1,800,000,100 seconds and list
`https://list.example`. The page is the single line between the markers, without the final line feed.

```json
{"worlds":[{"address":"https://hill.example","name":"Red Hill","description":"A hill with a view.","devices":["computer","phone"],"age":"everyone","permissions":[],"badge":"visited","date":1799990000,"paid":false}]}
```

The matching index binds that page, its list and its expiration.

```json
{
  "key": "BE5kSMtBxT-weVBCs5EzFhhKymHOxU5PTUBy9_t6n3GJnR0f8f8aMArx6uZ830mrxkPEKtdoP3BB2z2_qJVwV2Y",
  "text": "{\"origin\":\"https://list.example\",\"number\":4,\"issued\":1800000000,\"expires\":1800086400,\"pages\":[\"w2ViYQo-Eo2plXA897XuIBgFDFNqtYYPgkHU5VqbP8k\"]}",
  "signature": "CYeEaHdEdfSc6NhH3CQcZ-Zg4keZvpjAxLCfQ56LbzfChD5fYPZIC3xIP_maMUCZgjyYkyTGN8UUQnYy68swQA"
}
```

| Trial | Expected result |
|---|---|
| Check the example page and signature | One entry with a dated visit and no review badge |
| Alter one page byte or swap in another list's index | Reject that page or index |
| Browse a page with a cover while tracing requests | No connection to the game before selection |
| Two lists disagree on the same address, one paid | One destination, distinct claims and visible paid label |
| Remove consent and renew the snapshot | The listing disappears. A direct bridge still works |
| Compare a selected preview with a changed live permission | Ask again before any player details go out |
| Expire the list or replay an older revision | No stale badge, no permission grant and no forced fallback to a new origin |
| Submit the same origin repeatedly or search for an unlisted name | One queue entry at most. Search sends no query to any game |
| Fetch a valid policy, then one with an external report link or missing appeal | Only the valid response offers those actions. No report is sent |
| Add an unknown device alongside a supported one | Retain the listing. The known device still matches |
