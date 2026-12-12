# Changelog

## 0.1.15 — 2026-12-12

- Add `teleagent` (TeleAgent) as the lowest-priority runtime rule at priority
  39, using non-empty `TELEAGENT_CLIENT`, based on a static inspection of the
  macOS desktop build 3.2.0: the launcher passes the client marker to its engine
  and engine-run commands inherit it, while the integrated human terminal strips
  `teleagent_`, `teleai_`, `super_agent_` and `ais_` names before spawning a
  shell. Add product metadata, synthetic positive, empty/zero/whitespace
  boundary, configuration-only negative, declaration, coexistence and
  match-matrix regressions.

## 0.1.14 — 2026-11-23

- Add `gemini-tasks` (Tasks in Gemini) as a lowest-priority runtime rule at
  priority 38, using non-empty `GEMINI_WORKSPACE_DIR`, based on a redacted
  observation of the Gemini macOS app task-command sandbox; add product
  metadata, synthetic boundary, configuration-only negative, declaration,
  coexistence and match-matrix regressions.

## 0.1.13 — 2026-11-20

- Add `muse-code` (Meta Muse Code) as a registry runtime rule at priority 26,
  using non-empty `MUSE_RELEASE_INFO`, ahead of the Claude Code and Cursor CLI
  compatibility markers and distinct from the `muse` personal agent.
- Add `bolt` (non-empty `BOLT_ENV`, `BOLT_ORIGIN` or `BOLT_SERVER_URL`) and
  `rork` (non-empty `RORK_API_URL`) context hints, and accept non-empty
  `REPLIT_SESSION` as a Replit workspace alternative. These registry names do
  not establish agent execution and are not runtime markers.
- Keep Factory Droid's `FACTORY_ENV` unadopted; cite the Expo detector and
  sandbox-detector snapshots reviewed on 2026-11-20, and add product metadata,
  synthetic boundary, declaration, coexistence and match-matrix regressions.

## 0.1.12 — 2026-11-09

- Add `today` (Today AI personal assistant) as a runtime-marker product at
  priority 36, using non-empty `TODAY_ENV`; add synthetic positive, negative,
  declaration and coexistence regressions.

## 0.1.11 — 2026-11-03

- Accept bounded versioned declarations for known IDs/aliases and Claude Code's
  agent/harness formats, preserving literal alias precedence, ASCII normalization
  and unknown-declaration blocking; discard all version/mode text from results.
- Add Qwen Code and Roo Code, dedicated GitHub Copilot CLI runtime markers, and
  Cline's wrapper-launched CLI marker, with pinned injection-path evidence and
  scoped coverage limits. Keep Copilot configuration as context hints.
- Add redacted all-match diagnostics and a separate cross-rule match matrix to
  expose foreign matches hidden by a correct winner. Preserve the two-field core
  result, per-call named lookups and optional capabilities; add no process probes.

## 0.1.10 — 2026-11-02

- Add a lowest-priority DeepSeek Harness runtime rule: non-empty `DSH_SHELL`,
  based on the product's published shell-environment documentation and source
  plus an inspected macOS distribution and a live shell-tool observation; add
  synthetic boundary, configuration-only negative, fallback and nested-agent
  coexistence regressions.

## 0.1.9 — 2026-10-31

- Add a lowest-priority Lingguang runtime rule: non-empty `EXEC_FROM`, based on
  a redacted scoped observation; add synthetic boundary, fallback and
  nested-agent coexistence regressions.

## Unreleased

- Document registry snapshots as an accepted, limited evidence type in the
  contribution requirements, matching the specification's evidence types:
  label the snapshot, keep its claims scoped, and keep registry-only
  configuration or workspace names in the context table.
- Add official-source bilingual product metadata, preferring official GitHub
  About descriptions, keyed by canonical ID in the
  specification, with optional local lookup and development-time JSON exports.
  Preserve the detection result, rules and 0.1.11 conformance contract.
- Add pinned pre-commit lint/style checks for Python, Markdown and repository
  file hygiene, with matching local commands and a dedicated CI job.
- Consolidate Agent guidance into implementation, contribution and shared
  diagnostics guides, with one diagnosis table and report format.
- Organize both READMEs around two copy-paste prompts: implement detection in the
  user's project first, then contribute a product's signals.
- Keep shared source-pinning, privacy and authorization rules in the Agent entry
  point; keep evidence requirements and repository checks in CONTRIBUTING.md.
- Add optional local development checks, redacted live diagnostics and CI.
- Add a pull request template for rule evidence, scope and verification.
- Keep the 0.1.5 detection contract unchanged.

## 0.1.8 — 2026-10-31

- Add a lowest-priority Instinct runtime rule: non-empty
  `INSTINCT_OUTER_TOOL_USE_ID`, `INSTINCT_OUTER_TOOL_USE_STARTED_AT` or
  `INSTINCT_OUTER_TOOL_USE_TIMEOUT_SECONDS`, based on a redacted scoped
  observation; add synthetic boundary, fallback and nested-agent coexistence
  regressions.

## 0.1.7 — 2026-10-31

- Add a lowest-priority Devin runtime rule: non-empty `DEVIN_DIR` OR non-empty
  `DEVIN_DISABLE_HISTEXPAND`, based on a redacted scoped observation; keep the
  `/opt/.devin` file probe as a context hint and add synthetic boundary,
  fallback and nested-agent coexistence regressions.

## 0.1.6 — 2026-10-30

- Add `MANUS_OPERATOR_PLATFORM` as a non-empty alternative Cue runtime marker,
  based on a redacted scoped observation; add synthetic boundary and coexistence
  regressions.

## 0.1.5 — 2026-10-17

- Use non-empty checks for ordinary VT Code, WorkBuddy, Grok Bot, Cue and Muse markers.
- Retain exact Grok Build sentinel and Cursor execution-role comparisons.
- Cover arbitrary non-empty values, empty markers and compound-rule boundaries.

## 0.1.4 — 2026-10-17

- Remove configurable `JUNIE_DATA` from Junie detection; require non-empty `JUNIE_SHIM_PATH`.
- Add configuration-only negatives and coexistence/fallback regression cases.

## 0.1.3 — 2026-10-16

- Preserve the actual environment provider's name-lookup semantics, including native Windows lookup.
- Add explicit synthetic name-casing adapters and cross-provider conformance cases.

## 0.1.2 — 2026-10-16

- Define declaration trimming as U+0009 through U+000D and U+0020 at string boundaries.
- Add ASCII whitespace, retained NBSP, internal whitespace and control-character cases.

## 0.1.1 — 2026-10-16

- Define declaration normalization as locale-independent ASCII lowercase.
- Add uppercase-I and non-ASCII declaration cases to prevent language/runtime differences.
- Complete isolated catalog, runtime/context and alternative coverage; remove a duplicate fixture.

## 0.1.0 — 2026-10-16

- Initial language-independent detection contract and ordered marker rules.
- 35 canonical IDs, declaration aliases, and separate context-hint semantics.
- Non-empty QwenWork and Doubao Work rules; separate Manus and Cue identities.
- Evidence classifications, pinned source snapshots, and synthetic conformance cases.
