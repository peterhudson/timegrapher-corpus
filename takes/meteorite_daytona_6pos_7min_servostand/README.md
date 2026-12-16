# Meteorite-dial Daytona case, Dandong 4130 clone: six-position test on the servo stand, 7 min 32 s

Example take: it is public and can be fetched by name (`scripts/fetch.py DEST meteorite_daytona_6pos_7min_servostand`). `regress` never reads it. No checked readings are given here. The app's own readings for each position are in `raw/positions-test.json`; they are not checked readings.

- One of the first two takes made with the watch moved between positions by the USB-powered servo stand (partner take: `dd3285_explorer2_6pos_7min_servostand`, recorded 10 minutes earlier on the same stand). Recorded by the owner with the desktop app (timegrapher-app 1.2.0) as a guided Positions Test, from 2026-12-16 05:19:10Z to 05:26:43Z. 452.4 s of sound in one file, 48 kHz, 16-bit mono.
- Same watch as `meteorite_daytona_DU_75min`. Lift 52° as set in the app, 28,800 bph.
- **USB whine:** the stand's USB power puts steady lines at multiples of about 1 kHz on the sound, strongest at 5 to 8 kHz and 25 to 37 dB above the background (timegrapher#3229). The app's Reduce USB Whine was on for this take (`usb_whine = "v2"` in `raw/app_session.toml.txt`). The audio is as recorded, with the whine in it.
- The audio is the app's own `audio-001.flac`, copied byte for byte (SHA-256 checked against its source). `raw/file_map.txt` gives the original name. It decodes without error.
- `raw/app_session.json`, `raw/positions-test.json` and `raw/test-marks.json` are the app's own files, unchanged. `raw/app_session.toml.txt` is the app's `session.toml` with only its name changed, so that `regress` does not read `raw/` as a session (as in `pepsi3285_DU_7h`). `clock.csv` is the app's clock log (Unix time against audio frames).

## Positions

The app's test settles each position for 10 s, then reads 60 s. Times are seconds of sound from the start of the take, from `raw/app_session.toml.txt`; `raw/test-marks.json` marks the rest as before the test, settling or not used.

| Position | Read from (s) | To (s) |
|---|---:|---:|
| DU | 16.6 | 76.6 |
| DD | 92.9 | 152.9 |
| CD | 166.1 | 226.1 |
| CL | 239.3 | 299.3 |
| CU | 318.4 | 378.4 |
| CR | 391.6 | 451.6 |

The app logged one break, "paused", at 452.4 s, the end of the take.
