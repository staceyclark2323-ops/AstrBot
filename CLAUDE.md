# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

AstrBot is an open-source, multi-platform LLM chatbot and Agent development framework. It's a Python backend (`astrbot/`) with a Vue.js/Vuetify dashboard (`dashboard/`) bundled and served from the same process. It connects LLM providers (OpenAI, Anthropic, Gemini, etc.) to messaging platforms (QQ, Telegram, Discord, Slack, WeChat, Feishu, DingTalk, etc.) and supports a plugin ("Star") ecosystem, an agent/tool-use runtime, a knowledge base (RAG), and a WebUI/ChatUI.

## Setup and running

```bash
uv sync                 # install Python deps (~6-7 min the first time)
uv run main.py          # run the backend; WebUI on http://localhost:6185 (default: astrbot/astrbot)
```

Dashboard (Vue.js), only needed when working on the WebUI itself:

```bash
cd dashboard
pnpm install             # first time only
pnpm dev                 # http://localhost:3000
```

There is also an installable CLI (`astrbot = "astrbot.cli.__main__:cli"` in `pyproject.toml`, implemented in `astrbot/cli/`) with subcommands like `astrbot init` and `astrbot run` — this is the packaged/`pip install astrbot` entrypoint, distinct from running `main.py` directly from a source checkout.

## Linting and formatting

Ruff is the only linter/formatter; there is no separate type-checker gate in CI beyond pyright config for editors.

```bash
uv run ruff format .
uv run ruff check .
```

Pre-commit runs `ruff-check --fix`, `ruff-format`, and `pyupgrade` automatically (`.pre-commit-config.yaml`). Install once with `pre-commit install`. **Always run `ruff format .` and `ruff check .` before considering a change done.**

## Tests

Tests live in `tests/` (pytest + pytest-asyncio). Required env/dirs before running:

```bash
mkdir -p data/plugins data/config data/temp
export TESTING=true
```

Run everything:

```bash
uv run pytest
```

Run a single file or test:

```bash
uv run pytest tests/test_plugin_manager.py
uv run pytest tests/test_plugin_manager.py::test_some_case -v
```

Notes on the test setup (`tests/conftest.py`):
- Custom pytest markers: `unit`, `integration`, `slow`, `platform`, `provider`, `db`, `tier_c` (optional/non-blocking), `tier_d` (extended/integration).
- `--test-profile all|blocking` (or `ASTRBOT_TEST_PROFILE` env var) selects which tier gets run; `blocking` excludes `tier_c`/`tier_d`.
- Layout: flat `tests/test_*.py` files (mostly integration/adapter-specific, one per feature), `tests/unit/` (finer-grained unit tests), `tests/agent/` (agent/tool-calling subsystem: token counting, truncation, context management), `tests/test_kook/` (platform-specific suite with its own recorded-payload fixtures).
- `tests/fixtures/` holds shared mock platform clients (`mocks/`), a fixture plugin used to exercise the plugin loader (`plugins/fixture_plugin.py`), and sample configs/messages used across suites.

For a fuller local pre-PR check closer to CI, use the Makefile targets (see `scripts/pr_test_env.sh`):

```bash
make pr-test-neo          # uv sync --group dev, ruff checks, Neo-related tests, main.py smoke test
make pr-test-full         # everything above + dashboard build + full test suite
make pr-test-full-fast    # like pr-test-full but skips dependency sync and dashboard build
```

## Architecture

### Boot sequence

Two entrypoints converge on the same core startup:
- **`main.py`** (source checkout) — calls `runtime_bootstrap.initialize_runtime_bootstrap()` (patches aiohttp to use the `certifi` CA bundle before any network client is built), `check_env()`, resolves/downloads a compatible dashboard build (`check_dashboard_files`), then builds `InitialLoader(db_helper, LogBroker())` and awaits `.start()`.
- **`astrbot` CLI** (`astrbot/cli/`, packaged/`pip`/`uv tool` installs) — a Click app (`init`/`run`/`plug`/`conf`/`password`); `astrbot run` (`astrbot/cli/commands/cmd_run.py`) acquires a `FileLock` (`astrbot.lock`) to prevent concurrent instances, then calls the same `InitialLoader(...).start()`.

