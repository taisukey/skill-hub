# CATALOG — Starred Agent Skills

GitHub Starred から SKILL.md を含むリポジトリだけを抽出し、分類したカタログ。
生成: build_catalog.py / 元データ: catalog.json

## 専用スキル集（導入候補）（26 repos）

### [mattpocock/skills](https://github.com/mattpocock/skills) — 39 skills ★352655 · MIT
> 実務エンジニアリングのスキル集（2026-11-25 振分：grilling・wizard のみ部品取り導入、残り断捨離）
Skills for Real Engineers. Straight from my .agents directory.
- **ask-matt** (`skills/engineering/ask-matt`) — Ask which skill or flow fits your situation. A router over the skills in this repo.
- **code-review** (`skills/engineering/code-review`) — Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standard
- **codebase-design** (`skills/engineering/codebase-design`) — Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module'
- **diagnosing-bugs** (`skills/engineering/diagnosing-bugs`) — Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug t
- **domain-modeling** (`skills/engineering/domain-modeling`) — Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or edi
- **grill-with-docs** (`skills/engineering/grill-with-docs`) — A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as 
- **implement-spec** (`skills/engineering/implement-spec`) — Implement the result of /to-spec and /to-tickets in code.
- **implement** (`skills/engineering/implement`) — Implement a piece of work based on a spec or set of tickets.
- **improve-codebase-architecture** (`skills/engineering/improve-codebase-architecture`) — Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill throug
- **pr** (`skills/engineering/pr`) — Use when writing a PR body.
- **prototype** (`skills/engineering/prototype`) — Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whe
- **research** (`skills/engineering/research`) — Investigate a question against high-trust primary sources and capture the findings as a Markdown fil
- **retro** (`skills/engineering/retro`) — Conduct a retrospective on a coding session.
- **setup-matt-pocock-skills** (`skills/engineering/setup-matt-pocock-skills`) — Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, a
- **tdd** (`skills/engineering/tdd`) — Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions 
- **to-spec** (`skills/engineering/to-spec`) — Turn the current conversation into a spec and publish it to the project issue tracker: no interview,
- **to-tickets** (`skills/engineering/to-tickets`) — Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring 
- **triage** (`skills/engineering/triage`) — Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if n
- **wayfinder** (`skills/engineering/wayfinder`) — Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets
- **wizard** (`skills/engineering/wizard`) — Generate an interactive bash wizard that walks a human through steps only they can perform. Use when
- **claude-handoff** (`skills/in-progress/claude-handoff`) — Hand the current conversation off to a fresh background agent that picks up the work immediately.
- **ea** (`skills/in-progress/ea`) — Your executive assistant: hand it anything, it remembers what it learns, and you never manage its co
- **loop-me** (`skills/in-progress/loop-me`) — Grill me about specs for the workflows I want to build, within this workspace.
- **perfect-docs** (`skills/in-progress/perfect-docs`) — The target state for a library's documentation site: quick starts, Learn, Guides and Reference, one 
- **setup-ts-deep-modules** (`skills/in-progress/setup-ts-deep-modules`) — Wire dependency-cruiser into a TypeScript repo so each package is a deep module, with implementation
- **software-factory** (`skills/in-progress/software-factory`) — Shared language for designing a software factory: the tasks it runs and the services it plugs into.
- **writing-beats** (`skills/in-progress/writing-beats`) — Writing, exploit; assemble raw material into a journey of beats, grounding each term before a beat l
- **writing-fragments** (`skills/in-progress/writing-fragments`) — Writing, explore: mine raw fragments, no structure yet.
- **writing-shape** (`skills/in-progress/writing-shape`) — Writing, exploit: shape raw material into an article, paragraph by paragraph.
- **git-guardrails-claude-code** (`skills/misc/git-guardrails-claude-code`) — Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D, etc.
- **migrate-to-shoehorn** (`skills/misc/migrate-to-shoehorn`) — Migrate test files from `as` type assertions to @total-typescript/shoehorn. Use when user mentions s
- **scaffold-exercises** (`skills/misc/scaffold-exercises`) — Create exercise directory structures with sections, problems, solutions, and explainers that pass li
- **grill-me** (`skills/productivity/grill-me`) — A relentless interview to sharpen a plan or design.
- **grilling** (`skills/productivity/grilling`) — Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test 
- **handoff** (`skills/productivity/handoff`) — Compact the current conversation into a handoff document for another agent to pick up.
- **teach** (`skills/productivity/teach`) — Teach the user a new skill or concept, within this workspace.
- **to-questionnaire** (`skills/productivity/to-questionnaire`) — Turn a decision you can't fully answer into a questionnaire for someone else to fill in.
- **wait-what** (`skills/productivity/wait-what`) — Stop. That last message did not land: re-pitch it.
- **writing-for-agents** (`skills/productivity/writing-for-agents`) — Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.

### [obra/superpowers](https://github.com/obra/superpowers) — 15 skills ★340714 · MIT
> 開発方法論のスキル集（2026-11-25 振分：TKY-OPS §7 と重複のため全断捨離）
An agentic skills framework & software development methodology that works.
- **brainstorming** (`skills/brainstorming`) — You MUST use this before any creative work - creating features, building components, adding function
- **diagnosing-superpowers** (`skills/diagnosing-superpowers`) — Use when a superpowers session went wrong and your human partner wants to know why — repeated work, 
- **dispatching-parallel-agents** (`skills/dispatching-parallel-agents`) — Use when facing 2+ independent tasks that can be worked on without shared state or sequential depend
- **executing-plans** (`skills/executing-plans`) — Use when executing an implementation plan in the current session as the implementer yourself — your 
- **finishing-a-development-branch** (`skills/finishing-a-development-branch`) — Use when implementation is complete, all tests pass, and you need to decide how to integrate the wor
- **receiving-code-review** (`skills/receiving-code-review`) — Use when receiving code review feedback, before implementing suggestions, especially if feedback see
- **requesting-code-review** (`skills/requesting-code-review`) — Use when completing tasks, implementing major features, or before merging to verify work meets requi
- **subagent-driven-development** (`skills/subagent-driven-development`) — Use when executing implementation plans with independent tasks in the current session
- **systematic-debugging** (`skills/systematic-debugging`) — Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
- **test-driven-development** (`skills/test-driven-development`) — Use when implementing any feature or bugfix, before writing implementation code
- **using-git-worktrees** (`skills/using-git-worktrees`) — Use when starting feature work that needs isolation from current workspace or before executing imple
- **using-superpowers** (`skills/using-superpowers`) — Use when starting any conversation - establishes how to find and use skills, requiring skill invocat
- **verification-before-completion** (`skills/verification-before-completion`) — Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - req
- **writing-plans** (`skills/writing-plans`) — Use when you have a spec or requirements for a multi-step task, before touching code
- **writing-skills** (`skills/writing-skills`) — Use when creating new skills, editing existing skills, or verifying skills work before deployment

### [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — 15 skills ★216351 · MIT
> 最小変更を旨とするスキル集（2026-11-25 振分：shortcut: マーカー前提で手元のコードに合わず全断捨離）
Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.
- **ponytail-audit** (`.openclaw/skills/ponytail-audit`) — Quality audit of the whole repo: bugs, security, real load, missing tests, speed, and what to delete
- **ponytail-debt** (`.openclaw/skills/ponytail-debt`) — Harvest every shortcut: comment into one debt ledger, so deferrals get tracked instead of forgotten.
- **ponytail-gain** (`.openclaw/skills/ponytail-gain`) — Show ponytail measured impact as a scoreboard: less code, less cost, more speed, from the agentic be
- **ponytail-help** (`.openclaw/skills/ponytail-help`) — Quick reference for ponytail's modes, skills, and commands. One-shot display.
- **ponytail-review** (`.openclaw/skills/ponytail-review`) — Quality review of a diff: bugs, security, real load, missing tests, speed, and what to delete. Each 
- **ponytail-task-to-pr** (`.openclaw/skills/ponytail-task-to-pr`) — A task in, a reviewed GitHub PR out: code, PR, then review rounds that fix every comment until nothi
- **ponytail** (`.openclaw/skills/ponytail`) — Lazy senior dev mode for any coding task: the smallest change that fully solves it, and a reply a bu
- **caveman** (`.`) — >
- **ponytail-audit** (`skills/ponytail-audit`) — >
- **ponytail-debt** (`skills/ponytail-debt`) — >
- **ponytail-gain** (`skills/ponytail-gain`) — >
- **ponytail-help** (`skills/ponytail-help`) — >
- **ponytail-review** (`skills/ponytail-review`) — >
- **ponytail-task-to-pr** (`skills/ponytail-task-to-pr`) — >
- **ponytail** (`skills/ponytail`) — >

