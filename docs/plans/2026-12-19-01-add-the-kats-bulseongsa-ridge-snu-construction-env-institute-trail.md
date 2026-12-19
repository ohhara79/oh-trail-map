# Add the 국가기술표준원 불성사능선 서울대건설환경종합연구소 trail

## Context

Today's hike (2026-12-19, 09:39–17:13 KST) was exported from Ramblr as
`ohhara_11491293.gpx`, trip 11491293. Its track name is
`관악산 국가기술표준원 백운사능선 불성사계곡 불성사능선 팔봉분기점 봉계곡길 돌탑아래 돌탑자락길 넓은계곡 서울대건설환경종합연구소`:
from 국가기술표준원 on the 과천 side by 백운사능선, 불성사계곡 and
불성사능선 to 팔봉분기점, then along 봉계곡길, past 돌탑아래 and 돌탑자락길,
and by 넓은계곡 to 서울대건설환경종합연구소.

- 3,000 track points, ~8.3 km, ~1,310 m of raw ascent, elevation 88–581 m
- Bounds: lat 37.4234–37.4472, lon 126.9495–126.9797

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 7 h 34 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every nine seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (7.2, 3.6, 2.9, 2.8
and 2.7 minutes) are rests where the position moves less than 5 m, and no step
is faster than ~3.3 m/s, so there is no noisy GPS stretch to drop. The raw
ascent includes the usual barometric jitter; the app's own stats smooth it.

It carries one `<wpt>` stamp (관악산 육봉 국기봉_과천), as 44 of the existing
files carry stamps. The track passes within 8 m of it, next to its highest
point. The app reads only the track, so the stamp is kept as exported and
ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11491293.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 75 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start, 불성사능선 and the end.** It is not a
   loop: it starts at 국가기술표준원 and ends ~3.7 km away at
   서울대건설환경종합연구소. The usual start-and-end title would repeat that of
   the 2026-12-12 trail (`ohhara_11467340.gpx`), which joins the same two places
   over the 장군바위 ridges, so 불성사능선 goes in the middle to tell them
   apart.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   국가기술표준원 불성사능선 서울대건설환경종합연구소 trail". `backup/` and
   `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11491293.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11491293.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11491293.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11491293.gpx` → 3000.
3. 76 trails: `ls data/gpx/*.gpx | wc -l` → 76.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 8.3 km and 7 h 34 min.
   - Selecting it and pressing `C` zooms to the route from 국가기술표준원 by
     백운사능선 and 불성사능선 to 팔봉분기점, then along 봉계곡길 and
     넓은계곡 to 서울대건설환경종합연구소, with OSM and OpenTopoMap tiles drawn
     under the whole track.
   - Where it overlaps the other 국가기술표준원, 불성사, 봉계곡길 and
     서울대건설환경종합연구소 trails, all stay selectable and distinguishable
     by colour.
   - Its elevation profile runs ~88–581 m with `ohhara_11491293.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
