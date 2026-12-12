# Add the 국가기술표준원 서울대건설환경종합연구소 trail

## Context

Today's hike (2026-12-12, 10:19–17:17 KST) was exported from Ramblr as
`ohhara_11467340.gpx`, trip 11467340. Its track name is
`관악산 국가기술표준원 성묘지능선 장군바위1능선 장군바위2능선 장군바윗골계곡 장군바위능선 봉계곡길 학바위능선 연주약수 넓은계곡 서울대건설환경종합연구소`:
from 국가기술표준원 on the 과천 side up 성묘지능선, across the 장군바위 1st
and 2nd ridges and down 장군바윗골계곡, back up 장군바위능선, along 봉계곡길
to 학바위능선, then down by 연주약수 and 넓은계곡 to 서울대건설환경종합연구소.

- 3,000 track points, ~8.1 km, ~1,500 m of raw ascent, elevation 101–640 m
- Bounds: lat 37.4236–37.4472, lon 126.9495–126.9777

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6 h 57 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every eight seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (6.6, 5.1, 3.4, 3.2
and 3.0 minutes) are rests where the position moves less than 4 m, and no step
is faster than ~3.8 m/s, so there is no noisy GPS stretch to drop. The raw
ascent is high because the route climbs and drops between several ridges, plus
the usual barometric jitter; the app's own stats smooth it.

Unlike 44 of the existing files, it carries no `<wpt>` stamp; the app reads
only the track either way.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11467340.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 73 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 국가기술표준원 and ends ~3.6 km away at 서울대건설환경종합연구소,
   so the title is "국가기술표준원 서울대건설환경종합연구소".
   서울대건설환경종합연구소 is already the start or end of several trails;
   국가기술표준원 is the start of only one other (`ohhara_10843557.gpx`, from
   the initial import).
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   국가기술표준원 서울대건설환경종합연구소 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11467340.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11467340.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11467340.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11467340.gpx` → 3000.
3. 74 trails: `ls data/gpx/*.gpx | wc -l` → 74.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 8.1 km and 6 h 57 min.
   - Selecting it and pressing `C` zooms to the route from 국가기술표준원 up
     성묘지능선, across the 장군바위 ridges, along 학바위능선, then down past
     연주약수 to 서울대건설환경종합연구소, with OSM and OpenTopoMap tiles drawn
     under the whole track.
   - Where it overlaps the other 국가기술표준원, 학바위능선, 연주약수 and
     서울대건설환경종합연구소 trails, all stay selectable and distinguishable
     by colour.
   - Its elevation profile runs ~101–640 m with `ohhara_11467340.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
