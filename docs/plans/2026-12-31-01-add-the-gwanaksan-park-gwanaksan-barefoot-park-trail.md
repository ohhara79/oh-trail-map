# Add the 관악산공원입구 관악산맨발공원 trail

## Context

Today's hike (2026-12-31, 10:02–17:09 KST) was exported from Ramblr as
`ohhara_11531442.gpx`, trip 11531442. Its track name is
`관악산 관악산공원입구 돌산 돌산주변샛길탐방 관악산샘말공원 고시공원 신우초등학교 관악산맨발공원`:
from 관악산공원입구 up 돌산, exploring the side paths around it, then past
관악산샘말공원, 고시공원 and 신우초등학교 to 관악산맨발공원.

- 3,000 track points, ~11.8 km, ~1,143 m of raw ascent, elevation 75–258 m
- Bounds: lat 37.4570–37.4685, lon 126.9331–126.9479

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 7 h 7 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every eight or nine seconds is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (7.0, 6.2, 4.3, 3.4
and 2.7 minutes) are rests where the position moves less than 4 m. One step is
27 m long, but over 10 seconds (~2.7 m/s) and in line with the points around
it; no other is longer than 13.2 m, and none is faster than ~4.4 m/s, so there
is no noisy GPS stretch to drop. The raw ascent includes the repeated ups and
downs of the side-path exploring and the usual barometric jitter; the app's own
stats smooth it.

It carries two `<wpt>` stamps (서울둘레길2.0_12코스 관악산공원입구스탬프 and
삼성산 돌산 국기봉_관악구), as 47 of the existing files carry stamps. The track
passes ~65 m from the first and within 7 m of the second. The app reads only the
track, so the stamps are kept as exported and ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11531442.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 80 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 관악산공원입구 and ends ~310 m away at 관악산맨발공원, so the title
   is "관악산공원입구 관악산맨발공원". The 2026-10-18 trail
   (`ohhara_11246729.gpx`) has the close title "관악산공원입구 맨발공원", but it
   goes on to 대학동동네숲 and doesn't list 돌산; the full 관악산맨발공원 keeps
   the two apart.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   관악산공원입구 관악산맨발공원 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11531442.gpx` | New, 3,019 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11531442.gpx | 3019 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11531442.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11531442.gpx` → 3000.
3. 81 trails: `ls data/gpx/*.gpx | wc -l` → 81.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 11.8 km and 7 h 7 min.
   - Selecting it and pressing `C` zooms to 관악산공원입구, 돌산 and its side
     paths, then 관악산샘말공원, 고시공원 and 신우초등학교 to 관악산맨발공원,
     with OSM and OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 돌산, 관악산공원입구 and 관악산맨발공원 trails,
     all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~75–258 m with `ohhara_11531442.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
