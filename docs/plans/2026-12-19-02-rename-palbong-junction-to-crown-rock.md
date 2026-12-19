# Rename 팔봉분기점 to 팔봉능선 왕관바위

## Context

다사51873738, the 국가지점번호판 in 안양시 동안구 between 봉계곡길 and 팔봉능선, is named
`팔봉분기점`. That name came in with `2026-10-05-01-name-g57-and-gwacheon-signs.md`. It
only says that the trail forks here. `팔봉능선 왕관바위` gives the ridge and the rock
instead, so the point can be found by either one.

The name shows in the point popup, the national point list and the list filter.
Filtering for "왕관바위" finds nothing today.

This is a data change only.

## Change

1. **Rename 다사51873738** in `data/national_points_w_name.tsv:253`:

   | 지점번호 | 시/군/구 | 이름 |
   |---|---|---|
   | 다사51873738 | 안양시 동안구 | `팔봉분기점` → `팔봉능선 왕관바위` |

   No brackets, as before. Columns 1–4 and every other row stay byte-identical.

2. **Leave the neighbour alone.** 다사52233738 stays plain `팔봉능선`; the two names
   are still distinct.

3. **Leave the GPX files and old plans alone.** `팔봉분기점` also appears in
   `ohhara_10962501.gpx`, `ohhara_11491293.gpx` and earlier plans. The GPX files are
   kept as recorded, and the plans record what was done at the time.

## Files

| File | Change |
|---|---|
| `data/national_points_w_name.tsv` | 1 name: 팔봉분기점 → 팔봉능선 왕관바위 |

## Verification

1. Only that one row changed:
   `git diff --stat HEAD -- data/national_points_w_name.tsv` shows
   `1 insertion(+), 1 deletion(-)`, and
   `diff <(git show HEAD:data/national_points_w_name.tsv | cut -f1-4) <(cut -f1-4 data/national_points_w_name.tsv)`
   prints nothing.
2. The old name is gone: `grep -c 팔봉분기점 data/national_points_w_name.tsv` → 0, and
   `grep -c '팔봉능선 왕관바위$' data/national_points_w_name.tsv` → 1.
3. No duplicate name within a 시/군/구:
   `awk -F'\t' 'NR>1&&$5!=""{print $2"|"$5}' data/national_points_w_name.tsv | sort | uniq -d`
   prints nothing.
4. No stray whitespace or CR: `grep -nP '[ \t]$|\r' data/national_points_w_name.tsv`
   prints nothing.
5. `npm run build` passes.
6. `npm run preview`: filtering the national point list for "왕관바위" finds
   `팔봉능선 왕관바위`, and its popup shows the same name.