### [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) — 1 skills ★162639 · Apache-2.0
Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.
- **graphify** (`skills/graphify`) — Use for any question about a codebase, its architecture, file relationships, or project content — es

### [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — 2 skills ★88919 · MIT
A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings
- **security-audit** (`bench/audit-variants/lean`) — Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and 
- **security-audit** (`skills/security-audit`) — Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and 

### [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — 1 skills ★85801 · MIT
> 直近30日の話題リサーチ
The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.
- **last30days** (`skills/last30days`) — Research the last 30 days; doctor diagnoses broken sources.

### [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — 1 skills ★82951 · MIT
> 図解デザイン
Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.
- **diagram-design** (`skills/diagram-design`) — Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machin

### [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) — 2 skills ★67094 · MIT
> ADHD 読み手向け出力整形（2026-11-25 振分：i-have-adhd を導入）
A skill to stop your coding agent from burying the answer. ADHD-friendly output.
- **i-have-adhd** (`.cursor/skills/i-have-adhd`) — Shape output for a reader with ADHD: lead with the next action, number multi-step work, restate stat
- **i-have-adhd** (`skills/i-have-adhd`) — Shape output for a reader with ADHD: lead with the next action, number multi-step work, restate stat

### [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — 7 skills ★59302 · MIT
Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.
- **defuddle** (`plugins/obsidian/skills/defuddle`) — Extract clean Markdown from HTML pages with Defuddle CLI.
- **json-canvas** (`plugins/obsidian/skills/json-canvas`) — Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. Use when wor
- **knap** (`plugins/obsidian/skills/knap`) — Render Markdown from templates and structured data using Knap CLI. Use when the user asks to apply a
- **obsidian-bases** (`plugins/obsidian/skills/obsidian-bases`) — Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when 
- **obsidian-cli** (`plugins/obsidian/skills/obsidian-cli`) — Interact with Obsidian vaults using the Obsidian CLI to read, create, search, and manage notes, task
- **obsidian-headless** (`plugins/obsidian/skills/obsidian-headless`) — Sync and publish Obsidian vaults from the command line with Obsidian Headless (`ob`), without the de
- **obsidian-markdown** (`plugins/obsidian/skills/obsidian-markdown`) — Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other O

### [vercel-labs/skills](https://github.com/vercel-labs/skills) — 5 skills ★44252 · MIT
The open agent skills tool - npx skills
- **pr-labeling** (`.automations/pr-labeling/skills/pr-labeling`) — Classify a skills CLI pull request from its description and patch, while respecting existing labels.
- **triage** (`.automations/triage/skills/triage`) — Identify focused, evidence-backed skills CLI bug fixes worth quuu's attention.
- **pr-labeling** (`.vc/automations/workflows/pr-labeling/skills/pr-labeling`) — Classify a skills CLI pull request from its description and patch, while respecting existing labels.
- **triage** (`.vc/automations/workflows/triage/skills/triage`) — Identify focused, evidence-backed skills CLI bug fixes worth quuu's attention.
- **find-skills** (`skills/find-skills`) — Helps users discover and install agent skills. Use when the user asks to find or install a skill, or

