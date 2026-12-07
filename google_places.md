---
title: Google Places
parent: Features and UI
---

[back](README.md)
# Google Places API (New) — server-proxied discovery

Notes from building a store-discovery feature: a Flutter app that finds nearby
establishments through Places, behind a Go proxy. Everything here was learned by
hitting it, not from the docs.

## Never call Places from the client

The API key is the whole reason. A key shipped inside an app binary is
extractable, and Places bills per call — anyone who pulls it out is spending your
money. Proxy every call through your own server and keep the key there.

The secondary benefit is that you get to enforce constraints the client cannot
be trusted with: which place types are searchable, the radius ceiling, the
per-user rate limit, and the daily spend cap. If the client picks the place
types, a curious user can search categories your business never intended to pay
for.

## The two-key trap

Most projects that use Google Maps already have a key. **It is the wrong key for
a server proxy**, and this fails in a way that looks like a code bug.

| | Browser / app key | Server key |
|---|---|---|
| Restriction | HTTP referrers, or Android/iOS app | **IP addresses** |
| Used by | Maps JS in a web dashboard, Maps SDK in the app | your backend proxy |
| Lives in | `index.html`, app config | server `.env`, never committed |

A referrer-restricted key called from a server sends no referrer, so Google
returns:

```json
{
  "error": {
    "code": 403,
    "status": "PERMISSION_DENIED",
    "message": "Requests from referer <empty> are blocked.",
    "details": [{ "reason": "API_KEY_HTTP_REFERRER_BLOCKED" }]
  }
}
```

`referer <empty>` is the tell. No amount of adding entries to the referrer
allowlist fixes it — there is no referrer to match. Create a second key
restricted by **IP address** and restrict it to **Places API (New)** only.

Two more things that waste time here:

* **"Places API" and "Places API (New)" are different products.** The new one is
  what `places.googleapis.com/v1/places:searchNearby` uses. Selecting the legacy
  one authenticates and then fails at the endpoint.
* **Key restriction changes take up to 5 minutes to propagate.** A 403 right
  after editing a key is not necessarily a misconfiguration. Wait before
  re-editing.

Verify a key from the shell before blaming your code:

```sh
curl -s -X POST "https://places.googleapis.com/v1/places:searchNearby" \
  -H "Content-Type: application/json" \
  -H "X-Goog-Api-Key: $KEY" \
  -H "X-Goog-FieldMask: places.id,places.displayName" \
  -d '{"includedTypes":["grocery_store"],"maxResultCount":3,
       "locationRestriction":{"circle":{
         "center":{"latitude":19.4326,"longitude":-99.1332},"radius":500}}}'
```

## Billing is driven by the field mask

Places API (New) bills by SKU tier, and **the tier is chosen by which fields you
request**, not by the endpoint. `X-Goog-FieldMask` is therefore a cost control,
not a performance tweak.

Roughly: Essentials < Pro < Enterprise, each meaningfully more expensive. Ask for
`places.id,places.displayName,places.formattedAddress,places.location` and you
stay in a cheap tier; add opening hours or ratings and you jump one.

Two consequences worth designing around:

* **Request exactly the fields you render.** A wildcard mask is the most
  expensive possible call.
* **A separate Place Details call is usually unnecessary.** Nearby Search already
  returns the fields a "confirm this place" form needs. We dropped a planned
  Details call on selection once we noticed it was fetching data we already had —
  it would have doubled the per-discovery cost.

At the time of writing Nearby Search Pro gave 5,000 free calls/month, then about
$32 per 1,000. Check current pricing; the shape of the advice outlives the
numbers.

## Quota: enforce it yourself, atomically

Google's own quota is a blunt instrument — it protects the project, not a
tenant, and hitting it fails everyone at once. Track usage yourself, per account
and per user, per UTC day.

The important part is **how** you enforce it. The obvious implementation is a
race:

```
-- WRONG: two concurrent requests both read 9 against a limit of 10,
-- both proceed, and the count lands at 11.
SELECT searches FROM usage WHERE day = ?;   -- check
UPDATE usage SET searches = searches + 1;   -- act
```

Make the increment itself the check, and read `RowsAffected` as the answer:

```sql
UPDATE places_account_usage
   SET searches = searches + 1
 WHERE day = ? AND searches < ?;   -- limit in the predicate
-- RowsAffected == 0  ->  quota exhausted, refuse
```

Claim the slot **before** the upstream call. Then:

