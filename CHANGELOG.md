# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Spawn-depth guard: `run()` and `scripts/cc-recursive-team.sh` pass `CC_RECURSIVE_DEPTH` (depth + 1) and `CC_MAX_DEPTH` (the effective limit) to the child and refuse a spawn past the limit (`RunConfig.max_depth`, `CC_MAX_DEPTH`, `--max-depth`; default 2; a nested caller can lower it, not raise it) with **exit code 3**, without starting claude. A depth or limit that is not 1-9 ASCII digits is refused the same way. The guard is cooperative
- `RunConfig` and `RunResult` Pydantic models with field validation
- `run()` Python wrapper — subprocess invocation with env denylist, stream-json parsing, timeout handling (exit code 124)
- `scripts/cc-recursive-team.sh` — shell primitive with `--prompt`, `--timeout`, `--max-turns`, `--teams`, `--output-format` flags
- Public API: `from cc_recursive import run, RunConfig, RunResult`
- TDD test suite: 54 unit + 7 integration tests, 95% coverage
- Hypothesis property tests for model field invariants
- Project scaffold: pyproject.toml, Makefile, devcontainer, GitHub templates
- `make setup` (runs `setup_dev`), the standard entry point of the polyforge host convention. This repo is not in the polyforge host's `config/repos.conf`, so run it by hand after cloning
- LICENSE.md (MIT), SECURITY.md
- `RunProfile` enum: `PLAIN` (bare CC) vs `ENHANCED` (with .claude/ config)
- `skip_permissions` field (default True) — passes `--dangerously-skip-permissions`
- Shell script `--no-skip-permissions` flag
- `/loop` note: accepts syntax in `-p` but session exits after first iteration
- `artifact_parser.py` — session JSONL extraction, subagent tree reconstruction
- `ToolUseEvent`, `SubagentNode`, `SessionArtifacts` Pydantic models
- `parse_session()`, `extract_tool_uses()`, `find_session_jsonl()`, `find_subagents()` functions
- CI workflow (`.github/workflows/ci.yaml`) — lint, type check, test on push/PR
- Integration tests (`tests/test_integration.py`) — 7 real `claude -p` tests, excluded from `make test` by default
- `make test_integration` recipe for explicit integration test execution
- Env denylist approach (replaced allowlist) — child claude inherits full parent env minus CLAUDECODE
- `--verbose` flag auto-added when `output_format == "stream-json"` (required by CC in `-p` mode)

- `RunSettings(BaseSettings)` — env-var-driven config with `CC_` prefix (pydantic-settings)
- `RunConfig` inherits `RunSettings` — backward-compatible, env vars override defaults
- `CC_BINARY` env var for custom claude CLI path (default: `"claude"`)
- Prompt catalog: `prompts/` dir with `load_prompt()` loader — no hardcoded prompts in code
- `prompts/validate.txt`, `prompts/review.txt`, `prompts/benchmark.txt`

### Changed

- `.github/dependabot.yaml`: version updates once a month instead of once a week, one grouped PR for the Python
  dependencies and one for GitHub Actions, major versions included
- `setup_dev` runs `pip install uv` only when uv is missing, and stops if that install fails
  (`set -e`). Before, it ran `pip install uv` on every call, which may not work on an externally
  managed Python
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([env vars](https://code.claude.com/docs/en/env-vars))
- Spawn-depth guard follow-ups from the #24 review: `max_depth` is capped at 999,999,999 (the
  1-9 digit rule children apply to `CC_MAX_DEPTH`), the script refuses `--max-depth ""` instead of
  treating it as no flag, and its error messages name the malformed input without echoing the
  value. The non-ASCII digit test now skips unless the installed locale makes `[0-9]` match
  U+00B2, instead of passing without testing anything. The `mock_claude_project_dir` fixture sets
  file mtimes explicitly, so `test_finds_most_recent` no longer depends on write order (#25).
- CodeQL workflow: `actions/checkout` and `github/codeql-action` pinned to full commit SHAs
  (v7.0.1, v4.39.3) instead of the `v7` / `v4` tags.
- CI workflow: `actions/checkout` and `actions/setup-python` pinned to full commit SHAs
  (v7.0.1, v7.1.0) instead of the `v7` tags, which point at the same commits today.
- CI and CodeQL workflows hardened: checkouts no longer persist the token
  (`persist-credentials: false`), `GITHUB_TOKEN` is read-only in CI and scoped per job in CodeQL, uv comes from
  `astral-sh/setup-uv` (SHA-pinned, uv 0.13.7) instead of an unpinned `pip install uv`, and both jobs have a
  timeout and a per-ref concurrency group that cancels superseded PR runs.
- CI caches uv's downloads through `astral-sh/setup-uv` (its default cache); `make setup_dev` installs the
  same uv as CI (`uv==0.13.7`), and the CodeQL job drops `actions: read`, which a public repo does not need.
- Profile PLAIN no longer uses `--config-dir` or `--bare` — profile distinction is caller-controlled via working directory content

### Removed

- `.devcontainer/`: the polyforge host devcontainer replaces it. A Codespace opened on this repo
  alone now uses GitHub's default image and runs no setup. Not carried over: the Python 3.13 image
  and Node 24 feature, `UV_LINK_MODE=copy` and the Python extensions (host devcontainer items),
  `python.defaultInterpreterPath` and `makefile.configureOnOpen`

### Fixed

- `.claude/settings.json` names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so `commit-helper` did not install
- `Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last
  command, so `make lint` passed when `ruff format` failed but `ruff check --fix` did not; now the
  first failing command stops the recipe (qte77/qte77#262)
