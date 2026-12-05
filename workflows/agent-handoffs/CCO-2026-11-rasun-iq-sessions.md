# CCO: Conversation Context Object
## RaSun Video module + IQ sessions (bikeIQ, hikingIQ, walkingIQ, runningIQ), Nov 20 to Dec 3, 2026

**Purpose:** Hand this work to Cursor (or any agent) so it can finish the build and ship without re-deriving anything.
**Owner:** Rashad West (Sportstechwest)
**Last updated:** 2026-11-25 (real-voice 60:00 uploaded unlisted: bike `NgGqTkSKj18`, hike `6bZchRShJtk`, walk `E7dZJmnpfLo`; Public Tue catch-up / Thu 06:07 / Sat 06:07)
**Repo:** `rashadwest/Sportstechwest`
**Branch:** `claude/keen-volta-y1ux2u` (pushed, **not merged**, no PR yet)

> Agent instructions: read this whole file first. Treat "Verified facts" and "Research" as the source of truth. Do not reopen anything under "Decisions already made." Build the tasks in section 8 in order. If you change a script, package or the module, update this file in the same commit.

---

## 0. Getting the files (do this first)

Everything referenced below lives on the branch, not on `main` yet:

```bash
cd /Users/rashadwest/Sportstechwest
git fetch origin claude/keen-volta-y1ux2u
git checkout claude/keen-volta-y1ux2u
```

Then open this file at `workflows/agent-handoffs/CCO-2026-11-rasun-iq-sessions.md`. The appendix at the bottom has every episode's details, so this file works on its own even before you open the scripts.

---

## 1. Timeline

1. **"RaSun voice in ElevenLabs sounds good. Make a mod to push a video every other day."** Built the RaSun Video module on top of the existing ElevenLabs voice script, YouTube uploader and STW/IQ dispatcher. First episode drafted from the Beasley post (still awaiting review, not scheduled).
2. **"New post starting tomorrow: bikeIQ, breathe every 5 pedals, same way as our walking ones."** Added the `iq-session` format (walkingIQ/mentalIQ structure). Built "bikeIQ: Breathe Every 5 Pedals" (1 hour), approved and queued for **Fri Nov 20**. Tested a full 60:00 render with stand-in voice and music.
3. **"Plan the next two weeks: Sat, Tue, Thu. Change the imagery each time."** Drafted six 1-hour sessions with unique art, pinned to dates, all **awaiting approval**.
4. **"Use AIMCODE/Thanos to make sure this is what I should do, then give me the CCO so Cursor can build it."** Ran the review below. Applied the content fixes (research lines in descriptions, removed a health-claim tag). Wrote this file.

---

## 2. Files

| File | What it is |
|---|---|
| `scripts/rasun-video.py` | The module: `new`, `schedule`, `approve`, `build`, `status`. `iq-session` (`build_session`) and `iq-narration` (`build_narration`, real-voice file + music) live here. |
| `scripts/voice-generate.py` | ElevenLabs TTS. `--preset rasun` → RaSun `uERtS79IUtxplcyW7IEG`; UI-matched **s50/sim75** (0.5 / 0.75); content-addressed segment cache. |
| `scripts/stw-iq-dispatcher.py` | Scheduler. Generic `queue_upload` action with `build_if_missing`, `thumbnail_template`, `record_video_id_in`, and a run lock. |
| `scripts/youtube-upload.py` | Uploader (thumbnail MIME type now set from the file). |
| `scripts/make-iq-card.py` | Draws `visual.png` + `thumbnail.jpg` from the `card` block in `package.json` (6 themes, 6 motifs). |
| `scripts/make-bikeiq-card.py` | One-off card for the bikeIQ episode. |
| `stw-publish-schedule.json` | Job `rasun-every-other-day`: daily at 11:17, public, uploads only on dates in the queue. |
| `_data/rasun_queue.csv` | The publish calendar (`date,story`). |
| `video-packages/rasun/<slug>/` | One folder per episode: `script.txt`, `youtube.txt`, `package.json`, `visual.png`, `thumbnail.jpg`. Excluded from the Jekyll build. |
| `docs/RASUN-VIDEO-MODULE.md` | How the module works, setup, knobs. |
| `workflows/agent-handoffs/CCO-2026-11-rasun-iq-sessions.md` | This file. |

**Where it runs:** the n8n workflow (`workflows/n8n-stw-iq-dispatcher.json`) runs
`cd /Users/rashadwest/Sportstechwest && python3 ./scripts/stw-iq-dispatcher.py ... --grace-minutes 35` every 5 minutes.
It **does not git pull**. It runs whatever is checked out in that folder.

---

