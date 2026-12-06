# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code plugin/skill bundle for bug bounty and external red-team work, plus Python tooling around it:

- `skills/<name>/SKILL.md` — 85 skills (58 `hunt-*` per-vuln-class/framework skills). Each is markdown with YAML frontmatter; optional `references/` and `scripts/` subfolders (see `skills/offensive-osint/`).
- `commands/*.md` — 16 slash commands (`/hunt`, `/recon`, `/triage`, …). `/hunt` hands off to the `hunt-dispatch` meta-router skill.
- `engine/` — the engagement engine (stdlib Python): deterministic recon → rank → map to `hunt-*` skills (`arsenal.md`), with opt-in agent hunting (`--hunt`) via headless `claude -p`. Read `engine/README.md` for its design and safety rules.
- `cbh/` — the `cbh` CLI (PyPI package `claude-bughunter`, entry point `cbh.cli:main`); `scripts/cbh.py` is a shim to run it from a clone. Falls back to the bundled `cbh/data/skill_index.json` when `skills/` isn't on disk (pip install).
- `docs/disclosed-reports/` — cited disclosed-report pattern libraries, one file per `hunt-*` class; feeds `cbh classify` and the skill index.
- `mcp/hackerone/server.py` — HackerOne MCP server, wired up in `.claude-plugin/plugin.json`.
- `eval/` — capability/false-positive eval harness. `research/reports/` — report-harvest/citation pipeline (raw corpora are gitignored).
- `scripts/` — installers (`install.sh`/`.ps1`), `hunt` shell scaffold, generators, linters.

All Python is **stdlib-only** (`requests` is optional for `cbh`). Must support **Python 3.9** (CI runs 3.9 and 3.12) and Windows (there are encoding and PowerShell tests).

## Commands

Tests (unittest, not pytest — run from repo root; this is what CI does):

```bash
PYTHONPATH=".:engine" python -m unittest discover -s engine
PYTHONPATH=".:engine" python -m unittest discover -s tests
# single test file:
PYTHONPATH=".:engine" python -m unittest discover -s engine -p test_scope_idn.py
```

Engine self-tests and mock end-to-end run (no network, no agents):

```bash
python engine/agent.py; python engine/recon.py; python engine/scope.py --selftest; python engine/state.py; python engine/memory.py
BUGHUNTER_MEMORY_DIR=/tmp/eng/memory python engine/engine.py --scope engine/engagement.example.json --base /tmp/eng --mock --hunt
python scripts/cbh.py --help
```

Lint / consistency checks (each mirrors a CI workflow):

```bash
python3 scripts/lint_skills.py            # skill structure + secret/identifier scan
python3 engine/skill_map.py               # skill-routing self-check
python3 scripts/gen_skill_index.py --check
python3 scripts/gen_skill_catalog.py --check
python3 scripts/check_doc_counts.py       # skill/command counts in docs match disk
python3 scripts/scan_identifiers.py       # leak guard over every tracked file
python3 scripts/test_scan_identifiers.py
python3 eval/test_harness.py; python3 eval/oracle_portswigger.py
python3 research/reports/test_pipeline.py; python3 research/reports/test_citation_identity.py
shellcheck -S warning scripts/install.sh scripts/install-community-skills.sh scripts/hunt.sh
```

Enable the pre-commit leak guard once per clone: `git config core.hooksPath .githooks`.

## Rules when changing things

- **Leak guard is a hard rule:** no real client/engagement identifiers, target names, account IDs, endpoints, bounty amounts, or credentials anywhere in the tree. Examples stay class-based/anonymized. `scan_identifiers.py` fails closed. To ban a new name, use `scripts/.identifier-denylist.local` (gitignored) or add its sha256 to `scripts/.identifier-denylist.sha256` (see CONTRIBUTING.md for tokenization) — never commit the plaintext.
- **Regenerate derived files** after adding/renaming a skill, changing a skill description, or adding/renaming a disclosed report:
  `python3 scripts/gen_skill_index.py` (updates `cbh/data/skill_index.json`) and `python3 scripts/gen_skill_catalog.py` (updates `docs/skills.md`). Commit the output.
- **Doc counts:** adding/removing a skill or command changes counts hardcoded in README, USAGE, INSTALL, SECURITY, `docs/architecture.md`, `docs/credits.md`, `.claude-plugin/plugin.json`, etc. Run `check_doc_counts.py` and fix every flagged spot (if a doc's wording changed, update the script's CHECKS instead).
- **New skill:** `name` lowercase-hyphen and matching the directory; frontmatter `description` ≤ 1024 chars with trigger keywords woven into prose; body ≤ ~500 lines (overflow goes in `references/`); cross-reference complementary skills; mention in `README.md` and the `USAGE.md` decision tree. `hunt-*` skills also carry `sources:` and `report_count:` frontmatter.
- **Vendored skills** (from shuvonsec/claude-bug-bounty: `bug-bounty`, `bb-methodology`, `web2-recon`, `security-arsenal`, `triage-validation`, `report-writing`, `web3-audit`, `meme-coin-audit`) — only path-consistency tweaks here; substantive changes go upstream.
- No exploitation payloads aimed at specific real targets; keep content abstract per vuln class.
- **Engine safety invariants:** scope is a deterministic default-deny allowlist (deny wins) enforced at recon *and* hunt; agents are read-only unless `--allow-intrusive`; cross-engagement memory (`--use-memory`) and metrics (`--use-metrics`) are opt-in, and metrics must never store hosts/URLs/payloads. Recent fixes are mostly fail-closed hardening of scope parsing (IDNA, percent-encoding, IPv6) — keep new code fail-closed and add a `test_*.py` regression test.
- Version bump = change **both** `pyproject.toml` and `cbh/__init__.py` (publish workflow fails if the tag disagrees). See RELEASING.md.
- Commit style is Conventional Commits with scope, e.g. `fix(engine): …`, `feat(disclosed-reports): …`, `chore: regenerate skill catalog …`.
