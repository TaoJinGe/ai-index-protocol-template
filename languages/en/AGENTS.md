# Project instructions — AI Coding Rules

<!-- AI Coding Rules v2.0 | locale: en | initialized rules -->
- Before any project edit, read docs/RULES.md sections 0–8 (mandatory), and only applicable sections 9–13. If missing or incomplete, stop edits and report; do not invent replacement rules.
- Check relevant open TODOs; use ROOT_MAP and TREE_MAP to locate files, FLOW_ROOT_MAP and FLOW_TREE for functional dependencies; read relevant design documents. Prefer the minimum necessary source; expand along dependencies only as needed.
- If indexes are empty or missing, the first task is real index setup and its TODO only. Inspect actual structure; do not invent files/flows or modify business code. An empty project can have no flows. Report and get approval before business development. If only a part is missing, repair that part, not the entire project.
- Before editing: identify impact, relevant FLOW_IDs, project properties, risk and acceptance; prepare/update TODO. New or materially changed functions need proportionate product and technical design. Ask before broad or unauthorized changes.
- After editing: verify changed behavior and affected dependencies, sync relevant four indexes and design docs, run applicable automated checks, tick verified TODO items, archive completed tasks and report unresolved risks. Reuse valid checks; no false success.
- No needless repository-wide source reads, repeated scans, unrelated refactors, invented indexes, hardcoded secrets or unauthorized release/push. Follow file size and responsibility guidance in RULES.md, not a fixed file-count limit.
- Keep this project's working language (English) unless the user explicitly changes it. Project UI and public documentation localization are separate choices.