## 3. The plan at a glance

| Date | Episode (slug) | Practice | Art | Status |
|---|---|---|---|---|
| Fri Nov 20 | `bikeiq-breathe-every-5-pedals` | In for 5 right-foot pedals, out for 5 | Navy, bike wheel with 5 in / 5 out marks | **Approved, queued** |
| Sat Nov 21 | `hikingiq-heel-toe-grounding` | Heel-toe steps: in over 3 steps, out over 4 | Forest, topo contours + hiker silhouette | **Approved** (private draft) |
| Tue Nov 24 | `walkingiq-5-4-3-2-1-senses` | 5 see, 4 touch, 3 hear, 2 smell, 1 taste, in rounds | Teal, 5-4-3-2-1 dot rows + walker silhouette | **Approved** (private draft) |
| Thu Nov 26 | `runningiq-intention-and-gratitude` | Mantra "Light feet. Grateful heart." + gratitude for nature (Thanksgiving) | Sunrise over a road + runner silhouette | **Approved** (private draft) |
| Sat Nov 28 | `hikingiq-grounding-on-the-climb` | Same 3/4 heel-toe breath on uphill and downhill | Dusk, switchback mountain + hiker silhouette | **Approved** (private draft) |
| Tue Dec 1 | `walkingiq-5-4-3-2-1-reset-walk` | 5-4-3-2-1 aimed at resetting after a hard day | Night, streetlights + walker silhouette | **Approved** (private draft) |
| Thu Dec 3 | `runningiq-one-word-mantra` | Pick one word, say it on every left foot | Ember, rings around "YOUR WORD" + runner silhouette | **Approved** (private draft) |

**Session format (all seven):** 60:00 total. Spoken words only in `script.txt`. Read with about 5 seconds between lines. The builder inserts music holds after every cue so the file hits 60:00 (`max(5s, leftover / cue count)`). Do not write `[ride|walk|hike|run|quiet N]` in scripts. Music bed at 35%, looped and faded. Still card as the video (6 fps, `-tune stillimage`). About 3 to 5 minutes of speech per hour; the rest is guided practice time with music.

**Approve one:** `python3 scripts/rasun-video.py approve <slug>` (marks approved and queues it on its `planned_date`).

---

## 4. Verified facts

- **Render test:** full 60:00 bikeIQ build with stand-in voice and stand-in music: 1920x1080 H.264 at 6 fps, AAC, exactly 3600.0 s, 96 MB, about 7.5 min to encode in the cloud sandbox (Mac/Pi speed not measured). Segment timing: speech 5.0 min, 5 s gaps 115 s, ride blocks scaled x1.29.
- **Dispatcher tests (dry run + stand-in uploader):** queue lookup, build-if-missing, thumbnail pickup, YouTube ID written back to `package.json`, run lock blocks overlapping runs, existing jobs unchanged.
- **Not tested end to end:** real ElevenLabs RaSun voice, real YouTube upload, real music file. No ElevenLabs key or music in the sandbox.
- **Music file:** `output/music/background-manifestation-60min/track-a.mp3` (gitignored, lives on the Mac). Source and license are **not recorded anywhere in the repo**.
- **Breath math:**
  - bikeIQ: 5 right-foot strokes at about 80 rpm is about 3.75 s in and 3.75 s out, so about 8 breaths per minute, inside the under-10-per-minute slow-breathing range.
  - hikingIQ: 7 steps per breath at about 100 steps per minute is about 4.2 s per breath (about 14 per minute). That is a longer exhale synced to steps, **not** "slow breathing." The scripts only claim it helps you settle, which is fine.
- **Existing job:** `bikeiq-leisure` in `stw-publish-schedule.json` is `enabled: true`, daily at 06:23, with a fixed MP4 and no queue. If that MP4 exists on the Mac, the dispatcher re-uploads the same video every day.

---

## 5. Research (used in the YouTube descriptions, existence verified by search on 2026-11-19)

| Citation | Used for |
|---|---|
| Bramble, D. M., & Carrier, D. R. (1983). Running and breathing in mammals. *Science, 219*(4583), 251–256. doi:10.1126/science.6849136 | Breathing locks onto movement rhythm (bikeIQ, hikingIQ) |
| Zaccaro, A., et al. (2018). How breath-control can change your life: A systematic review on psycho-physiological correlates of slow breathing. *Frontiers in Human Neuroscience, 12*, 353. doi:10.3389/fnhum.2018.00353 | Slow breathing (under 10/min) linked to relaxation, less anxiety (bikeIQ, hikingIQ) |
| Emmons, R. A., & McCullough, M. E. (2003). Counting blessings versus burdens. *Journal of Personality and Social Psychology, 84*(2), 377–389. | Gratitude practice and well-being (runningIQ gratitude) |
| Blanchfield, A. W., Hardy, J., de Morree, H. M., Staiano, W., & Marcora, S. M. (2014). Talking yourself out of exhaustion: The effects of self-talk on endurance performance. *Medicine & Science in Sports & Exercise, 46*(5), 998–1007. doi:10.1249/MSS.0000000000000184 | Motivational self-talk: longer time to exhaustion, lower perceived effort (both runningIQ) |

