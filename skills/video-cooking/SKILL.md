---
name: video-cooking
description: Router that chains video-download → video-subtitle → video-dubbing into one command.
disable-model-invocation: true
---

# video-cooking

A **router**: give it a video URL, it runs `video-download` to fetch the raw video, then runs `video-subtitle` on the result, then runs `video-dubbing` to produce a Chinese-dubbed release. The downstream skills share a directory convention, so no file moving between them — the router hands the path and filename stem from one to the other, then verifies the final shipment.

This skill dispatches and verifies. All real work (downloading, transcribing, translating, burning, dubbing) lives in the skills it calls, executed by the [`cook`](https://github.com/ChHsiching/video-cook) CLI.

## When to reach for this router

Type `/video-cooking` when you have a **URL** and want the full raw-to-cooked pipeline.

Reach for the individual skills instead when:

- **Just want the file, no subtitles** → `video-download` directly. The router always continues to subtitles.
- **Already have a local file** → `video-subtitle` directly. The router's job is the download step you'd otherwise skip.
- **Want to review the raw video before committing to the (slow) subtitle pipeline** → `video-download` first, review, then `video-subtitle`. The router runs straight through with no review point.

## Prerequisites

All three downstream skills must be installed:

- `video-download` (`npx skills add ChHsiching/video-download-skill`)
- `video-subtitle` (`npx skills add ChHsiching/video-subtitle-skill`)
- `video-dubbing` (`npx skills add ChHsiching/video-dubbing-skill`) — needed for Step 3 (Chinese dub), which is on by default.

Plus the [`cook`](https://github.com/ChHsiching/video-cook) CLI (`pip install video-cook[all]`), which both downstream skills use as their deterministic executor. If any are missing, stop and tell the user which to install.

**Check and upgrade cook before starting the pipeline.** This is the agent's job, not the user's — the user never has to think about cook's version.

**Always run the upgrade first** (idempotent — `pip install -U` is a no-op if already latest):

```bash
<shared-venv>/Scripts/python -m pip install -U video-cook      # Windows
<shared-venv>/bin/python -m pip install -U video-cook           # macOS/Linux
```

Then **probe for the subcommands this run actually needs** — a version number is the wrong check (it couples the skill to cook's release schedule and goes stale every release). The right check is "does the command parse":

```bash
<venv>/Scripts/cook dub synth --help        # fails on cook < 0.3.0
```

For each stage the run will invoke, run its `--help` and read the exit code:
- Stages 1–2 (download + subtitle): `cook transcribe --help`, `cook subtitles --help`, `cook make-zh --help`, `cook make-full-srt --help`, `cook burn --help`, `cook verify-shipment --help`, `cook verify-subs --help`, `cook verify-burn --help`, `cook review-sheets --help`
- Stage 3 (dub): `cook dub separate --help`, `cook dub scan-reference --help`, `cook dub plan-merge --help`, `cook dub synth --help`, `cook dub check-fit --help`, `cook dub verify-takes --help`, `cook dub assemble --help`, `cook dub verify --help`, `cook dub verify-placement --help`, `cook dub invalidate --help` — unless the dub was declined in Step 0

If any probe fails (exit non-zero, "invalid choice", or "unknown subcommand"), the upgrade didn't take — re-run the `pip install -U`, and if it still fails, surface the actual error to the user (network, permissions, PyPI outage). Only proceed when every probe passes.

This decouples the skill from cook's version numbering: a new cook release adds a subcommand, the skill's probe starts passing, no skill edit needed.

**System tools (not pip-installable).** cook shells out to two system binaries it cannot install itself: **ffmpeg** (extract / burn / download's stream-merge + ffprobe verify) and **Node ≥ 22** (YouTube's signature challenge — cook hard-codes the Node runtime for yt-dlp, so Node must be on PATH before any YouTube download). Run `cook doctor` first: it reports both and is the single check for the whole environment. If either is missing, install it (Windows: `winget install ffmpeg` + a Node LTS installer, or static builds on PATH; macOS: `brew install ffmpeg node`; Linux: distro packages) before starting — `cook download` / `cook extract` / `cook burn` will otherwise die with a clean "ffmpeg not found" message rather than proceed.

**YouTube signature-challenge recovery.** If `cook download` fails with `n challenge solving failed` or `Only images available` (the extractor fell back to thumbnails), that is a missing-runtime condition, not a source problem. Recover yourself before surfacing it: `cook doctor` (confirm Node is present), then `pip install -U "yt-dlp[default]"` in the cook venv (pulls `yt-dlp-ejs` and the YouTube extractor's deps), then re-run `cook download` — cook already wires yt-dlp to use Node for the challenge. Setting up the deterministic backend is the agent's job, same convention as the cook upgrade above.

## The pipeline

### Step 0 — Capture publish intent

The user typed `/video-cooking` because they want to publish. Capture the intent once, at the start, so you can pass it downstream:

- **Which platforms?** Default: **all** (B站 + 小红书 + YouTube + archive). Only ask if you have reason to believe they want a subset (e.g. they said "just for B站").
- **Subtitle language output?** Default: **bilingual** (中英). Only ask if they want single-language.
- **Subtitle placement?** Default: **bottom-bar**. Most technical content (IDE/terminal/UI demos, diagrams, dense slides) has on-screen material the subtitles would otherwise cover; bottom-bar pads a black strip below the frame so nothing is obscured. Only switch to **overlay** when the lower frame is genuinely empty (centered talking head, slides with a wide bottom margin) — and even then, bottom-bar is a safe default. **Bar height is adjustable** — surface the `--bar-px` knob (see Defaults table) when confirming placement if the source has tall content in its lower third that the default bar would clip.
- **Chinese dub?** **Always ask.** Default: **yes** — the Chinese-dubbed release is a standard part of the shipment (alongside the bilingual subtitled release). Surface the cost in the question with the per-cue formula (see Time budget): typically overnight. Record the answer — every downstream reference to "the dub decision" points here.
- **Output paths?** Default: derive from source metadata (`<cwd>/<author>/<video-name>/`, `<name>` = `<video-name>`). Confirm with the user before download starts — these set the filename stem for every downstream artifact. **Confirm once here; do not re-ask downstream** — both `video-download` and `video-subtitle` would otherwise ask again.

Record the answers. Pass them to Step 2.

### Step 1 — Get the raw video

**If the user already has the video file**, stage the `raw/` directory yourself — download normally produces it, but the pipeline downstream reads `raw/<name>.raw.mp4` + `raw/<name>.source.json` + `raw/<name>.jpg`, so these must exist before Step 2.

1. **Pick `<name>`** — a slugified stem (e.g. `AI Skills for Real Engineering Teams.mp4` → `ai-skills-for-real-engineering-teams`). This stem propagates to every downstream file; choose it once and use it everywhere. Spaces in filenames break cook's path handling.
2. **Copy the video** to `raw/<name>.raw.mp4` (create `raw/` — the other stage dirs are auto-created by their respective cook commands).
3. **Write `raw/<name>.source.json`** — fetch the source page and capture the fields `cook show-source` reads (title, uploader, webpage_url, description, etc.). The description is the richest source — it often contains the topic outline, chapter titles, and mentioned tools/people that downstream translation and upload.md both need.
4. **Extract `raw/<name>.jpg`** — grab the source page's video poster (preferred — it's the author's chosen thumbnail; check the `<video>` element's `poster` attribute, or og:image). The poster is usually at `image.mux.com/.../thumbnail.jpg?time=N` (Mux-hosted) or a CDN URL. If no poster is found, fall back to `ffmpeg -ss 3 -i raw/<name>.raw.mp4 -frames:v 1` (skip t=0 — first frames are often mid-blink). For JS-rendered pages where `curl` returns empty, use a real-browser fetcher to read the rendered DOM.
5. **Verify**: `cook verify-shipment <output-root> <name> --stage raw` must exit 0 before proceeding.

Then skip to Step 2 with `<output-root>` and `<name>` in hand.

**If the user gave a URL (no local file)**, invoke `video-download`:

Hand it the URL plus any overrides from Step 0 (`--author`, `--name`). `video-download` (via `cook download`) reports `<output-root>` and `<name>` when done — the path to its `raw/` directory and the shared filename stem. **Capture both values**; they are the handoff to Step 2.

Done when `video-download` reports done **and** `cook verify-shipment <output-root> <name> --stage raw` exits 0. The stage check is the router's independent gate — don't just trust the downstream's "done", verify the raw/ shipment (mp4 + source.json + jpg) is actually present.

If `cook download` fails (auth wall it couldn't crack, network, etc.), stop and surface its error — Step 2 only starts on a confirmed Step 1 success.

### Step 2 — Invoke `video-subtitle`

Pass the `<output-root>` and `<name>` from Step 1, **plus the publish intent from Step 0**. Tell `video-subtitle` explicitly:

> "This run is for upload to `<platforms from Step 0>`. Produce the full shipment: cooked mp4, upload.md with per-platform titles/descriptions/chapters, cloud-srt/ for soft-sub platforms, cooked/cover.jpg. Don't skip cloud-srt or cover — the user is going to upload. The source context at `raw/<name>.source.json` (run `cook show-source` to surface it) has the author, links, and source description — use it for translation context and upload metadata, don't just rely on the transcript. If the Chinese dub will run (Step 3), also produce `transcript/<name>.en.full.srt` via `cook make-full-srt` — dubbing needs full sentences, not subtitle fragments."

Without this, `video-subtitle` might treat cloud-srt/ as lazy, forget cover.jpg, or translate purely from the transcript and miss the author/links/description the source platform already provided. The intent handoff is what makes the router produce a publish-ready shipment every time.

`video-subtitle` (via cook) runs end to end: extract audio → transcribe → **audit ASR proper nouns** → translate (with source context) → subtitles → burn → upload.md (with source context) → cover → README.

**Gate A — full-cue review of the cleaned English transcript.** Once the ASR audit has corrected the English transcript and before translate-from-clean-source begins, spawn a **fresh subagent** (not the router agent) to run a full-cue review against the audited English SRT. See [Full-cue review gates](#full-cue-review-gates) for the reviewer contract. Translate does not start until Gate A clears — translation quality is bounded by source quality, so the cleaned English must be confirmed correct end to end first.

Done when `video-subtitle` reports done **and** `cook verify-shipment <output-root> <name>` exits 0 (full shipment, all stages) **and** `cook verify-subs <output-root> <name>` exits 0 **and Gate B clears** — in that order, mechanical checks before review ([Full-cue review gates](#full-cue-review-gates)). If `cook verify-shipment` reports missing files, surface them and go back to the relevant step. If `cook verify-subs` names an issue, send `video-subtitle` back to its Step 4: fix the source cue, re-run `cook subtitles`, re-burn, then re-run both checks.

**Gate B — full-cue review of the burned bilingual video.** After the bilingual cooked video is burned and `cook verify-shipment`, `cook verify-subs` and `cook verify-burn` all exit 0, spawn a **fresh subagent** to run a full-cue review against the burned bilingual subtitles (every cue, both languages). See [Full-cue review gates](#full-cue-review-gates). Step 2 is not done until Gate B clears.

### Step 3 — Invoke `video-dubbing` (produces the Chinese-dubbed release)

**Runs unless the dub was declined in Step 0.**

Pass `<output-root>` and `<name>`. Tell `video-dubbing`:

> "The bilingual cooked video is done. Produce the Chinese dub for upload to `<platforms from Step 0>` alongside the bilingual release."

`video-dubbing` reads `raw/<name>.raw.mp4` (original audio, for Demucs separation + voice cloning reference) and `transcript/<name>.en.full.srt` (the full-sentence English transcript — produce it in Step 2 via `cook make-full-srt`; dubbing needs complete sentences not subtitle fragments), and writes its outputs to a new `dubbed/` stage folder plus `cooked/<name>.dubbed.mp4`. It does not modify anything `video-subtitle` produced.

**The `--python` flag is mandatory when IndexTTS2 lives in a separate venv** (the common case — its heavy deps like torch are isolated from cook's own Python). Every `cook dub` command takes it; resolving the venv is video-dubbing's Step 0.

**Dub pipeline stage order** (run in this sequence). Three are `cook dub` stages run under the IndexTTS2 venv; two are agent-owned steps (`extract_reference` runs a skill script directly, `translate` is pure authoring). For the exact commands and the quality gate on the dub translation, follow `video-dubbing`'s SKILL.md Step 1–3 — it owns those details:

1. **separate** (`cook dub separate`) — Demucs splits `raw/<name>.raw.mp4`'s audio into vocals and accompaniment.
2. **extract_reference** (agent-owned) — pulls a voice-cloning reference clip from the separated vocals (the dubbing skill's Step 2 owns the tool choice — the window scanner or the densest-window picker). Not a `cook dub` command.
3. **translate** (agent-owned) — produce the dub translation file (`transcript/translations_dub.txt`), one Chinese line per full-sentence English cue from `transcript/<name>.en.full.srt`, written to a char budget. Then generate `<name>.zh.dub.srt` via `cook dub make-srt <output-root> <name>`.
4. **synth** (`cook dub synth`) — IndexTTS2 synthesizes the Chinese audio cue by cue against the cloned voice (long cues are automatically chunked at sentence punctuation — single takes of 60+ chars collapse in pace; per-cue loudness matching follows synth, before assemble).
5. **assemble** (`cook dub assemble`) — assembles the dub on the **identity timeline**: the video is never re-timed; audio that runs past its window is compressed to fit, audio shorter than its window keeps its natural pace with a breathing pause — stretching to fill is forbidden (slowed TTS reads as robotic). The dubbed video's duration **must** match the raw exactly — a mismatch is a verification failure (the wrong pipeline ran), not an expected variant. It also copies the upload subtitles `cloud-srt/zh.dub.srt` + `cloud-srt/en.dub.srt`.

**Dub subtitles are bilingual, in the same bar layout as the Step 2 release.** The assemble stage runs the same `shorten` → `merge-short` → `biliteral` → `ass` pipeline on the original clock: ZH on top, EN below, the same bottom bar (the bar's pixel height adapts to the frame size). The union's repetition is role-swapped — English repeats across consecutive Chinese-fragment cues (in Step 2 it's the Chinese that repeats), so **English lines staying on screen across several cues are the design, not a defect**; the true-duplicate rule lives in [Full-cue review gates](#full-cue-review-gates).

**Gate C — full-cue review of the burned dubbed video.** The read has two parts. The text part reads the SRT that gets burned, which is on disk the moment `cook dub assemble` starts its encode. The frame part reads frames cut from the finished video. Once `cook verify-subs --dub <output-root> <name>` exits 0, dispatch a **fresh subagent** with the text part while the encode runs, and send it the sheet folder when the encode ends. The encode takes minutes and the text read is the longer part. The verdict covers both parts and comes back only after the sheets are read. See [Full-cue review gates](#full-cue-review-gates). Step 3 is not done until Gate C clears.

Done when `cooked/<name>.dubbed.mp4` exists, passes video-dubbing's Step 4–6 checks (`cook dub check-fit` and `cook dub verify-takes` from Step 4, `cook verify-subs --dub` and `cook verify-burn --dub` from Step 5, `cook dub verify` and `cook dub verify-placement` from Step 6 — each exits 0), **and Gate C clears**. On failure, try to recover — the Step 2 bilingual release ships regardless.

## Full-cue review gates

Three points in the pipeline seal human-readable content: the ASR-audited English transcript (Gate A), the burned bilingual video (Gate B), and the burned dubbed video (Gate C). Each is gated by a **fresh-subagent full-cue review** that starts only once the mechanical checks covering the same material pass. For Gate A that is the coverage audit (`cook dub audit-coverage`, run in `video-subtitle` Step 2b); for Gate B, `cook verify-shipment`, `cook verify-subs` and `cook verify-burn`; for Gate C, `cook verify-subs --dub` before its text part, then `cook verify-burn --dub` with the sheets. The checks catch what a script can judge, and the review catches the rest. The stage is done only when both are clean.

**Reviewer contract (same for all three gates):**

- **Fresh subagent, not the router agent.** The router agent is anchored on the work it just produced. Spawn a new subagent for the review so the read is independent.
- **The reviewer reads; the router prepares.** For Gates B and C, the router runs `cook review-sheets <output-root> <name> [--dub]`, which cuts one frame per cue from the burned video into contact sheets (ten cues per sheet, each strip labelled with its cue number and times, under `<output-root>/_review/`) and checks every strip's layout, together with `cook verify-burn [--dub]` (the picture area against the raw) and `cook verify-subs [--dub]`. The prompt points at the SRT, the sheet folder and the check results. The reviewer writes no checks of its own. One reviewer that extracted its own frames spent 4M tokens on a single gate, and another that wrote its own checks spent 17M. Gate C alone hands over in two instalments: the text when the encode starts, the sheets after the burn.
- **The prompt pins the read.** The prompt states how many lines the SRT has and where its last cue starts. The reviewer reads the SRT in chunks, each starting where the previous one ended, with the last chunk running to the end of the file. It reads the sheets ten to a message. Its report names the last cue it read, and the read is complete only when that cue is the file's last. One reviewer was told to "read it in three passes of 1500 lines". It stopped at line 4500 of 4520 and reported the final four cues as untranslated.
- **Read every cue end to end.** Read the whole SRT/ASS, in order, in context. The review principle is "read every proper noun in context and confirm it via web search" — **not** "search for a memorized list of known error signatures." Pattern-matching known errors misses novel ones; reading every line in context catches them.
- **Verdict calibration (bake into every reviewer prompt):** flag **word-level defects only** — grammar breaks, wrong words, split tokens, duplicates, misspellings. Speaker verbatim (false-starts, stammer repeats, resumptive pronouns), style inconsistencies (hyphenation, capitalization conventions), and previously-ruled keepers are NOT defects. Without this clause fresh reviewers trickle one-word findings across rounds (a 431-cue transcript took 4 rounds to converge 6→2→2→0; the calibration only entered the prompt at round 4).
- **What to flag:**
  - **Split words across cues** — a word broken at a cue boundary that should be one token.
  - **Adjacent duplicate lines** (Gate A) — the same cue repeated back-to-back.
  - **ASR errors in proper nouns** — names, places, brands, libraries, commands the transcription got wrong. For every proper noun you cannot confirm from context, web-search it and confirm before passing.
  - **Missing translation lines** (Gates B and C only) — cues with English but no Chinese (Gate B) or no Chinese audio / subtitle (Gate C).
  - **Layer routing** (Gates B and C). Never infer the rendered layer from SRT line order. Single-language union cues are routed to the rendered layer by CONTENT, not by their position in the SRT block. An ASCII-only cue renders in the EN band with an empty ZH-layer Dialogue above it; that is a correct empty-gap render, not a misroute. Three such false positives shipped to frame adjudication in the 2026-11 run. A reviewer suspecting a misroute must check the ASS `Dialogue` layer name (ZH vs EN) or measure band ink on a frame: decode the same timestamp; ZH-band ink 0 + EN-band text present = correct gap.
  - **True duplicate cues** (Gates B and C) — the bilingual SRT is built by timestamp-union: when one language's cue span is longer than the other's and crosses the other's breakpoint, the longer span's text repeats across the cues it spans so each language stays fully readable. That **structural repetition is by design, not a defect** — read the `[biliteral] timestamp-union (...)` log line to confirm the run took the union path before flagging anything. The actual defect to flag is a cue whose text is **verbatim identical** to the previous cue in *both* languages (same ZH **and** same EN), which slips past the union's built-in dedup. Fix those at the source — the bilingual SRT and both ASS files, then re-burn (Gate B); the dub's on-disk subtitle files under `dubbed/_full/` (`dubbing.bilingual.srt` — the burn input — and the merged SRTs, which reach only `cloud-srt/`), then re-run `cook dub assemble --keep-subs` (Gate C — a plain assemble regenerates the subtitles and wipes those hand edits). Ear-check samples for the user are cut **from the assembled dubbed video itself**, never from raw synthesis takes — the assembly chain sits between the two, and raw-take approvals have shipped videos rejected as robotic.
- **Fail loop.** On any defect found, the router fixes every listed defect, then **re-runs the same gate** (fresh subagent, full re-read) — not a spot-check of just the fixed lines. The stage is not done until a full review pass finds zero defects.

These are gates (completion criteria), not suggestions. The run does not advance past Gate A, and Step 2 / Step 3 do not declare done, until the corresponding gate has cleared.

**A silent-stretch complaint routes to the coverage audit first.** When the user reports a silent or empty stretch in a subtitled or dubbed release, the first move is `cook dub audit-coverage <output-root> <name>` — no `--python` flag, it runs in cook's own interpreter — diffing what the source audio says against what the transcript covers, not pacing, filling, or background-bed work. Music-masked speech that the transcript never captured dubs to silence no pacing fix can fill (a title-montage gap shipped three rejection rounds before the audit ran); video-dubbing's Step 3 and video-subtitle's Step 2b both carry the audit-and-splice procedure. When the audit finds a gap in an already-burned release, the second move is the repair cascade: splice the missing speech into the transcript, translate the new cues, re-synthesize just those takes, rebuild the affected release, and re-clear Gate B or Gate C before re-shipping.

## Execution discipline

These bind every stage, no exceptions.

- **Judge success by evidence, never by exit code.** `cook ... | tail` makes the pipeline's exit code `tail`'s (always 0) — failures have shipped looking like successes. The completion signal is the JSON `ok` field in cook's output, the stage's `done_marker` in its log, or the artifact itself (`ffprobe` the file). cook also prints a final status line on failure; that line, not the exit code, is the verdict.
- **Sample before batch.** Any operation applied to N files (atempo factors, renames, regex edits) runs on 2-3 samples first, with the result printed and direction/numerics verified before the batch runs.
- **Homegrown tools ship with assertions.** Scripts written during a run (timeline adjusters, merge planners) must assert their invariants on real data (tiling, monotonicity, no-overlap) and refuse on violation — otherwise they fail silently downstream.
- **Destructive batches get a manifest first.** Deleting or overwriting more than a couple of files requires a list ("these N files, because X") shown to the user for a nod.
- **`cooked/` holds the hand-off only.** The burned video, `upload.md` and `cover.jpg` are stored there, plus `cooked/<name>.dubbed.mp4` once Step 3 has run. Scratch frames, probes and logs from your checks stay in a folder outside `cooked/`. After a re-burn, once the new video clears its gate, move the old video to `<output-root>/_obsolete/`. That is one file, so it needs no manifest nod; name it once in the report to the user. `cook verify-shipment` reports any other video in `cooked/` as an issue.
- **Heavy stages never run back-to-back.** Model loads (whisperX, faster-whisper, IndexTTS2), multi-GB reads (assembly re-reads every take), and video encodes each saturate disk IO and memory on their own; chained with no gap they froze the whole session once. Space them (a sleep between stage launches, staggered worker starts) the way `cook dub synth --stagger` staggers model loads. This binds subagent parallelism too: one model-loading or batch-audio agent at a time; unit-test-only agents may run concurrently.
- **Restate ambiguous instructions.** When the user's direction could mean two things ("adjust the short sentences" — the audio? the video?), say the interpretation back in one sentence before acting.
- **Long tasks get a watcher and a scheduled reporter.** Whenever a stage runs longer than ~30 min (transcribe, dub synth, assemble), attach monitoring (the stage's log + product counts) AND create a scheduled in-session report every 30 minutes (progress, measured ETA from the log, anomalies) that tears down on completion. Both run as background timers: the reporter fires on its 30-minute cadence, the watcher wakes the session when the stage finishes, and the agent returns control right after launching them (blocking result-polling for hours tied up a session once and the user had to demand the polls stop). If the session restarts, re-attach both: find the stage's log under the per-video dir, count the products (e.g. `sent_*.wav` vs cue count) to locate the resume point, and re-create the 30-minute reporter — the cook process itself survives the restart (Windows doesn't kill orphaned children); the watcher and reporter do not.
- **Quote dub time by cue count** (formula lives in the Time budget row below), never by video length.

## Time budget

The pipeline is long. Set expectations with the user, and use the wait productively.

| Stage | Wall-clock | Notes |
|---|---|---|
| Download | ~5 min | Depends on source quality and network |
| Transcribe | ~50–90 min | CPU + `large-v3` at 0.5–0.7× realtime. GPU + float16 is ~5–10× faster. **The slow step.** |
| Translate | ~10–20 min | Agent work — depends on transcript length |
| Subtitle processing | ~30 sec | cook subtitles runs the full shorten/merge/ass pipeline |
| Burn | ~10–20 min | ffmpeg re-encode, 1080p, ~6× realtime on CPU |
| upload.md + README | ~10 min | Agent authoring |
| Dub (Step 3) | **cues × ~3.5 min + assemble 0.5-1h** | Per-CUE cost, not per video-minute: 240 cues ≈ 14h synth; 141 cues ≈ 8h. Assemble (fit + encode) adds under an hour. **Synth runs overnight.** GPU doesn't help (IndexTTS2 is CPU-bound by the single-thread constraint). |

**Long-task execution:** cook runs long tasks (transcribe, burn, dub synth/assemble) in the **foreground by default** — the command blocks until done and returns the exit code. When an outer task manager supervises the process (e.g. zcode's background tasks, or an agent shell), let it own the lifecycle: it tracks the process, notifies on completion, and can stop it. Run these long tasks through that manager rather than passing `--detach`. Reserve `--detach` for when you run cook directly from a terminal and want to reclaim it.

While long tasks run, the agent can:
- During transcription: pre-read the partial transcript, draft upload.md titles/description
- During burning: write the README (you know the file layout by then)

Don't sit idle waiting — fill the wait with authoring work.

## Defaults (don't over-ask)

The pipeline has sensible defaults. Only interrupt the user when you have reason to believe they want to deviate:

| Decision | Default | When to ask |
|---|---|---|
| Platforms | all (B站 + 小红书 + YouTube + archive) | User said "just for X" |
| Subtitle language | bilingual (中英) | User asked for single-language |
| Subtitle placement | bottom-bar (`--bar-px` on `cook subtitles` / `cook burn`; default and knobs in `--help`) — ASS coordinate units, equal screen pixels only on a 1080p frame (see video-subtitle Step 4) | Lower frame is genuinely empty (centered talking head, wide-margin slides) → switch to overlay. Source has tall lower-third content the default bar would clip → raise `--bar-px` |
| Transcription model | large-v3 | Video >60 min → mention medium is 2–3× faster, slightly less accurate |
| Output paths | derived from source metadata | Always confirm before download (sets the stem for everything) |
| Quality | best available | User said "1080p is fine" / "skip 4K" → pass `--quality 1080` |
| Chinese dub | on (always ask) | See Step 0 — surface the per-cue cost formula (Time budget), let the user decline. |

The path confirmation is the only one that's not optional — it sets the `<name>` stem that every downstream file inherits. Everything else has a working default; let the user override only if they speak up.
