# AI Coding Rules — template setup

This is the **uninitialized multilingual template**, not an initialized project. Do not implement business features before setup and index approval. No shell runtime or installer is required: an agent with repository read/write access performs these steps. If write access is unavailable, report that and do not claim completion.

## Choose a working language

- English: `en` — Initialize this project in English.
- 简体中文: `zh-CN` — 使用简体中文初始化本项目。
- 繁體中文: `zh-TW` — 使用繁體中文初始化本專案。
- Español: `es` — Inicializa este proyecto en español.
- 日本語: `ja` — 日本語でこのプロジェクトを初期化してください。

If no language is explicitly chosen, ask once. An explicit request to initialize in a language authorizes the template-only cleanup below. Never infer authorization from the user's language.

## Bootstrap (once per new project)

1. Confirm the target repository is the user's project, not the upstream template (TaoJinGe/ai-index-protocol-template or TaoJinGe/ai-coding-rules, including a local clone used for template maintenance). For upstream maintenance, preserve all translations, follow the applicable rules in languages/en/RULES.md and maintain language parity; do not run setup or invent business indexes. If the target is unclear, stop before edits.
2. Check the working tree and existing files. Read only the selected `languages/<locale>/AGENTS.md`, `languages/<locale>/RULES.md` and the corresponding README listed below. Verify both rule files are complete, have matching locale/version markers and contain no placeholders except project properties. If missing or inconsistent, stop; do not synthesize replacements.
3. Copy the selected AGENTS.md to the root and selected RULES.md to docs/RULES.md. Do not overwrite existing customized rules or README without explicit approval. The selected README may become a single-language starter README (remove template language links and upstream-only usage steps, retain a truthful project introduction; never invent project facts). If a real project README exists, preserve it. Record actual project properties in RULES.md as known; leave unknowns pending.
4. Verify the copies and resolve local links before cleanup. Delete ONLY unmodified template-owned files listed here: languages/{en,zh-CN,zh-TW,es,ja}/{AGENTS.md,RULES.md}, README.zh-CN.md, README.zh-TW.md, README.es.md, README.ja.md. Keep the new root AGENTS.md, docs/RULES.md, README.md, LICENSE and all index/TODO/design directories. Remove empty language directories only. Before deleting, verify the files are still template copies (compare against the original template/version or known pre-setup content); preserve and report unknown/modified files. Do not use a recursive wildcard deletion, touch user translations or rewrite Git history.
5. Re-read the installed root AGENTS.md and docs/RULES.md. Follow their first-index bootstrap, only build true indexes and a real setup TODO, report results and wait for user approval before business development. Empty projects legitimately have no business flows. On reruns, if installed rules exist, do not repeat language cleanup; resume unfinished setup safely, checking remaining files. If state is ambiguous, report it instead of overwriting.

README mapping: en → README.md; zh-CN → README.zh-CN.md; zh-TW → README.zh-TW.md; es → README.es.md; ja → README.ja.md. For non-English setup, read the selected README before replacing root README; preserve customized content.

GitHub copies template files as-is; it does not run setup automatically. Agents that do not discover AGENTS.md automatically must be explicitly instructed to read it (e.g. Claude Code). No Git commit, push, deployment or release without applicable authorization.
