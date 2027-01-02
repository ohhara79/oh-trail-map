# Add the 신우초등학교 관악산공원입구 trail

## Context

Today's hike (2027-01-02, 10:30–15:26 KST) was exported from Ramblr as
`ohhara_11539152.gpx`, trip 11539152. Its track name is
`관악산 신우초등학교 신우초등학교주변샛길탐방 돌산 돌산주변샛길탐방 관악산공원입구`:
from 신우초등학교, exploring the side paths around it, up 돌산 and its side
paths, then down to 관악산공원입구.

- 3,000 track points, ~9.5 km, ~731 m of raw ascent, elevation 81–252 m
- Bounds: lat 37.4596–37.4684, lon 126.9320–126.9481

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 4 h 57 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
about every six seconds is plenty for the map, the stats and the 3D playback, so
the file is taken as it is. The longest gaps (4.4, 3.2, 3.0, 2.5 and 2.1
minutes) are rests where the position moves less than 4 m, and no step is longer
than 13 m or faster than ~4.7 m/s, so there is no noisy GPS stretch to drop. The
raw ascent includes the repeated ups and downs of the side-path exploring and
the usual barometric jitter; the app's own stats smooth it.

It carries one `<wpt>` stamp (서울둘레길2.0_12코스 관악산공원입구스탬프), as 49 of
the existing files carry stamps. The track passes within 12 m of it. The app
reads only the track, so the stamp is kept as exported and ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11539152.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 82 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it starts
   at 신우초등학교 and ends ~1.4 km away at 관악산공원입구, so the title is
   "신우초등학교 관악산공원입구". No earlier trail has that title; the two that
   list 신우초등학교 only pass through it.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   신우초등학교 관악산공원입구 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11539152.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11539152.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11539152.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11539152.gpx` → 3000.
3. 83 trails: `ls data/gpx/*.gpx | wc -l` → 83.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 9.5 km and 4 h 57 min.
   - Selecting it and pressing `C` zooms to 신우초등학교 and its side paths, 돌산
     and its side paths, then 관악산공원입구, with OSM and OpenTopoMap tiles
     drawn under the whole track.
   - Where it overlaps the other 돌산, 관악산공원입구 and 신우초등학교 trails, all
     stay selectable and distinguishable by colour.
   - Its elevation profile runs ~81–252 m with `ohhara_11539152.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
