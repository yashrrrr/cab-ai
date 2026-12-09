# Research Dossier: VidGen (VideoGen) and CAB Agent (CAB Assist)

Prepared 2026-12-09 as source material for a report on both projects.

---

## 0. How to use this file

**Scope.** Two projects on the same workstation:

| Project | Path |
|---|---|
| A. VidGen (product name in UI: "skill-bites"; repos named VideoGen) | `C:\Users\312594\Desktop\VidGen_` with three git repos: `api`, `ui`, `agent`, plus a `skills` folder and loose files |
| B. CAB Agent (internal name: "CAB Assist"; UI title still "RFC Lifecycle PoC") | `C:\Users\312594\Desktop\USTC-ISXX-DG-AI-CAB-Agent` |

`C:\Users\312594\Desktop\VidGen_\VideoGen\` is a stale untracked copy of the three VidGen repos and was ignored.

**Method.** Three read-only explorers read the code, configs, docs and git history of both projects (one for the VidGen API and skills, one for the VidGen UI and agent plus the Project Fact Sheet, one for CAB Agent). Three of the claims most likely to be repeated in a report were then re-checked directly (section 6).

**Limits.**
- No tests were run and no application was started. Test counts are counts of test functions, not pass rates.
- LOC and file counts are approximate.
- Where a statement comes from a document (README, fact sheet, memory note) rather than code, it is marked **[doc]**.
- No secret values appear in this file. Environment variables are listed by name only. Section 7 records that credentials exist in certain places so they can be rotated; it does not reproduce them.

**Terms.**
- **CAB**: Change Advisory Board. **CR / RFC**: change request / request for change. **SCC**: Standard Change Catalogue.
- **Tier 0 / 1 / 2**: VidGen render tiers (static still, crossfaded stills, full animation).
- **Anchor phrase**: a verbatim phrase from the narration that an on-screen item is timed to.

---

## 1. Side-by-side comparison

| Dimension | VidGen | CAB Agent |
|---|---|---|
| Purpose | Prompt-to-explainer-video platform with a learning-course layer (lessons, AI trainer, quizzes, SCORM export) | AI-assisted intake and readiness review of change requests before a real CAB meeting; decision support only, never approves or rejects |
| Users | Corporate L&D trainers and individual learners; roles `user` and `superadmin` | Requestors, reviewers, admins (from Entra group claims) |
| Shape | Three deployables: Next.js web app, FastAPI orchestrator, render agent (Container Apps Job) | One FastAPI app serving a prebuilt React bundle from `static/` |
| Language and runtime | Python 3.11 (API, agent); Node 24 / Next.js 16 / React 19 (UI, plain JS) | Python 3.11; React 18 (Create React App) |
| Orchestration | LangGraph (script, storyboard and render graphs) with Azure SQL checkpoints | Hand-written sequential calls (6 to 7 LLM calls per AI review) |
| Hosting | Azure Container Apps (UI, API), Container Apps Job (agent), ACR | Azure App Service (Linux), app `ustiscab`, URL `cab.ustdev.com` |
| Data | Azure SQL (one JSON `documents` table plus users and checkpoints) and Blob | PostgreSQL on Azure; Blob with local fallback; `rfc_poc.db` SQLite is legacy and empty |
| Queue | Azure Service Bus (API to agent) | None |
| LLM access | LiteLLM gateway (`llmproxy.ustdev.com`): Claude Sonnet (main), Claude Haiku (guardrail), gpt-image-2 with FLUX fallback (images), text-embedding-3-small; Azure Speech for TTS | Same gateway family, Claude Sonnet via OpenAI-compatible API; reached by bare IP with SNI override |
| Auth | Entra ID bearer tokens (JWT, RS256 verified), server-side NextAuth in the UI, user table gate | Entra SAML 2.0 SSO, in-memory sessions, group-based roles |
| Tests | 598 test functions in the API (hermetic), 208 in the agent, 31 UI test files; CI runs none of them | None |
| CI/CD | Azure DevOps: lint, boundary greps, 200-line ceiling, OpenAPI artifact; deploy via `az acr build` and `az containerapp update` | Azure DevOps: vendors pip packages, zip deploy to App Service; no tests; frontend bundle committed |
| Code size | API about 44.7k Python LOC (442 files); agent about 20.1k Python LOC; UI about 16.1k JS LOC | Backend about 10.8k Python LOC (27 files); frontend about 10.9k LOC |
| History | API 269 commits, 2026-10-08 to 2026-12-09; UI 170; agent 148 | 165 commits, 2026-07-25 to 2026-09-07 |
| Contributors | Yashraj Soni, Sudhir Kumar, Divyansh Gupta | Yashraj Soni (two identities), Divyansh Gupta, Karthic Mohanan, plus two single-commit contributors |
| Maturity signal | Layered design with enforced boundaries, large test suite, cost metering | Proof-of-concept character: no tests, in-memory sessions, scoring marked "interim" |

---

## 2. How to read the two projects together

- Same team (three people appear in both sets of histories), same company infrastructure (Azure DevOps, Azure, Entra ID, Key Vault, internal LiteLLM gateway behind a corporate TLS-inspecting proxy), and a heavy use of AI assistance (31 of the latest 40 CAB commits carry a Claude co-author trailer; the VidGen repos have a `.claude` folder and decision logs).
- CAB Agent came first (July to September 2026); VidGen started in October 2026. VidGen's structure (interfaces and adapters, hooks that enforce boundaries, hermetic tests, per-call cost metering) reads as a response to the limits of the earlier proof of concept.

---

## 3. PROJECT A: VidGen (VideoGen / "skill-bites")

### 3.1 Product and architecture overview

**What it is.** An enterprise tool that turns a typed topic (optionally with uploaded PDF, PPTX, DOCX, MD or image sources) into a narrated 1920x1080 MP4 at 24 fps, with intro and outro bumpers and an optional `.srt` file. It also produces a SCORM 1.2 package for a single video or a whole course. The Python package is still named `s_bites`. The UI wordmark reads "VideoGen" with an older "skill-bites" name in places.

**Two product surfaces.**
1. **Projects** holding standalone videos.
2. **Learning courses**: Topic, Section, Unit, Lesson. Each lesson has generated written content, an AI Trainer chat, auto-generated quiz questions with scored attempts, and a video.

**Core idea: narration-locked timing.** Text-to-speech runs first, its measured duration is the only source of timing truth, and scene timing is derived from the TTS word marks. The LLM never writes HTML: it fills strict per-block schemas and Jinja templates own the markup.

**Three repos map to three compute boxes.**

```
Browser --(same-origin /api/*)--> Next.js proxy (adds Entra bearer token) --> API (FastAPI + LangGraph)
                                                                                   |
                           storyboard approved -> one Service Bus message          |
                                                                                   v
          Agent (Container Apps Job) claims 1 message, reads job.json + blobs, renders,
          writes clips, final.mp4, final.srt, usage_render.json, job status updates
Browser <-- polls GET /jobs/{id} (15 s) and SSE /jobs/{id}/events (API re-reads the job record)
```

- The browser never calls the backend directly and the UI never talks to the agent.
- The API owns everything up to storyboard approval. The agent owns everything after: render per segment, mux, concat, intro/outro, background music, subtitles, thumbnail promotion.
- The only meeting points between API and agent are one Service Bus queue and Blob/SQL storage. Each repo holds its own copy of shared models (`VideoJob`, `ComposedBlock`, `rendering/`), and a hand-written contract doc (`agent/docs/render-handoff.md`) describes the hand-off.
- **Deploy-order rule:** `extra="forbid"` is set on `VideoJob` and `ComposedBlock` in both repos, so any new field the API writes must reach the agent first.

**Brand.** Every video renders under a fixed UST motif: light background, UST teal palette (dark teal `#006E74`, light teal `#0097AC`), Aptos-style light typography as stated in guidelines, a footer ribbon and a small logo watermark. The licensed Fort font is not installed anywhere, so renders really use Arial locally and Liberation Sans in containers.

### 3.2 API (`VidGen_\api`, repo `videogen-api`)

**Stack.** Python 3.11+ (Docker and CI use 3.11; local venv is 3.12.8). FastAPI 0.143, uvicorn 0.54, sse-starlette, langgraph 1.2.15, pydantic 2.14, openai SDK 3.31 (pointed at the gateway), httpx, tenacity, truststore, azure-identity, azure-keyvault-secrets, azure-storage-blob, azure-cognitiveservices-speech 1.52, azure-servicebus, pyodbc, playwright 1.64, jinja2, pypdf, python-pptx, python-docx, pillow, pyjwt[crypto]. Lint: ruff (line length 100). System dependencies: Node 22+, ffmpeg, MS ODBC Driver 18.

**Layout (523 tracked files, about 44.7k Python LOC, 442 `.py` files).**

| Path | Role | Size |
|---|---|---|
| `api/` | FastAPI app, 31 routers, background-task runner, auth, stores | 74 files / 7.3k LOC |
| `core/` | Business logic, models, block schemas, guardrail, learning, usage cost | 147 / 13.6k |
| `core/graph/` and `nodes/` | LangGraph state, registration, retry policy, 35 pipeline nodes | about 3.8k |
| `interfaces/` | 11 abstract contracts plus error vocabulary | 13 / 0.95k |
| `adapters/` | `azure/` (33 modules) and `local/` (14) implementations | 52 / 5.7k |
| `rendering/` | HTML scene composition, timing, palettes, frame treatment; `templates/` has 50 Jinja/HTML files incl. 36 `_block_*.html` | 16 / 1.5k |
| `extraction/`, `scorm/`, `mux/` | Document extraction, SCORM 1.2 packaging, caption cues | small |
| `runtime_skills/` | 10 markdown prompt packs (1,200 lines) | |
| `scripts/` | Dev and ops tools, hooks, OpenAPI dump, fake server | 25 / 3.1k |
| `tests/` | 88 modules, 598 test functions | 10.8k |
| Root | `cli.py`, `config*.py` (13), Dockerfile, `azure-pipelines.yml`, `openapi.json` (252 KB, 91 operations, 76 schemas), `sql/schema.sql` | |

**Layering rule.** `core/` imports only `interfaces/`, never a vendor SDK. `langgraph` is allowed only under `core/graph/`. A pre-write hook (`scripts/hook_boundary.py`) and CI greps enforce this. `config.py` is the only module allowed to name concrete adapter classes. A project rule caps every `.py` file at 200 lines, enforced in CI (about 20 tracked files exceed it today).

**Interfaces and the adapter in use.**

| Interface | Adapter |
|---|---|
| LLMProvider | KeyVaultBearerLLMProvider |
| TTSProvider | AzureSpeechTTS |
| ImageProvider | GatewayImageProvider (optional) |
| Storage | SqlRoutedStorage wrapping BlobStorage (or DiskStorage if `LOCAL_STORAGE_DIR` set) |
| SkillRegistry | DiskSkillRegistry |
| JobQueue | ServiceBusJobQueue (enqueue only here) |
| RenderBackend | PlaywrightHyperFramesRenderBackend (used only for `capture`) |
| EventChannel | LocalEventChannel (in-process) |
| VectorStore | GatewayEmbeddingVectorStore |
| EmailSender | SmtpEmailSender (optional) |

The old `RUNTIME_ENV=local|azure` switch is gone; the Azure stack is always built and startup fails fast if a required setting is missing.

**Entry and request flow.** `api/main.py` loads `.env`, configures usage metering, builds the Entra token verifier (no unauthenticated mode) and calls `create_app(build_adapters(), ...)`. CORS comes from `WEB_ORIGINS`. `api/app.py::create_app` builds seven stores (`JobStore`, `UsageStore`, `AssetStore`, `LearningStore`, `ProjectStore`, `TrainerStore`, `AssessmentStore`), a `Notifier`, a `PipelineRunner`, mounts 31 routers and exposes `/healthz`.

There is no external worker for the first phases. `PipelineRunner` runs one `asyncio.Task` per job inside the API process. Tasks are not durable across a restart; a job left RUNNING is recovered with `POST /jobs/{id}/resume` once stale (`STALE_RUNNING_MINUTES`, default 30), continuing from the last LangGraph checkpoint.

**Pipeline (LangGraph).**

*Script graph* (`plan_segments`):
1. Gather source context: RAG over uploaded documents (limit 20,000 characters; longer documents are chunked at about 1,500 characters and the top 5 chunks chosen by embeddings) and analysed uploaded images.
2. Outline LLM call: about one segment per 28 s (`SECONDS_PER_SEGMENT = 28`, minimum 3 segments).
3. Order images and write narration per segment (image-grounded).
4. Optionally add a closing recap, then splice an opening greeting at index 0 and a sign-off at the end.
5. Lock consumed assets so concurrent jobs do not reuse them.

*Storyboard graph*:
1. `synthesize_segment` (fan-out per segment): Azure Speech TTS, measures duration and word marks, writes WAV, bills usage.
2. `assign_tiers`: `resolve_tiers(frame_budget, fps)` assigns Tier 0 (static, 1 frame), Tier 1 (reveal, 8 frames) or Tier 2 (animated). `FRAME_BUDGET` is 9500 and `FPS` 24 in the QA `.env`. By default only ASIDE importance is demoted below animated.
3. `plan_visuals`: one whole-video LLM call picks layout (SINGLE or GRID) and block types per segment. Variety rules are enforced in code with one bounded re-ask.
4. `generate_images`: turns planned `image_prompt` blocks into pictures through the illustration pipeline; never fails the job (downgrades to `TEXT_PANEL` on failure or cap).
5. `author_scene` (fan-out): one LLM call per block, constrained to that block's own strict schema (36 block types in `core/block_types.py`), then annotation authoring.
6. `collect_scenes` applies the whole-video annotation budget; `capture_storyboard` takes a Playwright screenshot per segment (never a full render).

*Full graph* (`build_graph`) is used by `cli.py` and older tests. Checkpoints are thread-keyed `{job_id}:script:{generation}` or `{job_id}:storyboard:{generation}` in `dbo.lg_checkpoints` and `dbo.lg_writes`. Retry policy: transient errors (`RateLimited`, `ProviderUnavailable`, `RenderFailed`) retried up to `MAX_RETRIES`; structured-output errors capped inside the node; a known LangGraph shared-counter caveat is documented in `core/graph/retry_policy.py`.

**Human review gate** (the single approval; script approval was merged into storyboard approval). Job statuses: QUEUED, RUNNING, AWAITING_STORYBOARD_APPROVAL, SUCCEEDED, FAILED, CANCELLED, plus legacy AWAITING_SCRIPT_APPROVAL. Reviewers can:
- give free-text feedback (re-narrate, re-measure, re-author, re-capture into a pending proposal);
- type narration directly;
- regenerate or upload an image per block (separate image proposal);
- run "Update script" to re-narrate segments whose image changed;
- reopen after render.

Approve validates that every referenced image exists, freezes `approved_storyboard_segments`, stores a spoken outro credit WAV ("created by VideoGen Agent", 5 languages), enqueues the render message and fires an email. A per-course `auto_approve_storyboards` flag does this automatically.

**Routes (91 operations, plus `GET /healthz`), grouped.** All require Entra auth; writes require the bearer header; browser-native reads (video, images, SSE, downloads) accept the `s_bites_session` cookie.
- *Auth and users:* `GET /auth/me`; `POST|DELETE /auth/session`; `GET /users/me/role`.
- *Admin:* `GET|POST /admin/user-groups`; `GET|POST /admin/users`; `PATCH /admin/users/{preferred_username}`; `GET /admin/usage`.
- *Projects:* list/create; get/patch/delete; `generate-all`; `retry-failed`; `export` (zip); `thumbnail`.
- *Jobs:* `POST|GET /jobs`; `GET|DELETE /jobs/{id}`; `resume`, `cancel`, `regenerate`, `usage`, `events` (SSE), `video`, `subtitles`, `thumbnail`, `scorm`.
- *Segment artifacts:* `/jobs/{id}/segments/{i}/` with `audio`, `audio/proposal`, `clip`, `scene`, `storyboard`, `storyboard/proposal`, `storyboard/image-proposal`, `images/{block}`.
- *Storyboard review:* `storyboard/approve|reopen|script-refresh`; per segment `feedback`, `proposal/accept|reject`, `narration` (PUT), per block `images/{block}/regenerate|upload`, `image-proposal/accept|reject`.
- *Assets (library):* create/list; get/patch/delete; `content`, `extracted`, `analysis`, `images`; `PUT /assets/order`.
- *Learning:* topics, sections, units, lessons CRUD; lesson `content`, `video`, `video/regenerate`, `video-watched`; topic `videos` and `videos/regenerate-failed`; per-lesson `trainer` and `questions` with `attempts`; topic `scorm` and `thumbnail`.
- *Voices:* `GET /voices`; `POST /voices/preview` (sample in en, es, fr, de, ja).

**Data and storage.**
- Key models: `VideoJob` (`extra="forbid"`; owner, project, topic/lesson, settings, segments, approved segments, video/subtitle/thumbnail keys, degraded segments, error, asset ids, flags), `Segment`, `Project`, `Asset`, `LearningTopic/Lesson`, `TrainerConversation`, `LessonAssessment`, `NotificationRecord`.
- `Storage` has no `list()`, so each store keeps an index file (`jobs/{owner}/index.json`, `jobs/{owner}/{job}/job.json`). Ownership is structural: the owner id is part of the key, so another user's object is a 404, never a 403.
- `SqlRoutedStorage` sends small JSON records to Azure SQL `dbo.documents`; audio, images, video and uploads stay in Blob. Tables in `sql/schema.sql`: `user_groups`, `users` (PK `preferred_username`, role `user` or `superadmin`, `is_active`, nullable `uid`), `documents`, `lg_checkpoints`, `lg_writes`. The schema script is destructive (drop and recreate).
- Single-writer discipline: after hand-off the agent is the only writer of `job.json`. Notifications and usage therefore live in separate records (`usage.json` from the API, `usage_render.json` from the agent).
- Events: the SSE endpoint replays history, subscribes before reading history (so none are lost, one may repeat), and re-reads the job record every 5 s. The in-memory event bus is single-replica only.

**AI providers and models** (all through the internal LiteLLM gateway, key fetched lazily from Azure Key Vault by service principal).

| Purpose | Model (from QA configuration) | Notes |
|---|---|---|
| Main LLM | `claude-sonnet-5-VideoGen` | Strict structured output via pydantic `response_format`; max output 16,000 tokens; concurrency 4; 4 attempts with jittered backoff capped at 30 s; optional Anthropic Messages API switch |
| Guardrail | `claude-haiku-4-5-VideoGen` | Separate provider, 500 tokens, 15 s timeout |
| Image | `gpt-image-2-videogen`, fallback `FLUX.2-pro-videogen` | 1536x1024, high quality; tries edits endpoint with the style sheet first, then plain generation |
| Embeddings | `text-embedding-3-small-VideoGen` | RAG ranking of oversized source documents |
| TTS | Azure Speech neural voices | Default `en-US-AvaMultilingualNeural`; SSML with word boundaries; 24 kHz 16-bit mono; managed identity; IP allow-listed resource |

Five languages with a curated voice catalog: English, Spanish, French, German, Japanese. Every billed call (LLM, image, embedding, TTS) is metered per job and stage; the gateway's own `x-litellm-response-cost` header is preferred over list-price estimates (`core/usage_prices.json` is the fallback; TTS is always list price). `GET /jobs/{id}/usage` returns totals with a `gateway_check`; `GET /admin/usage` returns dollars per user and group.

**Runtime skill packs** (`api/runtime_skills/`, markdown, restricted frontmatter, loaded from disk and baked into the Docker image). `load_step_prompt` always loads the step pack plus `house-style`.
1. `house-style.md` (81 lines): direct present-tense voice; punctuation rules because TTS pauses only on punctuation; numbers as spoken; never invent specifics.
2. `outline.md` (79): about 28 s per segment; segment 0 is a gentle on-ramp; explainer arc; visual-intent table; importance 1 to 5.
3. `scripting.md` (94): narration written for the ear, 12 to 18 words per sentence, segments independent, do not describe the slide.
4. `greeting.md` (47), `summary.md` (39), `signoff.md` (33): opening, recap and closing.
5. `visual-plan.md` (315): whole-video layout and block planning. Hard rules: no block type in more than a third of segments; `text_panel` leads at most one segment in four; at least 5 distinct types for 8 or more content segments; no consecutive repeats; segment 0 is the title card. The same rules are enforced in code.
6. `scene-authoring.md` (271): fills one block's payload; text density governed by measured duration; `anchor_phrase` copied verbatim from the narration.
7. `annotation-authoring.md` (84): 0 to 2 overlay marks per scene, most scenes none.
8. `scene-illustration.md` (157): brand illustration skill, `enforcement: enforce`. Image prompt: flat vector line art, about 4 px strokes, restrained palette (teal, dark teal, coral, warm beige, greys), 2 to 3 colours per image, one small solid black anchor square near the centre, white background, no text or logos. About 29 forbidden words (photo, 3D, CGI, gradient, cartoon, neon, logo and others). Image-check thresholds (min short side 480, aspect 1.0 to 2.0, white border 0.90, white share 0.50, flat-colour bins 40 as errors; contour, dark, colour and off-palette shares as warnings). A "Generated with AI" label is stamped by code at bottom right. Flow in `core/illustrator.py`: load skill, subject hooks, prompt hook, image generation with style sheet, image hooks, label stamp; one retry, then `TEXT_PANEL`.

**Content guardrail** (`core/guardrail.py` and related): screens uploads before analysis. Cheap regexes first (confidential markers, Luhn-validated card-like numbers, profanity), then one Haiku call over a bounded sample. 25 categories in two tiers (about 13 BLOCK such as hate, violence, self-harm, terrorism, illegal instructions, scams; about 10 WARN such as financial information, health records, confidential material, copyright, political or religious, misinformation; counts approximate). Verdicts cached by content hash. Fails closed on timeout or error. Personal data and prompt injection are deliberately not screened. When `ENABLE_GUARDRAILS` is off, uploads are unchecked with a logged warning.

**Authentication and authorisation.** Entra ID access tokens only; RS256 pinned; JWKS key selected by `kid`; `tid` must be a GUID and `iss` must match the issuer built from it; `aud` equals the client id; `exp`, `iat`, `iss`, `aud`, `sub` and `oid` required; required scope and optional app role; tenants limited to `AZURE_AD_ALLOWED_TENANTS`. Invalid tokens log the true reason but return a flat 401. Mutating routes accept only the bearer header; the SameSite=None cookie is accepted only on GET reads, which is the CSRF design. Login gate is the `dbo.users` row via `/users/me/role` (403 if not provisioned or inactive). Admin routes require `require_superadmin`.

**Errors and logging.** `interfaces/errors.py` is a vendor-agnostic vocabulary (`ProviderUnavailable`, `RateLimited`, `StructuredOutputError`, `ObjectNotFound`, `RenderFailed`, `CompositionInvalid` and others). Retries at three layers: adapters (tenacity), LangGraph policies, and the job runner (`MAX_RETRIES`, then FAILED with a 500-character error). Client disconnect cancels in-flight LLM work. Logging is plain INFO with per-node timings; the main observability is the usage and cost ledger. No APM or tracing integration.

**Deployment and CI/CD.**
- Docker: `python:3.11-slim-bookworm`, unixODBC with ODBC Driver 18 and connection pooling, Playwright Chromium, non-root user, port 8080, `uvicorn api.main:app` (never `--reload`: it breaks subprocesses on Windows). Node and ffmpeg are not in the API image because only `capture` runs there.
- `azure-pipelines.yml` (project `USTC-ISXX-DG-AI_VideoGen`): CI on `main` runs ruff check and format, boundary greps, the 200-line check and publishes `openapi.json`; DeployDev (`videogen-dev`) then DeployProd (`videogen-prod`, approval gate) run `az acr build` then `az containerapp update`. **CI does not run pytest.**
- Hosting: Azure Container Apps, ACR, Azure SQL, Blob, Service Bus, Azure Speech, Key Vault, LiteLLM gateway; resource group `USTDEV-VIDEOGEN-APP-RG`.
- Branch model: `origin/main` is almost empty (last commit 2026-10-08); the deploy pipeline triggers only on `main`, yet development happens on `sprint1` (211 commits ahead) and promotes through `dev` and `release` via numbered PRs. The checked-in pipeline therefore does not match how code is promoted; another pipeline definition likely exists in Azure DevOps.
- QA host `videogenqa.ustdev.com` is named in a memory note but appears in no repo file.

**Tests.** 88 modules, 598 test functions. `tests/conftest.py` makes the suite hermetic (credentials overwritten, any non-loopback socket raises). Covered: guardrail, usage and cost, job store/cancel/failure/events, storyboard flows, illustration hooks and label, visual plan and rendering rules, block schemas, assets and extraction, learning, projects, thumbnails, caption cues, key vault errors, disconnect guard. Gaps: no dedicated test for the Entra token verifier, none for `config.py` wiring, admin/user-role routes, SCORM, voices, notifications, SMTP, Azure SQL adapters or the checkpointer; no CI test step.

**History.** 269 commits across all branches, 2026-10-08 to 2026-12-09, Azure DevOps remote. Contributors (combined name variants): Yashraj Soni 128, Sudhir Kumar 85, Divyansh Gupta 56. Recent themes: illustration generation and brand-guideline images, proposal-accept and fail-state fixes, branding, funnel template, regenerate and auto-approve, cost accuracy ("cost video usage from LiteLLM's own price"), SSE terminal-event fix.

**Working-tree state** (branch `sprint1`, `fc125f5`): 9 modified files (illustration skill and illustrator, grid layout and timing, tests, skill markdown), untracked `core/illustration_label.py`, `tests/test_illustration_label.py` and `assets/fonts/`; 4 stashes.

### 3.3 UI (`VidGen_\ui`)

**Stack.** Next.js 16 (App Router, `output: 'standalone'` set but not used by the Dockerfile), React 19, plain JavaScript (no TypeScript), `next-auth` 5 beta with Microsoft Entra, TanStack React Query 5, `openapi-fetch` typed client over `openapi.json`, Zustand, Radix primitives, `motion`, dnd-kit, Tailwind CSS 4, ESLint 10, Prettier. About 246 JS/JSX files, 16.1k LOC non-test, 31 test files (2.9k LOC), 170 commits (2026-10-08 to 2026-12-09), branch `sprint1`, working tree clean.

**Layers.** `app/` (route stubs), `routes/` (12 pages), `features/` (achievements, admin, assets, auth, dashboard, errors, jobs, learning, player, progress, projects, segments, storyboard, submission, usage, voice-language), `components/` (about 28 shared), `adapters/` (13 mappers), `api/` (client, `endpoints.js` 596 lines, artifact URL builders, SSE source), `domain/` (pure view-model helpers). An ESLint rule forbids `features/`, `components/` and `routes/` from importing `src/api/*` directly: they must go through `adapters/` or `domain/`, so an API contract change should break exactly one adapter.

**Pages.**

| Route | What it does |
|---|---|
| `/login` | Animated artwork, Entra sign-in; inline rejection for unprovisioned or inactive accounts |
| `/projects` | Project cards, create project, AI-generated-content and 30-day retention notice |
| `/projects/new` | Pick kind (videos or courses, fixed) then defaults (name, language, voice, source files) |
| `/projects/[id]` | Rollup tiles, next-action banner, Items and Settings tabs, "Download all" zip, generate-all and retry-failed |
| `/projects/[id]/videos/new`, `/courses/new` | Video composer or course composer seeded with project defaults |
| `/jobs`, `/jobs/[jobId]` | Single-video list; the live studio page for one video (progress, review, result) |
| `/learning`, `/learning/[topicId]`, `.../lessons/[lessonId]` | Course list; course page (progress, auto-approve and music switches, generate-all, SCORM download, hierarchy tree); lesson with content, video, AI Trainer, quiz |
| `/library` | Document and image library (no sidebar link) |
| `/admin`, `/billing` | Superadmin only: users and groups; usage cost by user or group (labelled "estimate only") |
| `/healthz`, `/api/[...path]`, `/api/auth/[...nextauth]` | Probe; backend proxy; Auth.js |

**Proxy and auth.** `src/app/api/[...path]/route.js` forwards every method to `API_BASE_URL`, streaming bodies unparsed (JSON, multipart, audio, Range video, SSE), stripping hop-by-hop headers, forcing identity encoding so Range stays byte-exact, attaching the user's bearer token server-side, rewriting redirect `Location` under `/api`, and setting SSE headers that stop buffering stalls (Chrome `ERR_HTTP2_PROTOCOL_ERROR` otherwise). Auth is Entra as a confidential client with a JWT session and manual refresh-token rotation (60 s slack); access and refresh tokens never reach the browser. `useAuth()` yields `checking`, `signed-out`, `ready`, `unauthorized` (403 from `/users/me/role`) and `failed`.

**Key features.**
- *Video composer:* optional title, topic, project files (ticked) plus one upload for this video, voice and language dialog with audio previews, duration slider 30 to 600 s (default 300 s), background-music switch with a listen button.
- *Live progress:* SSE stream batched per animation frame, terminal event confirmed by a fresh fetch, seven phases (outline, voice, budget, visuals, scenes, render, finalize), progress derived from real segment data (never faked), clip-track timeline and waveform scope, witty captions that turn factual after 90 s, cancel with confirm. Polling: detail every 15 s, list every 10 s, quiet list every 60 s, stops only on 401, 403 or 404.
- *Storyboard review ("Review Script & Storyboard"):* per-segment real screenshot, tier badge, editable narration with "Rewrite narration", request-changes feedback, proposals shown side by side with accept or reject, image strip with regenerate (existing or typed prompt) and upload, "N scenes have new images" banner with "Update script", sticky bar with subtitles Yes/No and "Approve & Create Video". Error mapping (`storyboard-error.js`): 409 already past review, 422 missing preview or off-brand prompt or unsupported file type, 502 off-brand picture after retry, 503 no image provider.
- *Result:* custom video player (scrub with segment ticks, seek, volume, fullscreen, signed-URL expiry recovery), download menu (MP4, SRT, SCORM), "wrap report", usage cost panel with per-stage breakdown (list-price estimates; missing price shows a dash, never $0), segment inspector, reopen storyboard.
- *Document grounding:* PDF, PPT(X), DOC(X), MD and images; drag-reorder, include/exclude, section exclusion, extracted images nested under documents, polling while analysing; generation buttons held while images analyse.
- *Courses:* composer with level (Beginner, Intermediate, Advanced) and per-lesson duration; hierarchy tree with add, edit, delete at every level; per-lesson status dots; AI Trainer chat with markdown; one-question-at-a-time quiz (multiple choice, true/false, short answer), first answer scored, retake-all or retake-missed.
- *Other:* client-derived achievements, light and dark themes, skeleton loaders, toasts, reduced-motion support.

**State.** React Query (stale 5 min, gc 10 min, retry 1, no refetch on focus) with query-key factories; mutations update the cache directly; Zustand for sidebar, theme and toasts.

**Styling.** Tailwind 4 `@theme` tokens in `src/index.css` (1,063 lines): indigo accent, fuchsia "live" accent, tier colours (slate, indigo, violet), navy chrome, full dark theme. Fonts: Bricolage Grotesque (display), Geist (body), JetBrains Mono. `DESIGN.md` is stale (older warm-paper and orange palette).

**Config and deploy.** Server-side variables only (names): `API_BASE_URL`, `AUTH_URL`, `AUTH_SECRET`, `AZURE_AD_CLIENT_ID`, `AZURE_AD_CLIENT_SECRET`, `AZURE_AD_TENANT_ID`, `AZURE_AD_API_SCOPE`, `LOG_LEVEL`. Two-stage Dockerfile (`node:24-alpine`, exposes 3000, `npm start`). Security headers: nosniff, frame deny, strict-origin referrer. Pipeline mirrors the API's (CI on `main`, DeployDev then gated DeployProd); it sets `API_BASE_URL`, `AZURE_AD_*` and `AUTH_SECRET` but not `AUTH_URL`.

**Tests and drift.** Vitest and Testing Library files cover adapters, domain, poll policy, progress, composers, quiz, usage panel and the proxy route. The `test` script and the vitest, jsdom and testing-library dev dependencies were removed from `package.json` (commit `96ebaa4`) while `azure-pipelines.yml` and the README still call `npm test`, so the CI test step would fail. A memory note records a red baseline (19 failed files, 5 failed tests in early December). Other drift: `ui/openapi.json` (66 paths) lacks regenerate and video-watched routes the UI calls; README says the agent is "not built yet" and `PRODUCT.md` says no authentication and 3/7/10-minute lengths (all outdated); README mentions a missing `.env.example`, an `api:fetch` script that is not in `package.json`, and port 8080 while the container uses 3000.

### 3.4 Agent (`VidGen_\agent`)

**Purpose.** The render agent, run as an Azure Container Apps Job. It takes a job whose storyboard the reviewer approved and produces the final narrated MP4 plus SRT. It is not a browser-driving or "screenshot camera" engine: screenshots (Playwright) are only the mechanism for Tier 0 and Tier 1 stills; Tier 2 uses the HyperFrames CLI. TTS happened upstream. Package `videogen-agent` 0.1.0.

**Stack.** Python 3.11, langgraph with SQL checkpointing, pydantic, openai SDK (scene recovery only), httpx, truststore, tenacity, Azure identity/Key Vault/Blob/Service Bus, jinja2, `playwright==1.64.0`, Node package `hyperframes` pinned at 0.8.15, system ffmpeg, vendored `gsap.min.js`. 295 tracked files, about 20.1k Python LOC (about 4.2k tests, 36 test files, about 208 test functions), about 9.1k lines of HTML/Jinja templates. 148 commits (2026-11-11 to 2026-12-02 dated on `sprint1`). Contributors (approximate): Yashraj Soni 81, Sudhir Kumar 42, Divyansh Gupta 25. 5 stashes.

**Modules.** `core/` (models, scene schemas, 36 block types, tier resolver, frame budget, graph with `render_scene`, `finalize`, `scene_recovery`, `scene_fallback` and others), `rendering/` (compose, tier renderers, anchors and timing, brand colours, frame treatment), `mux/` (ffmpeg subprocess wrappers: audio mux, concat, music mix, subtitles, caption cues), `interfaces/` (13 contracts), `adapters/azure` and `adapters/local` (despite the name, the real in-process render backend), runner helpers (`render_runner.py`, `render_graph_run.py`, `render_gate.py`, `render_cancel.py`, `render_finish.py`, `job_failure.py`, `render_usage.py`), and `runtime_skills/` with three prompt packs. Same conventions as the API: 200-line ceiling, boundary greps, five invariants (measured duration, LLM never writes HTML, per-segment mux then concat, adapter parity, agent is the only writer of the job record after hand-off).

**Invocation** (`worker.py`): default `WORKER_MODE=once` claims one Service Bus message, renders that job and exits (exit 1 only on a final failure so Container Apps shows Failed); `--job-id ID --owner-id OWNER` renders one job without a queue; `--loop` drains the queue for development. SIGTERM requeues the claimed message.

**Render flow.**
1. Dequeue; load `job.json`; gate: drop duplicates and settled jobs, fail when attempts exceed `MAX_RETRIES`, refuse a missing approved storyboard, honour a cancel marker.
2. Save as running; race the render against a cancel-marker poll (every 3 s) and a wall-clock deadline (`RENDER_DEADLINE_S`, default 4,800 s; 80 minutes).
3. Download every segment's `narration.wav`, run the render graph (one `render_scene` task per approved segment fanned out with `Send`, then `finalize`). Checkpoint thread `{job_id}:render:v{storyboard_version}`.
4. On success save, complete the message, send email.

**`render_scene` per segment.** Skips segments that already have a clip. Adds a 600 ms lead-in (composition rendered 600 ms longer, word marks shifted, narration delayed) so the wipe and first block land before the voice. Composes and lints the HTML, then dispatches by tier. On `CompositionInvalid`, bounded recovery: re-author the scene once via an LLM call with geometry findings fed back, otherwise a deterministic fallback (title card for segment 0, else a text panel with up to three narration sentences, no LLM). Outcomes are recorded as degraded. Muxes narration over the silent clip and uploads `{job}/segments/{i}/clip.mp4`.

**Three tiers.**
- *Tier 0 STATIC:* one screenshot at the fully revealed end state (duration minus 0.5 s) held for the narration.
- *Tier 1 REVEAL:* several stills crossfaded; capture instants come from a `still_plan.json` sidecar; every caption-cue boundary is a mandatory sample with a hard cut; minimum spacing 0.2 s, at most 24 stills.
- *Tier 2 ANIMATED:* full `npx hyperframes render`; timeout `max(180 s, 12 x duration)`; a check pass covers motion, layout and WCAG contrast, reserving a caption zone.
- Stills are produced by seeking a paused GSAP timeline registered as `window.__timelines[id]`.
- Importance 1 to 5 maps to an ideal tier; frame costs are Tier 0 = 1, Tier 1 = 8, Tier 2 proportional to audio; the budget scales linearly with target duration, capped at 2x; over budget, lower-priority segments are demoted and recorded.

**Narration sync and grid timing** (`anchors.py`, `block_timing.py`, `renderable.py`, `timing_math.py`).
- TTS word marks are the clock. Each block and item carries an `anchor_phrase`; `resolve_anchor` does normalised token matching with fuzzy fallback (minimum 2 tokens) and returns `None` on no match, falling back to structural timing. Reveals start 0.25 s before the anchor word.
- Block entrance: structural start `0.15 + index x 0.25` s; the first block always enters on the structural beat; later blocks reveal at their anchors, bounded 1.5 s before segment end.
- Items: unmatched items are interpolated between matched neighbours; sortable blocks (`text_panel`, `icon_panel`, `icon_metric_list`) are reordered to narration order; structural blocks use non-decreasing clamping; the earliest item is pulled to at most 0.5 s after its block (`FIRST_ITEM_MAX_LAG_S`).
- **Grid fix (uncommitted in the agent working tree):** in GRID scenes each cell's content enters on the structural stagger; the first item or step of each cell appears exactly at the cell entrance (`first_item_lag_s = 0`), and later items stay synced to narration. Committed `HEAD` (`94a6d91`) still has `rendering/grid_timing.py` (fixed cascade, `GRID_ITEM_STAGGER_S = 0.25`, `GRID_CONTENT_SPAN_S = 1.5`), which made later grid items ignore narration. The working tree deletes that file and adds `first_item_lag_s` and `max_lag_s` parameters to the item and step resolvers, updating `renderable.py`, `block_timing.py` and `tests/test_grid_content_timing.py`. The API has its own `rendering/` copy, so both repos need the change and the agent must be redeployed as a container image **[memory note, verified against the working tree]**.

**Finalize** (`finalize.py`, `concat_segments.py`, `subtitles.py`). Restores missing clips; fetches optional `intro.mp4` and `outro.mp4` from the master container (best effort); optionally mixes the spoken outro credit over the outro; concatenates with hard joins (the only transition is each scene's own HTML wipe: circle iris, diamond iris or diagonal split, about 0.55 s); libx264 `veryfast` CRF 20; background music (when enabled) mixed under the video with sidechain-compressor ducking (about 8 dB). Writes `final.mp4` (set as `video_key` and `permanent_video_key`), `final.srt` only if subtitles are on (offset by the intro length; one cue per sentence), `degraded_segments`, `thumbnail_key`, and a video title via an LLM call for standalone untitled videos.

**Reliability.** Node retry policies are transient-only; a retryable failure is saved as `queued` (not `failed`) so Resume does not enqueue a duplicate; a final failure saves `failed` before dead-lettering, releases assets, emits a terminal event and emails the owner; Service Bus locks are renewed per message; cancel is a marker blob that the agent honours at claim time and while rendering (it kills ffmpeg and the node/chrome tree, keeps partial clips and checkpoint, no email). Usage: only scene-recovery LLM tokens are metered, written as raw units to `usage_render.json` before the succeeded status is saved; Azure compute cost is not counted.

**API contract** (`docs/render-handoff.md`, 193 lines). One Service Bus queue (API only producer, agent only consumer, at-least-once delivery, `DefaultAzureCredential`). The frozen `approved_storyboard_segments` carries narration, measured duration, word marks, tier, scene and storyboard key. Reads: segment narration WAVs, referenced images, `outro_credit.wav`, master-container `background_music.mp3`, `intro.mp4`, `outro.mp4`. Writes: clips, `final.mp4`, `final.srt`, `usage_render.json`, status updates. Events do not reach the API; the job record (every save stamps `updated_at`) is the only progress signal.

**Deployment.** Dockerfile (86 lines): Python 3.11 slim, ffmpeg, Node 24, real Google Chrome stable (HyperFrames' own browser download fails behind the TLS-inspecting proxy), ODBC Driver 18, `npm ci --omit=dev`, `CMD python worker.py`. Pipeline: CI (ruff, boundary greps, 200-line ceiling; **no pytest**), then `az acr build` and `az containerapp job update --image`. Parallelism: across jobs one execution per message (`maxExecutions` in a separate infra repo; documented 4 vCPU and 8 GiB); across segments a semaphore (`RENDER_MAX_CONCURRENCY`); splitting one job across containers is not built; `finalize` is serial.

**Configuration (names only).** Storage and queue: `AZURE_STORAGE_ACCOUNT_NAME`, `AZURE_STORAGE_VIDOES_CONTAINER` (sic), `AZURE_STORAGE_MASTER_CONTAINER`, `AZURE_SERVICE_BUS_QUEUE`, `AZURE_SERVICE_BUS_NAMESPACE`, `AZURE_SQL_CONNECTION_STRING`. Rendering: `FPS`, `FRAME_BUDGET`, `RENDER_MAX_CONCURRENCY`, `RENDER_WORKERS`, `RENDER_QUALITY`, `RENDER_DEADLINE_S`, `HYPERFRAMES_BROWSER_PATH`. Runtime: `MAX_RETRIES`, `APP_MODE`, `WORKER_MODE`, `WORKER_CLAIM_WAIT_S`. LLM: `MODEL`, `GATEWAY_URL`, `AZURE_VAULT_URL`, `SECRET_NAME`, `SECRET_VERSION`, `TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`, `PEM_FILE_PATH`, `MAX_OUTPUT_TOKENS`, `LLM_MAX_CONCURRENCY`, `ENABLE_ANTHROPIC_MESSAGES_API`, `ANTHROPIC_MODEL`. Email: `ENABLE_EMAIL_NOTIFICATIONS`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_FROM`, `SMTP_PASSWORD_SECRET_NAME`, `CC_EMAILS`. `QUEUE_ENV`, `EVENTS_ENV`, `STORAGE_ENV` are rejected at startup; `RENDER_ENV` is ignored. `CAMERA_PLANNING_ENABLED` is in the local `.env` but read by no code on this branch.

**Screenshot-camera feature (verified).** A memory note says it is "built, uncommitted". Verified state: it is committed on branch `feature/image_enhannements` (commit `06675dc`, 2026-12-02, 17 files, +1,191 lines: `rendering/image_camera.py`, `rendering/camera_math.py`, `core/image_camera_schema.py`, four camera test files) and **absent from `sprint1`**. It adds `ComposedBlock.camera`, a `#fit > #zoom > #pan` structure in the image-panel template, default static behaviour, only on Tier ANIMATED and SINGLE layout, with the whole picture shown and held first; rules: a move rests at least 1.2 s, the last lands at least 1.0 s before the cut, nothing zooms back out. Deploy the agent before the API because of `extra="forbid"`.

**Other limits.** Fort font absent (renders use Arial or Liberation Sans). Intro, outro and music are best effort (a missing blob is silently skipped). The thumbnail policy in a memory note ("covers always the generated one") is not what `pick_thumbnail_key` does (it prefers generated `gen_` images but can promote others). `config_database.py` still contains an `AsyncSqliteSaver` fallback; `adapters/local/job_queue.py` and `skill_registry.py` remain though unused; `decisionlog.md` references the removed `RUNTIME_ENV`.

### 3.5 Skills folder and top-level files (`VidGen_\skills`, `VidGen_\*`)

- **`skills/ust-brand-illustration/`** (also packaged as a `.skill` file): a Claude-style skill with `SKILL.md`, assets (`style_prompt.txt`, `style_sheet.png`, four reference examples, fonts README), `references/style-guide.md`, and scripts `build_prompt.py`, `generate.py` (OpenAI-compatible image API, default `gpt-image-1`, 1536x1024, steps down if a model refuses), `check_brand.py` (PASS, PASS with warnings, or FAIL with one regenerate), `add_label.py`. Workflow: subject with no style words, generate, check, stamp label, deliver. Rules: style text used unchanged, one picture per call, landscape only, no covers, logos or charts.
- **`skills/ust-brand-illustration-portable/`**: no-code pack for Gemini Gems and custom GPTs (`1-instructions.md`, `2-quick-prompt.txt`, `3-add-label.py`, reference images, README marked internal use only).
- Duplication risk: the brand style text exists in four places (`core/image_style.py`, `scene-illustration.md`, the skill's `style_prompt.txt`, the portable `1-instructions.md`); a test guards only the first two.
- **`check_voice.ps1`**: diagnoses Azure Speech 403s (gets the machine's exit IP, compares with the resource's IP allow-list, runs a real synthesis through the API venv).
- **`scr.ps1`**: fetches the gateway bearer secret from Key Vault; contains hard-coded service-principal credentials (see section 7).
- **`library_review.csv`**: 129 rows (`lib_id, use, filename, description, usage_guidance`), all `use=yes`; vision-style descriptions of illustration library images. Relates to the superseded image-library feature (branch `feature/illustration_lib`).
- **`VideoGen_Project_Fact_Sheet.docx`** (dated 16 Nov 2026; summarised in 3.6) and `VideoGen.zip` (232 MB).

### 3.6 Fact sheet summary **[doc]**

`VideoGen_Project_Fact_Sheet.docx` is the best high-level overview. It claims every statement was verified against code. Key points:
- *Pipeline:* outline and script (about 28 s of narration per segment, so about 15 segments for 7 minutes and about 21 for 10), voice (measured), frame budget (tiers), visual plan (one LLM call), images (optional), scene authoring, storyboard capture, human approval, then render in the agent.
- *Timing is measured, not guessed:* TTS before scene authoring; per-segment clips equal audio length before concatenation; failed scenes re-authored once, then recorded as degraded.
- *Tiers:* Tier 0 single screenshot; Tier 1 three to five crossfaded screenshots; Tier 2 full animation; budget scales with length, capped at 2x the 7-minute budget.
- *Scenes:* 36 block types; one block or a grid of 2 to 6; annotations; three wipe transitions; one motif per video; optional music, intro and outro (12 s reserved by the planner); spoken outro credit.
- *Grounding:* personal library of PDF, docx, pptx, md and images; courses read only files attached on purpose (an old document once hijacked a course's subject).
- *Courses, projects, SCORM:* a project is videos or courses, never both; SCORM 1.2 is real (`imsmanifest.xml`, launch page calling `LMSInitialize`, completion when the video ends); course export is a nested multi-item package.
- *Languages and cost:* five languages with voice samples; every billed call metered per job and stage, shown as list-price estimates; Azure compute excluded.
- *Reliability and security:* transient retries, resume from checkpoint, cancel including after hand-off, duplicate-message drop, email on success or failure; Entra sign-in, user table, roles `user` and `superadmin`, groups, reversible deactivation.
- *Facts to avoid:* no customer testimonials or usage numbers; do not say there is no authentication; do not say the agent is not built; length is a 30 s to 10 min slider (form default 5 min, backend default 7 min).
- The fact sheet predates the illustration skill, the "Generated with AI" label, the grid-timing fix, the 80-minute render deadline and the camera feature.

### 3.7 VidGen risks, tech debt and observations

1. **Not durable or multi-replica safe.** In-process pipeline tasks (restart orphans RUNNING jobs for 30 minutes until resumed), in-memory SSE bus, process-local `index_lock`.
2. **CI gaps in all three repos.** No test execution in any pipeline; UI CI would fail on a missing `test` script; deploy pipeline triggers on `main`, which is not where development lands.
3. **Contract drift risks.** Models and `rendering/` are copied between API and agent; `extra="forbid"` forces deploy order; the grid-timing fix needed edits in both; the contract doc lives in the agent repo only. Several docs referenced by READMEs are gitignored or absent (`CLAUDE.md`, `tasks.md`, `handoff.md`, `decisionlog.md` in the API, `docs/render-handoff.md` in the API, `.env.example` in all repos, `scripts/deploy_cloud.sh`).
4. **Config oddities.** The email password variable is literally named `SMTP_PAaSSWORD` in the API (docstring calls the spelling intentional) while the local `.env` defines an unread `SMTP_PASSWORD_SECRET_NAME`; email is currently off. `AZURE_STORAGE_VIDOES_CONTAINER` is misspelled in the agent. Dead settings: `CAMERA_PLANNING_ENABLED`. `truststore` is imported but absent from the API `requirements.txt`; `azure-keyvault-secrets` listed twice; venv 3.12 versus CI and Docker 3.11.
5. **Cost figures are list-price estimates** for many models (`usage_prices.json` notes several rates are not live-checked); TTS is always list price; Azure compute is excluded.
6. **Single-use assets.** An uploaded asset is deleted from the library once the video it grounded finishes rendering (project files are shared and not deleted).
7. **Duplicated brand style text** in four places.
8. **Uncommitted work** in API (illustration label) and agent (grid timing), and the camera feature stranded on a feature branch.
9. **No TODO/FIXME markers** in any tracked VidGen code; notes live in long docstrings and decision references (D-numbers) pointing to a decision log not in the API repo.

---

## 4. PROJECT B: CAB Agent ("CAB Assist")

Path: `C:\Users\312594\Desktop\USTC-ISXX-DG-AI-CAB-Agent`. Remote: Azure DevOps (first commits merged from a GitHub repo). Branches: `main` (checked out, clean), `cabmaster_qa` (0 ahead, 8 behind `main`), stale `origin/temp-clean-branch`.

### 4.1 Purpose, users, change types, workflow

**Purpose.** A UST Global internal tool in front of the Change Advisory Board. It handles:
- intake of change requests, with supporting documents;
- deterministic and LLM-assisted readiness checking against governance checklists;
- a multi-persona AI review that tells requestors whether a CR is ready for the real CAB meeting.

`AI_CAB_REVIEW_ARCHITECTURE.md` is explicit that the tool is decision support and never approves or rejects. The problem it addresses is CAB cycles wasted on incomplete submissions (missing architecture documents, DPIA, VAPT reports, finance approvals, acceptable-use policy and so on).

**Roles** (from `session.get_user_role`, using Entra group claims matched against `CAB_ADMIN_GROUPS` and `CAB_REVIEWER_GROUPS`):
- `requestor` (default): sees only their own CRs plus legacy rows with no owner.
- `reviewer`: sees all CRs and can open any wizard request.
- `admin`: sees all CRs and the global audit log (`/api/admin/audit-log`).
- If the group variables are unset (the proof-of-concept default) nobody is elevated.

**Change types.** `ChangeTypeEnum` has Normal, Impact, Expedited, Emergency, Standard and No Impact. The CAB Wizard has its own split: `CABType` is `IMPACT` (Normal, Expedited, Emergency) or `NON_IMPACT`. CR type for specialist routing is `infrastructure` or `application`; `mixed` appears only inside the readiness engine.

**End-to-end workflow.**
1. Entra SAML login; the SPA shows the dashboard (register of CRs).
2. "Submit CR" is a 3-step form: CAB request type and section or criteria type; justification, scope, affected systems; plans.
3. Documents are uploaded per category (24 file types). Each upload goes to `uploads/tmp` and Blob, then a best-effort template validation runs (no LLM). `POST /rfc/extract-documents` does one batched LLM auto-fill across all documents (currently disabled in the UI).
4. IMPACT requests answer 82 General questions then section or criteria questions; NON_IMPACT goes straight to criteria questions. A placeholder "(Draft)" row holds the wizard answers and is deleted after the real RFC is submitted.
5. `POST /rfc/submit` runs deterministic classification and may auto-approve a Standard change via the SCC, or escalate an ambiguous No Impact change to CAB.
6. On the detail page the user can trigger the AI CAB review (`/rfc/{id}/trigger-cab`) or the readiness check (`/api/cab/evaluate`).
7. Results show as tabs (Overall, Infrastructure or Application, Business, Security, Required Changes) with PDF export.
8. CRs are soft-deleted into "Recently Deleted" and can be restored or permanently deleted.

**Not implemented.** No approval, voting or sign-off workflow, no meeting scheduling, no emergency fast path. `approverConfirmed` is hard-coded false. `/rfc/{id}/complete` and the environment-staged predecessor gate are disabled.

### 4.2 Stack, database, storage

- Python 3.11 (`runtime.txt`; dev machine runs 3.12.8), FastAPI under uvicorn (`startup.sh`), React 18 SPA built into `static/` and served same-origin. Azure App Service (Linux) app `ustiscab`, production URL `cab.ustdev.com`.
- **Database:** PostgreSQL on Azure via `psycopg2-binary` (`db_connection.py`). Connection settings resolve from Key Vault secret `cabdb` (via `DefaultAzureCredential`), then `POSTGRES_*` variables; no localhost fallback; `sslmode=require` for azure.com hosts; a new connection per call (no pooling). SQLite `rfc_poc.db` is legacy (gitignored, 7 tables, 0 rows); `migrations/001_cab_wizard_schema.sql` still mentions SQLite.
- **Blob storage** (`blob_storage.py`): secret `connectionstring-StorageAccount` then `AZURE_STORAGE_CONNECTION_STRING`; container default `cab-uploads`; prefix `cr_files/{request_id}/`; local `uploads/` fallback unless `USE_LOCAL_STORAGE_FALLBACK=false`. Pre-submission files are staged at `cr_files/{token}{ext}` then finalised under the RFC id.
- **`requirements.txt`** is unpinned except `azure-storage-blob==12.19.0` and `typing_extensions>=4.8.0`: fastapi, uvicorn[standard], gunicorn (unused), pydantic, python-multipart, pypdf, python-docx, python-pptx, openpyxl, extract-msg, openai, httpx, python3-saml, redis (declared, unused), psycopg2-binary, python-dotenv, azure-identity, azure-keyvault-secrets, azure-storage-blob.
- **Frontend** (`rfc-lifecycle-poc`): react 18.3.1, react-scripts 5.0.1 (CRA), axios, jspdf and jspdf-autotable, html2canvas, react-markdown, Tailwind 3 (preflight off). `.pip.conf` pins pip to the Zscaler certificate.

### 4.3 Architecture

**Backend modules (flat layout, about 10.8k LOC in 27 files).**

| Module | Role | Lines |
|---|---|---|
| `main.py` | App, middleware, RFC routes, audit, retention | 1,437 |
| `cab_orchestrator.py` | AI CAB review | 1,166 |
| `cab_wizard_routes.py`, `cab_wizard_service.py`, `cab_wizard_models.py` | Wizard routes, question bank, scoring | 705, 660, 355 |
| `document_validator.py`, `document_extraction.py` | Template validation, LLM field extraction | 597, 526 |
| `auth.py`, `saml_config.py`, `session.py` | SSO, sessions, RBAC | 588, 250, 378 |
| `cab_readiness.py` | Deterministic readiness engine | 557 |
| `db_init.py`, `db_migrations.py`, `db_migrations_auth.py`, `db_connection.py` | Schema and connection | 441, 315, 266, 232 |
| `classification.py` | Rules-based classification | 361 |
| `blob_storage.py`, `llm_gateway.py`, `llm_http_client.py`, `ca_bundle.py`, `pii_guardrail.py` | Storage, LLM transport, PII | 258, 214, 135, 155, 56 |

**Request flow.** A `require_authenticated_session` middleware runs first (exempt: `/api/auth*`, `/health`, `/static`, `/docs`, `/openapi.json`, `/redoc`, OPTIONS; protected: `/rfc*`, `/scc-list`, `/api/*`; accepts the `cab_session` cookie or a bearer token). CORS is limited to `FRONTEND_URL` with credentials. Routes use `get_current_user`, then `ownership_clause()` for row scoping. On startup: `init_db`, `migrate_db`, `migrate_cab_wizard_schema`, `run_auth_migrations`.

**Routes.**

*Core (`main.py`):*

| Method and path | Purpose |
|---|---|
| GET `/health` | Health check (exempt) |
| GET `/api/admin/audit-log` | Global audit log, admin only |
| GET `/rfc/{id}/audit-log` | Per-RFC audit trail |
| POST `/api/cab/evaluate` | Readiness engine |
| POST `/rfc/upload-document` | Upload to tmp and Blob (pdf, docx, pptx, xlsx, jpg, jpeg, png, msg) |
| POST `/rfc/extract-documents` | Batched LLM auto-fill; status `ok`, `no_text`, `unavailable`, `no_fields` |
| POST `/rfc/submit` | Classify, SCC match, persist, audit |
| GET `/rfc/{id}`, GET `/rfc/{id}/documents/{doc_id}/download` | Detail and download (ownership-scoped) |
| POST `/rfc/{id}/trigger-cab` | Run the AI CAB review; status becomes "CAB Reviewed" |
| GET `/rfc-list` | List; also lazily purges CRs older than 7 days |
| POST `/rfc/{id}/delete`, `/rfc/{id}/restore` | Soft delete and restore |
| DELETE `/rfc/{id}/permanent` | Hard delete, no role or ownership check |
| DELETE `/rfc-list/deleted/purge-all` | Purges every soft-deleted RFC for all users, no check |
| GET `/rfc-list/deleted` | Recently Deleted list (also purges at 15 days) |
| GET `/scc-list` | Hard-coded 5-entry Standard Change Catalogue |
| POST `/api/documents/validate`, GET `/api/documents/template-categories` | Template validation and metadata |
| GET `/{full_path:path}` | SPA fallback (404 for `api/`, `docs`, `openapi.json`, `health`, `rfc*`) |

*Auth (`/api/auth`):* `GET /login` (503 page if IdP config missing), `POST /acs`, `GET /dev-login` (needs `DEV_AUTH_BYPASS=true` and non-production), `GET /logout`, `GET|POST /sls`, `GET /metadata`, `GET /me`, `GET /status` (public), `GET /stats` (unauthenticated; leaks names of missing SAML config and session counts).

*Wizard (`/api/cab-wizard`; id-keyed routes use `require_own_request`, which lets admin and reviewer through and 404s non-owners):* `POST /start` (IDs `cab-xxxxxxxxxxxx`), `POST /upload/{id}` (pdf, docx, pptx, xlsx, md, txt, jpg, jpeg, png, msg; max 50 MB), `POST /select-scope/{id}`, `GET /status`, `/questions`, `/questions/general`, `/review`, `POST /init-general/{id}` (82 rows), `GET /evaluate/{id}`, `PUT /answer/{id}` (actor hard-coded "USER", TODO), `POST /auto-populate/{id}`, and option and question-preview routes.

**AI CAB review pipeline** (`cab_orchestrator.run_ai_cab_session`).
1. Specialists run sequentially. `infrastructure` runs infra, business and security; `application` runs application, business and security; anything else runs all four. Each specialist sees only its relevant documents (`CATEGORY_SPECIALIST_MAP`; 4,000 characters per document, 12,000 per agent; up to 4 jpg/png images as vision attachments) and the first 200 characters of prior opinions. Each call is `max_tokens=2000` and ends with a `FLAGS: [...]` JSON block parsed by `parse_flags`. A response truncated with no flags injects a "Should-fix" process flag instead of a clean result.
2. `synthesize_decision`: the "CAB Readiness Advisor" chair sees the first 300 characters of each opinion. `parse_decision` is keyword-based: "critical" with "gap" or "missing" gives `Critical Gaps Missing`; "not ready", "needs preparation" or "incomplete" gives `Needs Preparation`; "ready for cab" gives `Ready for CAB`; the default is `Needs Preparation`.
3. Safety floor: any `Must-fix` flag forces `Ready for CAB` down to `Needs Preparation` (it never escalates to `Critical Gaps Missing`).
4. `summarize_overall_assessment` writes a prose summary of about 175 words (`max_tokens=500`), falling back to the full synthesis.
5. Flags are deduplicated (same category and difflib ratio of 0.55 or more), merged by an LLM pass (falling back to the input), and sorted by category, impact, risk level and severity. Flag schema: severity (Must-fix, Should-fix, Nice-to-have), impact (High, Medium, Low), risk level 1 to 5, category (Access/Permissions, Testing, Rollback/Recovery, Communication/SLA, Compliance/Security, Infrastructure, Other), `affected_element`, `recommendation`.
6. Results and `agent_logs` are saved on `change_requests`; audit event `cab_decision_recorded` is written.
There is no tool use and no RAG; persona prompts are hard-coded (changing them needs a redeploy).

**Readiness engine** (`cab_readiness.py`, `POST /api/cab/evaluate`). CR type is the stored `cr_type`, or an LLM classification (default `mixed`). Modules:

| Module | Areas | When |
|---|---|---|
| `module-3-form-validation` | 8 | Always |
| `module-1-infra` | 9 | infrastructure or mixed |
| `module-2-application` | 11 | application or mixed |
| `module-4-risk-security` | 16 | Always |
| `module-5-compliance-standards` | 7 | Always |

Each area is graded from a form field, from document presence only, or from matched document text by an LLM returning `STATUS: complete|partial|missing` and a `NOTE` (input truncated to 4,000 characters; thin or boilerplate content must not be marked complete; LLM unavailable gives `partial`; empty text gives `missing`). Conditional areas (AI architecture, vendor involvement, cloud hosting, vendor security, AI governance, business finance) apply by keyword, otherwise `not_applicable`. Some areas are optional (evaluated and reported but never scored).
- **Scoring** (`rubrics/scoring-config.json`): complete 1, partial 0.5, missing 0, not applicable excluded; default area weight 1 (effectively an unweighted average); module and overall thresholds are both `ready_min=90` and `conditional_min=60`, giving `ready`, `conditional`, `not_ready`. The file carries a "TODO(criteria): interim scoring model" disclaimer.
- Other outputs: missing mandatory and optional items with recommended actions, pending approvers (from `rubrics/approvers.json`, about 40 role or person keys, one marked "verify"), PII flags (categories and counts only), open verification items, and governance references (`governance_references.json` states the codes such as `CAB-GOV-FORM-01` are placeholders, not real policy numbers).
- **Defect (verified):** `evaluate_area` calls `_match_documents(...)` at `cab_readiness.py:394` but the function is not defined anywhere in the file (its docstring is orphaned after a `return` in `determine_cr_type`; the definition exists in commit `5034ae6` and was lost in the merge `3736187`). Any area that relies on `category_hint` document matching raises `NameError`, so `POST /api/cab/evaluate` returns a 500 at `HEAD`.

**Classification** (`classification.py`, pure keyword rules).
- Change type, in order: Emergency (emergency, outage, critical, system down, service down, production issue); Expedited (urgent, asap, expedited, quick); Impact (high, significant or major impact, business, customer, wide or broad impact); Standard (standard, routine, regular, scheduled; downgraded to Normal when no SCC match); No Impact (metadata, config, internal, no downtime or impact, downtime 0); else Normal.
- Impact: `1-High` if 3 or more systems or downtime above 4 h and the description mentions enterprise, production, mission, critical or all users; `2-Medium` if 2 or more systems or 1 to 4 h; else `3-Low`.
- Priority: Critical if High impact and the description mentions security, breach, compromised, critical or down; High if High impact or security, breach or vulnerability mentioned; Moderate for Medium; else Low.
- Risk 1 to 5 is the maximum of signals: estimated users (systems x 100: 500 or more gives 5, 100 or more gives 3), downtime above 0 gives 4, High impact 5, Medium 3, novelty words (new, first, novel, untested) 5; a test-case mention of "comprehensive" or "regression" caps risk at 3. Computed only for Normal, Impact, Expedited and Emergency.
- SCC is hard-coded: User Account Creation, Password Reset, Disk Space Extension, Application Log Rotation, Monitoring Threshold Update. A match needs a title keyword plus a service name in affected systems and yields "Auto-Approved (Standard Change Catalogue)".
- `evaluate_no_impact` runs 7 checks (user mention, downtime, multiple systems, rollback complexity, scope, test evidence, compliance); any failure escalates to Normal with status "Escalated to CAB (Ambiguous No Impact)".

**Question bank** (`data/question_bank.json`, 463 questions; built by `scripts/build_question_bank.py` from four workbooks in `data/`).
- IMPACT, 10 sections: General 82 (no answer key; 43 boolean, 37 text, 2 multi-select, each tagged with a lane such as Infrastructure, Application, Infosec, Data Privacy, AI, Integration, Roll Back, Testing), Configuration 20, Onboarding 15, Deployment & Implementation 15, Development Enhancement 16, Integration 17, Upgrade & optimization Fix 18, Validation & Testing 16, Migration 35, Decommission 22. Section questions are boolean with a `correct_answer`.
- NON_IMPACT: 11 criteria types, 207 boolean questions with `correct_answer`, `environment_type` (`PROD_ONLY` or `DEV_AND_PROD`), `parameter`, `sl_no` (for example Access & Permissions Adjustment 20, Backup/BC/DR 21, Migration Activities 25, Documentation and Process Updates 18).
- `requirement_classification`: 32 entries mapping requirement type to sub-type and criteria.
- Grading (`evaluate_criteria_answers`): score is the percentage answered wrongly; band LOW 0 to 29, MODERATE 30 to 70, HIGH above 70; General questions are never graded; unanswered counts as wrong; wrong answers return the stored justification.
- Wizard status values: `pending_upload`, `uploading`, `auto_populating`, `review`, `triggered`, `complete`; nothing ever sets the last two, and `cab_decisions` is never written.
- One-off scripts (`rebuild_impact_criteria_questions.py`, `add_non_impact_answer_key.py`) contain hard-coded local paths and cannot be re-run elsewhere.

**Standard templates** (`standard_templates/template_definitions.json`, version 1.0.0): 24 definitions (BRD, FRD, service owner approval, network and architecture diagrams, DPIA, cloud budget, deployment plan, cost approval email, AUP, VAPT report, test cases and results, QA, UAT and test sign-offs, SOP, functional flowchart, security assessment and others) with allowed extensions, page ranges, minimum word count, required sections and keywords. The template files themselves are gitignored. Validator rules: keywords pass at 50% found; sections fail if over 30% missing; overall score averages format, pages, words, keywords, sections and an optional LLM `completeness_score`; valid needs score 0.7 or more, valid format and valid sections; docx pages estimated at 500 words per page.

### 4.4 AI and LLM usage

**Gateway.** Three independently built clients: `cab_orchestrator.py` (raises `ValueError` at import if the gateway URL or key is unset, which crashes the whole app), `document_extraction.py` (hardened to degrade gracefully, default model `claude-sonnet-5-cabagent`), and `llm_gateway.py` (`chat_completion`, `call_llm`; never raises). All use the OpenAI SDK against an OpenAI-compatible LiteLLM proxy fronting Claude Sonnet. The gateway rejects an explicit `temperature`, so none is sent. Key resolution in `document_extraction`: env variable or `.env.llm`, then a managed-identity Key Vault fallback for unresolved `@Microsoft.KeyVault(...)` values (with a startup diagnostic); the other two clients lack this fallback.

**Transport** (`llm_http_client.py`, `ca_bundle.py`). The gateway certificate is issued by UST's internal CA. The base URL is a bare IP because the App Service VNet cannot resolve the DNS name, and the certificate has no IP SANs, so `_SNIHostnameTransport` connects to the IP but performs the TLS handshake and hostname check against `llmproxy.ustdev.com` (override `LLM_GATEWAY_TLS_SERVER_NAME`) and sets the Host header; full verification is kept. `get_ca_bundle()` merges certifi (or the system store) with `zscaler.pem` and `ustdev_internal_ca.pem` into `/tmp/cab-ca-bundle.pem`, exported as `REQUESTS_CA_BUNDLE` and `SSL_CERT_FILE`.

**Prompts.** Persona prompts live in `AGENT_PERSONAS` (chair, infrastructure, application, business, security), each ending in an instruction to output short markdown bullets and framed as a readiness reviewer, "NOT to approve or reject". User turns are built from persona name, prior-opinion excerpts, `SPECIALIST_FOCUS` ("stay in your lane"), the RFC summary (title, type, impact, priority, risk, description, problem, solution, outcomes, stakeholder impact, systems, plan, tests, back-out, justification, risk questionnaire), per-specialist document text, and `FLAG_INSTRUCTION`.

**Wizard auto-populate.** Questions go in batches of 10 across up to 6 worker threads (`max_tokens=4000`, first 8,000 characters of combined document text); the model returns `{question_id, answer, confidence, evidence}`; an answer is saved only if non-empty and confidence is at least 0.5 (0.7 or more is `ANSWERED`, 0.5 to 0.7 `LOW_CONFIDENCE`, else `NEEDS_USER_INPUT`). The feature is disabled in the frontend (commit `6d2edb0`) but the endpoint is live.

**Document field auto-fill** (`extract_rfc_fields`): input capped at 12,000 characters; output allow-list of 11 fields (title, description, problem_statement, proposed_solution, expected_outcomes, stakeholder_impact, business_justification, implementation_plan, test_cases, back_out_plan, affected_systems); told to omit anything unsupported. Extractors cover pdf, docx, pptx, xlsx, msg; images yield no text (no OCR). Template validation by LLM (`validate_with_llm`, first 8,000 characters) exists but the frontend always passes `use_llm_validation: false`.

**PII guardrail** (`pii_guardrail.py`, 56 lines). Regex heuristics only, with no checksum validation (any 12 digits can be flagged as Aadhaar-like): categories `ssn_like`, `aadhaar_like`, `pan_like`, `card_number_like`, `email_address`. `scan_for_pii` returns category and count, never the matched text. It runs only on the readiness engine's `pii_check` areas (Data Privacy Assessment, Data Privacy Alignment, Data Standards) and surfaces as `piiFlags`. It is not applied to prompts: document text goes to the gateway unredacted, and `redact_for_logging` has no callers.

**`guardrails.py`** is unrelated to AI: the "Environment-Staged Predecessor Gate" (QA needs a completed Dev RFC; Production needs a completed QA RFC; Emergency exempt). It is imported nowhere and the feature is disabled.

**"AskUcab" chatbot** (`AskUcabChatbot.jsx`, 636 lines) is a front-end-only mock (canned keyword responses, fake delay, sample cards) and is not imported anywhere, so it is dead code and not part of the review pipeline.

### 4.5 Auth, SSO, sessions, RBAC, audit

- **SAML 2.0** (python3-saml, strict mode, assertions must be signed, NameID email) against the UST Entra tenant. SP entity, ACS (`/api/auth/acs`) and SLS (`/api/auth/sls`) are on `cab.ustdev.com`. Two IdP signing certificates are supported (`x509certMulti`) so certificate rotation works. Attributes: email, given name, surname, UPN, object id, groups. RelayState is checked by `_safe_return_to` (relative paths or the `FRONTEND_URL` origin only) to prevent open redirects. No InResponseTo or replay tracking (documented limitation). `SSO.md` is outdated: it says groups are captured but not mapped to permissions.
- **Sessions** (`session.py`): in-memory dict, `secrets.token_urlsafe(32)` keys, sliding 8-hour timeout (`SESSION_TIMEOUT`); cookie `cab_session` (httponly, SameSite=lax, `secure` only when `ENVIRONMENT=production`). Sessions vanish on restart and break on scale-out; `redis` is declared but unused; a `user_sessions` table migration exists but is not wired in; `cleanup_expired_sessions` is never scheduled; no CSRF token; `SESSION_SECRET_KEY` is set in config but never read.
- **RBAC:** `get_user_role` (above); `require_role` exists but is unused; authorisation is by `ownership_clause` (`1=1` for admin and reviewer; own rows plus unowned rows otherwise) and an inline admin check on the audit log.
- **Audit:** `audit_log` (rfc_id, action, actor, timestamp as TEXT, details) is written best-effort for `rfc_submitted`, `document_uploaded`, `cab_readiness_evaluated`, `cab_decision_recorded`, `rfc_soft_deleted`, `rfc_restored`. `user_activity_log` (login, logout, pre-submit uploads) is written but never read by any endpoint, so the admin audit view omits login and logout despite its description. `answer_audit_log` records each answer change (actor `USER` or `AI`). `known_users` drives the "Welcome" versus "Welcome Back" greeting. Permanent deletes and purge-all are logged only to the application log, not the audit table.
- **Other controls:** uploads validated by extension only (no content sniffing or scanning); only the wizard enforces a 50 MB limit; no rate limiting; docs routes exempt from auth.

### 4.6 Frontend

CRA 5 / React 18, axios with credentials, API base from `REACT_APP_API_BASE` (empty in production for same-origin; the README's `REACT_APP_API_URL` is stale), about 2.9k lines of hand-written CSS in `App.css` with light and dark themes. The production build writes into the repo's `static/` folder via `BUILD_PATH` and is committed (about 6 MB including source maps; main bundle 885 KB) because the pipeline does not build the frontend; recent commits are literally "Rebuild static/". State is plain `useState` and `useRef` inside a 3,217-line `App.jsx`; there is no router (navigation is an `activeTab` state); no tests.

- `App.jsx` holds the tabs (`list`, `recently-deleted`, `submit`, `detail`, `settings`), the Submit wizard (`submitStage` form, general, criteria; `formStep` 0 to 2), toasts, upload rows, the 24 `FILE_TYPES`, and inner components (`FileDropZone`, `UploadRow`, `FlagsPanel`, `CabReadinessPanel`, `DecisionBadge`, `SettingsPage`).
- `Dashboard.jsx` (873 lines): top nav, hero band with greeting and a "CAB Admin" badge, five stat cards (Total Requests, Pending Review, Submitted, Approved, Recently Updated), search and filter by type and status, CR cards with time-ago and delete.
- `CABGeneralQuestionsForm.jsx` and `CABCriteriaQuestionsForm.jsx`: paginated per lane or parameter, saving answers via PUT; the criteria form ends with a graded result (score, band LOW/MODERATE/HIGH, correct answers and justifications). `StepIndicator.jsx` is the step nav.
- Detail page: documents with download, "Trigger AI CAB Review", "Check CAB Readiness" (module tabs, scores, missing items, approvers, governance references, PII flags, audit trail), typed-reveal animation of agent logs.
- `pdfExport.js` (683 lines, jsPDF and autotable, vector text): register PDF, per-tab CAB PDF, all-tabs PDF, full RFC report PDF.
- Dead components: `CABWizard.jsx`, `CABWizardLauncher.jsx`, `AskUcabChatbot.jsx` (hard-coded requester placeholder, TODOs; `CAB_WIZARD_STEP3_FRONTEND_COMPLETE.md` documents the abandoned wizard). The frontend sends `environment` and `environment_predecessor_rfc_id`, which the backend ignores, and reads `selectedRfc.cab_readiness_result`, which the API never returns.

### 4.7 Configuration, deployment

**Environment variable names (values redacted).**
- `.env` (ignored): `AZURE_STORAGE_CONNECTION_STRING`, `AZURE_STORAGE_CONTAINER_NAME`, `BACKEND_URL`, `FRONTEND_URL`, `ENVIRONMENT`, `BACKEND_PORT`, `DEV_AUTH_BYPASS`, `SAML_SP_ENTITY_ID`, `SAML_IDP_ENTITY_ID`, `SAML_IDP_SSO_URL`, `SAML_IDP_SLO_URL`, `SAML_IDP_CERT`, `SAML_IDP_CERT_SECONDARY`, `SESSION_TIMEOUT`, `SESSION_SECRET_KEY`.
- `.env.database` (ignored; example is tracked): `USE_KEYVAULT`, `KEYVAULT_URL`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
- `.env.llm` (ignored): `LLM_GATEWAY_BASE_URL`, `LLM_GATEWAY_API_KEY`, `LLM_GATEWAY_MODEL`, `LLM_GATEWAY_PEM_PATH`, `LLM_GATEWAY_PEM_MODE`.
- `.env.sso.template` (tracked): the SAML and session variables plus `SAML_SP_CERT`, `SAML_SP_PRIVATE_KEY`, `SAML_SIGN_REQUESTS`, `SAML_DEBUG`, `SAML_CONTACT_NAME`, `SAML_CONTACT_EMAIL`, `OPENAI_API_KEY`; commented: `AZURE_KEY_VAULT_URL`, `APPLICATIONINSIGHTS_CONNECTION_STRING`, `REDIS_URL`, `CAB_ADMIN_GROUPS`, `CAB_REVIEWER_GROUPS`.
- Read by code but in no env file: `LLM_GATEWAY_TEST_MODEL`, `LLM_GATEWAY_TLS_SERVER_NAME`, `AI_FOUNDRY_KEYVAULT_URL`, `AI_FOUNDRY_SECRET_NAME`, `AI_FOUNDRY_TENANT_ID`, `AI_FOUNDRY_CLIENT_ID`, `AI_FOUNDRY_CLIENT_SECRET` (last three only in commented-out code), `KEYVAULT_CA_BUNDLE`, `AZURE_STORAGE_CA_BUNDLE`, `USE_LOCAL_STORAGE_FALLBACK`, `CAB_ADMIN_GROUPS`, `CAB_REVIEWER_GROUPS`, `keyvault_url` (lowercase, App Service casing). Frontend: `REACT_APP_API_BASE`, `BUILD_PATH`.
- Key Vault secret names used: `cabdb`, `connectionstring-StorageAccount`, and the gateway key secret (a default vault URL and secret name are hard-coded in `document_extraction.py`).

**Pipeline** (`azure-pipelines.yml`, triggers on `main`): installs native libraries for python3-saml (libxml2, libxmlsec1, pkg-config), vendors all pip dependencies into `.python_packages/lib/site-packages` (App Service in South India cannot reach PyPI through corporate SSL inspection), zips the source, then `AzureWebApp@1` deploys to Linux web app `ustiscab` (resource group `USTDEV_IS_CABAGENT_APP_RG`, runtime `PYTHON|3.11`, `bash startup.sh`) with `SCM_DO_BUILD_DURING_DEPLOYMENT=false` and `ENABLE_ORYX_BUILD=false`. It builds no frontend, runs no tests, has no staging. `.deployment` says `SCM_DO_BUILD_DURING_DEPLOYMENT = true`, contradicting the pipeline.

**Startup** (`startup.sh`): deletes the App Service's `/agents/python/common/typing_extensions.py` stub (it shadows the real package and breaks anyio) then runs `python3 -m uvicorn main:app --host 0.0.0.0 --port 8000` with a single worker (matters for in-memory sessions; gunicorn is unused).

**Dockerfile** is stale and likely broken (old pinned versions including `anthropic==0.7.1`, does not install `requirements.txt`, runs `python db_init.py` at build time which needs a live Postgres, starts uvicorn with `--reload`) and is not used by the pipeline. `merged_ca_bundle.pem` (249 KB) is unused.

### 4.8 Tests, migrations, scripts, history, size

- **Tests:** none (no pytest or Jest, no CI test step). `test_pg.py` is an ignored connection scratch file.
- **Migrations:** no framework; schema evolution is idempotent inline code run at every startup (`db_init.py`, `db_migrations.py`, `db_migrations_auth.py`). Tables: `change_requests` (about 40 columns, mostly TEXT), `cab_decisions` (never written), `audit_log`, `uploaded_files`, `answers`, `answer_audit_log`, `document_chunks` (embedding column unused, never populated), `known_users`, `user_activity_log`, optional `user_sessions`. Timestamps are naive ISO strings stored as TEXT. A migration repairs rows whose `change_type` was wrongly set to `IMPACT` or `NON_IMPACT` by an old bug.
- **Scripts:** `scripts/build_question_bank.py`, the two one-off rebuild scripts, `reset_cab.py` (resets CAB review state), `generate_metadata.py` (writes `sp_metadata.xml`), `ca_bundle.py` (runnable diagnostic).
- **TODO markers:** wizard answer actor hard-coded "USER" (`cab_wizard_routes.py:371`); re-enable autofill (`App.jsx:1215`, `:1252`); requester hard-coded in `CABWizard.jsx`; production session store (`session.py:328`); rubrics marked "TODO(criteria)" with placeholder governance codes and one unresolved approver.
- **History:** 165 commits (21 merges), 2026-07-25 to 2026-09-07 (about six weeks). Busiest days: 2026-08-12 (23 commits), 2026-08-13 (18), 2026-07-27 (12), 2026-08-27 (12). On 2026-08-14 commit `bbe3b80` replaced the repo with a restructured deployment build, removing `.bmad-loop/` and `.claude/skills/*` (comments in `cab_readiness.py` still refer to them). Contributors by person (name variants merged): Yashraj Soni about 87 (51 under the work identity and 36 under a personal identity), Divyansh Gupta 41, Karthic Mohanan 14, Mohamed Jafeen 1, Anupama Sobha 1. 31 of the latest 40 commits carry a Claude co-author trailer.
- **Feature timeline (from commit messages):** Entra SAML SSO wired up (2026-08-23); LLM gateway fixes for internal CA and bare-IP TLS; 3-step submit wizard; single-page CAB wizard; batch document upload; auto-fill of General and Category questions from documents; multi-document support; per-user scoping of CRs and documents; Recently Deleted with restore and 7-day retention; downloadable per-CR documents; managed identity instead of service principal for the gateway key fallback; RBAC, audit logging, governance references and CR risk questionnaires (merged in `3736187`).
- **Most recent commits (2026-09-04 to 2026-09-07):** `408cfb5` fix for "No required changes flagged" on truncated reviews; `4bc0d7d` re-run AI review (reverted by `dcf6ce0`); `06e992d` and `c964822` error handling on permanent delete, and opening it to all authenticated users; `6d2edb0` and `394fbf9` autofill disabled in the UI; `7eb7326` and `71458d9` the typing_extensions shadowing fixes; `e272aa6` checkbox alignment plus `AI_CAB_REVIEW_ARCHITECTURE.md`.
- **Size:** 118 tracked files (16 under `static/`, 26 under `frontend/`); backend about 10.8k Python LOC in 27 files; frontend about 10.9k lines (App.jsx 3,217; App.css 2,858; Dashboard 873; pdfExport 683; AskUcabChatbot 636; CABCriteriaQuestionsForm 517; CABWizard 505; CABGeneralQuestionsForm 374; CABWizardLauncher 308); 463 questions; 4 workbooks; 3 rubric JSONs; 24 template definitions.

### 4.9 CAB Agent risks and limitations (roughly by severity)

1. **Readiness check broken at `HEAD`.** `_match_documents` is called but undefined, so `/api/cab/evaluate` raises `NameError` for document-hint areas (verified).
2. **Over-broad hard delete.** `DELETE /rfc/{id}/permanent` and `purge-all` have no role or ownership filter; any authenticated user can erase any soft-deleted RFC and purge-all clears every user's soft-deleted CRs. A comment above the route still says admin-only, and commit `c964822` deliberately relaxed it.
3. **Short-lived audit trail.** `CHANGE_REQUEST_RETENTION_DAYS = 7`: every CR of any status is permanently deleted 7 days after creation, with its audit rows and decisions, lazily on `/rfc-list` loads (soft-deleted RFCs: 15 days). That is incompatible with real change-governance record keeping.
4. **Audit gaps.** `user_activity_log` is never surfaced; permanent deletes are only in app logs; the global audit view omits login and logout.
5. **In-memory sessions**, no CSRF token, single-instance only.
6. **Unauthenticated `/api/auth/stats`.**
7. **Secrets hygiene** (section 7).
8. **LLM data handling.** Document text goes to the gateway unredacted; the PII scan covers only some readiness areas.
9. **Fragile parsing and rules.** Keyword-based decision parsing (and a Must-fix floor that never escalates); change-type triggers on bare words like "critical", "quick", "config", "new"; silent degradation of LLM grading and flag parsing.
10. **Startup crash coupling.** `cab_orchestrator` raises at import on missing LLM settings, taking the whole app down; the earlier hotfix `d5480fe` fixed this only in `document_extraction`.
11. **Latency.** 6 to 7 sequential LLM calls inside one request; no queue, background job or timeout handling.
12. **Packaging and drift.** Unpinned dependencies; hand-rebuilt committed frontend bundle; stale Dockerfile and `.deployment`; docs drift (`SSO.md`, architecture doc line references and model name, comments referencing deleted skills); dead code (`guardrails.py`, redis, three React components, `cab_decisions`, `document_chunks`, `require_role`, unused wizard states).
13. **Placeholder scoring.** No approved governance rubric: unweighted, identical thresholds, placeholder governance codes, one approver unresolved.
14. **No tests.**

---

## 5. Cross-project observations

**Shared patterns.**
- One small team, one Azure estate, one internal LiteLLM gateway reached through a corporate TLS-inspecting proxy (both projects needed custom CA handling and Key Vault key retrieval).
- Heavy AI-assisted development; both projects keep their own architecture or decision notes.
- Deliberate "AI proposes, human decides" gates: VidGen's storyboard approval; CAB's advisory-only review.
- Both avoid tool-use or autonomous agents in favour of fixed pipelines with structured outputs (VidGen: LangGraph with strict schemas; CAB: fixed specialist sequence with a JSON flags block).

**Differences in maturity.**
- VidGen enforces architecture mechanically (hooks, CI greps, 200-line ceiling, hermetic tests, per-call cost accounting); CAB has none of these and has no tests.
- VidGen separates concerns across three deployables and a queue; CAB is a single process with in-request LLM calls and in-memory sessions.
- VidGen's SQL layer is a JSON document table behind a `Storage` interface; CAB uses conventional relational tables with TEXT-heavy columns.

**Common weaknesses.**
- CI pipelines in both do not run tests.
- State held in process memory (VidGen pipeline tasks, event bus and index lock; CAB sessions).
- Generated or duplicated artifacts carried in the repo (VidGen copied models and `rendering/`, four copies of the brand style; CAB committed frontend bundle).
- Documentation drifting from code in both (READMEs, fact sheet, SSO notes), and missing `.env.example` files.
- Credentials found in scratch or local files (section 7).

---

## 6. Discrepancies and open questions (do not repeat these as fact)

**Verified directly during this research:**
1. `_match_documents` is called at `cab_readiness.py:394` and defined nowhere in that file. Confirmed.
2. `image_camera.py`, `camera_math.py` and four camera test files exist on `feature/image_enhannements` and not on `sprint1` in the VidGen agent repo. Confirmed. The memory note calling the feature "uncommitted" is out of date.
3. `ui/package.json` has no `test` script. Confirmed.

**Other discrepancies (from explorer findings):**
- `CAMERA_PLANNING_ENABLED` is in the agent's local `.env` but no code on `sprint1` reads it; a memory note describes it as an API-side flag.
- `videogenqa.ustdev.com` (QA host per a memory note) appears in no repo file.
- VidGen `origin/main` is almost empty while all three deploy pipelines trigger on `main`.
- Stale documents: UI `PRODUCT.md` (3/7/10 minutes, no authentication), UI `README` (agent "not built yet", `api:fetch`, port 8080), UI `DESIGN.md` (old palette and name), CAB `SSO.md` (no RBAC), CAB architecture doc (stale line references, model name), VidGen fact sheet (predates illustration skill, label, grid fix, 80-minute deadline, camera).
- The agent's thumbnail behaviour differs from the stated policy in a memory note.
- A memory note says the VidGen image-library feature is superseded and that library code is not in any repo as of 2026-12-09; `library_review.csv` remains as a leftover input.
- The API `.dockerignore` and README disagree about Node and ffmpeg: the README lists them as required, but the API image intentionally omits them.
- Open questions worth confirming with the team: which pipeline definition actually deploys VidGen (since `main` is empty); whether the `scr.ps1` credential has ever been committed or pushed; what the intended retention period for CAB records is (7 days is probably a proof-of-concept setting); whether CAB is expected to gain tests and persistent sessions before wider rollout.

---

## 7. Security observations (facts only, no secret values)

These are recorded so the owners can act; none of the values appear here.

**VidGen**
1. `VidGen_\scr.ps1` hard-codes service-principal identifiers and a client secret plus the Key Vault location in plain text. It sits at the Desktop level (outside the three repos' tracked files), and the Desktop folder is itself a git work tree. It should be confirmed that it was never committed or pushed; if it was, the secret should be rotated.
2. `api\.env` (gitignored, never committed) contains a commented-out SQL connection string with an embedded database password for the development server. The commented line should be removed.
3. `ui\src\auth\config.js` (`jwt` callback): the `if (LOG_LEVEL === 'debug')` has no braces, so only the raw access-token `console.log` is conditional while `logAccessTokenClaims(...)` always runs and logs claim names and non-personal claim values. With `LOG_LEVEL=debug` the raw access token is written to the server log.
4. `KeyVaultBearerLLMProvider` can log a curl reproduction including the live bearer key when `LOG_LEVEL=DEBUG` (documented and opt-in).
5. A scan of tracked code for secret-shaped literals found none; `scripts/hook_secret_scan.py` guards writes.

**CAB Agent**
1. The `origin` remote URL in `.git/config` embeds an Azure DevOps personal access token. It should be rotated and the remote reset to a token-free URL.
2. `test_pg.py` (gitignored, untracked) contains a hard-coded database host and password.
3. Ignored env files exist (`.env`, `.env.database`, `.env.llm`, `frontend/.env.*`) and hold live settings; tracked certificate material includes `CAB Agent.xml` (federation metadata, public), `merged_ca_bundle.pem`, `zscaler.pem`, `ustdev_internal_ca.pem`.
4. Application-level: unrestricted permanent delete and purge-all; unauthenticated `/api/auth/stats`; in-memory sessions with no CSRF token; uploads checked by extension only; no rate limiting; document text sent to the LLM unredacted; docs routes exempt from auth.

---

## 8. Appendix

### 8.1 Key file index

**VidGen API** (`C:\Users\312594\Desktop\VidGen_\api`): `api\main.py`, `api\app.py`, `api\pipeline_task.py`, `api\render_handoff.py`, `api\storyboard.py`, `api\token_verifier.py`, `config.py` and `config_llm.py`, `config_image.py`, `config_guardrail.py`, `config_database.py`, `config_queue.py`, `core\graph\pipeline.py`, `core\graph\node_registration.py`, `core\graph\retry_policy.py`, `core\illustrator.py`, `core\guardrail.py`, `core\tier_resolver.py`, `core\block_types.py`, `runtime_skills\*.md`, `sql\schema.sql`, `openapi.json`, `Dockerfile`, `azure-pipelines.yml`, `pipelines\deploy-steps.yml`.

**VidGen UI** (`...\VidGen_\ui`): `package.json`, `next.config.mjs`, `Dockerfile`, `azure-pipelines.yml`, `eslint.config.js`, `src\app\api\[...path]\route.js`, `src\auth\config.js`, `src\api\endpoints.js`, `src\api\artifact-urls.js`, `src\features\submission\PromptComposer.jsx`, `src\features\storyboard\StoryboardReview.jsx`, `storyboard-error.js`, `src\features\progress\use-job-stream.js`, `src\features\jobs\poll-policy.js`, `src\features\player\VideoPlayer.jsx`, `src\routes\*`, `src\index.css`, `PRODUCT.md`, `DESIGN.md`.

**VidGen agent** (`...\VidGen_\agent`): `worker.py`, `render_runner.py`, `render_graph_run.py`, `render_gate.py`, `render_cancel.py`, `job_failure.py`, `render_usage.py`, `core\graph\pipeline.py`, `core\graph\nodes\render_scene.py`, `finalize.py`, `scene_recovery.py`, `rendering\compose.py`, `renderable.py`, `block_timing.py`, `anchors.py`, `static.py`, `reveal.py`, `still_plan.py`, `brand_colors.py`, `mux\audio_mux.py`, `concat_segments.py`, `mix_music.py`, `subtitles.py`, `docs\render-handoff.md`, `docs\parallelization.md`, `decisionlog.md`, `CLAUDE.md`, `Dockerfile`, `azure-pipelines.yml`.

**VidGen other:** `skills\ust-brand-illustration\SKILL.md`, `skills\ust-brand-illustration-portable\1-instructions.md`, `VideoGen_Project_Fact_Sheet.docx`, `check_voice.ps1`, `library_review.csv`.

**CAB Agent** (`C:\Users\312594\Desktop\USTC-ISXX-DG-AI-CAB-Agent`): `main.py`, `cab_orchestrator.py`, `cab_readiness.py`, `cab_wizard_routes.py`, `cab_wizard_service.py`, `cab_wizard_models.py`, `classification.py`, `auth.py`, `session.py`, `saml_config.py`, `llm_gateway.py`, `llm_http_client.py`, `ca_bundle.py`, `document_extraction.py`, `document_validator.py`, `blob_storage.py`, `pii_guardrail.py`, `db_connection.py`, `db_init.py`, `db_migrations.py`, `db_migrations_auth.py`, `azure-pipelines.yml`, `startup.sh`, `Dockerfile`, `.deployment`, `requirements.txt`, `AI_CAB_REVIEW_ARCHITECTURE.md`, `SSO.md`, `data\question_bank.json`, `rubrics\scoring-config.json`, `rubrics\approvers.json`, `rubrics\governance_references.json`, `standard_templates\template_definitions.json`, `frontend\src\App.jsx`, `frontend\src\components\*`, `frontend\src\pdfExport.js`, `frontend\package.json`.

### 8.2 Headline numbers

| Metric | VidGen API | VidGen UI | VidGen agent | CAB Agent |
|---|---|---|---|---|
| Tracked files | 523 | 265 | 295 | 118 |
| Main-language LOC | about 44.7k Python (about 24k excluding tests) | about 16.1k JS (non-test) | about 20.1k Python | about 10.8k Python + about 10.9k frontend |
| Tests | 598 test functions | 31 test files (runner not declared) | about 208 test functions | none |
| Commits | 269 (all branches) | 170 | 148 | 165 |
| First to last commit | 2026-10-08 to 2026-12-09 | 2026-10-08 to 2026-12-09 | 2026-11-11 to 2026-12-02 (`sprint1`) | 2026-07-25 to 2026-09-07 |
| Other | 91 API operations, 76 schemas, 36 block types, 10 skill packs, 35 pipeline nodes | 12 pages, 13 adapters | 36 block types, 3 tiers | 463 questions, 24 template definitions, 5 readiness modules (51 areas) |

### 8.3 Glossary

- **Anchor phrase:** verbatim narration phrase an on-screen item is timed to (VidGen).
- **Block:** one of 36 scene building blocks (title card, text panel, charts, flowchart, image panel and others), authored against its own strict schema.
- **Tier 0 / 1 / 2:** static still / crossfaded stills / full animation, chosen under a global frame budget.
- **Storyboard:** per-segment screenshot, narration and scene shown to the reviewer; approval freezes it for the agent.
- **Proposal:** a pending change (narration or image) the reviewer accepts or rejects.
- **HyperFrames:** Node CLI that renders an HTML composition frame by frame.
- **LiteLLM gateway:** internal OpenAI-compatible proxy fronting the LLMs and image models.
- **SCORM 1.2:** e-learning packaging standard that VidGen exports.
- **CAB / CR / RFC:** change advisory board / change request / request for change.
- **SCC:** Standard Change Catalogue (pre-approved routine changes).
- **IMPACT / NON_IMPACT:** the CAB Wizard's two request types.
- **Readiness decision values:** `Ready for CAB`, `Needs Preparation`, `Critical Gaps Missing`.
- **Flag severities:** Must-fix, Should-fix, Nice-to-have.
