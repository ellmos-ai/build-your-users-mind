# Changelog

All notable changes to `build-your-users-mind` are documented here.

## Unreleased

- **Removed dead links to private repositories**: `ellmos-ai/ellmos-delegation-authority` (in `README.md`, `README_de.md`, `llms.txt`) and `research-line/prompt-archaeology-casestudy2` (in `llms.txt`) are private, so the links were a 404 for every reader. The contract test that required the first name now asserts that neither private repository is linked. Also dropped internal pipeline paths from published documents: the `.MODULES/_scripts/…` script line in the five localized `RELEASE_GATE.md` files and the private `_control-center` folder path in the decision-reference examples (`docs/`, `tests/test_decision_prediction.py`). Ported from the conflicted #3.
- **Rating page autosave that survives browser resets**: Every change is mirrored to the loopback bridge (`GET`/`POST /ratings/<run_id>`, same Origin/Host filter), which writes `~/.byum/ratings/<run_id>.json` atomically with the previous 20 versions (`serve --ratings-dir` to override). On load the page takes the newer of localStorage and the store and shows "gespeichert um hh:mm"; without the bridge it says the state lives only in the browser. The store answers only the bridge's own page origin (not `Origin: null`), so `file://` pages keep localStorage plus export and the new "Antworten laden" import. The remote STT call uses a proxy-free, non-redirecting opener (no `http_proxy` leak), and `scripts/stt_server.py` now checks `Host` and refuses any `Origin`.
- **Rating page voice: one microphone grant, own-origin bridge, optional bigger STT**: The voice script now keeps one `MediaStream` for the page instead of stopping the tracks after every note; browsers that do not persist a grant (Edge on `file://`) therefore prompt once per page load, not per click. Serving the page from the bridge (`serve --html`, open `http://127.0.0.1:8765/`) lets the browser remember the grant across loads; the page file is re-read per request. The bridge now accepts loopback `Origin`s only on its own port (plus `null` for `file://`). New opt-in `voice.engine: "remote"` forwards audio to a loopback `voice.remote_url`, served by the new `scripts/stt_server.py` (mlx-whisper, default `mlx-community/whisper-large-v3-turbo`, loopback-only); a bigger host is reached only through an operator-set port forward, so module code stays zero-egress. The public default (voice off, `engine: auto`) is unchanged.
- **Security: loopback voice bridge request filtering (#15)**: `scripts/rating_form.py serve` now answers 403 when the `Host` header is missing or not a loopback host (DNS-rebinding guard) and when an `Origin` header is present but neither `null` nor an `http(s)` loopback origin. The check runs before any body is read, so foreign `text/plain` POSTs no longer reach the transcriber. New tests in `tests/test_rating_form.py::BridgeRequestFilterTests`.
- **Marketing, Discoverability, Visual Architecture & Contract Tests (2026-10-29, Pfad B)**:
  - Maintained strict version-freeze discipline per `T-20260920-167562623` (`version = "1.1.0-dev"` in `pyproject.toml` and `ellmos-module.v2.json` unchanged).
  - Saturated 20/20 live GitHub repository topics via GitHub CLI (`ai-agents`, `decision-support`, `feedback`, `llm`, `personalization`, `prompt-analysis`, `theory-of-mind`, `user-modeling`, `agent-memory`, `claude-code`, `codex-cli`, `gemini-cli`, `llm-agents`, `llm-memory`, `local-first`, `prompt-archaeology`, `open-bricks`, `privacy-first`, `zero-egress`, `feedback-precognition`) and anchored canonical homepage URL (`https://github.com/ellmos-ai/build-your-users-mind#readme`).
  - Added canonical root `NOTICE` file formalizing copyright attribution for Lukas Geiger, ellmos-ai, and open-bricks umbrella under the MIT License with cross-reference to `THIRD_PARTY_LICENSES.md` and `THIRD_PARTY_LICENSES.txt`.
  - Upgraded `README.md` and `README_de.md` to comprehensive 18-point bilingual navigation parity with reciprocal dual HTML anchor tags (`<a id="sec-01"></a>` to `<a id="sec-18"></a>`) across all sections.
  - Added Section 3 Target Personas covering 4 profiles (`[PERSONA-01]` Autonomous AI Agent Developers & Multi-Agent Architects, `[PERSONA-02]` Local-First & Privacy-Focused Desktop Engineers, `[PERSONA-03]` Cognitive Science, Theory-of-Mind & HCI Researchers, `[PERSONA-04]` Prompt Engineers & Interaction Log Archaeologists) with high-intent search keywords.
  - Added Section 4 10-dimensional comparative matrix contrasting against 4 alternatives (Vanilla LLM Prompting, Vector RAG / Embeddings, Fine-Tuned Custom Models, External Profiling SaaS) mapped to invariants `INV-LOCAL-01` through `INV-SLA-10`.
  - Validated dual Mermaid diagrams (Pipeline Architecture Topology flowchart and Feedback Precognition sequence diagram) with `_tools/lint_mermaid.py` (0 syntax issues).
  - Formalized Section 6 Governance & Runtime Invariants (`INV-LOCAL-01` to `INV-SLA-10`), Level 1 SBOM transparency, and Section 18 statutory German gratuitous contract law (§ 521 BGB Gefälligkeitsrecht) disclaimer and 48-hour security response SLA.
  - Standardized PEP 621 metadata in `pyproject.toml` with 20 saturated keywords, `license-files = ["LICENSE", "NOTICE", "THIRD_PARTY_LICENSES.md", "THIRD_PARTY_LICENSES.txt"]`, and `Notice` URL in `[project.urls]`.
  - Updated `llms.txt` Stand 2026-10-29 with test baseline (140 passed), full 18-point navigation index, and NOTICE references.
  - Expanded automated test suite in `tests/test_metadata.py` with 7 new contract tests for NOTICE, PEP 639 license-files, 20/20 topics parity, 18-point dual anchors, personas, comparative matrix invariant mapping, and clean Mermaid diagrams (140 total tests passing, 100% green).

- **CI maintenance**: Update Checkout to v7 in the test and label-sync workflows, retaining Setup-Python v7 and GitHub-Script v9 on the current master branch.

- **Repository Hygiene, Dependabot Guard, SBOM Companion & Multi-Host Defense (2026-10-18, Pfad A)**:
  - Maintained strict version-freeze discipline per `T-20260920-167562623` (`version = "1.1.0-dev"` in `pyproject.toml` and `ellmos-module.v2.json` unchanged).
  - Added automated Dependabot configuration (`.github/dependabot.yml`) for `github-actions` and `pip` (weekly on Monday 06:00 Europe/Berlin, limit 3) and canonical `.github/labels.yml`.
  - Added automated pull request assignment workflow (`.github/workflows/auto-assign.yml`) and label synchronization workflow (`.github/workflows/label-sync.yml`) with concurrency groups (`cancel-in-progress: true`).
  - Added Level 1 SBOM text companion `THIRD_PARTY_LICENSES.txt` with Invariant Matrix (`INV-LOCAL-01` to `INV-SLA-10` all `VERIFIED`), unprivileged `RunAsInvoker` mode, statutory liability disclaimer (§ 521 BGB Gefälligkeitsrecht), and committed 48-hour security response SLA (`security@ellmos.ai`, `security@open-bricks.org`, `support@lukasgeiger.com`, `lukas@open-bricks.org`); updated `THIRD_PARTY_LICENSES.md` to Stand 2026-10-18.
  - Standardized PEP 621 metadata in `pyproject.toml` with `Contributing`, `Plain-Text License`, and `Third-Party Licenses Text` URLs; hardened pytest `norecursedirs` for temporary test artifacts.
  - Upgraded `CONTRIBUTING.md` to comprehensive bilingual guidelines (EN/DE) with quick-navigation anchors, Plan D clone workflow, quality gates, and version-freeze discipline.
  - Hardened `.gitignore` against multi-host conflict files (`*-IDEAPAD.*`, `*-IDEAPAD-GEI*`, `*_WORKSTATION*`, `*_WORKSTATION-LG*`, `*conflicted copy*`), OS artifacts (`thumbs.db`, `Desktop.ini`, `ehthumbs.db`, `ehthumbs_vista.db`), test directories (`.pytest_temp/`, `.pytest_tmp*/`), and multi-agent lock patterns (`LOCK.dev.*`, `LOCK.antigravity.*`, `LOCK.bugsearch.*`).
  - Added 8 new automated contract tests to `tests/test_metadata.py` (total 133 passing tests, 100% green).
  - Synchronized `llms.txt`, `README.md`, `README_de.md` badges (133 tests passed, Last-checked: 2026-10-18), and created local `MARKETING-LOG.txt`.

- **Security, Dependency & Licensing Audit (2026-09-11)**:
  - Added `THIRD_PARTY_LICENSES.md` formally certifying the 100% Zero-External-Runtime-Dependency guarantee (`dependencies = []`, Python 3.10+ PSF standard library) and inventorying dev/build tooling (`pytest`, `ruff`, `setuptools`, `build`).
  - Added PEP 639 standard metadata `license-files = ["LICENSE", "THIRD_PARTY_LICENSES.md"]` to `pyproject.toml`.
  - Hardened `.gitignore` with cryptographic certificate/key patterns (`*.pem`, `*.key`, `*.pfx`, etc.), package manager credentials (`.npmrc`, `.pypirc`), generic credential files (`credentials.json`, `secrets.json`, `id_rsa*`), patch leftovers (`*.orig`, `*.rej`), and multi-host sync collision tokens (`*-WORKSTATION-LG.*`, `*-ASUS-GEI.*`).
  - Expanded automated contract testsuite in `tests/test_metadata.py` with 3 new checks for zero-dependency certification, PEP 639 metadata, and gitignore patterns (125 total passing tests).
  - Synchronized `llms.txt`, `README.md`, and `README_de.md` badges and documentation.
- **Doc sync**: `llms.txt` still carried its 2026-08-26 `Last-checked` stamp (and 116 passed
  tests) from before the post-hold integration (PRs #5–#7) landed. Re-verified against a full
  local test run and updated `llms.txt`, `README.md` and `README_de.md` to `Last-checked:
  2026-09-06` / 122 passed tests. The `[1.1.0-dev]` entry below still correctly documents the
  earlier 2026-08-21/86-tests sync as its own historical step and is left unchanged.
- Added `templates/decision-ledger/` — an operator-neutral, append-only decision chain
  (`D-YYYYMMDD-NNN`) with an open-queue template, a decided-and-done archive template,
  and a multi-option decision-briefing template; linked from the main README.

## [1.1.0-dev] - 2026-08-26

- **Guarded journal write seam**: `decision_prediction.py --append` adds one event after
  revalidating the whole stream, rejects backdated `occurred_at`, writes atomically and returns an
  audit receipt with line and journal hashes. A rejected append leaves the journal unchanged; the
  journal plus receipt remain the only audit trail (ticket T-20260820-942457158).
- **Decision Prediction v2**: Added a closed, source-hashed `decision_ref`; explicit match, offered-
  option and no-fit outcomes; complete validation/recovery/bonus projections; and `final_score` with
  a tested `current_score` compatibility alias. Raw/private payload and action-receipt fields now fail
  closed, while execution authority remains outside the journal.
- **Post-Hold Integration**: Integrated the decision-prediction and Secure-Mode text-avatar work, the simulation-channel concept, and both post-competition quarantine branches after the Build Week judging hold ended.
- **Multi-OS CI Matrix**: Added concurrency cancellation, Ubuntu/Windows/macOS coverage, Python 3.10-3.13, compilation, Ruff, and test gates.
- **Repository Hygiene**: Expanded `.gitignore` for build artifacts, sync-conflict copies, generated data, and lock files.
- **Security Contract**: Added supported-version and 48-hour response commitments plus the ellmos-ai/open-bricks security contacts while retaining the prediction and Secure-Mode authorization boundary in both languages.
- **PEP 621 Metadata**: Added the complete project URL set, security and utility classifiers, and development dependencies.
- **Contract Tests**: Added checks for CI-matrix integrity, manifest boundaries, zero-egress imports, feature schemas, public-contract visibility, and bilingual documentation.

- **Marketing & Discoverability**: Synchronized Shields.io badges across `README.md` and `README_de.md` (CI status, 86 passed tests, Python 3.10-3.13, Platform support, 100% Offline / Zero-Egress Privacy, Local-First / Redaction-Bound Security, Ecosystem & Umbrella badges).
- **Quick Navigation**: Integrated bilingual quick navigation headers in `README.md` and `README_de.md`.
- **Ecosystem Matrix**: Expanded sibling tools and ecosystem matrix across `ellmos-ai`, `dev-bricks`, `doc-bricks`, `research-line`, and `open-bricks`.
- **Bilingual Security Policy**: Upgraded `SECURITY.md` to comprehensive English and German documentation, covering local-first & zero-egress invariants, fail-closed redaction bounds, non-elevation (user-mode), direct security contacts (`security@ellmos.ai` and `support@lukasgeiger.com`), and GitHub Private Vulnerability Reporting.
- **PEP 621 Classifiers & URLs**: Extended `pyproject.toml` with PEP 621 classifiers (Python 3.13, OS Independent, Windows, Linux, MacOS) and project URLs (Documentation, Changelog).
- **Automated Metadata Parity Tests**: Extended `tests/test_metadata.py` to 9 contract tests (86 total passed tests in suite), verifying bilingual security policy, PEP 621 classifiers, CI workflow integrity, and sibling ecosystem table parity.
- **LLM Context**: Synchronized `llms.txt` with Last-checked date `2026-08-21`, 86 passed tests, and complete sibling ecosystem list.

## 2026-08-16

- Added an append-only decision-prediction event architecture that keeps recommendation, likely
  choice, explicit user feedback, recovery scoring and execution authority separate.
- Added top-1 accuracy, multiclass Brier score and log loss alongside the operator-defined 0–10
  advice-process score with later adoption credits and explicit bonus events.
- Added a Secure-Mode-only text-avatar prototype with deterministic evidence retrieval, repeated
  redaction, privacy-minimized outputs, novelty escalation and optional loopback-only Ollama use.
- Added executable JSON schemas, synthetic examples and regression tests for both new contracts.

- Synchronized discovery metadata, Shields.io badges, and test status across `README.md`, `README_de.md`, and `llms.txt`.
- Added interactive bilingual Mermaid diagrams for system architecture and feedback-precognition runtime loop.
- Added comprehensive German documentation in `README_de.md` with complete parity.
- Added sibling tools matrix linking related repositories in `ellmos-ai`, `dev-bricks`, `research-line`, and `open-bricks`.
- Configured PEP 621 `pyproject.toml` with project metadata, pytest options, and `[tool.ruff]` lint settings.
- Added automated metadata, schema, and manifest parity testsuite in `tests/test_metadata.py` (5 assertions, 82 total passed).
- Added a declared-preferences layer: `templates/USER.md` at runtime-loop step (0.5) —
  operator-declared preferences and delivery defaults that outrank older distilled evidence;
  agent rule files (`CLAUDE.md`, `GPT.md`, `GEMINI.md`, …) act as consumers of it.
- Hardened all adapters to fail closed, validate timestamps/dates, and write atomically.
- Filtered Codex internal-context/plugin artifacts and carried turn-level project context.
- Expanded secret redaction, added operator-defined sensitive-data rules, and private file modes.
- Replaced chronological evidence counters with stable source-bound IDs and added corpus merging.
- Added fresh chunk manifests, safe domain filenames, a Stage-2 schema/worker contract, and strict
  completeness, unknown-ID, stale-file, and collision gates.
- Added fixture-based tests, pinned Ruff, and Windows/Linux GitHub Actions CI.
- Corrected public/repository metadata and documented explicit authorization, non-diagnosis, and
  irreversible/high-impact action boundaries.
- Marked translations as needing refresh from the authoritative English 1.1 contract.
- Refused empty corpus merges unless explicitly confirmed with `--allow-empty`.
- Rejected Gemini records whose protobuf timestamps omit the required seconds field.
- Made prediction scoring fail closed on malformed action-log rows and unknown values.
- Matched prediction feedback by date plus title and rejected ambiguous duplicate keys.
- Filtered Codex `AGENTS.md` injections and retained Kimi `turn.steer` corrections.
- Treated Gemini databases without the required `steps` table as partial-input failures.
- Expanded redaction for URI credentials, AWS secrets, Google API keys, quoted passwords, and
  corpus metadata fields.
- Extended the offline demo with an explicitly synthetic prediction/feedback scoring loop.
- Corrected the Codex attribution to avoid an unsupported per-session model-version claim.
- Documented the verified GPT-5.6/Codex final hardening session separately from the earlier,
  model-unspecified Codex adapter implementation.
- Synchronized the adapter implementation briefs with stable IDs, read-only sources, current CLI
  flags, and fail-closed output semantics.
- Added reviewable synthetic source-schema fixtures for all four adapters, including multi-block
  JSONL events and hex-encoded Gemini protobuf fields.

## 2026-06-17

- Added source adapters for Claude, Codex, Gemini/Antigravity, and Kimi.
- Added multilingual documentation with English as the authoritative source.
- Added MIT licensing and initial repository hygiene checks.
