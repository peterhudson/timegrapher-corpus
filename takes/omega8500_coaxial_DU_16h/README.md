# Omega 8500 (co-axial escapement), dial up, 15 h 53 min

Example take, recorded by the corpus maintainer on the watch lent for co-axial testing that also gave `omega8500_coaxial_DU_3h`; the watch's owner is not named. It is the corpus's longest co-axial take: an Omega 8500 automatic, 25,200 bph, dial up, starting 12.5 h after full wind. It also carries a stretch of capture losses under CPU load that the app did not record as gaps (below), so it doubles as a test take for timegrapher#2605. No reference figures: no tg reading and no paired reading from another instrument.

- **Where it came from:** recorded with the desktop app (timegrapher-app 1.1.0) on the C-Media USB pickup, from 2026-11-28 08:52:38Z to 2026-11-29 00:46:01Z (57,201.340 s of audio). The app's watch record puts the last full wind 12.5 h before the start (`wind_h = 12.5`), so the take ends about 28 h after winding. Where on the bench it sat is not recorded, so treat "dial up" as the pickup's own position, which may not be level (see the corpus README).
- **The files:** 191 files, `take_part01-001.flac` to `-191.flac`, the app's `audio-001.flac` to `audio-191.flac` byte for byte (`raw/file_map.txt`; SHA-256 in `corpus.json`), 48 kHz, 16-bit mono, with no tags. Files 001 to 012 are 3,600 s each; files 013 to 191 run from 241 frames to 3,254 s, because the app began a new file at each capture loss (below). Together they hold 2,745,664,318 frames, which is also the last frame count in `clock.csv`. Each decodes without error.
- `raw/app_session.json` and `raw/app_session.toml.txt` are the app's own session files, unchanged (the toml renamed so `regress` does not read `raw/` as a session). `clock.csv` is the app's clock log, unchanged (6,025 rows, about one every 10 s). The app's `result` block is its last live reading (a 10 s span, co-axial estimate, lift 38°); it is not a checked reading.
- **Lift angle:** 38°, from the timegrapher calibre table's Omega 8500 row (`lift_known = true`). Any amplitude read from this take is a co-axial estimate (beta).
- **Escapement:** `session.toml` says `escapement = "co-axial"` and names the calibre, which the table also marks co-axial. On a co-axial, beat error comes from the unlock only.
- **Tier:** example, as a long take: `fetch.py` leaves it out unless named, and `regress --smoke` does not read it.
- **Holdout rule:** a maintainer's bench take, not a contributed recording, so the rule does not apply; for the record, `scripts/holdout_rule.py` on it says holdout (first byte 0x3e); it is published as example, not used for tuning.
- **Privacy check:** the app's session files name the watch and calibre only. A scan of the whole take's voice band (300 to 3,400 Hz, one-second energy) finds one loud second, at take time 14:54:55, against a steady background of ticks; nothing like a run of speech. It was not listened to by ear at import.

## Capture losses from take time 12:00 (timegrapher#2605)

The first 12 hours are clean: after taking out the sound card's steady clock rate (−10.8 ppm against system time), the audio stays within 3 ms of `clock.csv`. From take time 12:00 (20:52Z) to the end, the workstation was also running CI builds and tests, and the capture lost short runs of audio, mostly single 10 ms buffers (122 of the 178 steps in `clock.csv` are 10 ms, the rest 20 to 50 ms). Each loss made the app start a new file, which is why files 014 to 191 are short.

| Take time | UTC (28 Nov) | Audio lost |
| --- | --- | --- |
| 12:00 | 20:52 | 0.01 s |
| 12:19 to 12:37 | 21:11 to 21:29 | 0.59 s |
| 12:47 to 12:59 | 21:39 to 21:51 | 0.34 s |
| 13:22 to 13:25 | 22:14 to 22:17 | 0.11 s |
| 14:19 to 14:28 | 23:11 to 23:20 | 0.39 s |
| 14:41 to 14:46 | 23:33 to 23:38 | 0.05 s |
| 15:13 to 15:53 (end) | 00:05 to 00:46 (29 Nov) | 1.10 s |
| **Total** | | **2.60 s** |

Each figure is the step in (system time − audio frames ÷ 48,000) across its window, after the −10.8 ppm rate is removed, so it is good to about 3 ms.

- **`gap_s` is 0 in `raw/app_session.json`.** The app logged all 178 breaks (and 179 "paused" notes) with `gap_s = 0`, so anything that joins the files end to end and trusts `gap_s` puts every beat after 12:00 up to 2.6 s early. This is the bug in timegrapher#2605 (https://github.com/peterhudson/timegrapher/issues/2605); the take may serve as its regression fixture.
- **`clock.csv` is the ground truth.** Its `frames` column counts only the audio actually captured, against system time, so the losses show as steps between its rows. Read rate across the losses from `clock.csv`, not from the files' running sample count.
