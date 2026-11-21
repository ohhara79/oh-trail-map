# Add the 관악푸르지오아파트 관음사 trail

## Context

Today's walk (2026-11-21, 07:15–09:44 KST) was exported from Ramblr as
`ohhara_11391112.gpx`, trip 11391112. Its track name is
`관악산 관악푸르지오아파트 까치산공원 효간공이정영묘역 관음사 까치산공원 관악푸르지오아파트`:
from 관악푸르지오아파트 over 까치산공원, past 효간공이정영묘역 to 관음사, and
back the same way over 까치산공원 to the apartments.

- 3,000 track points, ~7.9 km, ~563 m of raw ascent, elevation 61–222 m
- Bounds: lat 37.4674–37.4854, lon 126.9609–126.9763

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 2.5 hours it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
three seconds is still plenty for the map, the stats and the 3D playback, so
the file is taken as it is. It has no `<wpt>` stamps.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11391112.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 66 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the start and the turnaround.** It is a loop that
   starts and ends at 관악푸르지오아파트, and "관악푸르지오아파트 까치산공원"
   is already the title of the short evening loop `ohhara_11327522.gpx`. The
   far point is 관음사, so the title is "관악푸르지오아파트 관음사".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   관악푸르지오아파트 관음사 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11391112.gpx` | New, 3,017 lines, 309 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11391112.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11391112.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11391112.gpx` → 3000.
3. 67 trails: `ls data/gpx/*.gpx | wc -l` → 67.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 7.9 km and 2 h 29 min.
   - Selecting it and pressing `C` zooms to the route between
     관악푸르지오아파트, 까치산공원 and 관음사, with OSM and OpenTopoMap tiles
     drawn under the whole track.
   - Where it overlaps the other 까치산공원 trails, all stay selectable and
     distinguishable by colour.
   - Its elevation profile runs ~61–222 m with `ohhara_11391112.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
