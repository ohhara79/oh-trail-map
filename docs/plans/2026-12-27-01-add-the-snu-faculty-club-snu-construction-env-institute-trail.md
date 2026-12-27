# Add the 서울대교수회관입구 서울대건설환경종합연구소 trail

## Context

Today's hike (2026-12-27, 11:07–15:21 KST) was exported from Ramblr as
`ohhara_11519261.gpx`, trip 11519261. Its track name is
`관악산 서울대교수회관입구 수영장능선 수영장능선주변샛길탐방 연주대 도림천계곡 서울대건설환경종합연구소`:
from 서울대교수회관입구 up 수영장능선, exploring the side paths around it, to
연주대, then down 도림천계곡 to 서울대건설환경종합연구소.

- 3,000 track points, ~6.3 km, ~836 m of raw ascent, elevation 179–684 m
- Bounds: lat 37.4421–37.4560, lon 126.9499–126.9652

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 4 h 14 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every five seconds or so is plenty for the map, the stats and the 3D playback,
so the file is taken as it is. The longest gaps (5.3, 3.6, 2.0, 1.6 and 1.4
minutes) are rests where the position moves less than 5 m, and no step is
longer than 9 m or faster than ~4.1 m/s, so there is no noisy GPS stretch to
drop. The raw ascent includes the repeated ups and downs of the side-path
exploring and the usual barometric jitter; the app's own stats smooth it.

The recorded elevation reads high at the top: ~682 m at 연주대, where the other
trails that pass it read 610–651 m. The position there is fine, so it only
lifts the peak of the elevation profile, and the export is kept unedited.

It carries one `<wpt>` stamp (관악산 연주대_관악구), as 46 of the existing files
carry stamps, and the track passes within 10 m of it. The app reads only the
track, so the stamp is kept as exported and ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11519261.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 79 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the end.** It is not a loop: it
   starts at 서울대교수회관입구 and ends ~980 m away at
   서울대건설환경종합연구소, so the title is "서울대교수회관입구
   서울대건설환경종합연구소". `ohhara_10798451.gpx` joins the same two places
   over 수영장능선, 연주대 and 도림천계곡, but without the side paths; it came
   in with the first batch of trails, so no other commit has this title.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대교수회관입구 서울대건설환경종합연구소 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11519261.gpx` | New, 3,018 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11519261.gpx | 3018 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11519261.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11519261.gpx` → 3000.
3. 80 trails: `ls data/gpx/*.gpx | wc -l` → 80.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 6.3 km and 4 h 14 min.
   - Selecting it and pressing `C` zooms to 서울대교수회관입구, up 수영장능선
     and its side paths to 연주대, then down 도림천계곡 to
     서울대건설환경종합연구소, with OSM and OpenTopoMap tiles drawn under the
     whole track.
   - Where it overlaps the other 수영장능선, 연주대 and 도림천계곡 trails, all
     stay selectable and distinguishable by colour.
   - Its elevation profile runs ~179–684 m with `ohhara_11519261.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
