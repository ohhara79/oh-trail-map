# Add the 안릉부원군강득룡묘역 서울대건설환경종합연구소 trail

## Context

Today's hike (2026-11-28, 10:08–17:33 KST) was exported from Ramblr as
`ohhara_11422415.gpx`, trip 11422415. Its track name is
`관악산 안릉부원군강득룡묘역 과천시청계곡 일명사지능선 케이블카능선 새바위1능선 자하동천계곡 새바위2능선 케이블카능선 도림천계곡 학바위능선 서울대건설환경종합연구소`:
from the 안릉부원군 강득룡 묘역 on the 과천 side, up 과천시청계곡 and
일명사지능선 to 케이블카능선, a loop down 새바위1능선 into 자하동천계곡 and
back up 새바위2능선 to 케이블카능선, then down 도림천계곡, over 학바위능선
and out at 서울대건설환경종합연구소.

- 3,000 track points, ~8.8 km, ~1,352 m of raw ascent, elevation 91–652 m
- Bounds: lat 37.4284–37.4473, lon 126.9499–126.9873

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 7 h 25 min it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
nine seconds is still plenty for the map, the stats and the 3D playback, so
the file is taken as it is. The longest gaps (9.6 and 5 minutes) are rests
where the position moves only a few metres, and no step is faster than
~4.9 m/s, so there is no noisy GPS stretch to drop.

It carries one `<wpt>` (관악산 학바위 국기봉_안양), like several earlier
files. The app reads only the track, so it is kept in the file and simply not
drawn.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11422415.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 68 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the start and the end.** It is a one-way traverse
   from 안릉부원군강득룡묘역 to 서울대건설환경종합연구소, so the title is
   "안릉부원군강득룡묘역 서울대건설환경종합연구소".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   안릉부원군강득룡묘역 서울대건설환경종합연구소 trail". `backup/` and `log`
   stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11422415.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11422415.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11422415.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11422415.gpx` → 3000.
3. 69 trails: `ls data/gpx/*.gpx | wc -l` → 69.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 8.8 km and 7 h 25 min.
   - Selecting it and pressing `C` zooms to the route from the 과천 side over
     케이블카능선 and 학바위능선 to 서울대건설환경종합연구소, with OSM and
     OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 케이블카능선, 자하동천계곡 and 학바위능선
     trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~91–652 m with `ohhara_11422415.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
