# High Gate Baptist Cemetery — public records

Public-only burial index for [Cemetery-Website](https://github.com/VoidSignalLabs/Cemetery-Website).

The website loads `graves.json` via jsDelivr:

`https://cdn.jsdelivr.net/gh/VoidSignalLabs/cemetery-public-data@main/graves.json`

## Updating records

1. Replace or regenerate `graves.json` with Occupied + Confirmed burials only.
2. Commit and push to `main`.
3. Wait a minute or two for jsDelivr to refresh (or [purge the cache](https://www.jsdelivr.com/tools/purge) for that URL).

Do **not** include reservation owners, fees, internal notes, or uncertain identities.

## Schema

See the cemetery website README for the full `sections` / `people` schema.
