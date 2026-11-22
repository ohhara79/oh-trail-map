# Add the 암반천계곡 과천향교 trail

## Context

Today's hike (2026-11-22, 11:23–17:13 KST) was exported from Ramblr as
`ohhara_11401527.gpx`, trip 11401527. Its track name is
`관악산 암반천계곡 암반천계곡샛길탐방 승천거북바위능선 사당능선 자하동천계곡 과천향교`:
from 암반천계곡 by the 서울대 dormitories, along the 암반천계곡 side paths and
up 승천거북바위능선 to 사당능선, then down 자하동천계곡 to 과천향교.

- 3,000 track points, ~6.6 km, ~896 m of raw ascent, elevation 99–582 m
- Bounds: lat 37.4330–37.4577, lon 126.9559–126.9882

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 5 h 50 min it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
seven seconds is still plenty for the map, the stats and the 3D playback, so
the file is taken as it is. The longest gaps (7.5 and 6 minutes) are rests
where the position barely moves, and no step is faster than ~5.5 m/s, so there
is no noisy GPS stretch to drop.

It carries one `<wpt>` stamp (경기옛길 삼남길 제1길 과천향교스탬프), like
several earlier files. The app reads only the track, so it is kept in the file
and simply not drawn.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11401527.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 67 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the start and the end.** It is a one-way traverse
   from 암반천계곡 to 과천향교, so the title is "암반천계곡 과천향교".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   암반천계곡 과천향교 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11401527.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11401527.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11401527.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11401527.gpx` → 3000.
3. 68 trails: `ls data/gpx/*.gpx | wc -l` → 68.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.6 km and 5 h 50 min.
   - Selecting it and pressing `C` zooms to the route from 암반천계곡 over
     사당능선 to 과천향교, with OSM and OpenTopoMap tiles drawn under the
     whole track.
   - Where it overlaps the other 승천거북바위능선 and 자하동천계곡 trails, all
     stay selectable and distinguishable by colour.
   - Its elevation profile runs ~99–582 m with `ohhara_11401527.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