* **Refund on transport failure** (DNS, timeout before response) — the request
  never reached Google, so it was never billed.
* **Do not refund on an error status.** A 4xx/5xx from Google was billed.
* A per-user cap that refuses should refund the account slot it already claimed.

Worth testing with a mutation: swap the atomic update for check-then-act and
assert the test fails. Ours granted 30 slots against a limit of 7 under
concurrency — a bug no single-threaded test would ever have shown.

Also add a **burst limiter** separate from the daily cap. A daily counter does
nothing about a client looping ten times a second; a per-user rate limiter
(a few seconds between searches) does.

## Caching: read the policy before designing around it

Google's terms restrict what you may store from a Places response. In practice
**only the place ID is durably storable**; names, addresses and coordinates are
meant to be transient.

This kills the obvious cache design. We planned one, then realised a "hit" would
still have to re-fetch everything except the ID — so the cache saved nothing and
added a compliance problem. It was removed from the design entirely.

What is compliant, and better UX anyway: show the promoter what Places returned,
have them **confirm or correct it**, and store *their* confirmed values as your
own first-party data. The confirmation step is what converts Google content into
data you own. It also happens to catch bad geocoding.

Never store `rating`, `userRatingCount`, or `priceLevel`.

## Flutter client notes

**Degrade to manual entry, always.** Discovery is a convenience; the user is
standing in front of a real place that needs recording. Every failure mode ends
at the same place:

| Server signal | Meaning | UI |
|---|---|---|
| 503 `places_disabled` | no key configured | manual entry |
| 429 `quota_exhausted` | daily cap spent | manual entry, say when it resets |
| 429 `burst_limited` | too fast | manual entry, retry-after |
| 502 `places_unavailable` | Google unreachable | manual entry, transient |
| 422 `outside_campaign_bounds` | outside the study area | explain, do not offer search |

Have the server send a structured `code`, and key the client off that rather
than the HTTP status — two different 429s mean different things to a user.

**Show remaining quota** somewhere unobtrusive. Being cut off mid-route with no
warning is a bad field experience; a small counter costs nothing.

**Take the position from the device, not the map.** Discovery means "what is
near me". If you let the user pan a map and search the centre, the results no
longer describe where they are, and any distance you compute server-side becomes
meaningless as evidence.

**Reject a stale fix.** `Geolocator.getCurrentPosition` with a timeout commonly
falls back to `getLastKnownPosition()`, which has *no age limit*. Walk to a new
store with poor reception and you will silently stamp the previous store's
coordinates on a new record. Check the age of the fix and treat anything older
than ~60s as no fix at all:

```dart
bool isFixFreshEnough(Position p, {Duration maxAge = const Duration(seconds: 60)}) =>
    DateTime.now().difference(p.timestamp).abs() <= maxAge;
```

A record with **no** coordinates is honest. A record with someone else's
coordinates is not, and every proximity query downstream will treat it as real.

**Nullable coordinates are correct.** A user indoors with no signal, or entering
a place manually, legitimately has none. Never default to `0,0` — that is Null
Island, off the coast of Africa, and it silently poisons every distance
calculation and map. Model them as `double?` all the way through.

## Duplicate detection

Discovery is inherently duplicate-prone: two users in the same shop, or one
returning a week later. Names alone will not save you — half the corner shops in
any country are called some variation of the same three words.

What worked:

* Score candidates on **name similarity + address similarity + distance**, and
  treat an exact place-ID match as conclusive on its own.
* Turn the score into **tiers with different actions**, not a single threshold:
  auto-resolve when very high, ask the user when ambiguous, silently flag for
  later review when weak, create normally otherwise.
* **Keep the thresholds server-side.** The client should read a `recommendation`
  field and act on it; if the client re-derives the tiers, moving a threshold
  means shipping an app release.
* **The person on site is the better oracle.** When ambiguous, ask them plainly
  ("is this the same place?") and send the answer back as an explicit
  resolution.
* **Never delete the losing duplicate.** Point it at the survivor with a
  `merged_into_id` so a manager can undo. It also keeps its own lifecycle state,
  because it may have been fully surveyed before anyone noticed.
* The weak tier exists **specifically not to interrupt** the user. Flag it, move
  on, and surface it in a review queue.

## Attribution

If you display Places results you must show the Google attribution the terms
require. Check current requirements — they change, and they differ between
showing results on a map and in a plain list.
