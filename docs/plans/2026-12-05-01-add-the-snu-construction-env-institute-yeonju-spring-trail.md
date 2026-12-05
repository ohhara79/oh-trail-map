# Add the 서울대건설환경종합연구소 연주약수 trail

## Context

Today's hike (2026-12-05, 06:59–10:58 KST) was exported from Ramblr as
`ohhara_11446634.gpx`, trip 11446634. Its track name is
`관악산 서울대건설환경종합연구소 제4야영장 돌탑자락길 돌탑아래 연주약수가는길 연주약수고갯길 봉계곡길 삼거리약수터 제4야영장 서울대건설환경종합연구소`:
from 서울대건설환경종합연구소 past 제4야영장, along 돌탑자락길 to below the
돌탑, up 연주약수가는길 and over 연주약수고갯길, then down 봉계곡길 by
삼거리약수터 and back past 제4야영장 to the start.

- 3,000 track points, ~5.7 km, ~590 m of raw ascent, elevation 193–444 m
- Bounds: lat 37.4360–37.4478, lon 126.9470–126.9542

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 3 h 59 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every five seconds is still plenty for the map, the stats and the 3D playback,
so the file is taken as it is. The longest gaps (1.8, 1.6 and 1.1 minutes) are
rests where the position moves only a few metres, and no step is faster than
~4.7 m/s, so there is no noisy GPS stretch to drop.

It carries one `<wpt>` stamp (무너미고개 관악구), like several earlier files.
The app reads only the track, so it is kept in the file and simply not drawn.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11446634.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 70 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the start and the turnaround.** It is a loop that
   starts and ends at 서울대건설환경종합연구소, which already ends five other
   titles, none of them a loop over 연주약수. The far point is on
   연주약수고갯길, so the title is "서울대건설환경종합연구소 연주약수".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대건설환경종합연구소 연주약수 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11446634.gpx` | New, 3,018 lines, 304 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11446634.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11446634.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11446634.gpx` → 3000.
3. 71 trails: `ls data/gpx/*.gpx | wc -l` → 71.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 5.7 km and 3 h 59 min.
   - Selecting it and pressing `C` zooms to the loop from
     서울대건설환경종합연구소 up to 연주약수고갯길 and back down 봉계곡길, with
     OSM and OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 서울대건설환경종합연구소 trails, all stay
     selectable and distinguishable by colour.
   - Its elevation profile runs ~193–444 m with `ohhara_11446634.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
