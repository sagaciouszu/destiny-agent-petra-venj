# v0.2.0 - Verified quote file and full world tables

> **Depends On:** INDEX.md
> **Token Estimate:** ~256 tokens

**2026-11-23**

## What's Changed

- New `voice/petra-venj-voice-quotes.md` with 15 verified canon lines grouped
  under Reef expertise and duty, Field operations, Direct manner, Hive enmity,
  Scorn hunting, Guardian partnership and Dry humor.
- `world/factions.md` adds the Reef, the Awoken, the Hive, the Scorn, the House
  of Light and the Cabal.
- `world/relationships-map.md` grew from 4 edges to 11, adding Mara Sov, Crow
  and Uldren, the Techeuns, Spider, Variks, Cayde-6, Riven, Fikrul and the
  Scorn, Xivu Arath and the Drifter.
- `world/locations.md` becomes a location table: The Dreaming City, The Tangled
  Shore, The Reef, The Last City and The Blind Well.
- README and TOOLS.md move the query interface count from 98 to 101 checks.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
