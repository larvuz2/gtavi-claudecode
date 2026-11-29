# Media manifest

Large media is not in git. This is where each file lives and how to get it back.

## Source footage (Google Drive, shared by link)

Download any of them with
`curl -sSL -o <name> "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t"`

| File | Drive file id | Used for |
|---|---|---|
| FINAL teaser capy 08.mp4 (70 s trailer, 178 MB) | `1QQyOsrYhd_SXcGkZTJ7sSSsxR7h0Oz_o` | The 5 vertical social clips |
| Capyverse_Gameplay_24-Nov-2026.mov (8.7 min, 1.3 GB) | `1NdL0HxKpV1oZyLlSci2F5gOnVlPLl902` | Dev diaries: map travel, chests |
| Capyverse_DevDiary_November-24-2026.mp4 (editor + tests, 1:47, 69 MB) | `1x80lgBUlIlbNs6A28fWDbnQiQ2uOWu_X` | Dev diary: seagulls |
| ClownBoss_GroundHitAbility.mov (56 s) | `1m5cNre1fZU8B7ygFlc9kw3IE1BfMHseE` | Dev diary: clown boss (first part of the joined source) |
| ClownBoss_NoseDoubleDamage.mov (52 s) | `1PQ9QBge065GZVv8TWOW1dku38Qr7LXzH` | Dev diary: clown boss (second part, offset +56.4 s) |
| ClownBoss_DevDairy_Nov-25-2026.txt | `1hrMeNmZZSEgXaU5O1nJ66tvBlXBxtlJC` | Bob's notes (copy in `handoff/specs/clown_boss/bob_notes.txt`) |

Drive folders: `151zgilui4f7jDZ_U59s6zrcEY7TuKCS4` ("November 2026") and `1Y5zwiyEvHq0BjF6GfgfLJ-BnVaMEaFuh` (clown boss).

## Finished videos (Clip Drop page)

https://claude.ai/artifact/59vNPUJE8GMabSkKvjSFHh. Every finished video is playable and downloadable there; download them from the page.

| Section | Videos |
|---|---|
| Dev diary · Clown boss (v5, approved look) | horizontal 31 s, vertical 31 s |
| Dev diary · Seagulls v2 | horizontal 45 s (older opening style) |
| Bob · studio masters / Bob's cloned voice | voice comparison clips |
| Dev diary voice options | five AI voice samples (before the clone) |
| Reddit · Dev diaries | map travel, chests (older AI voice) |
| Capyverse · Nov 23 | five vertical social clips with three streamer voices |

## Rebuilding a finished video

Sources (above) + `handoff/specs/<video>/` (narration spec, segments, headline timings) + the commands in `HANDOFF.md` section 2 re-create it.
Voice takes are cached by text: a fresh run regenerates the generated lines (slightly different takes). Only the opening is fixed (`brand/opening/`).
To keep a diary exactly, re-use its rendered `_master.mp4` from the Clip Drop page instead of rebuilding it.
