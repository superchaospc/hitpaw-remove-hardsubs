---
name: hitpaw-remove-hardsubs
description: Remove burned-in or hardcoded subtitles from MP4/MOV cooking and short-form videos with HitPaw Edimakor on macOS. Use when asked to 自动去字幕、删除全部字幕、去除不同位置或移动字幕、批量检查字幕区域、从卡在 Downloading 的 HitPaw 任务取回结果，或验证无字幕视频成品。
---

# HitPaw Remove Hardsubs

## Subtitle quality and brief exceptions (user preference, 2026-11-02)

- Inspect representative frames before choosing a tool. Use **Text Remover** for plain hard subtitles, including outlined or shadowed text. For a solid or translucent bar or box, prefer **Watermark Remover** and tightly select the full backing together with the text, outline and shadow. An outline alone does not count as a backing.
- Preview difficult motion across the selection (hands, utensils, pan edges). Check for leftover text or bars, flicker, smearing and rectangular seams. For backed captions, only use Text Remover if a representative sample passes these checks. Do not automatically run both modes, switch to Object Remover or pay for a second pass.
- For a subtitle in an unusual position that appears for only a few frames or a very short interval, leave it intact when repair would damage the picture or enlarge the repair region. The user will crop or cut that portion later. Record its exact start/end times or frame numbers in the manifest/report as intentionally retained; do not invent a fixed duration threshold.
- Prioritize sustained main captions. Inspect the entire frame, but exclude the documented brief exceptions from the removal-region union. Do not expand a whole-video mask or submit another job solely to remove a brief outlier.
- Keep the full video, frames and audio. The user's statement that they will crop later does **not** authorize the agent to crop, trim, delete frames or cut the timeline. Deliver 1080×1920 as usual; only perform cuts when separately requested.
- Validate difficult short samples before processing the full video. Inspect the repaired region in motion for smearing, stretched textures, repeated patterns and damaged hands/food/utensils. No-text scans and outside-mask PSNR do not establish repair quality. List intentional residuals separately from failures and never describe a result containing them as completely text-free.

## Respect the requested scope

When the user asks only for bottom subtitles with Watermark Remover, process only the bottom text and its backing bar using that tool. Preserve other titles/text, full duration, audio and delivery geometry. Do not expand into Object Remover, photo repair, temporal reconstruction, extra samples or other cleanup unless the user requests it. Scope-specific user instructions override the general quality workflow below.

## Standing authorization for this user

The user's latest instruction on 2026-11-02 is: “如果积分消耗一次超过100，先报警给我，让我点通过，不到100的没关系”. This supersedes the earlier blanket automatic-submission authorization and the earlier quality-rework instruction not to worry about credits.

Before each credit-consuming submission, prepare the exact file, selected region, current displayed cost and sufficient balance. **If one submission costs more than 100 credits, show that concrete job and its cost to the user and wait for explicit approval before clicking Submit/Remove.** A progress update, silence, elapsed time or an earlier blanket authorization is not approval. For a submission below 100 credits, use the existing standing authorization after these checks. The user did not specify the exactly-100 boundary; if it arises, obtain approval rather than inventing authorization for that case. Do not split an otherwise single job into smaller charges to bypass approval. Record the displayed cost, threshold decision and any explicit approval in the manifest. Never purchase or top up credits. Submit each approved entry once; recover a stalled job rather than paying for a duplicate. Apply the same rule on MacBook and Mini, in Codex and Claude Code.

Remove hard subtitles with an inspect → choose scope → process → retrieve → verify workflow. Keep source files unchanged and place finished files in `~/Movies/去字幕成品/` unless the user specifies otherwise. Every finished file is vertical 1080×1920.

## Workflow

