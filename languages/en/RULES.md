# AI Coding Rules — project rules

<!-- AI Coding Rules v2.0 | locale: en -->
Sections 0–8 are mandatory for project edits. Sections 9–13 apply only to the relevant project properties and task. AGENTS.md is the execution entry, not a second rule source. No rule authorizes an action outside the user's request.

## 0. Project properties and applicability

| Property | Value | Scope |
| --- | --- | --- |
| Working language | English | Internal docs, indexes, TODO |
| Project type | Pending | Pending |
| SEO | Pending | Pending |
| New-tab navigation | Pending | Pending |
| Public README localization | Pending | Pending |
| Installer releases | Pending | Pending |
| Automatic software updates | Pending | Pending |

- Record actual properties after first index setup and before business development. Types may include website, desktop, mobile, server, library, CLI or other; multiple types are allowed.
- Set each optional property to enabled, disabled, partially enabled (specify area), not applicable or pending. Do not assume from technology alone; HTML/WebView does not imply SEO.
- Read properties before changes; check applicability afterwards. Ask only about unknown properties that affect the current task. Do not enable unknown optional features or block unrelated work.
- Change established properties only on explicit user request. Template upgrades must preserve real project properties and project-specific extensions.
- Internal documentation uses the selected working language; public documentation and UI localization are independent. No mandatory translation of internal docs.

## 1. Scope, navigation and change workflow

- Objective: precise navigation, small changes, bounded context, preserved functionality and persistent project knowledge.
- Before editing: read mandatory rules and applicable optional sections; resume related TODO; use relevant ROOT_MAP → TREE_MAP and FLOW_ROOT_MAP → FLOW_TREE; read relevant design docs.
- Determine affected files, FLOW_IDs, new/deprecated flows, interfaces, data/state/permissions, common areas, build/deployment and other dependencies. Read the minimum necessary source, expanding along actual references as needed; no fixed file-count limit.
- Define proportionate product/technical changes and acceptance before coding. Create/update TODO before business edits. For larger or risky changes explain scope, reasons, migration and verification, and obtain needed approval.
- Modify only the required scope; verify individual changes and regression risks; update affected indexes/designs/comments; run applicable checks; tick verified TODO items; archive and report.
- No unnecessary whole-repository source reads, opening all index files, repeated reading of unchanged known content, or broad refactoring as a side effect. Targeted search, directory listing and programmatic metadata traversal are allowed; do not dump full source into the agent context.
- First setup, authorized global audit or necessary dependency analysis may require broader reading; justify scope and use incremental/filtered results.
- If rules are missing/unreadable, stop edits and report. If indexes are empty/missing, only bootstrap real indexes and setup TODO; do not edit business code. Record unknowns, do not invent. After reporting, wait for user approval before development. An empty project has no fictitious flows; note the actual empty state. Repair only missing parts when appropriate.
- Explicit requests for full adoption/refactoring include real index setup, assessment of all in-scope editable files for size/responsibility, agreed structural changes and verification; do not claim full compliance after merely creating maps. First setup alone never authorizes refactoring.

## 2. File maps: ROOT and TREE

- docs/root/ROOT_MAP_*.md: first-level navigation to real directories, important files and relevant TREE maps. Split by actual areas; avoid overlapping ownership among ROOT maps.
- docs/tree/<path>.md: detailed map for one real directory; use an unambiguous path-based name. Create when a directory has more than five files, is complex or frequently changed; split large maps by real subareas and keep navigation. Do not mix unrelated directories.
- ROOT_MAP and TREE_MAP each have a 300-line maximum; split by responsibility/coverage, not arbitrary duplication.
- Every entry must include an actual file/directory path, a short specific natural-language responsibility, location within the module and necessary impact note. ROOT can summarize directories; TREE lists actual files/subdirectories within its coverage. Keep actual coverage explicit; do not imply all files require a TREE record.
- Include links or paths to child maps. Use consistent parseable entries, e.g. a bullet with backticked repository-relative path, then responsibility and impact. Legacy formats may be retained; document parser conventions before automating.
- For files involving functional actions, APIs, data or state include related FLOW_ID references. Do not duplicate full flow chains in file maps.
- Mark high-impact files: shared styles/themes/templates/regions, routing/entry points, configuration, build/deploy, service interfaces, credential readers and third-party integration.
- New, deleted, moved, renamed or repurposed files require relevant map updates. Maps must reflect real files; never fabricate structures or fill maps with bare paths.
- Exclude dependencies, generated artifacts, temporary files and other documented out-of-scope items as appropriate. Empty placeholder directories are not business modules.
- Preserve actual project layout; do not create framework-style folders or move existing files merely to match an example. Explain reasons, affected files/build/deploy, index updates and verification; obtain approval for directory migration.

