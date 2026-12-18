# Thresholding - Climbing / DrosoClimb

Video-checked recordings used to set the `falsechambers` threshold.

**Rule in `NLCLIMB.py`:** in window A (the Dark phase, `df.iloc[fps*3:fps*23]`), count the fraction of tracked frames where X is a whole number, ignoring X = 0. Drop the chamber if that is over **35%**.

Chambers dropped earlier by `removenans` are not counted below - they never reach `falsechambers`.

| recording | flies in (video) | empty chambers | chambers kept by code | real flies lost | empty chambers retained |
|---|---|---|---|---|---|
| `2026-07-06_14-04-50` | 4 | 13 | 4 | - | - |
| `2026-07-17_13-16-19` | 11 | 6 | 11 | - | - |
| `2026-07-17_14-09-11` | 13 | 4 | 13 | - | - |
| `2026-07-31_16-39-23` | 12 | 5 | 12 | - | - |
| `2026-08-17_17-05-53` | 12 | 5 | 12 | - | - |
| **total** | **52** | **33** | **52** | **none** | **none** |

Each recording has 17 chambers. Chamber numbers are listed where flies were lost or empty chambers kept; `-` means none.