1. Run `scripts/inspect-video.sh INPUT WORK_DIR` to probe the video and create full-frame contact sheets.
2. Locate the subtitles by scanning the **entire frame height**, never by eye and never within a
   guessed band. Contact sheets are for judging damage risk, not for measuring position: shrunk to
   thumbnail size, a low-contrast cue is invisible. Run the detector in
   [references/subtitle-scan.md](references/subtitle-scan.md) over every row from 0 to the full
   height and list the row ranges and durations per frame. Classify brief unusual-position exceptions first; take the union only of captions selected for removal.
   The edge scan only sees **outlined** captions. Plain white captions without a dark stroke
   (small cooking-step labels like 芝麻盐) score almost no edges and come back empty. Also run
   the scan at 30 fps with the row threshold lowered to 15, and look at every frame it flags.
   Check the selected captions visually and use a modest margin covering text, shadow and backing; avoid unnecessary repair area.
3. Choose precise regions for the captions selected for removal. Cover their text, shadows and backing bars with a modest margin. Split by shot/position where practical; do not use a tall full-width box just to include brief outliers. Wider masks can damage real image content. Use full-frame repair only if required sustained captions genuinely demand it, with sample-based visual validation.
4. Copy or link an awkward Unicode filename to an ASCII working filename when the macOS file picker is unreliable. Never alter the source.
5. Drive HitPaw Edimakor in **background app mode** (`app_screenshot` / `app_click` / `app_drag`), so the user keeps their mouse and their frontmost app while you work. Full-screen control is permitted only for the file-open dialog, and only as keyboard actions — see [references/hitpaw-gui.md](references/hitpaw-gui.md). Prefer accessibility elements; use coordinates only after reading the current screenshot. Re-measure the preview rectangle whenever the window changes.
6. Apply the per-submission credit approval rule above. Read the AI-credit balance in the header **before** you commit to a plan, and confirm the job fits inside it. The Remove button shows the task price next to the balance; if the balance is short, say so and stop rather than discovering it at the click. Never buy credits.
7. Confirm the selected mode in the sidebar before submitting. Use **Text Remover** for plain captions and **Watermark Remover** for backed captions unless the user specifies otherwise. Set the precise selected region and verify displayed cost/balance, submit once, and handle any compatibility conversion on the execution host. Do not resubmit a slow task; recover it from logs. A deliberate quality rework needs applicable user authorization and a separate manifest entry.
8. Poll the newest HitPaw log for a new result URL with `scripts/fetch-result.sh --wait OUTPUT`. The script switches the known US OSS host to its acceleration endpoint automatically.
9. Inspect the downloaded result at one frame per second across its entire duration. If a brief special-position title or panel is intentionally retained, list its frame/time range for the user to crop later. Do not trim or remove frames without a separate user request; persistent residual captions still require review.
10. Restore the source resolution first. HitPaw caps the long edge at 1080, so a 720×1280 or 1080×1920 source comes back as 608×1080. For a band or tall-box region, paste HitPaw pixels back inside **one feathered rectangle per confirmed caption** and keep the source everywhere else. Run the scripts with a Python that has numpy; the newest system/Homebrew Python often lacks it.
    - **Captions list.** `scripts/build-captions.py SOURCE CAPTIONS --sheet WORK_DIR/sheets` drafts `CAPTIONS`, one line per caption: `start end y0 y1 name`, in source frame numbers (inclusive) and source rows. It runs the loose 30 fps scan, clusters bands that persist for at least 8 frames with row drift under 10, and refines each start and end from per-frame edge counts in that caption's rows. View every sheet. Each strip must show its caption only in the middle panel, with the frame before and the frame after clean. Lines marked `#?` are suspects (wrong height, weak on/off contrast, no hard cut); keep one only after looking at it. The edge scan cannot see unstroked white text or emoji stickers, so add those lines by hand. The draft is for isolated captions. For a fixed band where captions follow each other back to back, or wrap onto two lines, it flags everything: write those lines by hand, one per stretch, with rows covering every text line. Details: [references/subtitle-scan.md](references/subtitle-scan.md).
    - **Composite.** `scripts/composite-captions.py SOURCE HITPAW CAPTIONS RESTORED --box X0 X1 Y0 Y1` (`--box` = the HitPaw selection in source pixels) measures the frame offset. Each caption's rectangle is where HitPaw changed pixels near its rows during its frames, padded and feathered. The script blends the Y, U and V planes directly, tags the raw input with the source's colour description, copies the source audio and writes `RESTORED.rects.json`.
    - **Its stray report.** Read the "repainted outside every caption" runs, and look first at any marked `caption-like`. That mark means the run lasted 20+ frames at 30 fps on at most 120 of 1920 rows. Such a run is usually a caption, sticker or emoji missing from `CAPTIONS`: add the line and rerun. On 2026-09-29 the report listed 14 runs. One was real, a 🍔 sticker at frames 2061–2087. The rest were short or spread over hundreds of rows: droplets, sesame seeds, a strainer's mesh.
    - **Acceptance.** Run `scripts/check-outside-psnr.py SOURCE RESTORED`. It makes a control, `RESTORED.control.mp4`: the source re-encoded with the same x264 settings and nothing else changed. Then it compares Y, U and V PSNR against the source **outside the patch rectangles**. Outside them the composite must match the control within 0.5 dB on every plane. On 2026-09-29 both scored Y 49.14, U 53.22 and V 54.22 dB. The v1.2.0 composite scored Y 35.32 dB there, with mean Y shifted by −1.64. Several dB lower means the pipeline is changing pixels it should not touch, so fix it before you deliver.
    - Do not go back to a whole-frame difference mask (the v1.2.0 `composite-mask.py`). HitPaw lightly repaints motion inside the box, so on 2026-09-29 that mask covered all 2572 frames and pasted 608-px pixels everywhere. Do not pipe rgb24, and do not tag colour only on the output side either. Both range-convert every untouched pixel: 43 dB outside the patch, Y shifted about −1.7 across the whole frame.
    - Never mux with `-shortest`: the source audio is often a few ms shorter, and `-shortest` silently drops the last frames. For a full-frame region, upscale the whole HitPaw result to the source size with Lanczos, and tell the user those pixels are reconstructed. Preserve the source audio.
