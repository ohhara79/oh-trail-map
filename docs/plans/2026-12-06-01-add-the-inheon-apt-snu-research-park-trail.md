# Add the 인헌아파트 서울대연구공원 trail

## Context

Today's hike (2026-12-06, 11:24–17:06 KST) was exported from Ramblr as
`ohhara_11451823.gpx`, trip 11451823. Its track name is
`관악산 인헌아파트 하마바위능선 마당바위약수계곡 하마바위능선 사당능선 마당바위약수계곡 하마바위능선 낙성대능선 상봉약수계곡 서울대연구공원`:
from 인헌아파트 up 하마바위능선, back and forth between 하마바위능선 and
마당바위약수계곡 with a stretch on 사당능선, then over to 낙성대능선 and down
상봉약수계곡 to 서울대연구공원.

- 3,000 track points, ~6.6 km, ~810 m of raw ascent, elevation 95–408 m
- Bounds: lat 37.4571–37.4682, lon 126.9598–126.9684

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 5 h 41 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every seven seconds is still plenty for the map, the stats and the 3D playback,
so the file is taken as it is. The longest gaps (5.5, 4.7, 4.2 and 4.1
minutes) are rests where the position moves only a few metres, and no step is
faster than ~4.5 m/s, so there is no noisy GPS stretch to drop.

It has no `<wpt>` stamps, so there is nothing extra in the file to ignore.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11451823.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 71 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order (하마바위능선 and 마당바위약수계곡 repeat because the route crosses
   between them several times), and the panel shows it as the trail's title,
   wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 인헌아파트 and ends ~340 m away at 서울대연구공원, so the title is
   "인헌아파트 서울대연구공원". 인헌아파트 starts no other trail yet.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   인헌아파트 서울대연구공원 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11451823.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11451823.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11451823.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11451823.gpx` → 3000.
3. 72 trails: `ls data/gpx/*.gpx | wc -l` → 72.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.6 km and 5 h 41 min.
   - Selecting it and pressing `C` zooms to the route from 인헌아파트 over
     하마바위능선 and 사당능선, then 낙성대능선 down 상봉약수계곡 to
     서울대연구공원, with OSM and OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 낙성대능선 and 서울대연구공원 trails, all stay
     selectable and distinguishable by colour.
   - Its elevation profile runs ~95–408 m with `ohhara_11451823.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