### [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) — 2 skills ★40582 · MIT
> 書籍 PDF をスキル化
Turn books and documents into structured, on-demand Agent Skills — ready to study, reference, and apply knowledge across AI agents.
- **book-to-skill** (`.`) — Converts books and documents into structured agent skills from local files (PDF, EPUB, DOCX, HTML, M

### [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — 9 skills ★36112 · ライセンスなし
Vercel's official collection of agent skills
- **vercel-composition-patterns** (`skills/composition-patterns`) — React composition patterns that scale. Use when refactoring components with
- **deploy-to-vercel** (`skills/deploy-to-vercel`) — Deploy applications and websites to Vercel. Use when the user requests deployment actions like "depl
- **vercel-react-best-practices** (`skills/react-best-practices`) — React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be 
- **vercel-react-native-skills** (`skills/react-native-skills`) — React Native and Expo best practices for building performant mobile apps. Use
- **vercel-react-view-transitions** (`skills/react-view-transitions`) — Guide for implementing smooth, native-feeling animations using React's View Transition API (`<ViewTr
- **vercel-cli-with-tokens** (`skills/vercel-cli-with-tokens`) — Deploy and manage projects on Vercel using token-based authentication. Use when working with Vercel 
- **vercel-optimize** (`skills/vercel-optimize`) — Use for Vercel cost and performance optimization on deployed projects, especially Next.js, SvelteKit
- **web-design-guidelines** (`skills/web-design-guidelines`) — Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check acc
- **writing-guidelines** (`skills/writing-guidelines`) — Review docs/prose for Writing Guidelines compliance. Use when asked to "review my docs", "check writ

### [abiosoft/colima](https://github.com/abiosoft/colima) — 1 skills ★32105 · MIT
> colima 利用スキル（M1 で利用中）
Container runtimes on macOS (and Linux) with minimal setup
- **colima** (`skills`) — >-

### [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) — 1 skills ★31880 · MIT
> 等角分解イラスト（Hermes 導入済み）
An agent skill for creating detailed, interactive isometric illustrations of real-world machines and complex systems. Generates polished SVGs with optional WebGL shaders and 3D effects.
- **anatomy** (`.`) — Build crafted, highly detailed, interactive isometric SVG figures that explain a technical idea as a

### [heydamir/unslop](https://github.com/heydamir/unslop) — 1 skills ★31779 · CC-BY-4.0
> UI の AI っぽさを取るスキル（導入済み）
A Claude skill that turns vibecoded, AI-looking UI into a designed interface
- **unslop** (`skills/unslop`) — Turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction f

### [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) — 2 skills ★30823 · MIT
> 文章の AI 痕跡掃除（2026-11-25 振分：nihongo・unslop と重複し断捨離）
A privacy-first app that strips AI watermarks from content you own.
- **clean-user-facing-text** (`skills/clean-user-facing-text`) — Clean and finalize authorized natural-language text intended for readers by auditing suspicious invi
- **remove-ai-marks** (`skills/remove-ai-marks`) — >

### [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) — 34 skills ★30038 · Apache-2.0
> スキル導入前のセキュリティスキャナ（門番として採用済み、同梱 skill-inspector）
Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.
- **skill-inspector** (`skills/skill-inspector`) — Review AI agent skills before installation using NVIDIA SkillSpector and source-aware semantic revie

### [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) — 9 skills ★29062 · MIT
> text-to-CAD プラットフォームのスキル群（2026-11-25 振分：cad サーバ前提のためスキル単体では入れない。プラットフォーム採用は別件判断）
Design physical products with AI
- **cad** (`skills/cad`) — Designs and edits 3D CAD - parametric parts, assemblies, mechanisms and 2D cut profiles, written as 
- **engineering-drawing** (`skills/engineering-drawing`) — Makes an engineering drawing of a part as a PDF, projected from its 3D geometry so the drawing follo
- **fea** (`skills/fea`) — Checks whether a part, or an assembly of bonded parts, is strong enough under its loads, as a linear
- **implicits** (`skills/implicits`) — Designs implicit models - shapes defined by a signed-distance field - and shows them live in the tex
- **pcb** (`skills/pcb`) — Designs, edits and reviews KiCad circuit boards and schematics (.kicad_pcb, .kicad_sch). Use for any
- **print3d** (`skills/print3d`) — Gets a part 3D printed - slices an .stl, .3mf or .obj into G-code with OrcaSlicer and, for a Bambu L
- **render** (`skills/render`) — Renders photoreal images and videos of a text-to-cad model, a STEP or an xbf with Blender - a hero s
- **robot-simulation** (`skills/robot-simulation`) — Writes and reviews robot and world descriptions (URDF, SRDF, MJCF) for ROS, MoveIt and MuJoCo. Use t
- **sendcutsend** (`skills/sendcutsend`) — Checks DXF and STEP files against SendCutSend.com's ordering guide, catalog and specs before an orde

### [firecrawl/anydoc](https://github.com/firecrawl/anydoc) — 1 skills ★24045 · MIT
> 文書→Markdown 変換（2026-11-25 振分：既存 documents と重複し断捨離）
Convert Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV, and PDF to clean Markdown. Built in Rust, with Node.js and Python bindings.
- **convert-documents-to-markdown** (`skills/convert-documents-to-markdown`) — Convert Word (.doc, .docx), PowerPoint (.ppt, .pptx), Excel (.xls, .xlsx), OpenDocument (.odt, .ods,

### [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) — 1 skills ★11834 · MIT
Agent skill that generates rich HTML pages or slide decks for diagrams, diff reviews, plan audits, data tables, and project recaps
- **visual-explainer** (`plugins/visual-explainer`) — Generate self-contained HTML visual explanations for systems, code changes, plans, data, and technic

### [backnotprop/pstack](https://github.com/backnotprop/pstack) — 63 skills ★8382 · MIT
> poteto のスキル集（2026-12-19 振分：sharpen は4問の型だけ採用し本体は入れない）
Use pstack with claude, codex, pi, antigravity - Skills and principles for rigorous AI-assisted engineering
- **reproduce-and-fix-issues** (`automations/benny/skills/reproduce-and-fix-issues`) — Reproduce triaged Slack bugs through a configured app-control adapter, verify existing fixes, and op
- **setup-benny** (`automations/benny/skills/setup-benny`) — Configure Benny and prepare its triage and repro automations. Use when installing Benny or changing 
- **triage-issue-reports** (`automations/benny/skills/triage-issue-reports`) — Triage Slack issue reports with one thread-only verdict, evidence review, cause-aware routing, track
- **architect** (`skills/architect`) — Sketch types, signatures, and module structure before code, then stay in the loop while implementati
- **arena** (`skills/arena`) — Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers i
- **automate-me** (`skills/automate-me`) — Use for \"automate me\", \"create/update/refresh my -mode skill\", \"turn/capture my preferences or 
- **benchmark-checklist** (`skills/benchmark-checklist`) — Vet a perf measurement (limiter, tuning, limits, errors, repeatability, relevance, and whether the w
- **blast-radius** (`skills/blast-radius`) — Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fa
- **bro** (`skills/bro`) — Restate the last message in plain human language, with no jargon.
- **correct** (`skills/correct`) — Find the mistakes agents keep repeating in this repo and make each one impossible. Try architecture 
- **create-formal-verification-skill** (`skills/create-formal-verification-skill`) — Generate a project-local skill that formally verifies the code where a bug costs the most and tests 
- **create-verification-skill** (`skills/create-verification-skill`) — Generate a project-local verification skill that drives your app the way a user does — any language,
- **figure-it-out** (`skills/figure-it-out`) — Design an auditable playbook when no narrower one fits: a large migration, an ambitious multi-part c
- **how** (`skills/how`) — Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership 
- **in-your-own-words** (`skills/in-your-own-words`) — Restate in your own words what you think the user's goals are and what problem they're trying to sol
- **interrogate** (`skills/interrogate`) — Use for \"interrogate\", \"adversarial review\", \"multi-model review\", \"challenge this\", \"stres
- **ketchup-video** (`skills/ketchup-video`) — Catch the user up like /ketchup, with a short subtitled video of slides for what happened and the wa
- **ketchup** (`skills/ketchup`) — Catch the user up on what changed in this chat since their last message, in plain words and small vi
- **maintain-formal-verification-skill** (`skills/maintain-formal-verification-skill`) — Bring a project's formal verification back in line with the code after the code changes: find the co
- **maintain-verification-skill** (`skills/maintain-verification-skill`) — Periodic pass that keeps a project's verification skill and feature map honest: parallel source read
- **make-bot-ui** (`skills/make-bot-ui`) — >-
- **no-comments** (`skills/no-comments`) — Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints.
- **no-prose** (`skills/no-prose`) — Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests,
- **poteto-help** (`skills/poteto-help`) — Guides users through pstack setup, /poteto-mode, and picking the skill, playbook, or principle for a
- **poteto-mode** (`skills/poteto-mode`) — poteto's agent style for concise, detailed responses, deliberate subagents, unslopped prose, simple 
- **principle-attack-the-premise** (`skills/principle-attack-the-premise`) — Apply when two or more fixes that share one premise have failed the same gate. Write the premise dow
- **principle-boundary-discipline** (`skills/principle-boundary-discipline`) — Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system bo
- **principle-build-the-lever** (`skills/principle-build-the-lever`) — Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the to
- **principle-encode-lessons-in-structure** (`skills/principle-encode-lessons-in-structure`) — Apply when you catch yourself writing the same instruction a second time, or notice a recurring corr
- **principle-exhaust-the-design-space** (`skills/principle-exhaust-the-design-space`) — Apply when facing a novel UI interaction or architectural decision with no precedent in the codebase
- **principle-experience-first** (`skills/principle-experience-first`) — Apply when product, UX, or feature-scope tradeoffs come up. Choose user delight over implementation 
- **principle-explain-the-number** (`skills/principle-explain-the-number`) — Apply before you measure, and before you trust, report, or act on a number you measured: a speedup, 
- **principle-fix-root-causes** (`skills/principle-fix-root-causes`) — Apply when debugging. Trace each symptom back to the first place the system went wrong and fix it th
- **principle-foundational-thinking** (`skills/principle-foundational-thinking`) — Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature 
- **principle-guard-the-context-window** (`skills/principle-guard-the-context-window`) — Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route
- **principle-laziness-protocol** (`skills/principle-laziness-protocol`) — Apply when refactoring, evaluating diff size, or tempted to add abstractions, layers, or signal thre
- **principle-make-operations-idempotent** (`skills/principle-make-operations-idempotent`) — Apply when designing commands, lifecycle steps, or processing loops that run amid crashes, restarts,
- **principle-migrate-callers-then-delete-legacy-apis** (`skills/principle-migrate-callers-then-delete-legacy-apis`) — Apply when introducing a new internal API while old callers still exist. Migrate callers and delete 
- **principle-minimize-reader-load** (`skills/principle-minimize-reader-load`) — Apply when reviewing or shaping code that's hard to trace. Count layers between question and answer,
- **principle-model-the-domain** (`skills/principle-model-the-domain`) — Apply when writing stateful logic, or when code branches a lot or repeats a shape assumption across 
- **principle-never-block-on-the-human** (`skills/principle-never-block-on-the-human`) — Apply when tempted to ask 'should I do X?' on reversible work.
- **principle-outcome-oriented-execution** (`skills/principle-outcome-oriented-execution`) — Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target 
- **principle-prove-it-works** (`skills/principle-prove-it-works`) — Apply after completing a task, before declaring done. Verify against the real artifact (run the feat
- **principle-redesign-from-first-principles** (`skills/principle-redesign-from-first-principles`) — Apply when integrating a new requirement into an existing design.
- **principle-separate-before-serializing-shared-state** (`skills/principle-separate-before-serializing-shared-state`) — Apply when concurrent actors might write to the same file, branch, key, or state object. Eliminate t
- **principle-sequence-verifiable-units** (`skills/principle-sequence-verifiable-units`) — Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits an
- **principle-subtract-before-you-add** (`skills/principle-subtract-before-you-add`) — Apply when sequencing an addition, refactor, or rewrite. Remove dead code, redundant validators, and
- **principle-test-behavior-not-implementation** (`skills/principle-test-behavior-not-implementation`) — Apply when you write, change, or keep a test. Assert what the code's users can observe, so that the 
- **principle-type-system-discipline** (`skills/principle-type-system-discipline`) — Apply when designing types, reviewing a function signature, or writing code in any statically-typed 
- **recall** (`skills/recall`) — Reconstruct your recent working context from your own chat history, live state, and the shared recor
- **reflect** (`skills/reflect`) — Mine the active transcript for durable learnings and route each to a concrete edit on an existing sk
- **reframe** (`skills/reframe`) — Teach the expert words for what the operator is building, borrow words from neighboring fields that 
- **setup-pstack** (`skills/setup-pstack`) — Configure which models pstack uses per role and at what reasoning budget. Detects your available mod
- **sharpen** (`skills/sharpen`) — Make a task deeper, not bigger, then rewrite the prompt. Use for /sharpen.
- **show-me-your-work** (`skills/show-me-your-work`) — Keep a reviewable decision trail for long-running or unattended work: a TSV log with one row per dec
- **statechart** (`skills/statechart`) — Check a TLA+ model with TLC or a Lean 4 proof and draw it as Mermaid. Report shortest bug paths for 
- **swarm** (`skills/swarm`) — Fan out N parallel workers, drain them, and return one report. Use for /swarm, 'swarm this', or para
- **tdd** (`skills/tdd`) — Use only when the user explicitly asks for TDD, a failing test, or a regression test, OR when the bu
- **teach** (`skills/teach`) — Explain a body of work plainly so a person actually understands it. Runs the `how` and `why` skills 
- **technical-writing** (`skills/technical-writing`) — Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instru
- **typescript-best-practices** (`skills/typescript-best-practices`) — TypeScript best practices. Use when reading or editing any .ts or .tsx file.
- **unslop** (`skills/unslop`) — Cut AI tells from any writing.
- **why** (`skills/why`) — Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, o

### [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu) — 1 skills ★3830 · MIT
> 日本語推敲スキル
AI生成の日本語を自然な日本語へ推敲するAgent Skill / Agent Skill for Refining AI-Generated Japanese into Natural Japanese
- **yomiyasu** (`skills/yomiyasu`) — AIが生成した日本語を推敲するスキル。利用者が yomiyasu の名前を出して頼んだとき（「/yomiyasu」、「$yomiyasu:yomiyasu」、「yomiyasu で推敲して」など）と、

### [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) — 2 skills ★2430 · MIT
> 寸法図スキル（導入済み）
Create Apple style dimensional drawings of UI components.
- **dimensional-drawing-motion** (`skills/dimensional-drawing-motion`) — Turn a finished dimensional drawing sheet into a ~10 s Apple-style motion film — lines draw themselv
- **dimensional-drawing** (`skills/dimensional-drawing`) — Make an Apple-style monochrome dimensional drawing of a UI component or physical product — title-blo

### [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) — 1 skills ★1092 · MIT
Inkworks: an agent skill for interactive 3D how-it-works pages drawn like an engineering sheet.
- **inkworks** (`skills/inkworks`) — Builds interactive 3D "how it works" explainer pages for any machine or mechanism (engines, pumps, l

### [sorrycc/skills](https://github.com/sorrycc/skills) — 11 skills ★175 · MIT
> 個人スキル集（2026-12-19 振分：eval-skill のみ試行導入、ambition は断捨離、残りは観測）
- **ambition** (`skills/ambition`) — Make a task far more ambitious, then rewrite the prompt. Use for /ambition.
- **create-skill** (`skills/create-skill`) — Scaffold a new Claude Code skill directory and SKILL.md. Use for /create-skill.
- **eval-skill** (`skills/eval-skill`) — Eval a skill or a change to it with blind runs and cross-family judges, then promote, trim or reject
- **first-principles** (`skills/first-principles`) — Solve a stuck or high-stakes problem from checked facts instead of copied answers. Use for /first-pr
- **frontend-rails** (`skills/frontend-rails`) — Build or polish a frontend page with a ready-made theme, then gate it in a browser. Use for /fronten
- **go-better** (`skills/go-better`) — Polish the product in this repo for one round: fix the worst friction with parallel subagents, then 
- **go-faster** (`skills/go-faster`) — Make an app or website 10-100x faster on every path users wait on, proven by benchmarks. Use for /go
- **prune-complexity** (`skills/prune-complexity`) — Cut accidental complexity 3-10x with strict types, exhaustive unions and behavior-preserving refacto
- **prune-dead** (`skills/prune-dead`) — Delete everything with no live path from a real entry point. Use for /prune-dead.
- **prune-tests** (`skills/prune-tests`) — Cut the test suite to the smallest set that kills every mutant it kills today. Use for /prune-tests.
- **review-like-cc** (`skills/review-like-cc`) — Review a diff for bugs the way Claude Code's /code-review does, with REVIEW.md support. Use for /rev

### [taisukey/chatmap](https://github.com/taisukey/chatmap) — 2 skills ★2 · MIT
Agent skill: map your chat threads (main + side chats) as a graph x historic timeline — branches, handovers, recurring deliveries
- **chatmap** (`.`) — Draw the user's conversation landscape as one map — every chat thread as a node, branch / handover /
- **chatmap** (`skills/chatmap`) — Reference for the chatmap data grammar (window.CM_DATA: dates/nodes/edges/events) and template views

## エージェント同梱（1 repos）

### [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) — 185 skills ★274431 · 独自・複合
> Hermes 本体のスキルライブラリ（optional-skills が追加プール）
The agent that grows with you
- **agent-merge-conflict-arbiter** (`optional-skills/autonomous-ai-agents/agent-merge-conflict-arbiter`) — Neutral arbiter for merge conflicts between two agents.
- **antigravity-cli** (`optional-skills/autonomous-ai-agents/antigravity-cli`) — Operate the Antigravity CLI (agy): plugins, auth, sandbox.
- **blackbox** (`optional-skills/autonomous-ai-agents/blackbox`) — Delegate coding tasks to the Blackbox AI multi-model CLI.
- **dynamic-workflow** (`optional-skills/autonomous-ai-agents/dynamic-workflow`) — Plan-in-code fan-outs, adversarial verification, waves.
- **grok** (`optional-skills/autonomous-ai-agents/grok`) — Delegate coding to xAI Grok Build CLI (features, PRs).
- **opencode** (`optional-skills/autonomous-ai-agents/opencode`) — Delegate coding to OpenCode CLI (features, PR review).
- **openhands** (`optional-skills/autonomous-ai-agents/openhands`) — Delegate coding to OpenHands CLI (model-agnostic, LiteLLM).
- **evm** (`optional-skills/blockchain/evm`) — Read-only EVM client: wallets, tokens, gas across 8 chains.
- **hyperliquid** (`optional-skills/blockchain/hyperliquid`) — Hyperliquid market data, account history, trade review.
- **solana** (`optional-skills/blockchain/solana`) — Query Solana wallets, tokens, txs, and NFTs in USD.
- **one-three-one-rule** (`optional-skills/communication/one-three-one-rule`) — 1-3-1 decision briefs: problem, three options, one pick.
- **ai-presenter-video** (`optional-skills/creative/ai-presenter-video`) — Make a verified AI presenter video from script + image.
- **anatomy** (`optional-skills/creative/anatomy`) — Explain an idea as an interactive isometric machine figure.
- **archify** (`optional-skills/creative/archify`) — Validated interactive HTML diagrams, upstream-maintained.
- **ascii-art** (`optional-skills/creative/ascii-art`) — ASCII art: pyfiglet, cowsay, boxes, image-to-ascii.
- **auteur** (`optional-skills/creative/auteur`) — Design and build cinematic, award-level web pages.
- **baoyu-article-illustrator** (`optional-skills/creative/baoyu-article-illustrator`) — Article illustrations: type × style × palette consistency.
- **baoyu-comic** (`optional-skills/creative/baoyu-comic`) — Knowledge comics (知识漫画): educational, biography, tutorial.
- **brag-slim** (`optional-skills/creative/brag-slim`) — Launch video from a project or URL, upstream-maintained.
- **brag** (`optional-skills/creative/brag`) — Project launch video via Hyperframes, upstream-maintained.
- **comfyui** (`optional-skills/creative/comfyui`) — Generate images, video, and audio via diffusion workflows.
- **concept-diagrams** (`optional-skills/creative/concept-diagrams`) — Generate flat, minimal educational SVG visuals as HTML.
- **creative-ideation** (`optional-skills/creative/creative-ideation`) — Generate ideas via named methods from creative practice.
- **design-md** (`optional-skills/creative/design-md`) — Author/validate/export Google's DESIGN.md token spec files.
- **draw-your-font** (`optional-skills/creative/draw-your-font`) — Turn a handwriting photo into an installable TTF font.
- **dream-loop** (`optional-skills/creative/dream-loop`) — Build stunning 3D scenes via a concept-art fidelity loop.
- **excalidraw** (`optional-skills/creative/excalidraw`) — Hand-drawn Excalidraw JSON diagrams (arch, flow, seq).
- **heartmula** (`optional-skills/creative/heartmula`) — HeartMuLa: Suno-like song generation from lyrics + tags.
- **hyperframes** (`optional-skills/creative/hyperframes`) — Render MP4/WebM videos from HTML compositions.
- **impeccable** (`optional-skills/creative/impeccable`) — Frontend design guidance, upstream-maintained (impeccable).
- **ip-as-logo** (`optional-skills/creative/ip-as-logo`) — Design minimal cute IP mascot marks readable at 32px.
- **kanban-video-orchestrator** (`optional-skills/creative/kanban-video-orchestrator`) — Plan and run multi-agent video production pipelines.
- **meme-generation** (`optional-skills/creative/meme-generation`) — Create meme PNGs from templates with Pillow text overlay.
- **mono-color** (`optional-skills/creative/mono-color`) — Generate one- or two-ink editorial print poster images.
- **pixel-art** (`optional-skills/creative/pixel-art`) — Pixel art w/ era palettes (NES, Game Boy, PICO-8).
- **pretext** (`optional-skills/creative/pretext`) — Build creative browser demos with DOM-free text layout.
- **simple-english** (`optional-skills/creative/simple-english`) — Rewrite text to ASD-STE100 Simplified Technical English.
- **sketch** (`optional-skills/creative/sketch`) — Throwaway HTML mockups: 2-3 design variants to compare.
- **social-media-content-calendar** (`optional-skills/creative/social-media-content-calendar`) — Plan multi-platform social campaigns: briefs to posting.
- **system-atlas** (`optional-skills/creative/system-atlas`) — Build explorable isometric architecture atlases as HTML.
- **tldraw-offline** (`optional-skills/creative/tldraw-offline`) — Drive and script tldraw offline canvases with an agent.
- **unreal-mcp** (`optional-skills/creative/unreal-mcp`) — Automate Unreal Engine editor scenes, actors, and renders.
- **jupyter-notebook** (`optional-skills/data-science/jupyter-notebook`) — Iterative Python via live Jupyter kernel (hamelnb).
- **actual-setup** (`optional-skills/devops/actual-setup`) — Set up Actual Computer (actual.inc) inference in Hermes.
- **docker-management** (`optional-skills/devops/docker-management`) — Manage Docker containers, images, volumes, and Compose.
- **hermes-s6-container-supervision** (`optional-skills/devops/hermes-s6-container-supervision`) — Modify or debug s6 services in the Hermes Docker image.
- **inference-sh-cli** (`optional-skills/devops/inference-sh-cli`) — Run 150+ AI apps (image, video, LLM) via inference.sh CLI.
- **pinggy-tunnel** (`optional-skills/devops/pinggy-tunnel`) — Zero-install localhost tunnels over SSH via Pinggy.
- **setup-wizard-generator** (`optional-skills/devops/setup-wizard-generator`) — Generate a bash wizard guiding a human through manual setup.
- **watchers** (`optional-skills/devops/watchers`) — Poll RSS, JSON APIs, and GitHub with watermark dedup.
- **adversarial-ux-test** (`optional-skills/dogfood/adversarial-ux-test`) — Roleplay a hostile user to find and triage UX pain points.
- **agentmail** (`optional-skills/email/agentmail`) — Use when an agent needs AgentMail CLI email inboxes.
- **3-statement-model** (`optional-skills/finance/3-statement-model`) — Build integrated IS/BS/CF financial workbooks in Excel.
- **comps-analysis** (`optional-skills/finance/comps-analysis`) — Build comparable-company valuation workbooks in Excel.
- **dcf-model** (`optional-skills/finance/dcf-model`) — Build discounted cash flow valuation workbooks in Excel.
- **excel-author** (`optional-skills/finance/excel-author`) — Build auditable financial workbooks headless via openpyxl.
- **lbo-model** (`optional-skills/finance/lbo-model`) — Build leveraged buyout workbooks with IRR/MOIC in Excel.
- **merger-model** (`optional-skills/finance/merger-model`) — Build M&A accretion/dilution workbooks in Excel.
- **polymarket** (`optional-skills/finance/polymarket`) — Query Polymarket: markets, prices, orderbooks, history.
- **pptx-author** (`optional-skills/finance/pptx-author`) — Build PowerPoint decks headless with python-pptx.
- **stocks** (`optional-skills/finance/stocks`) — Stock quotes, history, search, compare, crypto via Yahoo.
- **minecraft-modpack-server** (`optional-skills/gaming/minecraft-modpack-server`) — Host modded Minecraft servers (CurseForge, Modrinth).
- **pokemon-player** (`optional-skills/gaming/pokemon-player`) — Play Pokemon via headless emulator + RAM reads.
- **fitness-nutrition** (`optional-skills/health/fitness-nutrition`) — Workout planning, macros, and body metrics via wger/USDA.
- **neuroskill-bci** (`optional-skills/health/neuroskill-bci`) — Use live BCI cognitive and mood state from NeuroSkill.
- **fastmcp** (`optional-skills/mcp/fastmcp`) — Build, test, and deploy Python MCP servers.
- **mcp-oauth-remote-gateway** (`optional-skills/mcp/mcp-oauth-remote-gateway`) — Manual OAuth for remote MCP servers on headless gateways.
- **mcporter** (`optional-skills/mcp/mcporter`) — List, auth, and call MCP servers/tools from the terminal.
- **gif-search** (`optional-skills/media/gif-search`) — Search/download GIFs from Tenor via curl + jq.
- **songsee** (`optional-skills/media/songsee`) — Audio spectrograms/features (mel, chroma, MFCC) via CLI.
- **accelerate** (`optional-skills/mlops/accelerate`) — Run PyTorch training across GPUs with minimal changes.
- **chroma** (`optional-skills/mlops/chroma`) — Embedding database for RAG and semantic search.
- **evaluating-llms-harness** (`optional-skills/mlops/evaluation/evaluating-llms-harness`) — lm-eval-harness: benchmark LLMs (MMLU, GSM8K, etc.).
- **faiss** (`optional-skills/mlops/faiss`) — Fast vector similarity search at billion scale.
- **flash-attention** (`optional-skills/mlops/flash-attention`) — Speed up long-sequence transformer training and inference.
- **llama-cpp** (`optional-skills/mlops/inference/llama-cpp`) — llama.cpp local GGUF inference + HF Hub model discovery.
- **serving-llms-vllm** (`optional-skills/mlops/inference/serving-llms-vllm`) — vLLM: high-throughput LLM serving, OpenAI API, quantization.
- **lambda-labs** (`optional-skills/mlops/lambda-labs`) — On-demand GPU cloud instances for ML training.
- **modal** (`optional-skills/mlops/modal`) — Serverless GPU cloud for ML jobs and model APIs.
- **segment-anything-model** (`optional-skills/mlops/models/segment-anything-model`) — SAM: zero-shot image segmentation via points, boxes, masks.
- **nemo-curator** (`optional-skills/mlops/nemo-curator`) — Curate LLM training data: dedupe, filter, PII redaction.
- **obliteratus** (`optional-skills/mlops/obliteratus`) — OBLITERATUS: abliterate LLM refusals (diff-in-means).
- **peft** (`optional-skills/mlops/peft`) — Fine-tune large LLMs with LoRA on limited GPU memory.
- **pytorch-fsdp** (`optional-skills/mlops/pytorch-fsdp`) — Fully sharded data-parallel training for large models.
- **pytorch-lightning** (`optional-skills/mlops/pytorch-lightning`) — Clean training loops with built-in distributed support.
- **dspy** (`optional-skills/mlops/research/dspy`) — DSPy: declarative LM programs, auto-optimize prompts, RAG.
- **saelens** (`optional-skills/mlops/saelens`) — Train sparse autoencoders to interpret model features.
- **simpo** (`optional-skills/mlops/simpo`) — Reference-free preference alignment, simpler than DPO.
- **slime** (`optional-skills/mlops/slime`) — RL post-training for LLMs with Megatron and SGLang.
- **tensorrt-llm** (`optional-skills/mlops/tensorrt-llm`) — High-throughput LLM inference on NVIDIA GPUs.
- **torchtitan** (`optional-skills/mlops/torchtitan`) — Pretrain LLMs at scale with PyTorch 4D parallelism.
- **axolotl** (`optional-skills/mlops/training/axolotl`) — Axolotl: YAML LLM fine-tuning (LoRA, DPO, GRPO).
- **unsloth** (`optional-skills/mlops/training/unsloth`) — Unsloth: 2-5x faster LoRA/QLoRA fine-tuning, less VRAM.
- **stripe-link-cli** (`optional-skills/payments/stripe-link-cli`) — Agent payments via Stripe Link — cards, SPT, approvals.
- **stripe-projects** (`optional-skills/payments/stripe-projects`) — Provision SaaS services + sync creds via Stripe Projects.
- **box** (`optional-skills/productivity/box`) — Box manages cloud files, sharing, search, and metadata.
- **canvas** (`optional-skills/productivity/canvas`) — Fetch Canvas LMS courses and assignments via API token.
- **decision-questionnaire** (`optional-skills/productivity/decision-questionnaire`) — Turn an unanswerable decision into a questionnaire doc.
- **google-workspace** (`optional-skills/productivity/google-workspace`) — Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python.
- **here-now** (`optional-skills/productivity/here-now`) — Publish sites to {slug}.here.now and store files in Drives.
- **live-dashboard** (`optional-skills/productivity/live-dashboard`) — Build self-updating dashboards from live sources.
- **memento-flashcards** (`optional-skills/productivity/memento-flashcards`) — Spaced-repetition flashcards: create, review, quiz, export.
- **property-listings** (`optional-skills/productivity/property-listings`) — Present property and rental listings as desktop cards.
- **shop** (`optional-skills/productivity/shop`) — Shop catalog search, checkout, order tracking, returns.
- **siyuan** (`optional-skills/productivity/siyuan`) — Query and edit a SiYuan knowledge base via its API.
- **telephony** (`optional-skills/productivity/telephony`) — Provision Twilio numbers, SMS/MMS, and AI outbound calls.
- **bioinformatics** (`optional-skills/research/bioinformatics`) — Gateway to 400+ genomics and computational biology skills.
- **blogwatcher** (`optional-skills/research/blogwatcher`) — Monitor blogs and RSS/Atom feeds via blogwatcher-cli tool.
- **darwinian-evolver** (`optional-skills/research/darwinian-evolver`) — Evolve prompts/regex/SQL/code with Imbue's evolution loop.
- **domain-intel** (`optional-skills/research/domain-intel`) — Passive recon of subdomains, SSL certs, WHOIS, and DNS.
- **drug-discovery** (`optional-skills/research/drug-discovery`) — Drug discovery: ChEMBL search, drug-likeness, interactions.
- **gitnexus-explorer** (`optional-skills/research/gitnexus-explorer`) — Serve an interactive codebase knowledge graph web UI.
- **llm-wiki** (`optional-skills/research/llm-wiki`) — Karpathy's LLM Wiki: build/query interlinked markdown KB.
- **osint-investigation** (`optional-skills/research/osint-investigation`) — Follow the money via public records and sanctions data.
- **parallel-cli** (`optional-skills/research/parallel-cli`) — Agent-native web search, deep research, and enrichment.
- **qmd** (`optional-skills/research/qmd`) — Hybrid local search over notes, docs, and transcripts.
- **research-paper-writing** (`optional-skills/research/research-paper-writing`) — Write ML papers for NeurIPS/ICML/ICLR: design→submit.
- **rss-feeds** (`optional-skills/research/rss-feeds`) — Read RSS, Atom, JSON feeds; discover feeds behind a page.
- **scrapling** (`optional-skills/research/scrapling`) — Scrape sites with stealth browsing and Cloudflare bypass.
- **1password** (`optional-skills/security/1password`) — Set up op CLI, sign in, and read or inject secrets.
- **godmode** (`optional-skills/security/godmode`) — Jailbreak LLMs: Parseltongue, GODMODE, ULTRAPLINIAN.
- **oss-forensics** (`optional-skills/security/oss-forensics`) — GitHub supply-chain forensics: recovery, IOCs, reporting.
- **sherlock** (`optional-skills/security/sherlock`) — Find accounts for a username across 400+ platforms.
- **unbroker** (`optional-skills/security/unbroker`) — Remove your info from data-broker sites, by name or phone.
- **web-pentest** (`optional-skills/security/web-pentest`) — Authorized web pentest: recon, proof-based exploits, report.
- **openhue** (`optional-skills/smart-home/openhue`) — Control Philips Hue lights, scenes, rooms via OpenHue CLI.
- **reddit-reading** (`optional-skills/social-media/reddit-reading`) — Read Reddit: subreddits, search, threads, users. No browser.
- **ast-grep** (`optional-skills/software-development/ast-grep`) — AST-aware structural code search and rewrite via ast-grep.
- **code-wiki** (`optional-skills/software-development/code-wiki`) — Generate wiki docs + Mermaid diagrams for any codebase.
- **grill-me** (`optional-skills/software-development/grill-me`) — Adversarial plan interview before implementation.
- **hermes-agent-skill-authoring** (`optional-skills/software-development/hermes-agent-skill-authoring`) — Author in-repo SKILL.md files: frontmatter and structure.
- **inspecting-hermes-desktop-dom** (`optional-skills/software-development/inspecting-hermes-desktop-dom`) — Read the live Hermes desktop DOM/CSS over CDP.
- **node-inspect-debugger** (`optional-skills/software-development/node-inspect-debugger`) — Debug Node.js via --inspect + Chrome DevTools Protocol CLI.
- **pr-lens** (`optional-skills/software-development/pr-lens`) — Draw code changes as animated architecture/data-flow SVGs.
- **python-debugpy** (`optional-skills/software-development/python-debugpy`) — Debug Python: pdb REPL + debugpy remote (DAP).
- **rest-graphql-debug** (`optional-skills/software-development/rest-graphql-debug`) — Debug REST/GraphQL APIs: status codes, auth, schemas, repro.
- **subagent-driven-development** (`optional-skills/software-development/subagent-driven-development`) — Execute plans via delegate_task subagents (2-stage review).
- **cloudflare-temporary-deploy** (`optional-skills/web-development/cloudflare-temporary-deploy`) — Deploy a Worker live, no account, via wrangler --temporary.
- **har-derived-api-client** (`optional-skills/web-development/har-derived-api-client`) — Record a site's XHR into a HAR, derive an HTTP client.
- **page-agent** (`optional-skills/web-development/page-agent`) — Embed an in-page natural-language GUI copilot in web apps.
- **publish-site** (`optional-skills/web-development/publish-site`) — Versioned site deploys to GitHub/Cloudflare/Netlify Pages.
- **scrollcraft** (`optional-skills/web-development/scrollcraft`) — Premium scroll-driven landing pages; scroll = timeline.
- **apple-notes** (`skills/apple/apple-notes`) — Manage Apple Notes via memo CLI: create, search, edit.
- **apple-reminders** (`skills/apple/apple-reminders`) — Apple Reminders via remindctl: add, list, complete.
- **findmy** (`skills/apple/findmy`) — Track Apple devices/AirTags via FindMy.app on macOS.
- **imessage** (`skills/apple/imessage`) — Send and receive iMessages/SMS via the imsg CLI on macOS.
- **claude-code** (`skills/autonomous-ai-agents/claude-code`) — Delegate coding to Claude Code CLI (features, PRs).
- **codex** (`skills/autonomous-ai-agents/codex`) — Delegate coding to OpenAI Codex CLI (features, PRs).
- **computer-use** (`skills/autonomous-ai-agents/computer-use`) — Drive the desktop background-first; escalate on signal.
- **hermes-agent** (`skills/autonomous-ai-agents/hermes-agent`) — Use, configure, theme, extend, and orchestrate Hermes Agent.
- **architecture-diagram** (`skills/creative/architecture-diagram`) — Dark-themed SVG architecture/cloud/infra diagrams as HTML.
- **ascii-video** (`skills/creative/ascii-video`) — ASCII video: convert video/audio to colored ASCII MP4/GIF.
- **baoyu-infographic** (`skills/creative/baoyu-infographic`) — Infographics: 21 layouts x 21 styles (信息图, 可视化).
- **claude-design** (`skills/creative/claude-design`) — Design one-off HTML artifacts (landing, deck, prototype).
- **humanizer** (`skills/creative/humanizer`) — Humanize text: strip AI-isms and add real voice.
- **manim-video** (`skills/creative/manim-video`) — Manim CE animations: 3Blue1Brown math/algo videos.
- **p5js** (`skills/creative/p5js`) — p5.js sketches: gen art, shaders, interactive, 3D.
- **popular-web-designs** (`skills/creative/popular-web-designs`) — 54 real design systems (Stripe, Linear, Vercel) as HTML/CSS.
- **songwriting-and-ai-music** (`skills/creative/songwriting-and-ai-music`) — Songwriting craft and Suno AI music prompts.
- **sdlc-review** (`skills/devops/sdlc-review`) — Review Kanban handoffs and route verified outcomes.
- **email-inbox-triage** (`skills/email/email-inbox-triage`) — Triage an inbox: prioritize threads, draft replies safely.
- **himalaya** (`skills/email/himalaya`) — Himalaya CLI: IMAP/SMTP email from terminal.
- **youtube-content** (`skills/media/youtube-content`) — YouTube transcripts to summaries, threads, blogs.
- **obsidian** (`skills/note-taking/obsidian`) — Read, search, create, and edit notes in the Obsidian vault.
- **document-to-action-items** (`skills/productivity/document-to-action-items`) — Extract cited obligations, deadlines, tasks from documents.
- **maps** (`skills/productivity/maps`) — Geocode, POIs, routes, timezones via OpenStreetMap/OSRM.
- **meeting-action-items** (`skills/productivity/meeting-action-items`) — Turn meeting notes into cited decisions, owners, tickets.
- **microsoft-office** (`skills/productivity/microsoft-office`) — Create, read, and edit Word, PowerPoint, and Excel files.
- **pdf** (`skills/productivity/pdf`) — PDF files: create, read, merge, fill, OCR, edit text.
- **product-price-monitor** (`skills/productivity/product-price-monitor`) — Watch product, flight, or listing prices; alert on target.
- **teams-meeting-pipeline** (`skills/productivity/teams-meeting-pipeline`) — Teams meeting summaries, job replay, Graph subscriptions.
- **weekly-review-planning** (`skills/productivity/weekly-review-planning`) — Weekly reset: commitments, stalled work, next-week plan.
- **arxiv** (`skills/research/arxiv`) — Search arXiv papers by keyword, author, category, or ID.
- **competitor-news-monitor** (`skills/research/competitor-news-monitor`) — Watch named companies for material news; cited digests.
- **grounded-citations** (`skills/research/grounded-citations`) — Ground answers and documents in cited, verifiable sources.
- **xurl** (`skills/social-media/xurl`) — X/Twitter via xurl CLI: raw post search, posting, DM, media.
- **codebase-inspection** (`skills/software-development/codebase-inspection`) — Inspect codebases w/ pygount: LOC, languages, ratios.
- **dogfood** (`skills/software-development/dogfood`) — Exploratory QA of web apps: find bugs, evidence, reports.
- **github** (`skills/software-development/github`) — GitHub via gh CLI: PRs, issues, reviews, repos, auth.
- **requesting-code-review** (`skills/software-development/requesting-code-review`) — Pre-commit review: security scan, quality gates, auto-fix.
- **simplify-code** (`skills/software-development/simplify-code`) — Parallel 4-agent cleanup of recent code changes.
- **spike** (`skills/software-development/spike`) — Throwaway experiments to validate an idea before build.
- **systematic-debugging** (`skills/software-development/systematic-debugging`) — 4-phase root cause debugging: understand bugs before fixing.
- **test-driven-development** (`skills/software-development/test-driven-development`) — TDD: enforce RED-GREEN-REFACTOR, tests before code.
- **blocked-page-recovery** (`skills/web/blocked-page-recovery`) — Use when a fetch fails: 403/429, paywall, WAF, bot wall.

## 製品スコープ（通常は入れない）（55 repos）

### [morluto/rea](https://github.com/morluto/rea) — 8 skills ★504468 · MIT
Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

### [react/react](https://github.com/react/react) — 14 skills ★251515 · MIT
The library for web and native user interfaces.

### [anomalyco/opencode](https://github.com/anomalyco/opencode) — 25 skills ★234410 · MIT
The open source coding agent.

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) — 5 skills ★221876 · AGPL-3.0
Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### [n8n-io/n8n](https://github.com/n8n-io/n8n) — 47 skills ★214654 · 独自・複合
Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.

### [stablyai/orca](https://github.com/stablyai/orca) — 12 skills ★195811 · MIT
Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

### [garrytan/gstack](https://github.com/garrytan/gstack) — 82 skills ★144947 · MIT
Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

### [vercel/next.js](https://github.com/vercel/next.js) — 32 skills ★144064 · MIT
The React Framework

### [nodejs/node](https://github.com/nodejs/node) — 39 skills ★122612 · 独自・複合
Node.js JavaScript runtime ✨🐢🚀✨

### [supabase/supabase](https://github.com/supabase/supabase) — 24 skills ★116177 · Apache-2.0
The Postgres development platform. Supabase gives you a dedicated Postgres database to build your web, mobile, and AI applications.

### [microsoft/TypeScript](https://github.com/microsoft/TypeScript) — 4 skills ★112090 · Apache-2.0
TypeScript is a superset of JavaScript that compiles to clean JavaScript output.

### [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer) — 1 skills ★95973 · Apache-2.0
JavaScript API for Chrome and Firefox

### [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) — 6 skills ★91591 · MIT
Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown

### [grafana/grafana](https://github.com/grafana/grafana) — 4 skills ★78617 · AGPL-3.0
The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more. 

### [tw93/Mole](https://github.com/tw93/Mole) — 5 skills ★78462 · GPL-3.0
🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.

### [ansible/ansible](https://github.com/ansible/ansible) — 4 skills ★71834 · GPL-3.0
Ansible is a radically simple IT automation platform that makes your applications and systems easier to deploy and maintain. Automate everything from code deployment to network configuration to cloud management, in a language that approaches plain English, using SSH, with no agents to install on remote systems. https://docs.ansible.com.

### [BerriAI/litellm](https://github.com/BerriAI/litellm) — 10 skills ★65317 · 独自・複合
The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

### [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) — 1 skills ★65299 · MIT
👻 Ghostty is a fast, feature-rich, and cross-platform terminal emulator that uses platform-native UI and GPU acceleration.

### [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — 8 skills ★63952 · BSD-3-Clause
Chrome DevTools for coding agents

### [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — 13 skills ★56527 · Apache-2.0
Browser automation CLI for AI agents

### [herdrdev/herdr](https://github.com/herdrdev/herdr) — 5 skills ★55902 · Apache-2.0
the runtime your coding agents live on

### [pandas-dev/pandas](https://github.com/pandas-dev/pandas) — 1 skills ★50829 · BSD-3-Clause
Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more

### [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) — 1 skills ★41937 · Apache-2.0
The headless browser for AI agents and web scraping

### [google/langextract](https://github.com/google/langextract) — 1 skills ★39739 · Apache-2.0
A Python library for extracting structured information from unstructured text using LLMs with precise source grounding and interactive visualization.

### [meta/astryx](https://github.com/meta/astryx) — 1 skills ★36705 · MIT
An open source design system that's fully customizable and agent ready

### [google-labs-code/design.md](https://github.com/google-labs-code/design.md) — 4 skills ★30097 · Apache-2.0
A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.

### [srbhr/Resume-Matcher](https://github.com/srbhr/Resume-Matcher) — 1 skills ★29639 · Apache-2.0
The #1 AI Harness for Building Resumes, PDFs, Cover Letters & more, locally with 100+ LLMs support.

### [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) — 7 skills ★29279 · Apache-2.0
Computer use CLI for AI agents

### [steipete/CodexBar](https://github.com/steipete/CodexBar) — 3 skills ★23830 · MIT
Show usage stats for OpenAI Codex and Claude Code, without having to login.

### [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) — 28 skills ★22218 · Apache-2.0
SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP.

### [xtermjs/xterm.js](https://github.com/xtermjs/xterm.js) — 2 skills ★21445 · MIT
A terminal for the web

### [vercel-labs/json-render](https://github.com/vercel-labs/json-render) — 34 skills ★20156 · Apache-2.0
The Generative UI framework

### [e2e-inc/e2e](https://github.com/e2e-inc/e2e) — 15 skills ★15225 · Apache-2.0
e2e (e2e.com) is an open source testing framework for web, mobile and desktop. Use precise locators, plain-language steps, or mix both in one test.

### [emdash-cms/emdash](https://github.com/emdash-cms/emdash) — 40 skills ★14877 · MIT
EmDash is a full-stack TypeScript CMS based on Astro; the spiritual successor to WordPress

### [anomalyco/opentui](https://github.com/anomalyco/opentui) — 1 skills ★14167 · MIT
OpenTUI is a library to build terminal user interfaces (TUI)

### [rokartur/rscode](https://github.com/rokartur/rscode) — 6 skills ★13651 · Apache-2.0
Visual Studio Code, rebuilt in Rust

### [keplergl/kepler.gl](https://github.com/keplergl/kepler.gl) — 6 skills ★12156 · MIT
Kepler.gl is a powerful open source geospatial analysis tool for large-scale data sets.

### [anomalyco/hex](https://github.com/anomalyco/hex) — 3 skills ★11157 · MIT
Local voice dictation for mac, windows and linux

### [leanprover/lean4](https://github.com/leanprover/lean4) — 7 skills ★11070 · Apache-2.0
Lean 4 programming language and theorem prover

### [microsoft/inshellisense](https://github.com/microsoft/inshellisense) — 2 skills ★10819 · MIT
IDE style command line auto complete

### [openstatusHQ/openstatus](https://github.com/openstatusHQ/openstatus) — 7 skills ★9323 · AGPL-3.0
Open-source status page, incident response and uptime monitoring

### [vercel-labs/ui](https://github.com/vercel-labs/ui) — 5 skills ★9147 · Apache-2.0
A library of behaviors for agents to build and drive the next generation of user interfaces.

### [zed-industries/gpui](https://github.com/zed-industries/gpui) — 5 skills ★7908 · 独自・複合
A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

### [pierrecomputer/pierre](https://github.com/pierrecomputer/pierre) — 11 skills ★6774 · Apache-2.0
pierre’s open source code

### [microsoft/flint-chart](https://github.com/microsoft/flint-chart) — 11 skills ★4649 · MIT
🪄 Flint is a visualization language that lets AI agents reliably create expressive, good-looking charts from simple, human-editable chart specs.

### [s1dashu/quiet-md](https://github.com/s1dashu/quiet-md) — 1 skills ★4333 · MIT
Quiet — beautiful, lightweight, high-performance local notes, built in Rust. Made for people and agents to work together. Native Rust + GPUI for macOS, Windows and Linux; your notes are plain files you own, with optional self-hostable sync.

### [indexable-inc/blaze](https://github.com/indexable-inc/blaze) — 18 skills ★3397 · Apache-2.0
Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).

### [meta/muse-gadget-sdk](https://github.com/meta/muse-gadget-sdk) — 67 skills ★3327 · Apache-2.0
Open source SDK to build Muse gadgets

### [flohoeller/affectui](https://github.com/flohoeller/affectui) — 1 skills ★1864 · MIT
UI for AI agents. React components for what agents do – agent trees, tool calls, traces, handoffs and approvals – and for the rest of your app. One file each, install with shadcn or via MCP. Free and open source.

### [xykong/flux-markdown](https://github.com/xykong/flux-markdown) — 2 skills ★1396 · GPL-3.0
Markdown Preview Enhanced for macOS QuickLook

### [jolpica/jolpica-f1](https://github.com/jolpica/jolpica-f1) — 1 skills ★990 · Apache-2.0
Free & Open Source Formula 1 Racing API

### [0xff-ai/ael](https://github.com/0xff-ai/ael) — 5 skills ★536 · Apache-2.0
An open, machine-checked representation of a repository's intent, architecture, behavior, and reasoning, bound to source code.

### [taisukey/holon](https://github.com/taisukey/holon) — 1 skills ★2 · MIT
keifu-family tree explorer: any part becomes the whole — one file, 13.7 KB gzipped, BOM rows, CSV and the keifu grammar in. Zero dependencies.

### [taisukey/ohgi](https://github.com/taisukey/ohgi) — 1 skills ★2 · MIT
A sunburst & icicle viewer for the composition of a tree — one file, 22.4 KB gzipped incl. the Excel reader, runs on browsers back to a 2012 iPad. Zero dependencies. Pass it a tree, it opens as a fan.

### [taisukey/keifu](https://github.com/taisukey/keifu) — 1 skills ★2 · MIT
A genealogy viewer for multi-parent graphs — parts, revisions, who came from whom. One JavaScript file, 28.6 KiB gzipped, verified on an iPad 3 (iOS 9). Zero dependencies.
