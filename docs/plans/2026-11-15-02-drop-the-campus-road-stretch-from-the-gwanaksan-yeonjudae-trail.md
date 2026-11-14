# Drop the campus road stretch from the 관악산공원입구 과천향교 trail

## Context

The 관악산 관악산공원입구 … 연주대 … 과천향교 trail
(`data/gpx/ohhara_10840733.gpx`) is one 3,000-point segment straight from
Ramblr. Between 호수공원 and the 자운암 climb, the recording follows paved
roads through the 서울대학교 campus (past 서울대학교제1공학관) before the
track reaches the mountain path. That stretch is not trail: it adds a road
walk to the map line, ~0.66 km to the distance stat, and a flat urban detour
to the elevation profile and 3D playback.

- **05:43:20–05:52:15 KST, 25 Jul** (`2026-07-24T20:43:20Z`–`20:52:15Z`),
  232 points from lat 37.4515, lon 126.9499 to lat 37.4499, lon 126.9520.
  The last mountain-side point before it is `20:43:18Z` and the first one
  after it is `20:52:24Z`.

`parseGpx` (`src/gpx.ts:139`) reads every `<trkseg>` as its own segment, and
`computeStats` (`src/gpx.ts:77`) only sums distance within a segment. So the
fix belongs in the data, not the code: cut the road points and close the
segment at the cut, so no straight line is drawn and no distance is counted
across the gap.

## Change

1. **Delete the 232 points** from `20:43:20Z` through `20:52:15Z`, keeping
   `20:43:18Z` as the last point before the gap and `20:52:24Z` as the first
   after it.
2. **Split the track at the cut** by inserting `</trkseg><trkseg>` in place of
   the removed points, so the one segment becomes two (666 + 2,102 points).
3. **Touch nothing else**: the first and last points, the `<wpt>` stamps, the
   track name and the file name stay as they are, so the trail keeps its place
   in the list, its title and its duration.
4. **Commit only that file** plus this plan. `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_10840733.gpx` | −232 track points, 1 → 2 `<trkseg>` |

## Verification

1. `git diff --stat` shows only `data/gpx/ohhara_10840733.gpx` (2 insertions,
   232 deletions) and this plan.
2. Still well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_10840733.gpx')"`
   prints nothing.
3. `grep -c '<trkpt' data/gpx/ohhara_10840733.gpx` → 2768, and
   `grep -c '<trkseg>' data/gpx/ohhara_10840733.gpx` → 2.
4. `npm run build` passes.
5. `npm run preview`:
   - The trail's distance drops from ~8.6 km to ~7.9 km; its duration is
     unchanged.
   - Zoomed in on the 서울대학교 campus, the road stretch is gone and the line
     shows a short break instead of a straight jump.
   - The elevation profile and ▶ 3D playback run end to end without the road
     detour.
