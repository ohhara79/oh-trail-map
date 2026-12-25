# Add the 서울대교수회관입구 서울대기숙사 trail

## Context

Today's hike (2026-12-25, 11:04–17:08 KST) was exported from Ramblr as
`ohhara_11511927.gpx`, trip 11511927. Its track name is
`관악산 서울대교수회관입구 수영장능선 수영장능선주변샛길탐방 암반천계곡 서울대기숙사`:
from 서울대교수회관입구 up 수영장능선, exploring the side paths around
수영장능선, then down 암반천계곡 to 서울대기숙사.

- 3,000 track points, ~6.5 km, ~800 m of raw ascent, elevation 141–385 m
- Bounds: lat 37.4517–37.4608, lon 126.9547–126.9625

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6 h 05 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every seven seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (3.7, 3.2, 2.1, 2.1
and 2.1 minutes) are rests where the position moves less than 3 m, and no step
is longer than 8.5 m or faster than ~4.0 m/s, so there is no noisy GPS stretch
to drop. The raw ascent includes the repeated ups and downs of the side-path
exploring and the usual barometric jitter; the app's own stats smooth it.

Like the previous trail, it carries no `<wpt>` stamp; the app reads only the
track either way.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11511927.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 77 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 서울대교수회관입구 and ends ~640 m away at 서울대기숙사, so the
   title is "서울대교수회관입구 서울대기숙사". 서울대교수회관입구 is the start
   of three other trails (`ohhara_10773005.gpx`, `ohhara_10798451.gpx`,
   `ohhara_11428404.gpx`); 서울대기숙사 is the end of `ohhara_10822458.gpx` and
   `ohhara_11496318.gpx`, and the start of `ohhara_10824543.gpx`. No other
   trail joins the two.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대교수회관입구 서울대기숙사 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11511927.gpx` | New, 3,017 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11511927.gpx | 3017 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11511927.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11511927.gpx` → 3000.
3. 78 trails: `ls data/gpx/*.gpx | wc -l` → 78.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.5 km and 6 h 05 min.
   - Selecting it and pressing `C` zooms to 서울대교수회관입구, up
     수영장능선 and its side paths, then down 암반천계곡 to 서울대기숙사, with
     OSM and OpenTopoMap tiles drawn under the whole track.
   - Where it overlaps the other 수영장능선, 암반천계곡 and 서울대기숙사
     trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~141–385 m with `ohhara_11511927.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
