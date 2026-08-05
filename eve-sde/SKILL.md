---
name: eve-sde
description: Use when working with EVE Online's Static Data Export (SDE) — the game's static database of types/items, dogma attributes, industry/blueprints, the universe map, NPCs, and related reference data. Covers what the SDE is, its JSONL source format, which table holds what, and the local jsonl-evesde conversion toolkit that loads it into SQL databases. Triggers on "SDE", "static data export", "invTypes", "dogma", "EVE Online database", "typeID", or questions about EVE item/ship/blueprint/map data.
---

# EVE Online SDE (Static Data Export)

The SDE is CCP's dump of EVE Online's static game data: every item/ship/skill
(`invTypes`), their attributes and effects (`dogma`), manufacturing recipes
(`industryActivity*`/`industryBlueprints`), the universe map
(`mapDenormalize`, `mapSolarSystems`, ...), NPC corporations/agents,
certificates, skins, and more. It does *not* contain player data — no
characters' assets, wallets, or market orders (that's what
[ESI](../eve-esi/SKILL.md) is for). It's released periodically by CCP as a
zip of YAML files; this environment works from a JSONL re-export of that same
data (see [references/jsonl-format.md](references/jsonl-format.md) for why
that format exists and how it's structured).

Background reading: https://www.fuzzwork.co.uk/2021/07/17/understanding-the-eve-online-sde-1/

## What's on this machine

- **`/opt/sde/files/`** — the raw SDE, already extracted: 79 `*.jsonl` files,
  one per data domain (`types.jsonl`, `dogmaAttributes.jsonl`,
  `blueprints.jsonl`, `mapSolarSystems.jsonl`, ...), ~700MB total. This is
  the ground truth — when unsure what a field is actually called or shaped,
  read a line from here rather than guessing.
- **`/home/scripts/jsonl-evesde/`** — the conversion toolkit that loads those
  JSONL files into SQLite/MySQL/PostgreSQL/MSSQL. Has its own `CLAUDE.md`
  with authoritative, detailed dev instructions for that repo — read that
  directly when actively modifying the toolkit's code. This skill's
  [references/toolkit.md](references/toolkit.md) is a summary for using it
  from *outside* that repo (e.g. "just give me a SQLite file of the SDE").
- **`/home/scripts/jsonl-evesde/eve.db`** — an already-loaded SQLite copy.
  Often the fastest path to answering a data question: just query it instead
  of writing a JSONL parser.

  ```bash
  sqlite3 /home/scripts/jsonl-evesde/eve.db "SELECT typeName FROM invTypes WHERE typeID = 587;"
  ```

## Decision guide

- **"What table has X data?" / "what does this table look like?"** →
  [references/table-map.md](references/table-map.md) — the full JSONL
  file → DB table mapping (79 files, ~140 tables), pulled directly from the
  loader's own module list. Faster and more reliable than searching the JSONL
  files by hand.
- **"How does the dogma/industry/map/NPC system work conceptually?"** →
  [references/domains.md](references/domains.md) — explains the major data
  domains, their key tables, and how they relate (e.g. how `dgmTypeAttributes`
  + `dgmAttributeTypes` combine to give an item's stats).
- **"What does a raw JSONL record look like, and how do I parse one?"** →
  [references/jsonl-format.md](references/jsonl-format.md) — the `_key` /
  localized-string-dict conventions shared across every file.
- **"I need this data in a SQL database" / "load a new SDE release"** →
  [references/toolkit.md](references/toolkit.md), or for deep toolkit
  changes, `/home/scripts/jsonl-evesde/CLAUDE.md` directly.
- **"I just need one value"** → query `eve.db` above before writing any code.

## Key facts to not get wrong

- Every JSONL record's primary key is `_key`, not `id` or `typeID` — e.g. a
  line in `types.jsonl` has `"_key": 587` for typeID 587, not a `typeID`
  field.
- Localized strings (names, descriptions) are dicts keyed by language code:
  `"name": {"en": "...", "de": "...", "fr": "...", ...}`, not plain strings.
  Missing/removed content can show up as an explicit JSON `null` rather than
  an absent key — code that does `d.get('foo', {})` will get `None`, not
  `{}`, and crash on the next `.get()`. Guard with `(d.get('foo') or {})`.
  See [references/jsonl-format.md](references/jsonl-format.md).
- The relational schema has **no foreign keys** — every cross-table
  reference (`typeID`, `groupID`, `solarSystemID`, ...) is a plain unindexed-
  or indexed-but-unconstrained `INTEGER`. Don't assume the DB will catch a
  bad reference; the JSONL/SDE data itself is the source of truth for
  validity.
- `published: false` on an `invTypes` row means the item is inactive/removed
  from the game (an old blueprint, a design draft, a reskinned duplicate,
  etc.) — most tools should filter on `published = true` unless specifically
  looking at historical/unpublished data.