`InitialLoader.start()` (`astrbot/core/initial_loader.py`) builds `AstrBotCoreLifecycle` (`astrbot/core/core_lifecycle.py` — the real composition root: constructs `ProviderManager`, `PlatformManager`, `ConversationManager`, `PersonaManager`, `KnowledgeBaseManager`, `CronJobManager`, the plugin `Context`, and `PluginManager`, then one `PipelineScheduler` per config profile wired to the event queue via `EventBus`) plus `AstrBotDashboard` (`astrbot/dashboard/server.py`), and `asyncio.gather`s both.

### Message pipeline (`astrbot/core/pipeline/`)

Every inbound message flows through a fixed, ordered sequence of stages defined in `astrbot/core/pipeline/stage_order.py` and executed by `PipelineScheduler` (`astrbot/core/pipeline/scheduler.py`):

```
WakingCheckStage → WhitelistCheckStage → SessionStatusCheckStage → RateLimitStage
  → ContentSafetyCheckStage → PreProcessStage → ProcessStage
  → ResultDecorateStage → RespondStage
```

`ProcessStage` is where activated Star command handlers and/or the LLM/agent call actually happen (`process_stage/method/star_request.py` and `agent_request.py`); `ResultDecorateStage` applies reply prefixes, text-to-image, TTS conversion, etc. Each stage lives in its own subpackage (`astrbot/core/pipeline/<stage_name>/stage.py`) and subclasses the abstract `Stage` (`astrbot/core/pipeline/stage.py`, `initialize(ctx)` + `process(event)`), self-registering via `@register_stage`. Stages use an "onion" model: `process()` may return an `AsyncGenerator` that `PipelineScheduler._process_stages()` iterates, recursing into the remaining stages after each `yield` — so a stage can wrap logic around everything downstream of it, and any stage can halt the chain via `event.is_stopped()`. New cross-cutting message-processing behavior almost always belongs as a new/modified stage here, not scattered across platform adapters.

Between platform adapters and the pipeline sits `astrbot.core.event_bus.EventBus`: every `Platform.commit_event()` pushes onto a shared `asyncio.Queue`, and `EventBus.dispatch()` pulls events, resolves which config profile (`AstrBotConfigManager`) the event's `unified_msg_origin` belongs to, and spawns a `PipelineScheduler.execute(event)` task against that profile's scheduler — this is what makes multi-profile/multi-tenant config possible.

### Platform adapters (`astrbot/core/platform/`)

`Platform` (`astrbot/core/platform/platform.py`) is the abstract base every messaging integration implements (abstract `run()`/`meta()`, plus `commit_event()` to push onto the shared queue, `create_event()`, `send_by_session()`); concrete adapters live under `astrbot/core/platform/sources/<platform>/` (aiocqhttp/QQ via OneBot, qqofficial, qqofficial_webhook, telegram, discord, slack, dingtalk, lark/Feishu, wecom, wecom_ai_bot, weixin_oc/weixin_official_account, kook, line, satori, misskey, mattermost, webchat — the built-in dashboard chat widget). Adapters self-register via the `@register_platform_adapter` decorator (`astrbot/core/platform/register.py`, same self-registering pattern as `Star`), which also carries the default config template and WebUI i18n metadata for that adapter's settings form. `astrbot/core/platform/manager.py` (`PlatformManager`) owns adapter instantiation/lifecycle (`initialize()`/`run()`/`terminate()`). Platform status is tracked via `PlatformStatus` (pending/running/error/stopped). `AstrMessageEvent` (`astrbot/core/platform/astr_message_event.py`) wraps a raw `AstrBotMessage` plus platform/session metadata and is the object that actually flows through the pipeline.

### LLM/service providers (`astrbot/core/provider/`)

`AbstractProvider` (`astrbot/core/provider/provider.py`) is the base for all model-backed services, with four typed abstract subclasses: `Provider` (chat completion — `text_chat()`, `text_chat_stream()`, `get_models()`), `STTProvider` (`get_text(audio_url)`), `TTSProvider` (`get_audio(text)`, optional `get_audio_stream`), `EmbeddingProvider` (`get_embedding(s)`, `get_dim()`), `RerankProvider` (`rerank(query, documents)`). Concrete integrations self-register via `@register_provider_adapter` (`astrbot/core/provider/register.py`, keyed by `ProviderType`) and live flat in `astrbot/core/provider/sources/` — one file per provider: chat LLMs (`openai_source.py`, `anthropic_source.py`, `gemini_source.py`, `xai_source.py`, `groq_source.py`, `zhipu_source.py`, `openrouter_source.py`, ...), embedding (`openai_embedding_source.py`, `gemini_embedding_source.py`, `ollama_embedding_source.py`, ...), TTS (`edge_tts_source.py`, `elevenlabs_tts_source.py`, `azure_tts_source.py`, `volcengine_tts.py`, ...), STT (`whisper_api_source.py`, `whisper_selfhosted_source.py`, `sensevoice_selfhosted_source.py`, ...), and rerank (`bailian_rerank_source.py`, `tei_rerank_source.py`, `nvidia_rerank_source.py`, ...). `astrbot/core/provider/manager.py` (`ProviderManager`) owns provider instances/config, including which one is `curr_provider_inst` (the active default chat provider). `register.py` also owns the global LLM function-calling tool registry (`llm_tools`/`FuncCall`).

