# High Gate Baptist Cemetery — public records

Public-only burial index for [Cemetery-Website](https://github.com/VoidSignalLabs/Cemetery-Website).

The website loads `graves.json` via jsDelivr:

`https://cdn.jsdelivr.net/gh/VoidSignalLabs/cemetery-public-data@main/graves.json`

## Schema

Aligned with Sunrise CMS burial-site naming:

- `cemetery.key` / `range` / `lot` / `grave` → `burialSiteName`
- `cemeterySvgId` matches the cemetery master SVG element id (for example `2SES-1B-01`)
- optional `findagraveMemorialUrl` per person
- optional cemetery-level `findagraveCemeteryUrl`

## Updating records

1. Replace or regenerate `graves.json` with occupied, publicly releasable interments only.
2. Commit and push to `main`.
3. Wait a minute or two for jsDelivr to refresh (or [purge the cache](https://www.jsdelivr.com/tools/purge) for that URL).

Do **not** include purchasers, reserved-only ownership, fees, addresses, or internal notes.
