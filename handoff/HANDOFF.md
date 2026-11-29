# Capyverse video pipeline: handoff

Everything needed to keep making Capyverse videos the way they were made in this project: what we make, how,
with which services, which settings were approved, and where every file lives. Written for another Claude agent
(Claude Code or the Agent SDK) taking over the work.

Repository: `larvuz2/gtavi-claudecode`, branch `claude/festive-wozniak-rch076`. Everything below is relative to the repo root.

---

## 1. What we make

| Type | Format | Audience | Voice | Status |
|---|---|---|---|---|
| **Dev diaries** | Horizontal 1920x1080 first, then vertical 1080x1920 after approval | Reddit (r/gamedev, r/IndieDev, r/unrealengine), then TikTok/Reels/Shorts | Bob's cloned voice, calm developer-to-developer, "Studio Warm" master | Current main format |
| **Social clips** | Vertical 1080x1920, 15-20 s | TikTok / Reels / Shorts | Three AI "streamer" voices reacting live (shouts, laughs), Spanish | Made from the trailer |
| GTA 6 Twitch clips | Vertical | TikTok | Streamer's own audio | Retired: the project moved to Capyverse |

**Rule: horizontal first.** A dev diary is made horizontal, the human approves it on the Clip Drop page, then the vertical version is made from the same cut and audio and placed in the same section.

## 2. The dev-diary recipe (current, approved)

### Source footage
Bob (the developer) drops short screen recordings in Google Drive, usually in pairs: *editing in the engine* (Blueprints, particle editor, curves, animation tool) then *testing that change in game*. He adds a `.txt` saying what each clip shows. The script follows his notes and nothing more; never invent technical details.

Download: the Drive connector can't download files over 10 MB, so use
`curl -sSL -o file.mov "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t"` (works when shared by link).
Several clips for one diary: join them into one file (ffmpeg concat filter, fps 30) and offset the second clip's times by the first clip's length.
Bob's recordings have **no game audio** (silent), which is why sound effects are added.

### Structure (about 30 s)
| Time | What |
|---|---|
| 0-5.07 s | **Opening.** Bob: "Hey!" (0.2 s), "This is Bob!" (1.02 s), "Welcome to... Dev!" (1.97 s; "Dev" at 3.27 s), "Diary!" (4.02 s). DEV pops in at 3.27 s, DIARY at 4.02 s, big and centred, plain text. Reveal chime starts on DIARY. Quiet blaster fire under the whole opening. Background: one striking shot, dimmed and blurred (slow it with `@0.8` if short). |
| ~5.3-8 s | **Headline** thrown at the screen word by word, big and centred, synced to Bob saying it (e.g. "THE CLOWN BOSS / GOT MEANER"). Then it disappears. |
| middle | Pairs: editor footage at **3-4x speed** (a "4x SPEED" badge appears automatically), then the in-game test at 1x. Each narration line lands on the shot it describes. |
| end | A question for the comments, then Bob's excited "Let's gooo!" |

