# Seiko NH35, dial up, 34 s

Smoke take, contributed by an outside user with a bug report (timegrapher #3197). On timegrapher 1.2.0 this recording read about 105° at a 53° lift, where a Weishi 1900 on the same pickup read 270° to 286°. Each beat is followed, about 17 ms after its drop, by a sound louder than the drop, which the drop rule took for the drop. The take is here so the fix for #3197 runs on the real recording. No reference figures: no tg reading and no paired reading recorded with it.

- **Where it came from:** the reporter's own take, recorded with the desktop app (timegrapher-app 1.2.0) on a Weishi 1900's pickup wired in parallel to the computer's line in, on 2026-12-14, dial up. The reporter sent it in the app's report bundle with consent to CC0 publication (`corpus_cc0: true`, `listened_back: true`).
- **The file:** one file, `take_part01-001.flac`, the bundle's `audio/excerpt.flac` byte for byte (SHA-256 in `corpus.json`): 34.39 s, 96 kHz, 16-bit mono, with no tags. It decodes without error. The bundle's other files (app log, device names, results) are not published.
- **Lift angle:** 53°, the lift the reporter used (`lift_known = false`).
- **Holdout rule:** `scripts/holdout_rule.py` on this file says holdout (the SHA-256's first byte is 0x20). The take is development all the same: it came in as a bug report, and it was measured and the engine changed on it before import, so it cannot be a recording the engine has not seen.
- **Privacy check:** a spectrogram of the whole file shows the ticks and steady tones, with no bursts like speech. It was not listened to by ear at import; the reporter listened back before sending it.
