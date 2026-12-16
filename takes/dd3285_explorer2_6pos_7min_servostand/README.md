# Explorer II replica, Dandong 3285 movement: six-position test on the servo stand, 7 min 30 s

Example take: it is public and can be fetched by name (`scripts/fetch.py DEST dd3285_explorer2_6pos_7min_servostand`). `regress` never reads it. No checked readings are given here. The app's own readings for each position are in `raw/positions-test.json`; they are not checked readings.

- One of the first two takes made with the watch moved between positions by the USB-powered servo stand (partner take: `meteorite_daytona_6pos_7min_servostand`, recorded 10 minutes later on the same stand). Recorded by the owner with the desktop app (timegrapher-app 1.2.0) as a guided Positions Test, from 2026-12-16 05:10:00Z to 05:17:42Z. 450.1 s of sound in one file, 48 kHz, 16-bit mono.
- Same watch as `dd3285_explorer2_DU_69h`. Lift 59° as set in the app, 28,800 bph.
- **Calibre:** the movement is a Dandong 3285. The app's own files in `raw/` say "Dandong 3235", as in `dd3285_explorer2_DU_69h`, whose README explains why. The owner confirmed the 3285.
- **USB whine:** the stand's USB power puts steady lines at multiples of about 1 kHz on the sound, strongest at 5 to 8 kHz and 25 to 37 dB above the background (timegrapher#3229). The owner had Reduce USB Whine switched on, but the take was saved without it (no `usb_whine` in `raw/app_session.toml.txt`), because the switch reaches readings only from the next Listen (timegrapher#3230). The audio is as recorded, with the whine in it.
- **A hard case:** the app's rates move from −9.7 to +52.1 s/d across the positions, and amplitude is low (164° to 221°). Re-reading with the whine reduced does not change this, and beat detection is as sharp as on the Daytona take, so it looks like the watch, not the noise (timegrapher#3229).
- The audio is the app's own `audio-001.flac`, copied byte for byte (SHA-256 checked against its source). `raw/file_map.txt` gives the original name. It decodes without error.
- `raw/app_session.json`, `raw/positions-test.json` and `raw/test-marks.json` are the app's own files, with only the watch's name changed to "Explorer 2". `raw/app_session.toml.txt` is the app's `session.toml`, with the same name change and its file name changed so that `regress` does not read `raw/` as a session (as in `pepsi3285_DU_7h`). `clock.csv` is the app's clock log (Unix time against audio frames).

## Positions

The app's test settles each position for 10 s, then reads 60 s. Times are seconds of sound from the start of the take, from `raw/app_session.toml.txt`; `raw/test-marks.json` marks the rest as before the test, settling or not used.

| Position | Read from (s) | To (s) |
|---|---:|---:|
| DU | 14.3 | 74.3 |
| DD | 90.5 | 150.5 |
| CD | 163.7 | 223.7 |
| CL | 237.0 | 297.0 |
| CU | 316.2 | 376.2 |
| CR | 389.4 | 449.4 |

The app logged one break, "paused", at 450.1 s, the end of the take.