### Audio mix
- **Bob's voice** (the loudest), mastered with `scripts/vo_master.py --preset studio_warm`.
- **Music:** `brand/devdiary_music_01.mp3` at gain 0.3, ducked gently whenever Bob speaks. It sits about 5-10 dB below him.
- **Game/source audio:** at 0.2 (Bob's clips are silent anyway).
- **Opening SFX:** `brand/sfx_blasters.mp3` mixed into the mastered voice for 0-5.2 s at volume 0.18 with fades. `brand/reveal_chime.wav` on DIARY (dd_intro.py adds it).
- Final loudness about -14 LUFS.

### Commands (clown-boss example; exact settings in `handoff/specs/clown_boss/`)
```bash
# 1. voice: narration spec -> voice.wav + lines.json (opening lines point at the fixed takes in brand/opening/)
python scripts/narrate.py handoff/specs/clown_boss/narration_spec.json --out jobs/x/narr
python scripts/vo_master.py jobs/x/narr/voice.wav jobs/x/narr/voice_warm.wav --preset studio_warm
ffmpeg -i jobs/x/narr/voice_warm.wav -i brand/sfx_blasters.mp3 -filter_complex \
  "[1:a]aresample=48000,pan=mono|c0=0.5*c0+0.5*c1,atrim=0:5.2,highpass=f=150,volume=0.18,afade=t=in:d=0.4,afade=t=out:st=4.0:d=1.2[s];[0:a][s]amix=inputs=2:normalize=0:duration=first[a]" \
  -map "[a]" -ar 48000 jobs/x/narr/voice_warm_sfx.wav
# 2. horizontal cut with subtitles, headline, speed badges, music
python scripts/devdiary.py --src <joined_source.mp4> --segments "$(cat handoff/specs/clown_boss/segments.txt)" \
  --lines jobs/x/narr/lines.json --voice jobs/x/narr/voice_warm_sfx.wav --bed-gain 0.2 --tag "" --title "" \
  --title-words "$(cat handoff/specs/clown_boss/title_words.txt)" --title-end 8.07 \
  --music brand/devdiary_music_01.mp3 --out jobs/x/out/dd_base.mp4
# 3. opening overlay (plain text DEV / DIARY + chime)
python scripts/dd_intro.py jobs/x/out/dd_base.mp4 jobs/x/out/dd_master.mp4 --dev 3.27 --diary 4.02 --end 5.07 --text
# 4. vertical: same footage and audio
python scripts/devdiary_vertical.py --src jobs/x/out/dd_base.src.mp4 --audio jobs/x/out/dd_master.mp4 \
  --lines jobs/x/narr/lines.json --segments "..." --title-words "..." --title-end 8.07 --out jobs/x/out/dd_vert_base.mp4
python scripts/dd_intro.py jobs/x/out/dd_vert_base.mp4 jobs/x/out/dd_vert_master.mp4 --dev 3.27 --diary 4.02 --end 5.07 --vertical --text --chime ""
```
Segment syntax: `start-end` in source seconds, `@speed` optional (`0-19@4` = 4x, `39.6-40.9@0.5` = half-speed replay).
Headline syntax: `WORD@seconds,...`, a leading `|` starts the next line. Word times come from Whisper word timestamps on Bob's line.

### Narration spec format (`scripts/narrate.py`)
```json
{"engine": "fish", "reference_id": "<Bob's voice id>", "gap": 0.25,
 "lines": [
   {"at": 0.2, "wav": "brand/opening/01_hey.wav", "text": "Hey!", "caption": ""},
   {"at": 5.27, "text": "This week, our clown boss got meaner."},
   {"text": "(excited) Let's gooo!", "caption": "Let's gooo!"}]}
```
- `at`: start time in the finished video. `caption: ""` means not subtitled.
- `wav`: use a fixed, approved take instead of generating one.
- `(excited)` is a Fish Audio emotion marker and is **not spoken**.
- Spell "Capyverse" as **"Capy-verse"** in spoken text, or it can come out as "Capybars".
- Spoken text never uses ALL CAPS.
- Each generated line is cached by text, so re-running reuses approved takes. **When re-rendering an approved diary, copy its narr cache first**; otherwise you get new, different takes.

## 3. Bob's cloned voice

- **Service:** Fish Audio, model S2.1 Pro, reached through **treg** (the tool catalog; `treg` CLI, token `TREG_TOKEN`).
- **Voice:** private voice id **`fadb671a817e4d6e820b63903b83c636`** ("Bob - Capyverse dev diary"), owned by the treg team that made it. It works only with a treg token from **that same team**.
- **Made from:** Bob's three recordings `BobAudio_01/02/03.m4a` (87 s total, reading a script written to capture his tone). The recordings are **not in git** on purpose (a person's voice samples); get them from the human. Transcripts are in `handoff/voice/bob_0X.txt`. They were cleaned first (`highpass 70 Hz, afftdn, loudnorm -18`).
- **Re-cloning on another account:**
  `treg call fishaudio.voices.create --method POST --upload type=tts --upload "title=Bob" --upload train_mode=fast --upload visibility=private --upload voices=@ref_01.wav ... --upload "texts=<transcript 1>" ...`
  Use the new `_id` as `reference_id`.
- **Speaking:** `treg call fishaudio.tts.s2-1-pro --method POST -H "model: s2.1-pro" --data @body.json` with `{"text", "reference_id", "format":"wav", "sample_rate":44100}`. The header is required. Costs about $15 per 1M characters (a third of a cent per diary).
- **Approved sound:** `vo_master.py --preset studio_warm`, at Bob's natural pitch, dry (no room), with a strong chest boost, a cut to the boxy phone tone, presence, air, de-ess, two-stage compression, light saturation and a limiter. Presets `studio_deep` and `studio_deeper` (1-2 semitones lower) were rejected.
- **Approved opening takes:** `brand/opening/01-04_*.wav`, **never regenerate these**. "Hey!" and "Welcome to... Dev!" are cut from one approved take, and "This is Bob!" was spliced between them.
  - "Dev" is hard for the clone. These phrasings failed: "Hey, welcome to another dev" (heard as "the"), and "dev diary" in one breath (heard as "Dead Diary").
  - Always check new lines by transcribing them with Whisper (`medium` and `small`). Accept a line only when both models hear it right.
- **Consent:** Bob recorded the samples for this purpose. Keep the voice private.

## 4. Social clips with three streamer voices (vertical, Spanish)

- **Voices:** Gemini 3.8 Flash TTS via treg, with three speakers.
  - A, `Fenrir`: male, intense, white captions
  - B, `Puck`: male, goofy, light-blue captions
  - C, `Kore`: female, screams and laughs, pink captions
- **Style:** reactions, not narration. 1-6 word lines, one per shot, `tempo` 1.25 (1.3 for montages). Shouts get `"caption": ""`.
- **Cut:** `scripts/cut.py --layout focus` (a 4:5 window that follows the action, keyframed with `--focus "t:x,..."`), `--segments` jump cuts, a hook title for the whole clip, `--lang es` for the swear check.
- **Specs:** `handoff/specs/capy_social/*.json`. Exact commands: `cut_commands.sh`.
- **Choosing moments:** frame 1 must stop the scroll, one promise per clip, escalation, high-arousal moments, each key word on its shot, loop the ending.

