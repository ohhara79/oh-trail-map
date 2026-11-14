# Drop noisy GPS stretches from the 신림현대맨션아파트 trail

## Context

The 관악산공원입구 신림현대맨션아파트 trail (`data/gpx/ohhara_11367326.gpx`,
added in `2026-11-14-01-add-the-gwanaksan-park-sillim-hyundai-mansion-trail.md`)
was taken byte-for-byte from Ramblr. On the map it shows two places where
reception was unstable and the recorded track wanders off the path and doubles
back on itself:

- **12:15:35–12:16:48 KST** (`03:15:35Z`–`03:16:48Z`), 19 points around
  lat 37.4643, lon 126.9405: the track drifts ~40 m north, loops and comes
  back before the next good fix at `03:16:56Z`.
- **16:10:08–16:13:09 KST** (`07:10:08Z`–`07:13:09Z`), 22 points around
  lat 37.4648, lon 126.9340: a ~3-minute scribble west and back, with fixes
  10–25 s apart, before the next good fix at `07:13:51Z`.

These points add zig-zags to the map line, extra length to the distance stat
(~0.2 km) and a jittery stretch to the 3D playback.

`parseGpx` (`src/gpx.ts:137-143`) already reads every `<trkseg>` as its own
segment, and `computeStats` (`src/gpx.ts:77`) only sums distance *within* a
segment. So the cleanest fix is in the data, not the code: cut the bad points
and close the segment at each cut, so no straight line is drawn and no
distance is counted across the gap.

## Change

1. **Delete the 19 points** from `03:15:35Z` through `03:16:48Z`, keeping
   `03:15:33Z` as the last point before the gap and `03:16:56Z` as the first
   after it.
2. **Delete the 22 points** from `07:10:08Z` through `07:13:09Z`, keeping
   `07:10:00Z` and `07:13:51Z` on either side.
3. **Split the track at each cut** by inserting `</trkseg><trkseg>` in place
   of the removed points, so the one segment becomes three
   (744 + 1,569 + 646 points).
4. **Touch nothing else**: the first and last points, the `<wpt>` stamps, the
   track name and the file name stay as they are, so the trail keeps its place
   in the list, its title and its duration.
5. **Commit only that file** plus this plan. `backup/` and `log` stay
   untracked.

## Files

| File | Change |
|---|---|
| `data/gpx/ohhara_11367326.gpx` | −41 track points, 1 → 3 `<trkseg>` |

## Verification

1. `git diff --stat` shows only `data/gpx/ohhara_11367326.gpx` (4 insertions,
   41 deletions) and this plan.
2. Still well-formed GPX:
   `python3 -c "import xml.etree.ElementTree as E; E.parse('data/gpx/ohhara_11367326.gpx')"`
   prints nothing.
3. `grep -c '<trkpt' data/gpx/ohhara_11367326.gpx` → 2959, and
   `grep -c '<trkseg>' data/gpx/ohhara_11367326.gpx` → 3.
4. `npm run build` passes.
5. `npm run preview`:
   - The trail's distance drops from ~13.7 km to ~13.5 km; its duration is
     unchanged (7 h 5 min).
   - Zoomed in at the two spots, the zig-zags are gone and the line shows a
     short break instead of a straight jump.
   - The elevation profile and ▶ 3D playback run end to end without the
     jittery stretches.
