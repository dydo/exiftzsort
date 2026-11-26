# Changelog

All notable changes to this project will be documented here.

## [1.1.1] - 2026-11-26
### Fixed
- A broken symlink at the target name was treated as a free name; the symlink then failed and the copy fallback wrote through the broken link to its target. Names occupied by any symlink (even broken) are now skipped, and a failed symlink is an error (no copy fallback). `--copy` creates files with O_EXCL and never overwrites an existing path
- `--cmp-mode filecmp` used `shallow=True`, so two different files with the same size and mtime were treated as duplicates without reading them; it now compares contents

## [1.1.0] - 2026-11-26
### Added
- `-n`, `--dry-run`: report what would be linked/copied without creating directories, links or copies; collisions and duplicates within the run are simulated
- Summary line at the end (`linked`, `copied`, `duplicate`, `already_linked`, `mtime_fallback`, `skipped_dir`, `unsupported`)
- Symlink mode skips sources that a symlink in the output tree already points to (`already_linked`), so re-running over a processed directory adds nothing

### Fixed
- EXIF timestamp selection was nondeterministic (tags were held in a `set`): `DateTimeOriginal` is now always preferred over `DateTimeDigitized` and `DateTime` (edit/save time). `CreateDate` (not a PIL tag name) replaced by `DateTimeDigitized`
- Videos without GPS location always fell back to file mtime (`NameError` on `tz_name` was swallowed); `creation_time` is now used and converted to the configured timezone. `creation_time` without fractional seconds is also accepted, and pre-1971 values fall back to mtime
- Extensions missing the leading dot (`flv`, `m2ts`, `mpg`, `vob`, `wmv`, `mpls`, `trl`) never matched
- `NameError` in the symlink-to-copy fallback path

### Changed
- Per-file "Skipped ... directory" messages moved from WARN to DEBUG (counted in `skipped_dir` instead)
- Output directories are created only when a file is actually written

## [1.0.1] - 2025-07-05
### Added
- `--exif-timezone` now supports `local` (used as default)
- Improved `--help` output with wrapped descriptions and clearer formatting

### Changed
- Reformatted `argparse` definitions using multi-line syntax for readability
- Introduced early return in `convert_location_to_exif_style()` for cleaner logic
- Refactored `get_datetime_from_ffprobe()` to reduce nesting and avoid side-effects when GPS timezone detection fails
- Enhanced skip directory log messages with reasons (e.g., "LINE", "Facebook")

## [1.0.0] - 2025-06-30
### Added
- Initial release
- Organize photos/videos into date-based folders using EXIF or metadata timestamps
- Supports symbolic linking or copying
- Duplicate detection by file comparison or hashing
- Timezone interpretation from EXIF metadata (`--exif-timezone`): supports `"auto"`, `"local"`, and IANA timezone names
- Optional directory skipping with `--enable-skip-dir` and `--skip-dirs`
- User-friendly command-line help with usage examples
