---
tags: [business, sportstechwest, youtube, iq-hours, automation]
area: Business
owner: Rashad West
updated: 2026-11-28
---

# IQ Hours: Automation Tracker

The working note for the real-voice IQ hours on Sports Tech West: what's live, what's blocked, and how much of the pipeline runs on its own.

> [!important] Locked rules (from `.cursor/rules/iq-narration-hours.mdc`)
> - Pauses inside a take are capped at **7s**
> - The loop body repeats through **60:00** with **7s music** between loops (`layout=loop-vo-every-7s`)
> - **Outro plays once, at the very end.** "That's …IQ… Sports Tech West. I'm Rashad West." never repeats every loop
> - **Unlisted first.** Public only after Rashad listens
> - Never the 28s shred with multi-minute music beds. Never single-pass VO followed by ~50 min of music
> - Customer-facing names only: **Rashad West / Sports Tech West**
> - Redo shredded hours **one at a time**: bike → hike → walk

---

## Episode board

| Episode | Slug | Status | Live ID | Prior ID (retire) | Public target |
|---|---|---|---|---|---|
| RunningIQ: intention & gratitude | `runningiq-intention-and-gratitude` | ✅ listen-OK, unlisted | `gtYZw87lDCw` | — | Tue Dec 2, 06:07 |
| bikeIQ: breathe every 5 pedals | `bikeiq-breathe-every-5-pedals` | 🔴 shredded, needs rebuild | `NgGqTkSKj18` | — | after listen-OK |
| hikingIQ: heel-toe | `hikingiq-heel-toe-grounding` | ⏸ waits for bike listen-OK | `6bZchRShJtk` | — | — |
| walkingIQ: 5-4-3-2-1 senses | — | ⏸ waits for hike listen-OK | `E7dZJmnpfLo` | — | — |

**Never make these Public:** `t3zZcOkhL6M` (single-pass bed), `9CPR1CBlcgI` (shredded), `HYwwGaxmieQ` (old name)

Status key: 🎙 VO ready · 🔨 built · ⬆️ unlisted · 👂 waiting for your listen · ✅ listen-OK · 📅 scheduled · 🌐 public · 🔴 broken · ⏸ held

---

## Now (only this)

- [ ] **Unblock: push the Mac code to GitHub.** `build_narration`, `iq-narration-hours.mdc`, the dispatcher changes and the CCO aren't on any branch yet (newest is Nov 21)
- [ ] Builder: split body and outro (loop body every 7s, outro appended once) + update `layout.json`, QA, and the rule note
- [ ] Rebuild **bikeIQ only**: `python3 scripts/rasun-video.py build --slug bikeiq-breathe-every-5-pedals --force`
- [ ] Upload unlisted (`scripts/youtube-upload.py`, no `--synthetic-media`) with `prior_youtube_video_id=NgGqTkSKj18`; put the new ID in the board and the CCO
- [ ] 👂 **Rashad listens to bikeIQ.** Hike and walk stay held until then

---

## Automation roadmap

Target flow. Only the 🙋 steps are manual:

```
🙋 record VO → package → build + QA → unlisted upload → notify
→ 🙋 listen + approve → schedule Public 06:07 → retire prior ID in CCO
```

### 1. Get the code into git (blocker)
- [ ] Commit and push the builder, the rule, the dispatcher and the CCO from the Mac
- [ ] Keep big audio out of git; `package.json` points to where it lives on disk

### 2. Lock down the builder
- [ ] Body/outro split (see Now)
- [ ] QA fails the build on: outro count > 1 · pause > 7s · gap between loops > 7s · length off 60:00 · low VO coverage ("music desert")
- [ ] Synthetic-audio test fixture + GitHub Actions job, so QA runs on every push without real VO

### 3. Approval states in the queue
- [ ] Add `status`, `youtube_id`, `prior_youtube_video_id` to `_data/rasun_queue.csv`
- [ ] States: `vo_ready → built → unlisted → listen_ok → scheduled → public`
- [ ] One-line approve command: `scripts/stw-iq-dispatcher.py approve <slug>` (only Rashad sets `listen_ok`)

### 4. Nightly build + upload (Mac)
- [ ] `rasun-prebuild.sh` (launchd): build → QA → unlisted upload for **one** `vo_ready` row per night
- [ ] Write the new ID back to the queue and the CCO

### 5. Notify
- [ ] Send the unlisted link (email / push / Slack) when an upload lands

### 6. Auto-schedule after approval
- [ ] `listen_ok` → `rasun-schedule-publish.py` sets `publishAt` 06:07 on the queue date → `scheduled`
- [ ] Only touches the ID in that row, never old drafts

### 7. Guardrails in code
- [ ] Refuse an upload if the old internal name shows up in the title, description or tags
- [ ] Refuse an upload without a passing `layout.json` QA stamp
- [ ] Refuse Public unless the row is `listen_ok`
- [ ] Refuse more than one upload per night

### 8. Later
- [ ] Auto thumbnails + chapters
- [ ] Short clip cross-post (Metricool) once a video is Public
- [ ] Weekly roll-up: what's waiting for your listen

---

## Do not
- Rebuild hike and walk in the same pass as bike
- Use the API to flip privacy on old drafts
- Go back to synthetic TTS for the intimate-hour path
- Use the old internal name anywhere customer-facing

## Weekly check (Sunday, ~20 min)
- [ ] Anything 👂 waiting for my listen? Listen → approve or note fixes
- [ ] Anything 📅 scheduled this week? Confirm the date
- [ ] Studio: views, avg view duration, subs per episode
- [ ] Pick the next roadmap box to automate

## Log
- **2026-11-28** Tracker created. RunningIQ listen-OK (`gtYZw87lDCw`). bikeIQ rebuild blocked: the current builder code is only on the Mac.

## References (repo)
- Handoff log: `workflows/agent-handoffs/CCO-2026-11-rasun-iq-sessions.md`
- Narration rule: `.cursor/rules/iq-narration-hours.mdc`
- Scripted ElevenLabs hours: `.cursor/rules/iq-session-timing.mdc`
- Builder: `scripts/rasun-video.py` · Uploader: `scripts/youtube-upload.py` · Dispatcher: `scripts/stw-iq-dispatcher.py`