## 5. Rules that apply to everything

- **Clean language:** no swear word may be heard or shown.
  - `cut.py` and `devdiary.py` mute swears found by Whisper and drop them from captions.
  - `check.py` re-transcribes the finished file with two models and two chunk alignments.
  - Use `--lang` to match the spoken language.
- **Captions** must match what is said; use the game's own subtitles where they exist.
- **Readable overlays:** subtitles never cover the HUD health bar. Crop the Windows taskbar from screen recordings (vertical does it with `crop ih*0.955`).
- **Accurate scripts:** say only what the footage shows or Bob's notes say.
- **Approval first:** every video goes on the Clip Drop page first and waits for the human's OK.
- **Never paste raw media URLs in chat.** Deliver on the Clip Drop page.

## 6. Delivery: the Clip Drop page

- **What it is:** a Claude artifact, https://claude.ai/artifact/59vNPUJE8GMabSkKvjSFHh (the user's account; shared by link).
- **What each clip gets:** a big player, a Download button that saves the MP4 itself, and a Copy button (Reddit title and body for dev diaries, TikTok caption for vertical clips).
- **How videos are stored:** inside the artifact's asset store, with a 20 MB cap per file. Two-pass encode to about 18.2 MB; keep the `_master.mp4` for direct uploads.
- **Who can update it:** only an agent with Artifact tools on the same claude.ai account. Another agent can deliver finished files another way (for example Drive or a folder) and the human can upload them.

## 7. Services and credentials

| Service | Used for | How it is reached | What the new agent needs |
|---|---|---|---|
| **treg** (treg.to) | Fish Audio (Bob's voice), Gemini TTS, Nano Banana Pro images, Lyria music | `treg` CLI or `https://treg.to/call/<id>` with `X-Treg-Token` | `TREG_TOKEN` for the **same team** (to keep Bob's voice id); otherwise re-clone (section 3) |
| **Upload-Post** (upload-post.com) | Posting to TikTok, YouTube, IG, X, LinkedIn | `npm i -g @upload-post/cli`, or `POST https://api.upload-post.com/api/upload` with header `Authorization: Apikey <key>`; `scripts/post.py` | The API key. Profile `default`; social accounts must be connected in its dashboard. **Reddit posting is currently disabled by Upload-Post** (503 `reddit_unavailable`), so post Reddit by hand. TikTok needs a paid plan (Basic, about $24/month). |
| **Google Drive** | Bob's source videos | Drive connector to list files; `curl` to download | Folder links from the human |
| **Higgsfield** (Epidemic Sound library) | Licensed sound effects (the blasters) | Higgsfield MCP `search_sound_effects` and `download_sound_effect` | Higgsfield connector |
| **FAL** | Not used yet; `FAL_KEY` is set in the environment | | Optional |

## 8. Tools to install

- **System:** `ffmpeg` built with `libass` (subtitles) and `rubberband` (pitch), plus the **Inter** font family (`/usr/share/fonts/opentype/inter/Inter-Black.otf` is referenced).
- **Python:** `pip install -r requirements.txt pedalboard` (faster-whisper, numpy, opencv, yt-dlp, deep-translator, edge-tts, pedalboard). Whisper models download from Hugging Face on first use.
- **Node:** `@upload-post/cli`.
- **Memory:** cutting segments one at a time (`concat_segments`) keeps memory low; an all-in-one trim graph ran out of memory on an 8-minute source.

## 9. File map

| Path | What |
|---|---|
| `scripts/narrate.py` | Voice lines (Fish clone / Gemini / fixed wav), timing, caption lines |
| `scripts/vo_master.py` | Studio voice mastering presets |
| `scripts/devdiary.py` | Horizontal dev diary: cuts, speed-ups, subtitles, word-by-word headline, music ducking, swear check |
| `scripts/devdiary_vertical.py` | Vertical version of an approved horizontal diary |
| `scripts/dd_intro.py` | DEV / DIARY opening overlay (`--text` = plain typography, the approved look) + chime |
| `scripts/sfx_reveal.py` | Synthesizes the 3 s reveal chime |
| `scripts/cut.py` | Vertical social clips: layouts, jump cuts, focus window, captions, voice mix |
| `scripts/clean.py`, `scripts/check.py` | Swear detection and muting, final rule check |
| `scripts/clips.py`, `twitch.py`, `moments.py`, `facecam.py`, `post.py` | Twitch radar, moment finder, webcam detection, Upload-Post posting |
| `skills/*/SKILL.md` | Step-by-step instructions (the most detailed: `skills/drive-narrated-clips/SKILL.md`) |
| `brand/opening/` | The four approved opening takes |
| `brand/devdiary_music_01.mp3`, `reveal_chime.wav`, `sfx_blasters.mp3` | Music and sound effects |
| `brand/*_alpha.png` | AI DEV / DIARY sign art (retired; plain text is used now) |
| `handoff/voice/` | Transcripts of Bob's recordings (the audio itself is shared privately, not in git) |
| `handoff/specs/` | Exact narration specs, segments and headline timings of every finished video |
| `handoff/media_manifest.md` | Where every source and finished video lives |
