# Video Generation Workflow

End-to-end walkthrough of what happens between `POST /v1/video/generate` and a downloadable MP4.

---

## Overview

```
User Request
     │
     ▼
┌─────────────────────────────────┐
│  1. Job Creation                │
│     Create JobRecord (queued)   │
│     Return job_id immediately   │
└──────────────┬──────────────────┘
               │ async
               ▼
┌─────────────────────────────────┐
│  2. Script Generation           │
│     Topic + theme → Gemini      │
│     Structured script returned  │
│     (speakers, lines, SFX cues) │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  3. Audio Synthesis             │
│     Each line → TTS chain       │
│     Character voices per theme  │
│     Audio segments assembled    │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  4. SFX Selection & Timing      │
│     Script cues → SFX library   │
│     Local assets first          │
│     Local generation, then      │
│     cloud API as fallback       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  5. Video Assembly              │
│     Background video + audio    │
│     mix → master track          │
│     Subtitle rendering (PIL)    │
│     SFX timing applied          │
│     FFmpeg final render         │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  6. Job Completion              │
│     File written to output/     │
│     JobRecord → completed       │
│     Download URL available      │
└─────────────────────────────────┘
```

---

## Step 1 — Job Creation

The API endpoint creates a `JobRecord` with status `queued` and returns the `job_id` to the client in `202 Accepted`. The heavy work is handed off to a background task immediately — the HTTP connection is not held open.

The output path is computed deterministically at this point: `output/{sanitized_topic}_{job_id}.mp4`. The `job_id` suffix ensures two concurrent jobs on the same topic never write to the same file.

---

## Step 2 — Script Generation

The topic and theme are passed to the script generator. The theme drives:
- Which AI model configuration is used
- The speaker configuration (dialogue vs. monologue)
- The tone, pacing, and structural arc of the content
- The SFX vocabulary available for the script

The generator returns a structured script: a sequence of segments, each with a speaker, line of dialogue, and an optional sound effect cue.

Every line is guaranteed to be plain spoken text before it reaches text-to-speech or subtitles — any formatting markup in the generated script is removed, so it is never read aloud.

---

## Step 3 — Audio Synthesis

Each segment is sent to the text-to-speech chain. In production the chain starts with locally hosted cloned-voice models and keeps cloud providers as overflow. Speakers are assigned distinct voices per theme. A job is voiced by a single engine for consistency: a failed line is retried once, and a second failure re-voices the whole job on the next engine. The audio pipeline is sequential — provider rate limits and the GPU are respected via a semaphore and a lock, not unbounded parallelism.

Each segment's real audio duration is measured after synthesis and stored — this duration drives subtitle timing and SFX placement in subsequent steps.

---

## Step 4 — SFX Selection and Timing

Sound effects are **opt-in**: they are generated only when the request asks for them, and the server can switch them off entirely (an opt-in request then returns `422 sfx_unavailable`). When requested, cues from the script are resolved against the SFX library with a three-tier approach:

1. **Local library first** — scored against the cue's requirements
2. **Local generation** — used when no library asset meets the quality threshold; the result is stored in the library and reused by later jobs
3. **Cloud generation** — overflow when local generation is unavailable

Selected SFX assets are timed precisely to the script — placement at the start or end of a segment, with fine-grained offset control and volume adjustment per cue.

---

## Step 5 — Video Assembly

All assets are composited into the final video:

- Background video is selected from the theme's asset pool and trimmed or looped to match the total audio duration
- Background music is mixed with the voice track at the theme's configured volume level
- SFX events are mixed into the master audio at their computed timestamps
- Subtitles are rendered as PIL images and composited as timed ImageClips; each subtitle is measured and fitted to the frame (wrapped, then shrunk, then broken mid-word only as a last resort)
- FFmpeg renders the final MP4 at target quality settings

---

## Step 6 — Job Completion

The output file is verified to exist. If it does, the `JobRecord` is updated to `completed` with the output path stored. If it does not exist (pipeline returned without writing), the job transitions to `failed`.

The download URL becomes available. The video is retained for `VIDEO_RETENTION_HOURS` (default 72h), after which the file is deleted and the job transitions to `expired`.

---

## Campaign Workflow (bring-your-own media)

The campaign format (`POST /v1/campaign/generate`) reuses the same audio, VFX and render stages, with a different front half and background:

1. **Validate and charge** — plan and access gate, rate limit, then an atomic upfront credit charge
2. **Resolve and probe media** — every referenced upload is content-checked before any paid call, so a bad asset fails fast
3. **Section-aware script** — narration is generated for all sections at once, then checked against each section's own context; drifting sections are reworked
4. **Audio** — the same voice and SFX stages as the topic workflow
5. **Section backgrounds** — each section's media is timed to that section's narration; images and videos are framed for vertical output without cropping landscape sources
6. **Render and reconcile** — final render, then the upfront charge is reconciled against real cost; a failure at any stage refunds in full

---

## Operating Modes

| Mode | Script source | Audio source | Use case |
|---|---|---|---|
| `DEBUG` | Pre-written mock JSON | Pre-recorded MP3 files | Development, CI, integration testing |
| `PROD` | Gemini / Claude (provider chain) | Local voice models, cloud overflow | Real content generation |

Mode is controlled by the `APP_MODE` environment variable. The pipeline code is identical — only the service implementations swap.
