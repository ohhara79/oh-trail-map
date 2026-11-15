# Add the 승천거북바위능선 서울대건설환경종합연구소 trail

## Context

Today's hike (2026-11-15, 11:14–17:47 KST) was exported from Ramblr as
`ohhara_11374073.gpx`, trip 11374073. Its track name is
`관악산 승천거북바위능선 암반천계곡 암반계곡능선 사당능선 자하동천능선 자하동천계곡 관악사 연주대 자운암능선 서울대건설환경종합연구소`:
from the foot of 승천거북바위능선 by the 서울대 dormitories, down 암반천계곡
and up 암반계곡능선 to 사당능선, over 자하동천능선 and 자하동천계곡 to 관악사
and 연주대, then down 자운암능선 to 서울대건설환경종합연구소.

- 3,000 track points, ~7.3 km, ~1,004 m of raw ascent, elevation 157–657 m
- Bounds: lat 37.4421–37.4605, lon 126.9495–126.9730

That box is inside `TILE_BOUNDS` (lat 37.39–37.49, lon 126.90–127.00,
`src/basemaps.ts:27`), so the local OSM, OpenTopoMap and terrain tiles cover it
and no tile refetch is needed.

At about 6.5 hours it hits Ramblr's 3,000-point cap, like the other long trips
(see `2026-10-17-01-add-the-yongma-and-songamsa-trails.md`). A point every
eight seconds is still plenty for the map, the stats and the 3D playback, so
the file is taken as it is.

It carries two `<wpt>` stamps (관악산 자운암 국기봉 and 관악산 연주대), like
several earlier files. The app reads only the track, so they are kept in the
file and simply not drawn.

Trails are whatever `.gpx` files are in `data/gpx/` (`src/trailFiles.ts`),
bundled at build time and sorted by file name. So adding the file is the whole
change: no code, no list to update.

## Change

1. **Add the file** as `data/gpx/ohhara_11374073.gpx`, byte-for-byte as Ramblr
   exports it. Keep Ramblr's name, as the other 65 files do, and leave the
   track name as is: it follows the usual `관악산 …` followed by the places in
   order, and the panel shows it as the trail's title.
2. **Name the commit "start end".** The track begins on 승천거북바위능선 (the
   name has no separate trailhead, unlike `ohhara_10824543.gpx`'s
   `서울대기숙사 승천거북바위능선 …`) and ends at 서울대건설환경종합연구소, so
   the title is "승천거북바위능선 서울대건설환경종합연구소".
3. **Leave `data/meta.json` alone.** `published_time` is the page's publish
   date, not a last-updated date, and a new trail doesn't change it.
4. **Stage only that file** plus this plan, and commit them as "Add the
   승천거북바위능선 서울대건설환경종합연구소 trail". `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11374073.gpx` | New, 3,019 lines, 310 KB |

## Verification

1. Only the new files are staged: `git diff --cached --stat` shows
   `data/gpx/ohhara_11374073.gpx | 3019 +++` and this plan.
2. It is well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11374073.gpx')"`
   prints nothing, and `grep -c '<trkpt' data/gpx/ohhara_11374073.gpx` → 3000.
3. 66 trails: `ls data/gpx/*.gpx | wc -l` → 66.
4. `npm run build` passes and emits one more GPX chunk under `dist/assets/`.
5. `npm run preview`:
   - The new trail is last in the trail list (it sorts last by file name), with
     its own colour and stats of about 7.3 km and 6 h 33 min.
   - Selecting it and pressing `C` zooms to the route between the 서울대
     dormitories, 사당능선 and 연주대, with OSM and OpenTopoMap tiles drawn
     under the whole track.
   - Where it overlaps the 서울대기숙사 승천거북바위능선 and the
     서울대건설환경종합연구소 자운암능선 trails, all stay selectable and
     distinguishable by colour.
   - Its elevation profile runs ~157–657 m with `ohhara_11374073.gpx` in the
     corner, and ▶ 3D plays it over the terrain.
