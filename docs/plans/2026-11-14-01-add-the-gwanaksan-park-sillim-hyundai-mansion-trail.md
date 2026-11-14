# Add the 관악산공원입구 신림현대맨션아파트 trail

## Context

Today's hike (2026-11-14, 10:11–17:16 KST) was exported from Ramblr as
`ohhara_11367326.gpx`, trip 11367326. Its track name is
`관악산 관악산공원입구 관악산맨발공원 신동아블루아파트 관악산샘말공원 고시공원 신우초등학교 신림현대맨션아파트 관악산공원입구`:
a loop from the 관악산공원 entrance, past 관악산맨발공원, along the 신림 side
through 관악산샘말공원, 고시공원 and 신우초등학교 to 신림현대맨션아파트, and
back to the 관악산공원 entrance.

- 3,000 track points, ~13.7 km, ~1,122 m of raw ascent, elevation 74–256 m
- Bounds: lat 37.4591–37.4684, lon 126.9325–126.9481

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 7 hours it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
eight or nine seconds is still plenty for the map, the stats and the 3D
playback, so the file is taken as it is.

It carries two `<wpt>` stamps (the 서울둘레길 12코스 관악산공원입구 stamp and
삼성산 돌산 국기봉), like several earlier files. The app reads only the track,
so they are kept in the file and simply not drawn.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11367326.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 64 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit after the turnaround.** The track starts and ends at
   관악산공원입구, so the usual "start end" title would repeat itself; use the
   start and the last new place, 신림현대맨션아파트, instead.
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   관악산공원입구 신림현대맨션아파트 trail". `backup/` and `log` stay untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11367326.gpx` | New, 3,019 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11367326.gpx | 3019 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11367326.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11367326.gpx` → 3000.
3. 65 trails: `ls data/gpx/*.gpx | wc -l` → 65.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 13.7 km and 7 h 5 min.
   - Selecting it and pressing `C` zooms to the loop between the 관악산공원
     entrance and 신림, with OSM and OpenTopoMap tiles drawn under the whole
     track.
   - Where it overlaps the 관악산공원입구 맨발공원 trail, both stay selectable
     and distinguishable by colour.
   - Its elevation profile runs ~74–256 m with `ohhara_11367326.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
