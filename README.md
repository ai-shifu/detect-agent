# detect-agent.md

A Markdown specification that agents implement and maintain.

It describes how to recognize AI agent execution environments using local signals.

## Supported agents

The specification covers **46 product IDs**:

| Recognition | Agents |
| --- | --- |
| Runtime markers (39) | Antigravity, Augment CLI, Claude Code, Claude Cowork, Cline, Codex, Crush, Cue, Cursor CLI, DeepSeek Harness, Devin, Doubao Work, Gemini CLI, GitHub Copilot CLI, Goose, Grok Bot, Grok Build, Hermes Agent, Instinct, Junie, Kilo Code, Kimi Code, Kiro, Lingguang, Manus, Muse, Muse Code, OpenClaw, opencode, Pi, Qwen Code, QwenWork, Roo Code, Tasks in Gemini, TeleAgent, TRAE, VT Code, WorkBuddy, Today |
| Context hints (5) | Bolt, Cursor (editor), Replit, Rork, Zed |
| Explicit declaration only (2) | hi, SandBase Harness |

Coverage and matching conditions are defined in [the specification](detect-agent.md).
Context hints describe an editor or workspace environment; they do not confirm
active agent execution. Every listed product can also be explicitly declared.

Read [product metadata](detect-agent.md#product-metadata) to obtain descriptions and official sources by canonical ID.

Choose one of the two tasks below and **paste its prompt into your agent**. The
agent follows the linked workflow, reads the rules, does the work, and verifies
the result. You do not need to study the rule tables or choose an SDK.

[中文说明](README.zh-CN.md)

## 1. Let an agent implement detection in your project

Use this in the project that needs detection. Your agent implements the
specification in **your project's language and conventions** and tests that
implementation against the shared cases.

```text
Implement agent-environment detection in my current project.
Read https://github.com/ai-shifu/detect-agent and follow docs/implement-detection.md
from a single pinned commit. Read the full specification and conformance cases
at that same commit. Use this project's language and conventions, integrate the
detector, and run all shared cases through the implementation you add here.
If detection is wrong, follow docs/diagnostics.md to locate and repair the cause.
Keep environment values private, add no runtime network dependency, and report
the source commit, changed files, actual test results and any coverage limits.
```

The result is working code and tests in your project, with a recorded source
version. [Agent workflow →](docs/implement-detection.md)

## 2. Let an agent contribute its own recognition signals

Use this inside the agent product whose recognition you want to improve. It
checks existing coverage, investigates real signals, and proposes a change to
**this repository** when the evidence supports one.

```text
Help detect-agent.md recognize the agent product running this task.
Read https://github.com/ai-shifu/detect-agent and follow docs/contribute-agent.md
from a single pinned commit. Use your actual command environment to check the
existing rule, and gather evidence for any missing or incorrect signals.
If detection is wrong, follow docs/diagnostics.md to locate and repair the cause.
If a rule needs changing, prepare and verify a minimal change in a separate
checkout of that repository and open a pull request. Otherwise report the
verified result and coverage limits. Keep environment values private and leave
main unmerged.
```

The result is a verified coverage report or an evidence-backed PR. Recognition
that already works does not need a new rule. [Agent workflow →](docs/contribute-agent.md)

## How it works

[Specification 0.1.15](detect-agent.md) covers **46 canonical product IDs**. It
defines declarations, ordered runtime rules, context hints and exact matching
semantics. Detection describes environment context; it does not authenticate
the immediate caller.

Known declarations can include a version suffix. Optional diagnostics retain
all runtime and context matches without exposing their values; the
[match matrix](conformance/matches.json) checks intended overlaps and foreign
matches hidden by a correct winner. Core detection does not inspect process trees.

The specification and [synthetic cases](conformance/cases.json) can be read with
an agent's normal tools. A consuming implementation needs no SDK or runtime
connection to this repository. Agents pin a source commit when they start, so
rules and cases stay reproducible.

## Product metadata

Product names, English and Chinese descriptions, official sources and review
dates are defined in the specification's [product metadata](detect-agent.md#product-metadata),
keyed by the same canonical IDs as the recognition rules. Descriptions prefer the
official product repository's GitHub About text when available, with official
product pages as fallbacks. Implementers can embed
this table locally and look up the detected ID to obtain its description.

The development tools read the specification directly and return JSON:

```sh
python3 scripts/check.py agent-info --id codex
python3 scripts/check.py export-metadata > agent-metadata.json
```

Use exports to generate a table in your project's language at development time.
The optional metadata lookup returns null for unknown IDs and remains separate
from the two-field detection result. Production lookup requires no network or
Python dependency. See the [implementation workflow](docs/implement-detection.md#provide-product-metadata-when-needed).

## Acknowledgments

Thank you to the maintainers and contributors of these open-source projects for
sharing recognition rules, agent signals, evidence and design ideas that informed
this specification and its diagnostics:

- [Hugging Face · huggingface.js](https://github.com/huggingface/huggingface.js) — public agent harness registry.
- [Vercel · detect-agent](https://github.com/vercel/detect-agent) — shared detection rules and the `AI_AGENT` naming convention.
- [Together · detect_agent](https://github.com/togethercomputer/detect_agent) — Python port and rule-evaluation reference.
- [Expo · agent-cli-detector](https://github.com/expo/agent-cli-detector) — runtime signals and extensible detection strategies.
- [am-i-vibing](https://github.com/ascorbic/am-i-vibing) — execution-environment classification and recognition signals.
- [uarix · agent-harness-detector](https://github.com/uarix/agent-harness-detector) — investigation leads for additional desktop and hosted products.
- [ai-agent-detect](https://github.com/agent-detect/ai-agent-detect) — evidence records, all-match diagnostics and cross-detector tests.

The [specification's references](detect-agent.md#8-evidence-coverage-and-references)
record the adopted signals, reviewed snapshots and their coverage limits.

[Agent entry point](AGENTS.md) · [Diagnostics and repairs](docs/diagnostics.md) ·
[Contribution requirements](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

Original content is [MIT licensed](LICENSE). Referenced projects retain their
own licenses and attribution.
