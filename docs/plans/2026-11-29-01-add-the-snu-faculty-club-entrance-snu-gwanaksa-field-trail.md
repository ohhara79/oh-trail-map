# Add the 서울대교수회관입구 서울대관악사운동장 trail

## Context

Today's hike (2026-11-29, 11:11–17:19 KST) was exported from Ramblr as
`ohhara_11428404.gpx`, trip 11428404. Its track name is
`관악산 서울대교수회관입구 암반천계곡 암반천계곡주변샛길탐방 승천거북바위능선 암반천계곡 사당능선 암반천계곡 사당능선 마당바위능선 마당바위계곡 서울대관악사운동장`:
from 서울대교수회관입구, up 암반천계곡 with a detour along the side paths
around it, over 승천거북바위능선, two loops between 암반천계곡 and 사당능선,
then down 마당바위능선 and 마당바위계곡 and out at 서울대관악사운동장.

- 3,000 track points, ~6.7 km, ~974 m of raw ascent, elevation 143–584 m
- Bounds: lat 37.4468–37.4619, lon 126.9546–126.9698

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6 h 7 min it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
seven seconds is still plenty for the map, the stats and the 3D playback, so
the file is taken as it is. The longest gaps (4.3, 2.9 and 2.8 minutes) are
rests where the position moves only a couple of metres, and no step is faster
than ~4.4 m/s, so there is no noisy GPS stretch to drop.

It carries no `<wpt>`, so there is nothing extra in the file the app ignores.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11428404.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 69 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the start and the end.** It is a one-way traverse
   from 서울대교수회관입구 to 서울대관악사운동장, so the title is
   "서울대교수회관입구 서울대관악사운동장".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대교수회관입구 서울대관악사운동장 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11428404.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11428404.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11428404.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11428404.gpx` → 3000.
3. 70 trails: `ls data/gpx/*.gpx | wc -l` → 70.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.7 km and 6 h 7 min.
   - Selecting it and pressing `C` zooms to the route from 서울대교수회관입구
     up 암반천계곡 and over 사당능선 to 서울대관악사운동장, with OSM and
     OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 암반천계곡, 승천거북바위능선, 사당능선 and
     마당바위능선 trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~143–584 m with `ohhara_11428404.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
