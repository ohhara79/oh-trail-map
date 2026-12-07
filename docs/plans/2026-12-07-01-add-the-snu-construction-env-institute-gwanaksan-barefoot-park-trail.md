# Add the 서울대건설환경종합연구소 관악산맨발공원 trail

## Context

Today's hike (2026-12-07, 12:03–16:48 KST) was exported from Ramblr as
`ohhara_11453656.gpx`, trip 11453656. Its track name is
`관악산 서울대건설환경종합연구소 제4야영장 제5야영장 우거지약수터 평지사거리 삼거리약수터 학바위능선 제2광장 전암암장가는길 성주암 관악산맨발공원`:
from 서울대건설환경종합연구소 past the 제4 and 제5 campgrounds and
우거지약수터, through 평지사거리 and 삼거리약수터, up 학바위능선, then down
by 제2광장 and the path toward 전암암장, past 성주암 to 관악산맨발공원.

- 3,000 track points, ~10.1 km, ~800 m of raw ascent, elevation 110–384 m
- Bounds: lat 37.4387–37.4678, lon 126.9381–126.9524

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 4 h 46 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every six seconds is still plenty for the map, the stats and the 3D playback,
so the file is taken as it is. The longest gaps (4.1, 2.9, 2.6 and 2.2
minutes) come in one rest where the position moves only a few metres, and no
step is faster than ~4 m/s, so there is no noisy GPS stretch to drop.

It carries one `<wpt>` stamp (무너미고개 관악구), as 43 of the existing files
carry stamps. The app reads only the track, so it is kept as exported and
ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11453656.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 72 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 서울대건설환경종합연구소 and ends ~2.3 km away at 관악산맨발공원,
   so the title is "서울대건설환경종합연구소 관악산맨발공원".
   서울대건설환경종합연구소 is already the start or end of several trails;
   관악산맨발공원 is passed by the 2026-10-18 맨발공원 trail but ends none yet.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대건설환경종합연구소 관악산맨발공원 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11453656.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11453656.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11453656.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11453656.gpx` → 3000.
3. 73 trails: `ls data/gpx/*.gpx | wc -l` → 73.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 10.1 km and 4 h 46 min.
   - Selecting it and pressing `C` zooms to the route from
     서울대건설환경종합연구소 past the campgrounds and 우거지약수터, up
     학바위능선, then down past 성주암 to 관악산맨발공원, with OSM and
     OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 서울대건설환경종합연구소, 학바위능선 and
     성주암 trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~110–384 m with `ohhara_11453656.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