### Plugin system ("Star")

Plugins are called **Star**s internally (`AstrBot Star` = plugin, handler = `star_handler`; see `astrbot/core/star/README.md`). Key pieces:
- `Star` (`astrbot/core/star/base.py`) is the plugin base class; subclassing it auto-registers metadata into `star_map`/`star_registry` via `__init_subclass__`.
- `astrbot/core/star/star_manager.py` (`PluginManager`) discovers and loads plugins from two locations: **built-in** plugins under `astrbot/builtin_stars/` (`reserved_plugin_path`, imported as `astrbot.builtin_stars.<dir>.main`, cannot be uninstalled) and **user-installed** plugins under `data/plugins/` (`plugin_store_path`, imported as `data.plugins.<dir>.main`, installable from a git repo URL via `PluginManager.install_plugin()`, hot-reloadable via `watchfiles` when `ASTRBOT_RELOAD=1`). Loading reads `metadata.yaml` (name/author/version/`astrbot_version` compat range/`support_platforms`) and an optional `_conf_schema.json` for a WebUI-editable plugin config, instantiates the `Star` subclass with `(context, config)`, and fires `OnPluginLoadedEvent` hooks.
- Plugin handlers register behavior via decorators from `astrbot.api.event.filter` (re-exported from `astrbot/core/star/register.py` and `astrbot/core/star/filter/`): `@filter.command`, `@filter.command_group`, `@filter.event_message_type`, `@filter.permission_type`, `@filter.platform_adapter_type`, `@filter.custom_filter`, `@filter.llm_tool`, plus lifecycle hooks like `@filter.on_llm_request`, `@filter.on_llm_response`, `@filter.on_decorating_result`, `@filter.on_astrbot_loaded`, `@filter.on_plugin_loaded`/`on_plugin_unloaded`/`on_plugin_error`.
- `astrbot/builtin_stars/builtin_commands/` and `astrbot/builtin_stars/astrbot/` are reference examples of the expected plugin shape: a `metadata.yaml` (name/desc/author/version), a `.astrbot-plugin` marker file, and a `main.py` defining a `Star` subclass whose methods are decorated command/event handlers.
- The stable public plugin-facing surface is `astrbot/api/` (`astrbot.api.star`, `astrbot.api.event`, `astrbot.api.event.filter`, `astrbot.api.provider`, `astrbot.api.platform`, `astrbot.api.message_components`, `astrbot.api.all`) — plugins should import from here rather than reaching into `astrbot/core/` internals directly.

### Agent / tool-use runtime (`astrbot/core/agent/`)

Handles the actual LLM agent loop distinct from the plugin system: tool execution (`tool_executor.py`, `tool.py`), MCP client integration (`mcp_client.py`), message/response modeling (`message.py`, `response.py`), handoff between agents (`handoff.py`), and hooks (`hooks.py`). Related subsystems: `astrbot/core/skills/` (skill manager, "Neo" skill sync), `astrbot/core/knowledge_base/` (RAG: parsers, chunking, retrieval, sqlite-backed KB store), and `astrbot/core/computer/` (sandboxed code/shell execution — the "Agent Sandbox" feature).

### Dashboard/WebUI backend (`astrbot/dashboard/`)

A FastAPI app (`astrbot/dashboard/api/app.py`, ASGI runtime in `asgi_runtime.py`) exposing a versioned REST API. `astrbot/dashboard/api/router.py` assembles one `APIRouter` per domain (auth, providers, plugins, chat, conversations, cron, knowledge_bases, personas, skills, subagents, platform, t2i, etc.) under `astrbot/dashboard/api/*.py`, backed by corresponding `astrbot/dashboard/services/*.py` modules. The Vue frontend in `dashboard/` is a separate Vite/Vuetify app; its generated API client comes from the OpenAPI spec at `openspec/openapi-v1.yaml` via `pnpm generate:api` (`@hey-api/client-axios`) — **regenerate this whenever backend routes, request/response schemas, or the OpenAPI definitions change** (`cd dashboard && pnpm generate:api`).

