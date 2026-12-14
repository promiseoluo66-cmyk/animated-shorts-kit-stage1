# Amazing Facts Shorts — Project Status & Roadmap

**Project:** Animated Shorts Kit integration  
**Test repository:** `promiseoluo66-cmyk/animated-shorts-kit-stage1`  
**Main production repository:** `promiseoluo66-cmyk/amazing-facts-shorts`  
**Last updated:** 2026-12-14  
**Current milestone:** Stage 1 — isolated rendering proof  
**Budget:** $0

---

## 1. Project goal

Build a reliable automated production system for three educational/curiosity YouTube Shorts per day.

Target output:
- Vertical 1080 × 1920 video at 30 FPS.
- Professional animated cartoon characters with real movement, gestures and interactions.
- Engaging illustrated environments and camera movement.
- Research-backed, fact-checked scripts.
- Natural narration and timed subtitles.
- Automated media-quality checks.
- Telegram review and explicit approval before private YouTube upload.

The immediate goal is not to automate publishing. It is to prove that the supplied animation toolkit can render reliably in a free GitHub Actions environment.

## 2. Repository responsibilities

### Main production repository

[`amazing-facts-shorts`](https://github.com/promiseoluo66-cmyk/amazing-facts-shorts)

This remains the home of the existing production pipeline and previous engineering work. Do not replace it with this test repository.

Existing components to preserve and evaluate for reuse:
- Tavily topic research and topic selection.
- DeepSeek through the Wakoya Router API for script/scene generation.
- Script validation and fact-checking.
- Piper narration and timing-related work.
- Stickman Engine V2 and its existing rendering/quality checks.
- FFmpeg/FFprobe media tooling.
- Telegram approval and private-upload safeguards.
- Graphify workflow and artifacts.

### Isolated toolkit test repository

[`animated-shorts-kit-stage1`](https://github.com/promiseoluo66-cmyk/animated-shorts-kit-stage1)

This repository is for inspecting and testing the supplied toolkit without disturbing the production repository.

The repository is currently public. Files committed here are publicly accessible. Do not add credentials, API keys, private user data, or secrets.

## 3. What has been done

### Project planning and architecture
- Defined the target of three educational/curiosity Shorts daily.
- Established the target vertical output format: 1080 × 1920 at 30 FPS.
- Identified the supplied Animated Shorts Kit as the animation candidate to evaluate.
- Selected the Ricks Clips style as the initial style to investigate; Roblox remains a separate style and is not part of the first test.
- Decided that DeepSeek should direct scenes through validated structured JSON, with an adapter translating approved story data into the toolkit format.
- Decided to preserve Stickman Engine V2 as a fallback until the new toolkit is proven.
- Decided not to duplicate the existing research, scripting, narration, validation, approval or Graphify systems.

### Stage 0 — audit and planning
- Reviewed the main repository and the separate `docs/stickman-completion-roadmap` branch at a planning level.
- Recorded a reuse strategy for the existing production components.
- Identified the need to verify toolkit registries, package dependencies, render commands and Linux compatibility directly against the archive before relying on them.
- Stage 0 decisions are documented in the conversation and prior audit report. Do not treat unverified toolkit claims as runtime test results.

### Stage 1 — setup
- User explicitly approved Stage 1.
- Created this separate test repository.
- Uploaded the original archive to the repository root as `animated-shorts-kit.zip`.
- Confirmed through GitHub repository contents that the ZIP is present on `main`.
- GitHub reports the archive size as **1,590,106 bytes**.
- The repository contains the ZIP and manual-only Stage 1 workflows. The five-second workflow completed successfully on 2026-12-14 (evidence below). A separate 10-second pilot workflow has now been added but has not yet been dispatched.

Archive location: [`animated-shorts-kit.zip`](https://github.com/promiseoluo66-cmyk/animated-shorts-kit-stage1/blob/main/animated-shorts-kit.zip)

## 4. What is not yet done

The following are still outstanding. Do not mark them complete without evidence.

- Recompute and verify the SHA-256 checksum of the ZIP fetched from GitHub against the original archive.
- Extract the exact uploaded archive and inspect its actual files.
- Verify package manifest and lockfile, dependency versions, Node.js requirements, Remotion setup, browser requirements, FFmpeg requirements and fonts.
- Verify character, action, prop, environment, camera and lighting identifiers against the source registries.
- Resolve any documentation-versus-source discrepancies in character/action counts.
- Confirm the exact toolkit render command and required assets.
- Create an isolated, manually triggered GitHub Actions workflow.
- Run a five-second 540 × 960 preview on a free public-repository runner.
- Inspect the resulting MP4 and record its dimensions, frame rate, duration, codec, render time and logs.
- If the first preview passes, run the separately approved ten-second pilot.
- Compare the new toolkit with Stickman Engine V2 using actual render evidence.

No successful render of the supplied toolkit has yet been established in this project record.

## 5. Stage 1 test plan

### Stage 1A — source and runtime verification
1. Fetch the committed ZIP from this repository.
2. Verify its byte size and SHA-256.
3. Extract it without changing the archive.
4. Inspect the package files, source registries, assets and render instructions.
5. Document exact runtime and system requirements.

**Acceptance:** archive identity and required source/runtime details are verified and recorded.

### Stage 1B — isolated five-second preview
1. Add a manual-only workflow under `.github/workflows/`.
2. Use a standard GitHub-hosted runner for this public repository.
3. Install only the dependencies required by the verified toolkit instructions.
4. Render a five-second preview at 540 × 960.
5. Upload the preview and logs as workflow artifacts for inspection.

**Acceptance:** workflow succeeds; the MP4 exists; its duration, dimensions, frame rate and codec are checked; a character action and camera movement are visibly present; logs and render time are recorded.

### Stage 1C — ten-second pilot
Proceed only after Stage 1B passes and the user approves the next test. Keep it isolated from production.

## 6. Safety, budget and execution rules

- Keep the budget at **$0**. Do not enable billing, paid APIs, paid runners or subscriptions.
- Prefer free public-repository GitHub Actions runners for this isolated test, subject to current GitHub limits and usage policies.
- Workflows must be manually triggered for this experiment. Do not add a schedule or automatic production trigger.
- Do not call DeepSeek, Wakoya, Tavily or other live APIs for the five-second renderer test.
- Do not send Telegram messages or publish/upload videos to YouTube.
- Do not modify the main production repository or merge branches without explicit user approval.
- Do not delete or overwrite existing work.
- Never place secrets in this public repository or in workflow logs.
- Inspect actual files before choosing commands or changing code.
- Test every implementation and report the evidence. Never claim a test passed if it was not run.
- Keep Graphify intact; do not duplicate or rewrite its workflow.
- The user primarily works from an Android phone. Keep instructions phone-friendly and explanations simple.

## 7. Existing renderer and branch preservation

Stickman Engine V2 and the separate `docs/stickman-completion-roadmap` branch contain previous work that must be preserved. The roadmap branch has recorded sprite/render evidence, but that evidence is not proof that the supplied Animated Shorts Kit works.

Do not merge the roadmap branch wholesale. Review and selectively reuse compatible components only when required and approved.

## 8. Progress checklist

- [x] Define project goal and output targets.
- [x] Establish main-repository versus test-repository responsibilities.
- [x] Approve isolated Stage 1.
- [x] Create the Stage 1 test repository.
- [x] Upload `animated-shorts-kit.zip` to the test repository.
- [x] Verify the ZIP is listed in GitHub repository contents (1,590,106 bytes).
- [ ] Verify the uploaded archive SHA-256 against the original.
- [ ] Inspect the extracted toolkit source and runtime requirements.
- [ ] Verify all toolkit registries against source.
- [ ] Add manual-only Stage 1 workflow.
- [ ] Run five-second preview on a free public runner.
- [ ] Inspect MP4 and save test evidence.
- [ ] Obtain approval before the ten-second pilot.
- [ ] Compare renderer results and decide whether to integrate the toolkit.

## 9. Update procedure

After each milestone, update this file with:
- Date and milestone.
- Exact files and branches changed.
- Workflow run URL and commit SHA, where applicable.
- Commands and tests actually executed.
- Pass/fail results and evidence.
- Remaining blockers and next approved action.

**Current status:** Stage 1 is approved and the toolkit ZIP is present in this test repository. Source verification and the first toolkit render are still pending.
