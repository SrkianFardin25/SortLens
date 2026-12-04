# Task 10: Real Takeout audit fixes
Status: done
Roadmap line: `Full Takeout metadata` / `Exact + near duplicates` / `Review + approve/undo`

## Why
Live testing on a real 20 GB Google Takeout zip exposed six bugs and performance bottlenecks across Takeout sidecar matching, album detection, Locked Folder handling, zip reading speed, duplicate byte counts / pHash tuning, corrupt file timestamps, and shared sidecar moves.

## Fix
- `app/importers/takeout.py`: keep zip archives open via `MediaReader` across `scan_takeout`, match `(n)`-in-original-filename sidecars (`DSC_0124 (1).jpg`), ignore non-album root JSONs (`shared_album_comments.json`, `user-generated-memory-titles.json`), recognize `Locked Folder` / `inLockedFolder` as `special_folder="locked_folder"`.
- `app/db/store.py`: bump `IMPORTER_VERSION` to `3`.
- `app/pipeline/dupes.py` & `app/pipeline/solo.py`: skip `locked_folder`, tune `NEAR_DISTANCE = 4`, record `near_bytes` and `album_copy_bytes`, keep `status="error"` consistent when image decode fails, raise `_phash` pixel cap for stitched panoramas.
- `app/pipeline/dates.py`: guard `datetime.fromtimestamp` against corrupt/overflowing `mtime`.
- `app/core/plans.py`: handle multiple items sharing one sidecar inside the same plan (`apply` and `undo`).

## Done when
- [x] Regression tests fail before fixes and pass after fixes
- [x] `scripts/check.sh` passes
- [x] Re-verified on real 20 GB Takeout zip
