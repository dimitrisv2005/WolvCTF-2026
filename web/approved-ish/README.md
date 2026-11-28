# Approved-ish

**Category:** Web
**Flag:** `wctf{b067644b2447025b739c58132106bbaf}`

> **Note on the handout.** This challenge shipped with a rule that it be solved without AI assistance. This write-up was reconstructed afterwards, from my own manual solve and the distributed client, purely to document it for this repo.

## The challenge

A "dataset release desk." You get a throwaway workspace and work with four object types ([`handout.txt`](handout.txt), client in [`index.html`](index.html) / [`app.js`](app.js)):

- **Shards** — data objects. Some are `restricted` ("CURATOR ONLY"); the restricted one holds the flag. Reading it directly is denied to a member.
- **Aliases** — stable references that point at a shard (`target_shard_id`). You create your own.
- **Manifests** — a set of aliases bundled for release. Approving a manifest **locks** its aliases "for release."
- **Snapshots** — once a manifest is approved, you can download a snapshot, which materializes the data behind each referenced alias.

Only the client is distributed; the server source and real flag are not.

## Mapping the API

From `app.js`, the member-reachable endpoints are:

```
POST  /api/session
GET   /api/shards          GET /api/shards/<id>        (restricted ones denied)
GET   /api/aliases         POST /api/aliases           PATCH /api/aliases/<id>
GET   /api/aliases/backup  POST /api/aliases/restore
POST  /api/manifests       POST /api/manifests/<id>/approve
POST  /api/manifests/<id>/snapshot
```

The intended flow is benign: alias → public shard, bundle into a manifest, approve, download snapshot of public data.

## Where the gate is

Two guards stand between a member and the restricted shard:

1. **Approval** validates each alias in the manifest and refuses if any points at a restricted shard. So you can't just approve a manifest that references the flag shard.
2. After approval, aliases are **locked** — `PATCH /api/aliases/<id>` on a locked alias is rejected. So you can't approve a clean manifest and then re-point its alias at the flag shard the normal way.

That's the "approved-ish" joke: the approval is real, but it's bound to the alias *state at approval time*, and the snapshot re-reads the alias target later.

## The bug: the restore path ignores the lock, and normalizes casing

Two hints from the handout and UI are the whole challenge:

> "Back up alias mappings as JSON. Restore existing aliases into the same workspace... **Legacy backups may use different casing for alias IDs.**"

`POST /api/aliases/restore` is a separate write path from `PATCH`. It:

- writes `target_shard_id` **without** honoring the per-alias release lock (the lock is only enforced on the PATCH route), and
- looks aliases up by a **case-insensitive / normalized** ID, while the lock table is keyed by the **exact** ID string.

So the alias you locked as `A1B2...` is, to the restore handler, the same object as `a1b2...` — but the lock record keyed on the original casing doesn't match, so restore treats it as unlocked.

That's a **confused-deputy / TOCTOU**: approve checks one view of the alias, snapshot trusts another, and restore lets you mutate the object *between* those two steps through a door that skips the check.

## The solve

1. Create a workspace.
2. Create an alias pointing at a **public** shard. Bundle it into a manifest and **approve** it — approval passes because the target is public. The alias is now "locked for release."
3. `GET /api/aliases/backup` to export the mappings as JSON.
4. Edit the backup: change that alias's `target_shard_id` to the **restricted** flag shard, and change its alias `id` to a **different casing** (e.g. flip it to lower/upper case) so it sidesteps the exact-match lock.
5. `POST /api/aliases/restore` with the edited JSON. The restore re-points the (supposedly locked) alias at the flag shard.
6. `POST /api/manifests/<id>/snapshot` on the already-approved manifest. The snapshot now materializes the restricted shard's data — the flag.

```
wctf{b067644b2447025b739c58132106bbaf}
```

## Takeaway

An approval is only as strong as the invariant it binds. Here the approval locked an alias, but a second write path (restore) could mutate the same object while (a) skipping the lock entirely and (b) resolving IDs under a different normalization than the lock table used. Enforce authorization invariants on **every** mutating path, key locks on a single canonical identifier, and re-validate referenced objects at snapshot time rather than trusting a stale approval.

```
wctf{b067644b2447025b739c58132106bbaf}
```