5-4-3-2-1 is a practitioner grounding technique, not a studied treatment. The walkingIQ descriptions call it a focus tool and point people with ongoing anxiety to a professional.

Caveat: verified from abstracts and indexes, not full texts. Claims are kept general to match.

**Policy facts (verified 2026-11-19):**
- YouTube renamed "repetitious content" to **"inauthentic content"** on July 15, 2025. Mass-produced, template-driven videos with little variation can lose monetization at the **channel** level.
- The YouTube Data API has `status.containsSyntheticMedia` (added Oct 30, 2024). It is settable on `videos.insert`, so uploads can carry the "altered or synthetic content" disclosure.

---

## 6. Thanos review

**Verdict: Go.** It's the right move: it reuses the IQ format that already works for you and puts RaSun on a steady cadence. Fix 3 blockers before tomorrow and build 3 high-priority items this week.

### @AIMCODE: content quality

| Check | Status | Notes |
|---|---|---|
| **C** Clarity | Pass | One rule per episode (5 and 5 pedals, 3 in 4 out, 5-4-3-2-1, one mantra). |
| **L** Logic | Pass | Each hour runs learn, then practice, then load (climb, effort, stress), then quiet blocks, then cool-down. Week 2 builds on week 1 (Alpha Evolve layering). |
| **E** Examples | Pass | Concrete cues: right foot at the bottom, heel then toe, the shape of one leaf. |
| **A** Adaptation | Pass | Fallbacks built in (drop to 4 and 4, 2 in 3 out, change your word), a short game-day version of 5-4-3-2-1, safety lines in every intro. |
| **R** Results | Partial | Nothing is measured. Option for later: an end-of-session check-in ("rate your calm 1 to 10 now vs. the start") to mirror the Pressure Gap idea. |
| Peer-reviewed research | Pass (after fix) | "Why it works" line added to all 7 descriptions (section 5). |
| Health claims | Pass (after fix) | Removed the "anxiety relief" tag. 5-4-3-2-1 framed as a focus tool. |
| Zhang (story-first) | Pass | Every episode opens on a hook line, not theory. |
| Resnick (build something) | Pass | The viewer does the practice live, during long quiet blocks. |
| Jobs (simple) | Pass | One rule, one hour, one card. |

### @Garvis: technical

| Check | Status | Notes |
|---|---|---|
| Builder, scaling to 60:00, dispatcher, lock, ID write-back | Pass | Section 4 tests. |
| **Code reaches the machine** | **BLOCKER** | The Mac runs a local checkout with no pull. Merge to `main` and pull, or tomorrow's bikeIQ never runs. |
| **RaSun voice ID on the Mac** | Pass (2026-11-20) | RaSun `uERtS79IUtxplcyW7IEG` on `ELEVENLABS_VOICE_ID` + `ELEVENLABS_VOICE_ID_RASUN`. Prior Ra `XZrsM88QEbRreJGsS4Xf` and SunRa retired. |
| **Music license** | **BLOCKER** | Unknown source. A claimed track on 7 hour-long uploads means Content ID claims or blocks. |
| AI disclosure | High | RaSun is a synthetic, realistic voice. Set `containsSyntheticMedia` on upload (task C2). |
| Build at upload time | High | Each session voices about 50 segments plus an hour-long encode at 11:17. Prebuild nightly (task C4). |
| Duplicate daily upload | High | `bikeiq-leisure` re-uploads daily if its MP4 exists. Rashad to decide (task C5). |
| ElevenLabs credits | Check | About 3,000 to 5,000 characters per session, about 30,000 for all seven. Confirm the plan has room. |

### @Launch: distribution

| Check | Status | Notes |
|---|---|---|
| Titles, descriptions, tags, thumbnails | Pass | Under 100 characters, keyword-first, unique thumbnail per episode. |
| Inauthentic-content risk | Medium | 7 hour-long, mostly-music videos from one template in 14 days. Mitigated by distinct scripts, narration with real instruction, distinct art and research lines. Chapters (task C3) add more visible substance. Don't scale past this cadence until week-2 metrics are in. |
| Discovery | Gap | The IQ framework calls for a **3-minute version** next to every hour. Shorts cut from each session would be the discovery engine (task C6, phase 2). |
| Publish time | Decision | 11:17 is late for Saturday hikes and morning runs. Consider 05:47 or the evening before (Rashad decides). |
| Playlist | Gap | Put all IQ sessions in one playlist (task C7, phase 2). |
| Measure | Plan | One week after Nov 21: views, average view duration, subs per video. Compare IQ sessions to blog breakdowns. |