### Config

`astrbot/core/config/default.py` defines `DEFAULT_CONFIG` (the canonical schema/defaults for every config section) and `VERSION` (which must derive from `astrbot.__version__` in `astrbot/__init__.py`, not a hardcoded string). `AstrBotConfig` (`astrbot/core/config/astrbot_config.py`) wraps a JSON config file merged with these defaults; multiple named profiles can run simultaneously via `AstrBotConfigManager` (`astrbot/core/astrbot_config_mgr.py`), each with its own `PipelineScheduler` (see `EventBus` above). Persistence: main config at `data/cmd_config.json`, per-plugin configs at `data/config/<plugin_dir>_config.json`, the core SQLite DB at `data/data_v4.db`, plugins in `data/plugins/`. Runtime paths are resolved through `astrbot/core/utils/astrbot_path.py` (`get_astrbot_config_path`, `get_astrbot_plugin_path`, `get_astrbot_temp_path`, etc.) — use these helpers rather than hardcoding `data/...` paths, and use `pathlib.Path` rather than string paths in general.

### Other notable directories

- `openspec/` — the OpenAPI spec (`openapi-v1.yaml`) and dashboard config (`config.yaml`) that drive frontend API-client generation.
- `scripts/` — release automation (`prepare_release.py`), CI test runners (`run_pytests_ci.sh`, `pr_test_env.sh`), smoke test (`smoke_startup_check.py`), hatch build hook (`hatch_build.py`), and a systemd unit template.
- `k8s/` — example Kubernetes manifests for deploying AstrBot standalone and alongside NapCatQQ.
- `docs/` — VitePress documentation site (built/deployed separately, see `.github/workflows/build-docs.yml`); `docs/scripts/update_openapi_json.py` refreshes its OpenAPI JSON from `openspec/openapi-v1.yaml` (invoked via `dashboard`'s `pnpm generate:docs:openapi`).
- `samples/` — small static assets used by tests/health checks (e.g. `stt_health_check.wav`, used by `STTProvider.test()`'s default health check).
- `changelogs/` — per-version changelog files created by the release script.

## Conventions

- **Commit messages**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, etc.), in English.
- **Branch naming**: `fix/<short-desc-or-issue-number>` for bug fixes, `feat/<short-desc>` for features.
- **Language**: all code comments and log messages in English.
- **Docstrings**: Google style (`Args:`, `Returns:`, `Raises:`) on non-obvious functions/methods.
- **Paths**: use `pathlib.Path` and `astrbot.core.utils.astrbot_path` helpers, not raw string paths into `data/`.
- **Simplicity**: follow KISS/first-principles — smallest change that solves the actual problem; avoid speculative abstractions, config switches, or compatibility layers. Prefer inlining logic over extracting helper functions unless the same logic is repeated 3+ times or a function would otherwise exceed ~50 lines.
- **No report files**: don't add summary/report markdown files (e.g. `xxx_SUMMARY.md`) as part of a change.
- **Version bumps**: keep `[project].version` in `pyproject.toml` and `__version__` in `astrbot/__init__.py` in sync; `VERSION` in `astrbot/core/config/default.py` derives from `astrbot.__version__`.
- **WebUI dialogs**: use `text-h3 pa-4 pb-0 pl-6` as the base class for dialog titles; use `variant="text"` or `variant="tonal"` for dialog buttons.
- **Cross-platform**: `pyproject.toml` requires Python `>=3.12`; target Windows/macOS/Linux, x86/ARM64. (Note: ruff's `target-version` and the `pyright` block in `pyproject.toml` are still pinned to `py310`/`3.10` even though `pyrightconfig.json` and `requires-python` say 3.12 — an existing inconsistency in the repo's own config, not just this doc.)
- **Releases**: cut a short-lived `release/*` branch per release via `uv run python scripts/prepare_release.py <version>` (updates version files, generates the changelog, runs checks); PR that branch into `master` with a `chore: bump version to <version>` title, then tag `master` after merge (see `AGENTS.md` for the full tag/branch cleanup steps).
