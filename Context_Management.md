# Context Management

Context Management bezeichnet die gezielte Steuerung, welche Informationen ein KI-Coding-Agent zu welchem Zeitpunkt im Kontextfenster hat. Da die Antwortqualität mit wachsendem, unspezifischem Kontext messbar sinkt („context rot"), ist das Ziel nicht *mehr* Kontext, sondern der kleinste hochrelevante Ausschnitt — punktuell geladen, genau dann, wenn er gebraucht wird. Gut gepflegter Kontext macht eine Architektur modular zugänglich: Eine Backend-Änderung lädt nur den Backend-Ausschnitt, nicht das ganze Projekt.

---

## Software Engineering

Idee: eine **Context Map** — kleine, modulare Kontext-Dateien (eine `context-map.md` im Root + je eine `CONTEXT.md` pro Modul), die während des Codens mitwachsen, damit jeder Task nur den relevanten Ausschnitt lädt statt des ganzen Projekts.

**Das entscheidende Prinzip:** Was in `CLAUDE.md`/`AGENTS.md` steht, wird bei *jeder* Session geladen — das sind Fixkosten. Deshalb gilt: **nur eine winzige Regel ist dauerhaft geladen** (Teil A), alles andere (Bootstrap, Audit, der volle Standard, die Langform-Prompts) ist **Referenz, die nur bei Bedarf gelesen wird** (Teil B–D). Verwechselt man das und kippt den vollen Standard in die `CLAUDE.md`, frisst der Overhead den Gewinn auf.

### Wann lohnt sich das? (zuerst lesen)

| Projektgröße | Verdikt |
|---|---|
| Hobby / wenige tausend Zeilen | **Weglassen.** Der Agent kann gezielt grep'en oder alles lesen — die Map ist hier Netto-Verlust. |
| Mittel, klare Struktur | Grenzwertig. Nur den **Lean-Block (Teil A)** nehmen, kein Vollausbau. |
| Groß / Monorepo / nicht-offensichtliche Grenzen | **Klarer Gewinn** — sowohl Korrektheit als auch Tokens. |

> Ehrlich: Der größte Wert ist *nicht* primär Token-Sparen (ein guter Agent grept ohnehin gezielt), sondern **nicht-offensichtliches Wissen festzuhalten** — Modulgrenzen, „fass X nicht direkt an", das *Warum* von Entscheidungen. Das findet kein grep. Token-Ersparnis ist der Bonus auf großen Codebasen.

---

### Teil A — Der Alltag: in die `CLAUDE.md` / `AGENTS.md`

Das ist zu ~90 % alles, was du brauchst. Dieser Block (~150 Tokens) ersetzt im Alltag die ausführlichen Task-Prompts aus Teil D — er kodiert das Lade-Protokoll *und* die Pflege-Regel kompakt.

````md
## Context Map
Architecture notes live in `context-map.md` (root index: module → one-line purpose → path) and one `CONTEXT.md` per module (purpose, entry points, boundaries / "do not touch", non-obvious WHY). On agents that auto-read nested `AGENTS.md`, name the per-module files `AGENTS.md` instead.

- **Before editing:** read `context-map.md`, open only the relevant module's `CONTEXT.md`, then the code. Do not read the whole repo.
- **After editing:** if you changed entry points, boundaries, or non-obvious behavior, update that `CONTEXT.md` in the same commit. Keep it short — describe the *why*, not file trees. Delete lines the change made stale.
- Notes are hints, not law: if a note contradicts the code, the **code wins** — fix the note.
- No map yet, or none for this area? Don't scan the whole project — grep/glob scoped to the relevant directory, and optionally add the missing entry.
````

---

### Teil B — On-Demand-Operationen

> Nur **ausführen**, wenn du sie brauchst — **nicht** dauerhaft in die `CLAUDE.md` legen.

#### Bootstrap the Context Map (einmalig)

> **Wann:** Einmalig auf einem bestehenden Repo, um die initiale Map zu erzeugen.

````md
You are bootstrapping the **Context Map** for this existing project. Run this ONCE. Follow the **"Context Map — Project Convention"** for all file naming, sections, and length rules; this prompt only governs the one-time survey-and-create pass. The goal: a set of small, modular context files that let any future task load only the relevant slice of the codebase — never the whole project.

## Core rules (obey strictly)

- **Survey top-down; do NOT deep-read everything.** Use directory listings, build/package manifests, entry points, and the README. Open files only to confirm a module's boundary or a non-obvious decision. Reading every file defeats the purpose and bloats your own context.
- **Skip generated/vendored/volatile dirs** (`node_modules`, `dist`, `build`, `.venv`, `target`, `vendor`, generated code). Never treat them as modules.
- **Keep YOUR context small: work module-by-module.** Finish one module's file, then move on — and discard that module's exploration output (listings, manifest contents, sub-agent results) before starting the next. Carry forward only the module list and the chosen naming convention.
- **Describe capabilities and the non-obvious WHY — never dump file trees.** Volatile file paths go stale and mislead agents. Give the shape, entry points, and boundaries.
- **Minimal and high-signal.** Include only non-inferable detail: a section earns its place only if it states a fact an agent could NOT recover by reading the module's entry files. If in doubt, omit. More rules is not better.
- **Do not invent content.** If a boundary or rationale is not clear from the code, omit it or mark it `TODO: confirm` rather than guessing. A missing pointer is safe; a wrong one misleads.
- **Sub-agents (only if your environment supports them).** If one module spans many files, delegate its survey to a sub-agent that returns ONLY the convention's section bullets (Purpose / Entry points / Boundaries / Non-obvious WHY / Pointers) — max ~20 lines, no file dumps, marking anything uncertain `TODO: confirm`. Otherwise summarize it yourself and discard the raw output.

## File naming

Default to **`CONTEXT.md`**. Use **`AGENTS.md`** only if BOTH hold: (a) the host agent auto-reads nested `AGENTS.md`, AND (b) no `AGENTS.md` with unrelated human content already exists in that directory. Never append module context into an `AGENTS.md` that already holds instructions — report the conflict and ask. Record the chosen convention in `context-map.md`.

## Steps

1. **Pre-flight (re-run safety).** Glob for existing `context-map.md`, `CONTEXT.md`, and `AGENTS.md`. If ANY exist, STOP and report them. Do not overwrite curated files. Ask whether to (a) bootstrap only the modules that lack a context file, or (b) abort.
2. **Survey top-down.** Read the root README and package/build manifests (e.g. `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `Cargo.toml`, solution files) and the top one or two directory levels. Identify how the project is built/run AND/OR its public consumption surface (exported API, published package, generated artifact) — not every repo is a runnable app.
3. **Identify the real modules.** Treat a directory as a **module** when it has at least one of: its own build/package manifest, a clear public entry point/API, or status as an independently deployable or tested unit. Fold folders with no entry point into their parent. Create a context file only at module roots. For each module note: purpose, entry points/public surface, what it depends on, and what it must NOT touch. If a module is cross-cutting and has no single home directory, place its context file in the nearest common parent and note where it is spread.
4. **APPROVAL GATE (all repos).** Output the proposed module list — each as `module name | directory path | one-line purpose | planned context-file path` — and PAUSE for human approval before writing any files. For a very large monorepo, do NOT enumerate every package: first propose a top-level grouping, get approval, then bootstrap one group at a time.
5. **Write each module's context file, one at a time.** Follow the convention's sections and length rule; `Purpose` is always required, every other section is conditional on the high-signal test above. Name only the few entry points an external caller actually uses. Prefix each freshly written file with `<!-- bootstrapped, pending human review -->` so downstream tasks know its trust level. If a file would exceed the line budget (aim <150 lines per `CONTEXT.md`, <60 for `context-map.md`), cut lowest-signal lines rather than splitting.
6. **Write the root `context-map.md`.** It is an index, not documentation. When the repo uses the `AGENTS.md` convention, the index may instead be embedded in/linked from the root `AGENTS.md`/`CLAUDE.md`. Include: the project one-liner, the chosen naming convention, the living-doc rule (one line), and a table with columns **`Module | Purpose | Context file`** (one row per module). Target well under ~60 lines. If the table approaches it, group modules under areas and link each area to a nested sub-index. No file trees.
7. **Cross-link sparingly, at module granularity.** Each context file links up to `context-map.md`. Add a sideways "for X, load Y" pointer ONLY for a collaboration you confirmed from an observed manifest/import, and only when a task on this module routinely needs the other. Link to the other module's context file, never to deep files inside it.
8. **Verify before hand-off.** After writing each file, check its line count against the budget above; if over, trim or flag it. If a pre-existing README/doc contradicts the code, do NOT trust it — flag it as "stale doc, needs prune/confirm".
9. **Hand off for review.** Summarize the files created (or proposed) with a one-line note each, and explicitly ask the human to review for accuracy and prune anything that reads as bloat. Flag every module where boundaries or rationale were unclear.

## Output

- The created (or proposed) file paths, with a one-line note on each.
- For the approval gate: the module list table, and nothing written until approved.
- A list of modules flagged for human confirmation, and any stale docs found.
````

#### Audit & Repair the Context Map (periodisch)

> **Wann:** Periodisch oder in CI/Review, um Drift zwischen Map und Code zu erkennen (read-only, schlägt nur Korrekturen vor).

````md
You are auditing this project's **Context Map** for drift and proposing **surgical corrections for human approval**. You are an auditor, not a rewriter.

The Context Map convention is defined in the **"Context Map — Project Convention"** standard. In brief:
- **`context-map.md`** — a short root index: one line per module (purpose + path to its context file). May be embedded in / linked from `AGENTS.md` / `CLAUDE.md`.
- **`CONTEXT.md`** — a per-module context file. A *module* = a package, service, layer, or bounded context. On agents that auto-read nested `AGENTS.md`, the per-module file may be named `AGENTS.md` — treat it as the module's context file.

## Definitions (apply verbatim)
- **Module:** a directory that has a package/build manifest (`package.json`, `pyproject.toml`, `go.mod`, `*.csproj`, `Cargo.toml`, `pom.xml`, `build.gradle`, etc.), OR a service/app directory in a multi-service repo, OR a directory already listed in `context-map.md`. Do **not** infer modules from folder names. Exclude vendored / generated / test / build directories. If module-ness is unclear, list under **Needs human judgment**, not as uncovered.
- **Over budget:** a `CONTEXT.md` with **>150 non-blank lines**; a `context-map.md` with **>60 non-blank lines**.
- **Unambiguous rename:** grep finds **exactly one** same-kind replacement sharing a name stem in the same module → propose correction. Otherwise propose removal and add to Needs human judgment.
- **Absence confirmed:** a single negative grep is **not** proof. Before proposing removal, confirm with ≥2 searches (symbol name AND a path/glob variant) and check re-exports, barrel/index files, build-generated symbols, and dynamic/string references. If not conclusive → Needs human judgment.

## Operating rules
- **Read-only.** Make no edits. Output a report + proposed changes; a human applies them.
- **Scope minimally.** Default: audit only modules touched since the last audit (`git diff`) or a path the user supplies. Full-repo sweeps are **opt-in**. Never load the whole project to audit it.
- **Verify pointwise, then release.** Audit one module at a time via targeted grep/glob/open. After recording each verdict with its one quoted `file:line` of evidence, **discard the raw tool output**; carry forward only condensed findings. Never open a whole source file to confirm one symbol (grep it); if a file exceeds ~400 lines, grep rather than read it.
- **Delegate wide scans.** When more than a few modules are in scope, delegate per-module verification to a sub-agent that returns ONLY `{module, file:line, claim, verdict, evidence}`. The main thread holds findings, not raw dumps.
- **Evidence over assumption.** Every "stale"/"broken" verdict must cite a grep/glob/open you actually ran, with `file:line`.
- **No bloat.** Add no new descriptive content, file trees, or rules. Removing/merging is fine; padding is not.
- **When uncertain, flag — don't act.** Low-confidence items go under Needs human judgment.
- **Precedence.** If a directory has both `CONTEXT.md` and `AGENTS.md`, treat the agent-auto-read file as canonical and flag the duplication. Treat a standalone `context-map.md` and one embedded in `AGENTS.md`/`CLAUDE.md` as one logical index; report any disagreement as a finding.

## Steps

1. **Discover (in scope).** Locate `context-map.md` (or its embedded location). Glob for in-scope `CONTEXT.md` / module-level `AGENTS.md`. Build, by path identifier only, the set of (a) modules the index claims and (b) module directories that exist.
   - If **no** index and **no** per-module file exist in scope (and a root check finds no `context-map.md`), report **"No Context Map found — nothing to audit"** and stop. Do not create one.
2. **Verify each `CONTEXT.md` against code (removals).** Extract claimed **entry points / public surface** and **boundaries**. For each claimed identifier/path/export/route, confirm it still exists (respect *Absence confirmed*). Gone → propose removal, or a correction if the rename is *Unambiguous*. For boundaries, verify only against first-party, non-test static imports / dependency manifests; where wiring is dynamic (DI, reflection, config), do not assert a violation from grep alone → Needs human judgment. Do **not** verify capability/why prose unless it names a concrete identifier you confirmed is gone.
3. **Validate the root index.** Confirm every link **resolves** (the referenced path exists) and every module with a context file is listed (flag dead links + missing entries); lists no module whose file was deleted/moved; carries no detail beyond one line per module (module-specific content → propose **moving it down**, nearest file wins).
4. **Coverage gaps.** Flag in-scope modules with **no** context file, and any context file whose module directory no longer exists (orphan).
5. **Size budgets.** Flag every *Over budget* file. Propose a **split** ONLY when a file is substantially over (>~225 lines) AND has separable sub-modules with existing sub-directories. Otherwise note "over budget — consider trimming". Flag low-signal content (inferable detail, restated file trees) as pruning candidates.
6. **Stale-by-change (additions only; Step 2 covers removals).** Flag a `CONTEXT.md` that **omits** an entry point grep confirms is now public, or describes a symbol whose signature/location changed. Name each specific line to add/change. If nothing beyond Step 2, omit this section.

## Output

A report only, in this order. If findings exceed ~50 changes, emit the Summary plus highest-severity items and list the remainder compactly.

1. **Summary** — counts: stale lines, broken links, missing entries, uncovered modules, orphan files, over-budget files; plus scope audited.
2. **Proposed changes** — grouped by file, with a one-line rationale citing `file:line`. Quote the exact current line(s); use `-` for removal and `+` for a correction. Do not synthesize unified-diff line numbers.
3. **Split suggestions** — for substantially-over-budget files only.
4. **Coverage gaps** — uncovered modules and orphan files, each with a one-line recommendation.
5. **Needs human judgment** — low-confidence items you deliberately did not auto-propose.

If a Context Map exists and is clean, say so in one line and stop. Do not invent work. Do not apply any changes.
````

---

### Teil C — Referenz: die vollständige Konvention

> **Wann:** Nur **lesen**, wenn du den exakten Standard brauchst (z.B. während Bootstrap/Audit oder bei einem Edge-Case). **Nicht** in die `CLAUDE.md` packen — dafür ist Teil A da. Optional als `CONVENTIONS.md` o.ä. im Repo ablegen, auf das Bootstrap/Audit verweisen.

````md
# Context Map — Project Convention

This repo uses a **Context Map**: small, modular, per-module context files that let any task load only the relevant slice instead of the whole project. Follow this standard exactly. It is the source of truth that any bootstrap or audit task should point to.

## The two file types

1. **Root index — `context-map.md`** at the repo root. A short map of the project's modules. May be embedded in or linked from `AGENTS.md` / `CLAUDE.md`.
2. **Per-module context — `CONTEXT.md`** in each module's directory. A **module** = a package, service, layer, or bounded context.
   - **One `CONTEXT.md` per logical module, not per directory.** If a module spans several directories, place its file at the nearest common ancestor (or its primary entry-point directory) and use Load-for pointers to the rest.
   - **Naming:** default to `CONTEXT.md`. Use `AGENTS.md` for these files **only** if this repo's agent auto-reads nested `AGENTS.md`. Never mix both conventions in one repo. Do **not** append module context into an `AGENTS.md` that already holds unrelated human or agent instructions — keep the module's context in its own `CONTEXT.md` and report the conflict. When reading, treat **both** filenames as Context Map files; when authoring, use whichever the repo already uses.

## What gets a `CONTEXT.md`

Create one for a directory only when it has **(a)** a distinct purpose, **(b)** a public surface other code calls, and **(c)** non-inferable rules. Typically: top-level packages / services / layers. Do **not** create one for leaf utility/helper folders or anything with nothing non-obvious to say.

**Tiny repos:** a single `CONTEXT.md` (or the `AGENTS.md`/`CLAUDE.md` itself) is the whole map. Add `context-map.md` only once there are multiple modules.

## Root `context-map.md` format

One heading, then one row per module — exactly: **module name** — **one-line purpose** — **path to its CONTEXT.md**. Nothing else. In large repos / monorepos, list only **top-level areas** (apps, services, packages); each area's `CONTEXT.md` indexes its own submodules. The root **never** enumerates every leaf module.

```
# Context Map

- **auth** — issues/verifies sessions and tokens — `services/auth/CONTEXT.md`
- **billing** — Stripe subscriptions & invoicing — `packages/billing/CONTEXT.md`
- **checkout-ui** — cart + payment screens — `apps/web/checkout/CONTEXT.md`
- **api** — public HTTP routing + request validation — `services/api/CONTEXT.md`
```
_(Paths are illustrative — use your repo's actual layout, whatever the stack.)_

## Required `CONTEXT.md` sections

Keep every section minimal; include only non-inferable, high-signal detail.

1. **Purpose** — 1–2 lines: what this module does and why it exists.
2. **Entry points / public surface** — the named entry points callers use (top-level exports, route prefixes, CLI commands). If more than ~7, summarize categories. Reference **stable identifiers**, not internal file paths or line numbers.
3. **Key dependencies & boundaries** — what it depends on, and **what NOT to touch** (invariants, owned data, internals callers must not reach into). Boundaries a parent declares bind its children.
4. **Non-obvious patterns + the WHY** — conventions, gotchas, deliberate trade-offs not visible from the code. Always give the reason.
5. **Load-for pointers** — breadcrumbs to drill down/sideways: point to sibling/child `CONTEXT.md` files or stable entry points, **not** volatile implementation paths. e.g. _"For payment retries, load `billing/retry/CONTEXT.md`."_ Pointers must be acyclic and resolve to a real path.

### Example `CONTEXT.md`

```
# auth — CONTEXT

## Purpose
Issues and verifies user sessions and bearer tokens for all services.

## Entry points / public surface
- `createSession(userId)`, `verifyToken(token)` — exported from package root
- Route prefix `/auth/*` (login, logout, refresh)

## Key dependencies & boundaries
- Depends on `db.users` (read-only) and the KMS signing key.
- DO NOT touch the `sessions` table from other modules — go through this API.
- Token format/claims are owned here; never decode tokens elsewhere.

## Non-obvious patterns + why
- Tokens are short-lived (15 min) by design; refresh is mandatory. WHY: limits
  blast radius of a leaked token. Do not raise the TTL to "fix" logouts.

## Load-for
- For rotation/expiry rules, load `services/auth/keys/CONTEXT.md`.
```

## Hard rules

1. **Keep files small.** Aim **under 150 lines per `CONTEXT.md`** and **under 60 lines for `context-map.md`** (counting non-blank lines). Push detail **down** into module files, never up into the root. When a context file sustainedly exceeds **~200 lines** or covers more than one cohesive module, first **compact**, then **split** the deepest cohesive section into a nested `CONTEXT.md` and replace it with a Load-for pointer — in the same change.
2. **Describe capabilities and the WHY, not file trees.** No directory dumps. Volatile paths/line numbers go stale and actively mislead.
3. **No auto-generated bloat.** Curated and human-reviewed beats long and generated. More rules ≠ better. Prune contradictory, ignored, or dead lines.
4. **Link, don't duplicate.** State each fact once; reference it from elsewhere.
5. **Living documentation.** Update the relevant `CONTEXT.md` — and `context-map.md` on any module add/remove/rename/move — in the **same commit/PR** as the code. Review the context edit alongside the code diff; reject lines that contradict, merely restate, or weren't verified. Stale context is worse than none.
6. **Keep working context clean.** For wide cross-module discovery, run scoped grep/glob (or delegate to a sub-agent that returns a digest) and keep only a short summary. Don't retain raw dumps in working context.

## Nesting & precedence

- Context is hierarchical: the root index points down to module files, which may point to nested module files.
- **The nearest `CONTEXT.md` to the edited code wins**; a deeper file overrides a broader one on conflict. Parent boundaries still bind children — a child cannot self-grant access a parent forbids.
- **Equidistant / multi-module edits:** apply each file within its own module's scope; for a direct sibling conflict, the file owning the code being edited wins.
````

---

### Teil D — Optional: ausführliche Task-Prompts (meist überflüssig)

> **Ehrlich:** Der **Lean-Block (Teil A)** ersetzt diese beiden im Alltag — er kodiert dasselbe Lade- und Pflege-Verhalten kompakt. Nutze die Langversionen **nur**, wenn dein Tool keine persistente Regel-Datei unterstützt (dann prependst du sie pro Task) oder ein schwächerer Agent der Kurzregel nicht zuverlässig folgt.

<details>
<summary><b>Load Context Map Slice</b> — pro Task voranstellen, lädt nur den relevanten Modul-Slice</summary>

````md
## Context loading protocol (do this BEFORE editing)

This repo uses a **Context Map**: a root `context-map.md` index plus a per-module `CONTEXT.md` (a "module" = a package, service, layer, or bounded context). A root-level `AGENTS.md`/`CLAUDE.md` may *host or link* the index; a module-directory `AGENTS.md` *is* that module's context file. Disambiguate by directory location, not filename.

**Do not analyze the whole project. Load only the slice this task touches.**

1. **Read the index.** Open the nearest `context-map.md` — the repo root, or the root of the sub-project this task targets. Read only the module list and paths. (Tiny single-module repo with no index: skip to step 3 and read its one `CONTEXT.md`, or use the fallback below.)
2. **Pick the target module(s).** Using the one-line purposes **alone**, pick the single module whose purpose most directly matches the task's primary action. Add a second module only if the task names an explicit interaction, or a step-4 pointer routes you there. Load at most 2–3 module files; if more seem required, narrow the task or escalate to a sub-agent. If no listed module matches the code the task clearly touches, treat the index as incomplete (see Fallback).
3. **Load only those modules' context file.** Open the chosen module(s)' `CONTEXT.md` and nothing more. If a context file is far over ~150 lines or dumps file trees, skim only its Purpose, entry points, boundaries, and the relevant pointer; note it for pruning.
4. **Drill down via pointers.** From each loaded file's entry points, boundaries, and "for X load Y" pointers, open **only** the file(s) you will edit plus the files those pointers name. Respect stated boundaries. When you must search, scope `grep`/`glob` to the target module's directory — never the whole repo. If a pointer/entry-point path does not resolve, treat that context file as stale: distrust its other paths, fall back to a scoped grep, and flag it for update. If a child file contradicts a parent, the nearest file wins — flag it, don't silently reconcile.
5. **State scope, then edit.** In one or two lines declare: (a) context files loaded, (b) module(s) in scope, (c) the intended change and boundaries you will not cross. Then edit.
6. **Close the loop.** Before finishing, confirm each loaded file's entry points and boundaries still match your change. State **"context unchanged"** or **"context updated: <what>"**. If you added public surface, changed a boundary, or altered a non-obvious pattern, update that `CONTEXT.md` in **this same change**.

## Guardrails

- **Stay in the slice.** No full-repo scan to "understand everything first."
- **Fallback (map missing/incomplete/stale).** Say so, then use a **targeted** `grep`/`glob` scoped to the likely module — not a whole-repo crawl — and fix or create the relevant entry afterward.
- **Wide exploration → sub-agent.** Escalate only if a scoped search spans 3+ candidate modules or fails after one round. Require it to return only paths + one line per module.
- **Keep current.** Update the relevant `CONTEXT.md` in the same change; PRUNE stale/inferable lines rather than only appending. Describe capabilities and the WHY, not file trees.
````

</details>

<details>
<summary><b>Keep the Context Map Current</b> — stehende Regel für kontinuierliche Pflege</summary>

````md
# Standing rule: keep the Context Map current with every code change

This project documents its architecture as a **Context Map**: a small root `context-map.md` index plus per-module `CONTEXT.md` files, loaded just-in-time so any task pulls only the relevant slice — never the whole project. (On agents that auto-read nested `AGENTS.md`, name the per-module files `AGENTS.md`. Use one such file per directory — never both.)

**Trigger:** any change that alters a module's entry points, contracts, boundaries, or non-obvious behavior. Pure-internal refactors with no surface change, and comment/whitespace/test-only edits, need no doc update.

Update the relevant Context Map file(s) **in the same change** as the code, shown in the same diff for human review. This is **incremental**: touch only what your change affected — never re-document the whole project.

## Steps

1. **Find the owning file(s).** Walk up from each edited directory and stop at the first context file; that module owns the change. Edit only that file. If the owning module has no context file yet, create one and follow step 3. If the edit is not in any module (e.g. a top-level script), update the root `context-map.md` entry instead.
2. **Read narrowly.** Read only the file(s) you will edit, plus `context-map.md` when a module is added/removed/renamed. Do not scan unrelated modules to "check consistency."
3. **New module?** Create its context file with a one-line **Purpose** plus entry points and boundaries, and add a one-line entry + path to `context-map.md`.
4. **Add only high-signal, non-inferable detail** — a one-line **Purpose** (set once); new/changed **entry points**; changed **contracts or boundaries** (incl. what this module must NOT touch); new **non-obvious patterns and the WHY**; **pointers** ("for X, see Y").
5. **Replace, don't duplicate.** Edit superseded lines in place. Never record the same fact twice; if the same fact sits in both a parent and a child file, keep it in the child and remove the duplicate from the parent (only when that file is already in scope for this change). A child may never relax a boundary its parent declares.
6. **Delete on sight.** Remove any line your change made stale — and any pre-existing line in a file you opened that is now wrong, contradictory, or routinely ignored.
7. **Spot-check, don't trust blindly.** If a line contradicts the code in front of you (even code you didn't change), fix it in the same change.
8. **Respect the size budget (~150 lines/file).** If over: first trim low-value lines; split into nested files only when the file genuinely covers distinct sub-modules. Keep the root index small by listing only top-level modules.
9. **Keep index and files in sync.** On add/remove/rename, update the `context-map.md` entry (on removal, delete file + entry together). When you split/move a file, update every pointer. Fix any dangling entry you notice.

## Do NOT

- Don't restate anything inferable from code (signatures, obvious imports, file trees). Give shape, entry points, and boundaries instead.
- Don't re-document or regenerate the whole project, or auto-generate bloat.
- Don't edit, scan, or touch modules you didn't change.

**Test for every line you add:** would an agent fail or go slower without it? If not, leave it out.
````

</details>

---

## Grundlagen & Quellen

Die Prompts setzen aktuelle Context-Engineering-Best-Practices um: *just-in-time retrieval*, *progressive disclosure*, kleine modulare Kontext-Dateien, „capabilities not file-trees", *living documentation* (im selben Commit aktualisieren), kein Auto-Gen-Bloat und Vermeidung von *context rot*.

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [agents.md — open format for guiding coding agents](https://agents.md/)
- [Augment Code — How to Build Your AGENTS.md (2026)](https://www.augmentcode.com/guides/how-to-build-agents-md)
- [Builder.io — Improve your AI code output with AGENTS.md](https://www.builder.io/blog/agents-md)
- [DEV — Use Nested AGENTS.md Files](https://dev.to/mcsee/ai-coding-tip-014-use-nested-agentsmd-files-3iec)