## 3. Functional maps: FLOW_ROOT and FLOW_TREE

- docs/flow-root/FLOW_ROOT_MAP_*.md: navigation by real functional domain, scope, corresponding FLOW_TREE, major entry points and high-impact notes.
- docs/flow-tree/*.md: actual functional chains; group by domain, split by meaningful subdomains, each file ≤ 300 lines. FLOW_ROOT maps also ≤ 300 lines.
- Each flow has one unique stable definition of FLOW_ID (uppercase English plus number, e.g. ITEM_SAVE_001); references may repeat. Do not reuse deprecated IDs.
- Each flow records the following fields, using N/A or pending with reason where genuinely inapplicable/unknown: FLOW_ID, name, entry (page/command/event etc.), trigger, client file, client function/event, API/server entry, server core files, data impact, state changes, related FLOW_IDs, risk, verification, status.
- Applicable fields must describe actual behavior; plans are explicitly marked planned, never presented as implemented. Non-UI projects use their real entries, not invented frontend/backend fields.
- Before changing an action, route, command, form, link, popup, upload/download, authentication, save/delete, API, data, state, administration or other flow, inspect its map and linked flows; identify affected interfaces, dependencies and verification.
- Update relevant four maps after changes to files, entry points, behavior, API, data/state, permissions, links or relationships. A purely local edit with no map change needs only confirmation, not pointless rewrites.
- Preserve obsolete flow records with status deprecated, replacement FLOW_ID (or none), and reason. Historic paths may remain as historical references, not live dependencies.
- Do not treat a relationship map as the product or architecture specification.

## 4. Code responsibility and file size

- Keep each source file cohesive, with a clear primary responsibility; avoid unrelated functions, high coupling, duplicated logic and hidden side effects.
- Prefer independent modules for complex or reusable components, actions, API handlers, state and data processing; simple controls can stay within their owning component. Do not split every button or ban all UI/logic co-location; follow framework conventions and actual separation of concerns.
- For AI-editable source, aim at ≤ 300 physical lines including comments and blanks. At 301–500 lines assess responsibility and whether splitting helps. Above 500 lines normally split by responsibility; a justified exception may be retained when the language/framework or coherent logic warrants it.
- Record justified exceptions and any stack-specific thresholds in project technical notes/configuration; keep checker settings consistent. Do not silently relax them.
- Never compress code, remove useful comments or mechanically cut files to meet a number. Preserve behavior and clear dependencies; avoid cyclic dependencies. Existing oversize files are not permission for unrelated refactoring.
- Generated output, vendor code and lockfiles are excluded from ordinary source-size limits; do not manually modify generated or third-party artifacts. If only an artifact is available, report the limitation and obtain explicit approval for a necessary exception.

## 5. Human-readable design and comments

- docs/design/README.md is the project knowledge entry; docs/design/product/README.md and docs/design/technical/README.md are category navigation. Generate after setup approval as real requirements emerge; no preset business modules.
- Product: goals, users/use cases, requirements, behavior, business rules, boundaries, decisions/reasons, acceptance and status. Research/competitor analysis is optional, not a prerequisite for every task.
- Technical: architecture, module responsibilities, reusable infrastructure, implementation principles, alternatives/trade-offs, interfaces, data, algorithms/formulas, constraints, exceptions, risks and verification as applicable.
- Independent domains use directories with README navigation; complex subdomains may nest; independent topics use files, simple details use sections. Aim for ≤ 300 lines per design document; split by topic, not mechanically.
- Use plain language and enough detail for a new human or agent to understand why and how, not just a list of paths. Link related design topics, real paths, FLOW_IDs and tests where useful; keep one current authoritative description per topic.
- Distinguish planned, in progress, implemented and deprecated; never fabricate details. New or materially changed functions require proportionate product and technical design before implementation; small fixes need only check and update affected design.
- Sync affected design when requirements, behavior, paths, decisions or implementation change. When code and design disagree, investigate; do not silently legitimize a bug or overwrite a requirement. Preserve decision history in Git, not duplicate “final/fixed” docs.
- Keep meaningful local comments near code (intent, contracts, parameters/returns, unusual decisions); update them with code. Use existing extractors for deterministic API/schema/reference docs when worthwhile. Do not manually duplicate extractable facts. Generated, fully reproducible docs may be ignored by Git if generation and source are documented; authoritative rationale, indexes and tasks remain tracked.
- Read only relevant knowledge documents in new sessions; do not dump the whole knowledge base.

## 6. TODO and completion

- docs/todo/ holds open tasks; docs/todo/completed/ archives finished tasks. Create directories if missing; no other TODO subdirectories. No fabricated tasks.
- Simple task: one Markdown file; medium: grouped phases; large: parent and child files with unique IDs across active and archive (e.g. 001, 002-01). Link parent/child by relative paths; avoid unbounded nesting.
- Before changes, resume relevant existing tasks, confirm actual progress and record goal, steps, dependencies and acceptance. Each checklist item uses one line with - [ ] or - [x]. Simple work stays simple.
- Tick immediately after completing and verifying the item; parent items only after all linked work passes. Keep blockers unchecked with reason; update when requirements change. Do not mark placeholders or untested claims complete.
- After required verification and index/design sync, archive completed tasks without overwriting or deleting history; fix parent/child links and related indexes. Check archive structure after moving.
- Track TODO with code/maps/design in Git (public or private); push only when authorized. No secrets, private personal/business information or sensitive unfixed vulnerability details; review TODO and Git history before any authorized public conversion. Never change visibility unilaterally.
- If commit/push is unavailable, retain local progress and report.

## 7. Automated checks and tool lifecycle

- Prefer deterministic tools for mechanical checks; the agent interprets anomalies and verifies semantics. Reuse existing linters, tests, build tools and checkers first; create a project-specific script only for recurring checks with practical benefit. No prescribed runtime, script directory or tool dependency.
- Applicable checks: file sizes, index coverage/invalid paths/duplicate ownership, unique FLOW_ID definitions and valid references, local document links, TODO ID/archive/checklist consistency, secret detection, diff scope, invalid/cyclic dependencies, syntax/types, tests/build. Optional checks in sections 9–13 follow project properties.
- Compare actual paths and declared coverage, not all filesystem files blindly; distinguish directory summaries from entries, references from definitions, and deprecated/historical links from live ones. Honor documented exclusions and justified exceptions. A reported difference is not proof of a bug or a mandate to restore/delete a file.
- Checkers default to report-only; no automatic fixes, deletion, broad scans by the agent, or secrets in output. Use concise actionable results; do not dump full source. AI investigates, updates the appropriate code/docs, and reruns affected checks.
- Validate new or changed checkers against known normal, abnormal and excluded cases (e.g. add/remove/rename with and without map updates, duplicate ID, valid repeated reference, deprecated flow, exempt file); compare expected and observed results. Document coverage, limitations and invocation; do not claim exhaustive correctness.
- Keep reusable scripts/tests/config tracked in Git and indexed; reuse rather than regenerate. Discover actual paths dynamically; do not hardcode business file lists unless a justified explicit allowlist. Centralize thresholds/exclusions where possible. When rules, formats, structure or stack change, assess and update scripts/config/tests. Remove obsolete tooling only after verifying no dependency; disposable one-off scripts may be removed.
- Trigger checks by changes/risk, not fixed time/count: local checks at logical milestones; necessary checks at task completion and before commit, reuse still-valid results; complete applicable validation before authorized release. Skip unrelated code checks for docs-only changes. Prefer incremental checks of changed files and affected dependencies; run full scans/tests when necessary, including baseline setup or global consistency. A tool traversing metadata is not an agent reading all source.
- Checks do not replace business acceptance, manual review or security judgment. If a required check cannot run, report exactly why and what remains unverified.

## 8. Change boundaries and reporting

- Do not unilaterally rewrite whole pages, introduce frameworks/large dependencies, migrate layout, remove compatibility, alter existing selectors/fields/API paths, shared behavior, SEO/analytics/ads, project properties, generated artifacts or third-party directories. Explain reason, impact, verification and get necessary approval.
- Never hardcode real credentials, keys, tokens or passwords; keep production/private endpoints, debug information, sensitive balance/price/task IDs or temporary private URLs out of public frontends, docs and commits. Use safe configuration and access controls; do not expose secrets in logs.
- Mark shared styles/templates, interfaces, routing, permissions, data changes and build/deploy as high impact. Preserve existing behavior outside requested scope; do not overcomplicate simple tasks.
- Report changed files and purpose, shared/visual/interaction effects, API/data/SEO/build effects (if applicable), four-index and design synchronization, TODO progress/archive, file-size exceptions/responsibility assessment, actual checks/results and remaining risks, project-property applicability, commit/push status. Do not claim checks not run.
- No unauthorized formal release, Git push, destructive cleanup or visibility change.

## 9. Frontend and shared UI (when applicable)

- Identify source page, shared/private template, shared/private style/script, or generated output before editing. Shared styles, theme variables, layout, navigation/header/footer/sidebar, dialogs, forms, uploads, history, API configuration, language switches/cards/buttons and reusable areas have wider impact; mark and explain affected pages.
- Prefer page-private styles for local changes; shared styles only for semantically consistent reuse. Do not pollute shared styles for one page or alter selectors without checking script/template/external dependencies.
- Do not change shared DOM hierarchy, class/id/data-* attributes, field names, button meaning/target, compatibility or embed private content in shared templates without approval.
- Preserve visual style, mobile layout, dialogs, upload, history, API configuration, field names/parameters/submit paths, navigation and consistent behavior across existing languages; verify affected variants.
- New-tab navigation only for enabled areas that need the original page preserved. Ordinary navigation, login/register, anchors, tabs, dialogs and continuous flows keep existing behavior; no forced new tab for non-enabled areas. Use noopener for new tabs (e.g. rel="noopener"); preserve targets and language consistency. Not an SEO tactic.

## 10. SEO (when enabled)

- Public content intended for indexing: appropriate title, description, semantic H1, canonical, hreflang where language variants exist, sitemap, robots and suitable structured data. Verify access, crawlability, links and indexing scope.
- Internal systems, authenticated workspace, software UI and pure APIs normally do not need SEO. Do not add SEO config to non-target areas; normal accessibility/security/title semantics remain applicable.
- For publicly accessible pages not intended for indexing use noindex as appropriate; protect private data with authentication/access control. robots/noindex are not security.
- Do not change SEO fields, indexing strategy, analytics/ads without authorization. Explain affected pages/search representation and verification. Use automated URL/metadata checks where practical.

## 11. Backend, build and interfaces (when applicable)

- Separate local administration, build tools, frontend and business backend responsibilities where present; separate unrelated build, UI, API, configuration, data processing and third-party integrations. Follow actual architecture; do not force extra layers.
- Apply section 4 to large modules; protect contracts, data/state and permissions. Verify relevant API paths, parameters and response structures, migrations and builds; do not expose sensitive data.
- Use actual source and build processes; do not edit vendor/generated outputs by default.

## 12. Public GitHub README localization (only when enabled)

- Public project docs are independent from the internal working language. Agree on supported languages and one source of truth; if using the five-language convention: README.md (chosen base), README.en.md, README.zh-CN.md, README.zh-TW.md, README.es.md, README.ja.md as applicable, no duplicate base language. Existing projects may keep their own names.
- Keep navigation order and relative links consistent, mark current language, sync feature/install/use/config/security content from the chosen base, check links and missing translations. Do not change software UI languages merely because README is translated.
- The upstream AI Coding Rules template itself maintains five complete translations; derived projects do not inherit a requirement to maintain five.

## 13. Release and automatic updates (only when enabled and authorized)

- Use SemVer and vX.Y.Z tags for installer releases. Upon explicit release authorization, prefer GitHub Actions for tests/build/package/verification/release when appropriate. A normal commit is not release approval.
- If CI quota/service fails, use an available equivalent local native environment, Docker or other suitable build environment, preserving the same checks. Upload verified artifacts to GitHub Releases as authorized; never skip checks or claim success if blocked. Report concrete blockers. Create/push formal tags only with release authorization.
- Build only supported OS/CPU combinations. Put installers in Release Assets, not Git source history. Release notes cover features, fixes, improvements, downloads, install/update and security; provide direct real asset links categorized by supported OS/architecture and installer/portable formats, with recommended versions when applicable.
- When public release localization is enabled, prepare localized notes under docs/releases/vX.Y.Z/ before tagging, link to the same tag and back to official release; use ordinary links, not unsupported native language switching or custom JS.
- Generate/upload SHA256SUMS.txt; verify version, tag, names, checksums, links and actual test/build/release. No false success; protect signing keys/tokens, avoid changing visibility, account for private download authorization and CI permissions/costs; never embed private tokens in client.
- Automatic update, if enabled, uses appropriate stack and trusted release source, verifies signatures and integrity, distinguishes package signing from OS code signing, preserves old version on failure and protects user data/config/credentials. No fake signing claims.
- Websites, servers, libraries and other projects without installer/update needs skip these clauses.
