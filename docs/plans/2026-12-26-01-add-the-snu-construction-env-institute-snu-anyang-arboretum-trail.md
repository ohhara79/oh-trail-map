# Add the 서울대건설환경종합연구소 서울대안양수목원 trail

## Context

Today's hike (2026-12-26, 10:25–17:15 KST) was exported from Ramblr as
`ohhara_11515895.gpx`, trip 11515895. Its track name is
`관악산 서울대건설환경종합연구소 우거지약수터 우거지약수터주변샛길탐방 서울대안양수목원 염불암능선 거북바위계곡 서울대건설환경종합연구소`:
a loop from 서울대건설환경종합연구소 past 우거지약수터, exploring the side
paths around it, over 무너미고개 to 서울대안양수목원, then up 염불암능선 over
삼성산 and down 거북바위계곡 back to 서울대건설환경종합연구소.

- 3,000 track points, ~17.0 km, ~1,107 m of raw ascent, elevation 105–543 m
- Bounds: lat 37.4190–37.4478, lon 126.9336–126.9503

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6 h 50 min it reaches Ramblr's 3,000-point cap, like the other long
trips (see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point
every eight seconds or so is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is. The longest gaps (5.9, 5.0, 2.7, 2.3
and 1.7 minutes) are rests where the position moves less than 7 m, and no step
is longer than 14.5 m or faster than ~3.6 m/s, so there is no noisy GPS stretch
to drop. The raw ascent includes the usual barometric jitter; the app's own
stats smooth it.

It carries three `<wpt>` stamps (삼성산 안양, 삼성산 삼성산 국기봉_안양 and
무너미고개 관악구), as 45 of the existing files carry stamps. The track passes
within 5 m of the last two and ~61 m from the first. The app reads only the
track, so the stamps are kept as exported and ignored.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11515895.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 78 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title, wrapping it as needed.
2. **Name the commit after the start and the turnaround.** It is a loop that
   starts and ends within 5 m at 서울대건설환경종합연구소, which is already the
   start or end of many trails. The far point, ~3.4 km away, is on the
   서울대안양수목원 side, so the title is "서울대건설환경종합연구소
   서울대안양수목원". No other trail's title has 서울대안양수목원 in it.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   서울대건설환경종합연구소 서울대안양수목원 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11515895.gpx` | New, 3,020 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11515895.gpx | 3020 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11515895.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11515895.gpx` → 3000.
3. 79 trails: `ls data/gpx/*.gpx | wc -l` → 79.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 17.0 km and 6 h 50 min.
   - Selecting it and pressing `C` zooms to the loop from
     서울대건설환경종합연구소 past 우거지약수터 to 서울대안양수목원, then up
     염불암능선 and down 거북바위계곡, with OSM and OpenTopoMap tiles drawn
     under the whole track.
   - Where it overlaps the other 우거지약수터, 무너미고개 and 거북바위계곡
     trails, all stay selectable and distinguishable by colour.
   - Its elevation profile runs ~105–543 m with `ohhara_11515895.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