---

## 7. Decisions already made (do not reopen)

- **Format:** spoken script only, about 5 s between lines when reading; builder inserts music holds to hit 60:00; music at 35%, still card (`iq-session`). **Also:** `iq-narration` = one real-voice file + music bed, duration from the audio (no ElevenLabs, no AI label).
- **Voice:** ElevenLabs ID `uERtS79IUtxplcyW7IEG` (internal label RaSun) with TTS **stability 0.5 / similarity 0.75** for hour prototypes. Customer-facing name is always **Rashad West** / **Sports Tech West**. Spoken close: "I'm Rashad West." Card credit: Voice: Rashad West.
- **bikeIQ short (2026-11-22):** `format: iq-narration`, voiceover at `voiceover.m4a`, music 0.20. RaSun private hour draft stays `dT2uzEB-ED0` (`prior_youtube_video_id`). New short gets its own unlisted `youtube_video_id`.
- **Real-voice hours (2026-11-25):** bike / hiking Heel-Toe / walking senses = `iq-narration` from `Youtube Videos/*.m4a` → `voiceover.m4a`, chunked + music beds to **60:00**, **no** AI label. Uploaded **unlisted** tonight: bike [`NgGqTkSKj18`](https://youtube.com/watch?v=NgGqTkSKj18), hike [`6bZchRShJtk`](https://youtube.com/watch?v=6bZchRShJtk), walk [`E7dZJmnpfLo`](https://youtube.com/watch?v=E7dZJmnpfLo). **Set Public:** bike now/tonight (Tue catch-up); hiking **Thu Nov 26 06:07**; walking **Sat Nov 28 06:07**. Prior RaSun IDs on `prior_youtube_video_id`.
- **runningIQ Intention & Gratitude (2026-11-27 loop redo):** `iq-narration` **loop-vo-every-7s** — clamp in-take pauses to 7s, loop ~6.8 min VO with **7s music between loops** × 9 through 60:00. Unlisted [`gtYZw87lDCw`](https://youtube.com/watch?v=gtYZw87lDCw). **Set Public: Tue Dec 2 06:07.** Priors (do not Public): single-pass bed `t3zZcOkhL6M`, shredded `9CPR1CBlcgI`, RaSun `HYwwGaxmieQ`. Card: `sunrise` / runner. QA via `layout.json` + dispatcher gate.
- **Bike / hike / walk real-voice hours:** still on old shredded layout until rebuilt one-at-a-time after Running listen-OK.
- **Distinct art pass (2026-11-25):** regen cards for running + climb (`dusk`/`switchback`) + reset (**retarget** `night`→`ember` / `streetlights`). Thumbs pushed to climb `DGQMIU77-KM` and reset `kIyhqQn3xao`.
- **Muddy-lake thumb cleanup (2026-11-25):** replaced identical creek stills on three public walkingIQ videos with distinct typographic cards: `QNVCcZBVIL4` (Box Breath / forest), `12NQl3BxxfY` (Brisk 5-Count / dusk), `tlHvcwUGP6c` (10 Min Meditation / night). Sources in `output/thumbnails/lake-cleanup/`. In-video frames for those shorts may still show the creek; thumbs only this pass.
- **Private drafts (2026-11-20 lock pass):** bikeIQ `dT2uzEB-ED0`; hikingiq heel-toe `YbBbdtQaRiM`; walkingiq senses `oypiXn7Lk0k`; runningiq gratitude `HYwwGaxmieQ` (live loop `gtYZw87lDCw`; priors `t3zZcOkhL6M` / `9CPR1CBlcgI`); hikingiq climb `DGQMIU77-KM`; walkingiq reset `kIyhqQn3xao`; runningiq mantra `UWhSgIj9t_M`.
- **Lane:** RaSun queue (`_data/rasun_queue.csv`), job `rasun-every-other-day`, **unlisted** listen drafts at 06:07 until Rashad sets Public (was private 2026-11-19; unlisted from 2026-11-21). Existing already-uploaded private drafts stay private unless flipped in Studio.
- **Upload time:** **06:07** local (changed from 11:17 2026-11-19).
- **Calendar:** Fri Nov 20 bikeIQ, then Sat/Tue/Thu from Nov 21 to Dec 3, as in section 3. Week 2 = second takes on the same three ideas, with new art.
- **Approval gate:** nothing uploads unless `approved: true`. All seven IQ sessions approved 2026-11-19.
- **Music:** keep `output/music/background-manifestation-60min/track-a.mp3` (Rashad cleared 2026-11-19).
- **Art:** typographic cards + athlete silhouette matching the lane (cyclist/hiker/walker/runner).
- **hikingIQ breath:** "3 breaths in, 4 out" is implemented as **one inhale over 3 heel-to-toe steps, one exhale over 4**. Change only if Rashad says so.
- **bikeIQ count:** one pedal = right foot at the bottom (one revolution).
- **runningIQ:** Rashad's prompt cut off at "over and over again through the…". Implemented as "through the run."
- **Nov 26 episode** closes with "Happy Thanksgiving from Sportstechwest."
- **Art:** generated typographic cards, no stock or photos, one theme and motif per episode.
- **Style:** no em dashes in scripts or descriptions.

---

## 8. Cursor build tasks (in order)

### C1. Ship to the machine (blocker, before Nov 20 06:07 local time)
**Status (2026-11-20): MOSTLY DONE on this Mac.** `.env` has RaSun `uERtS79IUtxplcyW7IEG` on both voice IDs (longer-trained; switched 2026-11-20). Prior local builds may still be on older Ra audio until force-rebuild. Still open: merge PR #5 to `main` (or keep running from `claude/keen-volta-y1ux2u` checkout — dispatcher does not git pull).
1. Open a PR `claude/keen-volta-y1ux2u` into `main`. Wait for CI (`blog-validate.yml`, `site-health.yml`, `jekyll.yml`) and merge (Rashad merges).
2. On the Mac: `cd /Users/rashadwest/Sportstechwest && git checkout main && git pull` (or stay on the feature branch if that is what launchd/n8n runs).
3. Confirm `.env`: `ELEVENLABS_VOICE_ID_RASUN=uERtS79IUtxplcyW7IEG` (RaSun longer-trained; not prior Ra/SunRa).
4. Prebuild / force-rebuild if cache is stale:
   ```bash
   python3 scripts/rasun-video.py build --force --slug bikeiq-breathe-every-5-pedals
   ```
5. Run `python3 scripts/stw-iq-dispatcher.py --run-now rasun-every-other-day --dry-run` and check `output/stw-iq-dispatcher.log` shows the bikeIQ upload command.

**Done when:** `output/video/rasun-bikeiq-breathe-every-5-pedals.mp4` exists on the Mac, is 60:00, and the voice and music sound right. **Met locally 2026-11-19 after Ra redo.**

### C2. AI disclosure on upload (high)
**Status (2026-11-19): DONE (code + dry-run).** Real Studio label still needs one live/unlisted upload.
- `scripts/youtube-upload.py`: add `--synthetic-media` flag; when set, put `"containsSyntheticMedia": true` in `body["status"]`.
- `scripts/stw-iq-dispatcher.py`: if a job (or resolved queue job) has `"contains_synthetic_media": true`, pass `--synthetic-media`.
- `stw-publish-schedule.json`: add `"contains_synthetic_media": true` to `rasun-every-other-day`.
- **Done when:** a dry run shows `--synthetic-media` in the RUN line, and a real upload shows the "Altered or synthetic content" label in YouTube Studio.

### C3. Chapters in descriptions (high)
**Status (2026-11-19): DONE.** Dry-run build writes `chapters.txt`; dispatcher dry-run appends Chapters + `--synthetic-media`.
- Script syntax: a line `## Chapter title` starts a chapter at the next segment. Today `#` lines are comments, so `## ` must be checked first in `parse_session`.
- In `build_session`, while laying out the timeline, record each chapter's start time and write `video-packages/rasun/<slug>/chapters.txt` (`0:00 Intro`, `4:35 Learn the count`, ...). YouTube rules: the first chapter at 0:00, at least 3 chapters, each at least 10 s.
- In the dispatcher's `resolve_queue_job`, if `chapters.txt` exists next to `youtube.txt`, append it to the description under a "Chapters" heading.
- Add `## ` markers to all 7 scripts, following the bullet list already in each `youtube.txt` (warm-up, build, climb, cruise, cool-down, and so on). Don't change the spoken text.
- **Done when:** a test build writes a valid `chapters.txt` and the dispatcher dry run shows chapters in the description.

### C4. Nightly prebuild (high)
**Status (2026-11-19): DONE (launchd).** `com.sportstechwest.rasun-prebuild` at 02:13; registry row `stw-rasun-prebuild`; amber until first scheduled run.
- Add a scheduled run (new n8n workflow next to `n8n-stw-iq-dispatcher.json`, or launchd) at **02:13** local time:
  ```bash
  cd /Users/rashadwest/Sportstechwest && python3 scripts/rasun-video.py build --upcoming 2 >> output/rasun-prebuild.log 2>&1
  ```
- It only builds approved, queued episodes for today to today+2. `build_if_missing` in the dispatcher stays as the fallback.
- **Done when:** the MP4 for the next queued date exists before 11:17 without a manual build.

### Phase 1b. Unlisted listen + Morning Report
**Status (2026-11-19): Infra DONE.** Manifest `stw-iq-test-listen.manifest.json` (bikeIQ + hikingIQ + walkingIQ senses). Helpers: `scripts/stw-iq-listen-test-push.sh`, `scripts/stw-sync-listen-checklist.sh`, `--write-listen-queue` on uploader. Morning Report reads `output/stw-iq-listen-queue.json` (`stw_listen`) and has three YouTube checklist rows. No real unlisted upload until bikeIQ MP4 exists.

### C5. Duplicate bikeIQ job (Rashad decides first)
**Status (2026-11-19): DONE.** `bikeiq-leisure` set `"enabled": false`. Upload time moved to **06:07**. Job privacy updated **2026-11-21 to unlisted** (listen link + prep, then Public in Studio). All IQ episodes approved. Athlete silhouettes added. Music: keep `track-a.mp3`.

### C6. 3-minute / Shorts versions (phase 2, after week-1 metrics)
- `rasun-video.py short --slug <slug>`: 1080x1920, 45 to 60 s, the hook segment plus the core instruction segments with 1 s gaps, a vertical version of the card (add a vertical layout to `make-iq-card.py`), music at 35%.
- Queue Shorts as their own job (a separate queue CSV) so they don't take the hour-long slots.

### C7. Playlist (phase 2)
- Adding to a playlist needs the `https://www.googleapis.com/auth/youtube` scope (the current token only has `youtube.upload`), so Rashad will need to re-consent once.
- Add an optional `--playlist-id` to `youtube-upload.py` (`playlistItems.insert` after upload), plus a `playlist_id` on the job.

### C8. stretchIQ then swimIQ
**Status (2026-11-21): DONE (private drafts).** Credits opened; one of each built with short snips + locked RaSun stack.

| Date | Slug | Practice | Private draft |
|------|------|----------|---------------|
| Sat Dec 5 | `stretchiq-exhale-into-the-hold` | In for three, out for four; soften on the exhale | https://youtube.com/watch?v=nkpIy8LZydY |
| Tue Dec 8 | `swimiq-breathe-every-5-strokes` | In for five strokes, out for five strokes | https://youtube.com/watch?v=BRNl91t9qvo |

Silhouettes: `stretch`, `swimmer` in `add-iq-athlete-silhouette.py`. Queue rows appended to `_data/rasun_queue.csv`. Job privacy **unlisted** at 06:07 (from 2026-11-21).

**General rules for Cursor:** spoken scripts only (no pause tags); builder owns music holds to hit `duration_seconds`; read cadence is about 5 s between lines; don't touch scripts' spoken text without Rashad; keep the approval gate; no em dashes; update this CCO in the same commit as any change. See `.cursor/rules/iq-session-timing.mdc`.

---

## 9. Rashad's decisions needed

**Resolved 2026-11-19:**
1. Episodes approved. New uploads go up **unlisted** so Rashad can listen via link, then set Public in Studio.
2. Music: keep `track-a.mp3` (cleared by Rashad).
3. Upload time: **06:07**.
4. `bikeiq-leisure`: **disabled**.
5. AI disclosure: on (C2).

**Still open (C1):** merge PR #5 / pull on the machine that runs the dispatcher. Voice locked to Ra; all 7 MP4s rebuilt and bikeIQ smoke-listened 2026-11-19.

## 10. Reuse ideas

- **Shorts:** each hook line plus one instruction makes a 45-second vertical clip (C6).
- **Blog:** "Breathe on rhythm" post tying the IQ sessions to the research in section 5, linking each video.
- **BallCODE / curriculum:** breath math (pedals per minute to breaths per minute) is a ready-made rate lesson.
- **Teams:** the 5-4-3-2-1 short version ("one thing you see, one you hear, next play") as a timeout or free-throw routine.
- **Next activity lanes (C8):** stretchIQ + swimIQ built 2026-11-21 (one each); private drafts ready for Dec 5 / Dec 8.

---

## Appendix A. Rashad's requests, word for word

1. "RaSun voice in 11 Labs now sounds really good. We could use it for pushing a video maybe every other day on the site. So can we create a mod for that so that we can push more videos on the Sports Tech West YouTube channel?"
2. "Lets go with a new post starting tomorrow schedule it and create it. I wa thinking about a bike IQ one where you hare breathing during every 5 pedals. Do that the same way we have been doing our walking ones"
3. "Lets plan for the next two weeks. Saturday, Tuesday, Thursday. Change the imagery each time. I am thinking Saturday to do one around "hikingIQ" focusing on grounding. Keep telling them to focus on heel toe for 3 breathes in and then heal toe for 4 breathes out, repeat. "WalkingIQ" 5-4-3-2-1 technique to anchor yourself by identifying five things you see, four you can touch, three you hear, two you smell, and one you taste with. Do a "RunningIQ" Start your run with a positive intention or mantra to guide your focus and cultivate gratitude for nature. Then do it over and over again through the [cut off]. Go through each so I can approve each one"
4. "Use AIMCODE/Thanos to make sure this is what I should do and then give me the CCO so cursor can build it"

---

## Appendix B. How the RaSun Video module works

```
Blog post or IQ idea
   │  rasun-video.py new --post <post>     (blog breakdowns: drafts script with Claude if ANTHROPIC_API_KEY is set)
   │  or a hand-written iq-session folder  (all 7 episodes here)
   ▼
video-packages/rasun/<slug>/   script.txt · youtube.txt · package.json · visual.png · thumbnail.jpg
   │  Rashad reviews → rasun-video.py approve <slug>
   ▼
_data/rasun_queue.csv          date,story (planned_date honored; otherwise every other day)
   │  stw-iq-dispatcher.py, job "rasun-every-other-day", daily 11:17, uploads only on queued dates
   │    ├─ builds if the MP4 is missing: RaSun voice per segment (ElevenLabs) + 60:00 assembly (ffmpeg)
   │    └─ uploads public to YouTube, writes youtube_video_id back into package.json
   ▼
YouTube
```

- **Two formats:**
  - **Blog breakdown** (default): one 2.5 to 3.5 minute narration over the post's hero image with a slow push-in.
  - **`iq-session`** (`"format": "iq-session"` in `package.json`): per-segment voice, spoken script only, builder even holds to hit duration, music bed.
  - **`iq-narration`** (`"format": "iq-narration"`): external `voiceover` file + music; duration from audio; no ElevenLabs / no `--synthetic-media`.
- **Segment voice cache:** keyed by text, so editing one line re-voices only that line.
- **Output paths:**
  - `output/audio/rasun-<slug>-segments/` (voice segments)
  - `output/video/rasun-<slug>.mp4` (the finished video)
  - `output/stw-iq-dispatcher.log` (scheduler log)
- **Safety:**
  - Renders write to `*.partial.mp4` and are renamed only when finished.
  - The dispatcher holds a lock (`output/stw-iq-dispatcher.lock`, considered stale after 2 h), so overlapping 5-minute runs can't double-upload.
  - Dry runs never build or call ElevenLabs.
- **`package.json` keys for sessions:** `format`, `duration_seconds` (3600), `music`, `music_volume` (0.35), `approved`, `planned_date`, `publish_date`, `youtube_video_id`, `card` (theme, motif, kicker, line1, line2, sub, thumb).

---

## Appendix C. Episode details

All episodes: 1 hour, RaSun voice, safety line in the intro ("somewhere safe, one ear open"), short affirmations between practice blocks, closing line "...again with us. Sportstechwest. I'm RaSun."

### 1. Fri Nov 20 · bikeIQ: Breathe Every 5 Pedals (`bikeiq-breathe-every-5-pedals`) · APPROVED
- **YouTube title:** 1 Hour Breathing Ride: Breathe Every 5 Pedals | bikeIQ | Sportstechwest
- **Practice:** count one pedal each time the right foot reaches the bottom. In for 5, out for 5. On climbs, drop to 4 and 4 if needed, then come back.
- **Arc:** learn the count → add the breath → build pressure → climb → crest and recover → cruise → cool-down (in 5, out 6).
- **Lines:** "I breathe on rhythm. I ride on rhythm." · "I can be uncomfortable and still be in control." · "I recover on purpose."
- **Art:** navy panel, bike wheel with 5 orange (in) and 5 white (out) pedal marks. Thumbnail: "BREATHE EVERY 5 PEDALS."
- **Size:** 780 spoken words, 51 segments.

### 2. Sat Nov 21 · hikingIQ: Heel-Toe Grounding (`hikingiq-heel-toe-grounding`)
- **YouTube title:** 1 Hour Grounding Hike: Heel-Toe Breathing, 3 In 4 Out | hikingIQ | Sportstechwest
- **Practice:** every step lands heel first and rolls to the toe. Inhale over 3 heel-to-toe steps, exhale over 4. Repeat all hour.
- **Arc:** find the step → add the count → notice ground, sounds, air → uphill (shorter steps), downhill (soft knees) → quiet blocks → cool-down (out for 5).
- **Lines:** "I am here. I am grounded." · "Every step brings me back." · "I move with the ground, not against it."
- **Art:** forest green, topographic contours with a dotted trail to the summit. Thumbnail: "HEEL / TOE / 3 IN · 4 OUT."

### 3. Tue Nov 24 · walkingIQ: 5-4-3-2-1 Senses (`walkingiq-5-4-3-2-1-senses`)
- **YouTube title:** 1 Hour 5-4-3-2-1 Grounding Walk: Anchor Yourself With Your Senses | walkingIQ | Sportstechwest
- **Practice:** 5 things you see, 4 you can touch, 3 you hear, 2 you smell, 1 you taste. Four rounds: learn it, find what you missed, one breath per sense, then on your own. Includes a color game (find 5 things of one color) and a one-of-each closing round.
- **Lines:** "I am here. Right now. That's enough." · "My senses bring me home." · "I come back to the moment. Every time."
- **Art:** teal, rows of dots 5-4-3-2-1 labeled SEE / TOUCH / HEAR / SMELL / TASTE. Thumbnail: "5-4-3-2-1 / GROUNDING / WALK."

### 4. Thu Nov 26 (Thanksgiving) · runningIQ: Intention & Gratitude (`runningiq-intention-and-gratitude`)
- **YouTube title:** 1 Hour Gratitude Run: Light Feet, Grateful Heart | runningIQ | Sportstechwest
- **Practice:** set an intention before the pace rises: "Light feet. Grateful heart." RaSun repeats it about 15 times and the runner says it back. Gratitude prompts: one thing in nature, then a stretch for someone who helped you get here, the ground under you, the sky.
- **Close:** "Happy Thanksgiving from Sportstechwest. I'm RaSun."
- **Art:** warm sunrise over a road. Thumbnail: "LIGHT FEET. / GRATEFUL / HEART."

### 5. Sat Nov 28 · hikingIQ: Grounding on the Climb (`hikingiq-grounding-on-the-climb`)
- **YouTube title:** 1 Hour Uphill Grounding Hike: 3 In, 4 Out on Any Terrain | hikingIQ | Sportstechwest
- **Practice:** same 3-in, 4-out heel-toe breath. Flat warm-up → climb with half-length steps, lean from the ankles, 2 in / 3 out if needed → pause at the summit on both heels → descent with soft knees, quiet feet → flat → cool-down.
- **Lines:** "I climb at my own pace." · "I can be breathing hard and still be grounded." · "I bring the ground with me."
- **Art:** dusk purple, two mountains with a switchback trail and a summit flag. Thumbnail: "GROUNDED / ON THE / CLIMB."

### 6. Tue Dec 1 · walkingIQ: 5-4-3-2-1 Reset Walk (`walkingiq-5-4-3-2-1-reset-walk`)
- **YouTube title:** 1 Hour Reset Walk: 5-4-3-2-1 Grounding After a Hard Day | walkingIQ | Sportstechwest
- **Practice:** let the day out, name what you're carrying and set it down, then 5-4-3-2-1 rounds that get more specific (the shape of one leaf, the quietest sound). Includes the athlete's short version: "One thing you see. One thing you hear. Next play."
- **Lines:** "I am more than one moment." · "I learn from the day. I don't live in it." · "I am reset. I am ready for tomorrow."
- **Art:** night navy, road lined with glowing streetlights. Thumbnail: "RESET / YOUR / HEAD."

### 7. Thu Dec 3 · runningIQ: One Word Mantra (`runningiq-one-word-mantra`)
- **YouTube title:** 1 Hour One Word Mantra Run: Pick Your Word, Run With It | runningIQ | Sportstechwest
- **Practice:** pick one word (strong, smooth, free, steady, thankful, or your own). Say it on every left foot. Find something in nature that matches the word. When it gets hard, shrink the world to the word on the next step. You're allowed to change the word.
- **Art:** ember red, rings around "YOUR WORD." Thumbnail: "ONE / WORD / RUN."

### Not scheduled · Beasley breakdown (`practicing-is-not-pressure-beasley-vs-stephenson`)
- A blog-breakdown format test (416 words, about 3 minutes) from the "Practicing Isn't Pressure" post. Awaiting Rashad's review. Not part of the IQ calendar.