11. Conform every finished file to vertical **1080×1920**, whatever the source size: `scripts/conform-vertical.sh RESTORED FINAL`. It fit-scales the picture, centres it on black when the aspect is not 9:16, never crops or stretches, copies audio, keeps every frame, and stream-copies media that is already 1080×1920. Deliver only `FINAL`. It refuses to overwrite an existing `FINAL`, so on a rerun delete the old one first; otherwise you verify a stale file. Do not skip step 10 and conform the 608×1080 result directly: that throws away source detail the composite keeps.
12. Run `scripts/verify-clean.sh FINAL VERIFY_DIR`. It fails unless the file is exactly 1080×1920 with square pixels. View every generated sheet, run the subtitle scan on `FINAL` (both the strict 5 fps pass and the 30 fps threshold-15 pass), and view a source-vs-final crop of every stretch the loose pass flags. Water droplets and shrimp whiskers trip it too, so judge by eye. The step 10 outside-patch PSNR check must have passed. Confirm the complete decode before claiming completion.

## Safety and privacy

- Never store API keys, signed URLs, task UUIDs, account balances, user names, source videos, screenshots, logs, or absolute home paths in this skill.
- Resolve the home directory at runtime. Keep temporary URLs only in process output.
- Preserve original media. Write intermediates under a caller-provided work directory.
- Treat cloud submission as consuming paid credits. Verify the exact file, region, displayed cost and sufficient balance before clicking Remove. Apply the per-submission credit rule above, including explicit approval for a charge over 100 credits, then submit only once.
- If removal visibly damages food, hands, tools, or other important content, report it and keep the raw processed result for comparison.

## GUI details

Read [references/hitpaw-gui.md](references/hitpaw-gui.md) before controlling HitPaw or troubleshooting a stalled download.

## Example requests

- “自动去掉这个视频的全部字幕。”
- “字幕在多个地方出现，帮我全画面去字并验收。”
- “HitPaw 已处理完成但一直卡在 Downloading，帮我取回。”
- “把 Downloads 里的三条视频逐个检查并去字幕。”
