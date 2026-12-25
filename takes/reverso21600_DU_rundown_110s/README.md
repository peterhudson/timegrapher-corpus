# Reverso Duo running down, 21,600 bph, dial up: 110 s in two pieces

Smoke take. It is here to pin a fault: as this watch ran down, its beats turned uneven, live on Auto lost its lock, and locked on again at 19,800 bph (timegrapher issue #3846, fixed in #3902). Manual wind, calibre unknown, 21,600 bph; lift not known (the take was made at the default 52°). No reference figures: the watch is too uneven for them in the second piece.

- **What it must show:** read live on Auto, one piece straight after the other, no rate but 21,600 is ever locked on to.
- **The files:** two pieces of one app take, exact samples, not filtered or resampled, 48 kHz, 16-bit mono. They don't follow each other: over 12 h lie between.

  | File | Length | Where in the take | What is in it |
  |---|---:|---|---|
  | `take_part01-001.flac` | 30 s | about an hour in | the watch running well |
  | `take_part02-001.flac` | 80 s | from 13:41:08 | the watch running down, about 4 min before its beat was last heard: its beats are uneven, and the lock is lost 30 s in |

- **Why both pieces:** the fix asks more of another rate only once a watch has been heard in the same listen. In the take it had been heard for over 13 h. The second piece alone begins too uneven to be known.
- **Where it came from:** a Power Reserve Test recorded with the desktop app (1.2.0) and a USB microphone on 2026-12-23, dial up, started 68.6 h after winding by the take's own note.
- **Holdout rule:** `scripts/holdout_rule.py` on these files says holdout (the first file's SHA-256 begins 0x05). The take is development all the same: the fix for #3846 was checked on it before it came here, so it cannot be a recording the engine has not seen.
- **Privacy check:** a spectrogram of the whole cut shows the beats and steady tones, with no bursts like speech. It was not listened to by ear.
- No `session.toml`, so `regress` does not read this take; tests name it by id.

## Measured before it came here

The two files one after the other, given to core's `LiveAnalyzer` on Auto in blocks of 50 ms, from 20 starts 25 ms apart, at timegrapher 6455c220. "Rule off" is the same code with `may_lock` always answering yes, as before #3902.

| | Rule on | Rule off |
|---|---:|---:|
| Starts with a lock at 19,800 | 0 of 20 | 20 of 20 |
| Time at 19,800, all starts | 0 s | 495 s |

With the rule on, the lock is lost 30 s into the second piece and found again, at 21,600, 5.5 s later. The rule asks for another rate to be named for 6 s, so this is a near case.
