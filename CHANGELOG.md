# Changelog

## 1.1.1 (2026-12-26)

- The full KCD2 zip is back, repacked with merge builder 1.0.1. Everything else in it is the same as in 1.1.

## KCD2 merge builder 1.0.1 (2026-12-26)

- The merge builder is now an ordinary program folder instead of a single self-unpacking exe. 18 of 67 VirusTotal scanners flagged the old zip, mostly with generic names; the new one shows 0 of 68. What it does hasn't changed.
- The two 1.1 zips were taken down, because both held the old exe.

## 1.1 (2026-12-20)

- KCD2 merge builder now ships as a Windows program (`KCD2MergeBuilder.exe`). Python is no longer needed. `Build-Merge.bat` still works and runs it.
- The merge builder's output is now identical from run to run. Before, the order of XML attributes in merged files could change between runs; the merged content was the same.
- New licence: the Loveless Gaming Free-Use License (free to use; no re-uploads or modified copies without asking). Version 1.0 stays MIT.

## 1.0 (2026-11-17)

- First release, Kingdom Come: Deliverance II: the merge builder, a tuned `user.cfg`, the key scheme, small fixes and experimental console scripts.
