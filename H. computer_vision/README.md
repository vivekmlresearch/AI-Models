
# Computer Vision Projects


# Projects 1:

#AI Video Intelligence Studio

[https://vivekmlresearch.github.io/AI-video-scope/]

(More details here: https://github.com/vivekmlresearch/AI-video-scope)

**A local-first, evidence-driven creative workstation for video generation, editing, analytics, multi-model evaluation and auditable AI workflows.**

Release 0.5.0 · 27 December 2026 · MIT

VidScope V4 redesigns the V1–V3 workstation around a media canvas, storyboards, timeline editing, a searchable asset library, agent skills and traceability. It uses an original Material 3 Expressive-inspired design system, three palettes (Light, Dark and Sky Blue), responsive layouts and no CDN dependencies. All of V3's single-generation, multi-model benchmarking and analysis methods remain available.

> The bundled CPU generator is procedural, not a neural text-to-video foundation model. Optional local neural models require compatible installed weights/hardware. Google models require explicit consent, Internet connectivity, entitlements and credentials. This is a single-user GitHub research workstation, not a deployed enterprise SaaS; managed identity, gateways, safety services and collaboration are deployment work, not simulated capabilities.

## What's new in 5.0

- **GitHub Pages-ready static edition** in `docs/index.html`, with no server, installation, credentials or external CDN calls. It actually decodes videos in the browser and calculates visual/scene/audio evidence. It is not a mock-up of the Python engine.
- **History / Archive** in both editions. Local runs store the original video and reports automatically under the selected workspace (`runs/` by default); reopen original video, evaluation and measured evidence after restarting. The Pages edition stores reports and original video blobs in IndexedDB on the same origin; export a portable ZIP or, where supported, write a run folder to disk.
- **Three original 15+ second MP4 calibration fixtures** with annotated scene boundaries. Use Video Analytics → Sample video lab to preview and analyse. Every run calculates evidence anew; no canned analysis.
- Same full local generation studio, Google adapters, multi-model benchmarking, storyboard, timeline, agents, evaluation and trace tools. Light default, Dark and Sky Blue retained.

## Publish on GitHub Pages (no Python required)

1. Extract the ZIP and upload the **contents** of the project folder into your GitHub repository (including `docs/.nojekyll`, `.github/` and both sample directories).
2. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and **/docs**, then Save. If your default branch is different, select that branch. GitHub publishes the static site; it does not run FastAPI. See [official setup documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
3. Once GitHub reports successful deployment, open `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`. The browser edition uses relative URLs, so project subpaths work. A public repo publishes the sample clips and source code; never commit sensitive user runs or keys.
4. Click **Analyse sample**. Wait for real frame measurements and the scene-cut evaluation; open **History / Archive** and reopen the saved clip. Export the ZIP to keep results independent of browser storage.

Local static preview: run `python -m http.server 8000 --directory docs` in the repo and open `http://localhost:8000/`. For the full edition use the Windows/Unix launchers below. No live cloud API is called by the static site.

| Feature | Local edition | GitHub Pages |
| --- | --- | --- |
| Analysis | FFmpeg, optional local/cloud neural models | Canvas, frame histograms, motion, Web Audio (codec permitting) |
| Generation/AI agents/advanced evaluations | Available (neural options require credentials/weights) | Use local edition; not exposed on static site |
| Persistent history | Project workspace on disk | IndexedDB per browser origin; directory or ZIP export |
| Sample evaluation | Run reference scene metrics | Run one-to-one reference scene metrics |
| User media | Local disk | Browser only; no upload endpoint |

### Original calibration clips

| Clip | Duration | Designed evidence | Annotated cuts |
| --- | ---: | --- | --- |
| Conveyor inspection | 18 s | Moving workpieces, defect close-up, stopped line | 6, 12 s |
| Image quality calibration | 20 s | Sharp grid, blur, low-light, high contrast motion | 5, 10, 15 s |
| Signal and operations briefing | 18 s | Silent baseline, steady diagnostic tone, intermittent pulses | 6, 12 s |

These are synthetic original research fixtures, not footage of real industrial operations. The diagnostic tones are non-musical. Rebuild with `python scripts/build_samples.py` (requires base dependencies/FFmpeg), the script mirrors the generated samples into `docs/pages/samples/` automatically. The published catalog includes checksums and exact reference annotations. See [deployment & archive guide](docs/PAGES_DEPLOYMENT.md).

## Previous release: 4.1

- **Fix for Windows error 10048:** launchers select and reserve a free loopback port, starting at 8765, then open that exact app URL only after it starts. An existing process is never stopped. A workspace lock introduced in V4.1 prevents two V4.1 servers from writing the same runs folder.
- **Video Generator is the default workspace:** direct prompt-to-video creation, native MP4 sample preview, example prompt cards, multi-model selection, optional advanced controls, evaluation, export, analysis, timeline and trace handoff. Storyboard retains a distinct sidebar entry.
- **Light is the default**, with Dark and Sky Blue selectable in the header or Settings. A new versioned preference key resets older dark-default installs to Light once, then remembers your chosen theme.
- The header, server startup line and /api/version identify the source release. Cache-busted assets prevent stale V4 web files when reusing a port.

## Workspaces

| Surface | Working capability |
| --- | --- |
| Video Generator / Storyboard | Direct prompt-to-video and multi-model generation; persistent storyboard, shot briefs, continuity notes, priorities, generation estimates, per-shot engine/profile, approval, selective regeneration, available image/video references, preview and timeline handoff. Single-clip multi-model comparison preserved. |
| Timeline editor | Trim, split, reorder, scrub and assemble video clips; user-supplied audio with offset/gain; editable timed captions/descriptions; agent highlight suggestions; actual H.264 MP4 and WebVTT export. |
| Analytics | Bounded frame/audio analysis, scene detection, quality diagnostics, optional local objects, OCR, speech, captions, semantic search and optical flow; optional Gemini video review, labeled evaluation. |
| Asset library | Import video/image/audio, reuse analysis inputs and generated/editorial outputs, paginated cards, thumbnails, metadata, search including indexed temporal evidence. |
| Agent control tower | Local Director, Analyst, Editor, Accessibility, Brand Safety and Auditor roles; seven structured, versioned skills; review workflow, evidence gaps, handoffs, health/status/history and human review. |
| Evaluation lab | Actual technical checks, optional rubric judges, model comparisons, repeatable benchmark trials, performance and human reviews, current saved-job monitoring, link to evidence traces. |
| Trace explorer | Job state, signed local event chain, stage traces, evidence reports and downloadable bounded audit packages; clear local/managed identity and safety distinction. |
| History / Archive | Persistent run folders: reopen original analysis inputs, reports and evaluations; generation, benchmarks, edits and agents indexed. |
| Architecture | Model roles, data flow, integration readiness and local/cloud boundaries. |
| Settings | Masked API key, cloud opt-in, Vertex project/location, local model paths, role preferences, density, themes and defaults. |

## Start in Windows

1. Install **Python 3.11–3.13** from [python.org](https://www.python.org/) and current [FFmpeg/FFprobe](https://ffmpeg.org/download.html), ensuring both are on PATH. For example, in Windows Terminal:

   ```cmd
   winget install --id Gyan.FFmpeg --exact
   ```

   Verify the publisher and package first. Close/reopen the terminal. Run `ffmpeg -version` and `ffprobe -version`. A Python ffmpeg wrapper alone does not install these required executables.
2. Extract the ZIP into a fresh folder. Double-click **`START_VIDSCOPE.bat`** at the ZIP root (or `scripts/start_windows.bat`). Or:

   ```cmd
   python -m venv .venv
   .venv\Scripts\python.exe -m pip install -e .
   .venv\Scripts\python.exe -m vidscope serve --open-browser
   ```

3. The launcher opens the **actual URL** from its READY message. If 8765 is occupied (e.g. by V1), the app picks 8766 or another free port; do not reopen an old 8765 tab. The first screen must show **Video Generator** and **5.0** in the header. Choose **Use sample prompt**, select Local Motion, and click **Generate video & evaluate**. Play the resulting clip, export it, evaluate it or send it to Timeline. To assemble multiple shots, open **Storyboard** from the sidebar. Try importing your own video in Assets and running an evidence review in Agents.
   
   To select a specific port manually, use `.venv\Scripts\python.exe -m vidscope serve --port 8766 --open-browser`. If that port is in use, omit --port for automatic selection, or use --port 0. No existing process is terminated.
4. Keep earlier V1–V4.0 files as backup. To reuse an existing runs folder, close all other VidScope servers first, back up the workspace and use `vidscope serve --workspace PATH`. Do not publish your runs, model weights or keys.

**Do not launch two server versions against the same runs folder.** The lock only protects V4.1-aware launchers; old versions did not implement it. Extract into a new folder.

macOS/Linux: `bash scripts/start_unix.sh`. Installation needs Internet unless dependencies are pre-cached; the base runtime thereafter requires no cloud credentials or frontend build tooling.

## Neural generation and Google connection

Open Settings → Connections. Use a restricted Gemini Developer API key for supported Developer API features. To use Vertex Veo, install the optional Google adapter and configure Application Default Credentials (ADC) outside the app, project, supported location, enabled service and billing. Optional GCS output URI may be needed. Connection testing checks credential/metadata access, not entitlement or pricing.

```bash
python -m pip install -e ".[google]"
python -m pip install -e ".[adk,mcp]"
# optional local packages; install in a compatible neural environment
python -m pip install -e ".[wan]"
python -m pip install -e ".[vision,speech,semantic,detect]"
```

Engines: Local Motion; local Wan; Gemini Omni video; Veo 3.1 standard, fast and lite. The model catalog is role-specific, not every Google model as a video generator. Planner, image keyframe, judging, visual perception, speech and semantic models are separately selectable in relevant views. See [V3 model and provider details](docs/STUDIO_V3.md) and the in-app Architecture and model capability matrix. Provider model IDs, preview entitlements, locations, duration/resolution choices, response contracts and price can change; verify current access. API keys are session memory only, not shipped or persisted. For local model setup see [V1](docs/ANALYSER_V1.md) and [V2](docs/STUDIO_V2.md).

Generation media is silent in this workstation: provider audio is stripped, short video references are normalized to silent proxies when used, and native audio generation is not exposed. Upload authorized audio and add it to the timeline; video source audio is not copied automatically. Current Omni adapter supports one image or a short video reference, not uploaded audio conditioning. Long projects are assembled from bounded independent shots; visual character consistency is prompted/referenced, not guaranteed. No live frame streaming or arbitrary style-transfer/inpainting API.

## Architecture

```text
Web workspace (accessible HTML/CSS/JS; M3-inspired tokens)
  ├── Generation / storyboard / editor / library
  ├── Analysis / benchmark / quality
  ├── Agent skills / trace / architecture / settings
  └── FastAPI loopback API
       ├── local task gate + revisioned JSON documents
       ├── FFmpeg/FFprobe + NumPy/SciPy + optional JAX / local AI
       ├── optional Google Developer API / Vertex Veo + ADC
       ├── local skill workflows + optional ADK/MCP bridges
       └── run reports, media, evals, HMAC-linked audit journal
```

## Documentation

- [Product vision, personas, sitemap and detailed view specifications](docs/PRODUCT_DESIGN.md)
- [DESIGN.md — design tokens and rationale](DESIGN.md)
- [Cloud and agent integration boundary](docs/CLOUD_DEPLOYMENT.md)
- [Validation and limitations](docs/VALIDATION.md)
- [Security and privacy](docs/SECURITY.md)
- [Benchmarking protocol](docs/BENCHMARKING.md), [analysis evaluation](docs/EVALUATION.md), [generation evaluation](docs/STUDIO_EVALUATION.md)
- [Technology stack](docs/TECH_STACK.md), [original architecture](docs/ARCHITECTURE.md)
- [Versioned agent skills](src/vidscope/skills/skills.md), [V3 release](docs/STUDIO_V3.md)

## Developer workflow

```bash
python -m pip install -e ".[dev]"
python -m unittest discover -s tests -v
python -m vidscope --help
node --check src/vidscope/web/v4.js
```

GitHub Actions includes Python 3.11–3.13 offline regression, JavaScript tests on real decoded fixture frames and a live browser smoke test. Examples contain synthetic/illustrative requests and prior measured fixtures, not public benchmark claims. Do not publish runs or credentials. Use separate demo and sensitive workspaces. See LICENSE for source licensing; external model and media rights are separate.
