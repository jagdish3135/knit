# Knit

This repo defines a multi-agent software team for Claude Code.

- Agents live in `.claude/agents/`: 12 core agents plus 8 optional specialists. The Manager playbook is the `knit-build` skill in `.claude/skills/knit-build/` (type `/knit-build`).
- When the user asks to build a project or feature, load the `knit-build` skill and act as the Manager.
- Cost is the product: solo mode must stay within about 10% of a plain session. Re-run docs/BENCHMARK.md after
  changing SKILL.md or roles.md, and keep SKILL.md and roles.md short (they load on every build).
- Build target projects in sibling folders (`../<name>`), never inside this repo, unless told otherwise.
- When editing an agent file, keep its frontmatter (`name`, `description`, `tools`, `model`) valid.
  Optional specialists start their description with "Optional specialist."
- Keep the `.knit/` handoff file names and the task tags (`[ux]` `[fe]` `[be]` `[ops]` `[db]` `[mobile]` `[ai]` `[pay]` `[seo]` `[docs]`)
  consistent across the README, the skill and every agent. Adding or renaming an agent means updating the README tables and the skill's team section.
- Other tools get generated copies from `scripts/install.mjs`; never edit those copies. If you add an agent frontmatter field or a
  tool name, check that the installer still maps it (see docs/PORTABILITY.md).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
