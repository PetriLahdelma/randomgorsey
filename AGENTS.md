# AGENTS.md

Project instructions for coding agents are in [CLAUDE.md](CLAUDE.md): stack, layout, commands, CI and conventions. Read it before working here. The shared cross-project memory contract is below.

<!-- LLM-WIKI:START -->
## Cross-project LLM-wiki

This repo participates in the shared LLM-wiki at `~/SAPDevelop/llm-wiki`.

Read before non-trivial work:
- Start with a compact project memory packet: `~/SAPDevelop/llm-wiki/wiki/tools/llm-wiki-context.mjs --project "randomgorsey" --query "<task or topic>"`.
- For broader retrieval, search adjacent concepts with `~/SAPDevelop/llm-wiki/wiki/tools/qmd-query.sh "randomgorsey <task or topic>"`.
- Open relevant pages under `~/SAPDevelop/llm-wiki/wiki` before deciding.

Capture at the end of a task when one of these happened (one capture per trigger):
- a PR merged with a decision or its reason (`--kind decision`);
- a problem or gotcha cost more than about 15 minutes (`--kind gotcha`);
- you saw a pattern that also shows up in another repo (`--kind pattern`);
- a release, migration or infrastructure change landed (`--kind decision`).

Command: `~/SAPDevelop/llm-wiki/wiki/tools/llm-wiki-capture.mjs --project "randomgorsey" --kind <kind> --title "<title>" --summary "<what changed and why>"`.
Never capture secrets, personal data, raw logs or transient TODOs. Do not edit compiled wiki pages from this repo; the wiki's ingest pass files captures into pages.
<!-- LLM-WIKI:END -->
