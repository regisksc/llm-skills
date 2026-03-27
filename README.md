# llm-skills

A collection of Claude Code skills for structured Flutter development.
Each skill is a focused instruction set for a specific phase of the development lifecycle —
designed to be invoked in sequence, produce indexed artifacts, and hand off context automatically to the next step.

---

## Flutter Skills

Located in `flutter/`. Install any skill by copying its folder to `~/.claude/skills/`.

```
flutter/
├── flutter-init/          ← pre-session project bootstrap
├── flutter-scope/         ← requirements + UX/UI direction
├── flutter-shell/         ← running app skeleton
├── flutter-feature/       ← one feature, end-to-end
├── flutter-review/        ← PR-style iteration review
└── flutter-app-builder/   ← full app construction (multi-sprint)
```

---

### `flutter-init`

**Invoke:** `/flutter-init` — no prompt needed.
**When:** Before any coding session. Run solo before the session starts.

Bootstraps a production-ready Flutter project:
- Pre-approves all Flutter dev tool permissions via `update-config` so nothing interrupts the session
- Pins Flutter via FVM, runs `flutter create`
- Adds Riverpod, go_router, Freezed, mocktail to `pubspec.yaml`
- Creates `.sessions/` artifact directory (gitignored) and `INDEX.md` — the session memory index
- First clean git commit

**Expected output:** A clean, runnable Flutter project committed to git. `.sessions/INDEX.md` ready to track all session artifacts.

---

### `flutter-scope`

**Invoke:** `/flutter-scope` + paste the raw feature/app description.
**When:** When you know what you're building, before writing any code.

Turns a raw description into a complete, approved scope document:
- Asks one batch of clarifying questions covering functional requirements, non-functional requirements (performance, accessibility, devices), and UX/UI intent — user answers once
- Fetches 2–3 browser design references (Dribbble, Behance, HIG) matching the app's tone
- Runs `superpowers:brainstorming` + `frontend-design` in parallel for requirements and design direction, then validates with `ui-ux-pro-max`
- Writes a timestamped, indexed artifact to `.sessions/` covering: screen map, acceptance criteria per feature, NFRs, color/typography/motion/layout direction
- Also writes `BACKLOG.md` with a prioritized sprint order
- Waits for explicit approval before proceeding

**Expected output:** `.sessions/001-TIMESTAMP-scope-[slug].md` — the root artifact for the session. `BACKLOG.md`. Does not write any code.

---

### `flutter-shell`

**Invoke:** `/flutter-shell` — no prompt needed (reads scope artifact automatically).
**When:** After scope is approved.

Builds the minimum viable running skeleton — no real feature logic:
- Reads the scope's **UX/UI Direction** section to drive all design decisions
- Invokes `frontend-design` for concrete color/typography/spacing tokens and `ui-ux-pro-max` for motion constants and state design guidelines
- Creates only the architecture directories the scope actually needs (domain / data / presentation, skipping unused layers)
- Wires Riverpod `ProviderScope`, GoRouter, and `MaterialApp.router` with stub providers and placeholder screens
- Writes `app_theme.dart` (tokens) and `app_motion.dart` (durations/curves) from the design skill outputs
- Produces a **Feature Kickoff Summary** in its artifact — the design token names, router structure, and UX constraints that every subsequent feature must respect
- Checkpoints: asks you to run the app and confirm the structure before proceeding

**Expected output:** A running app with navigation, theme, and placeholder screens. `.sessions/002-TIMESTAMP-shell.md` with the Feature Kickoff Summary.

---

### `flutter-feature`

**Invoke:** `/flutter-feature` + feature name + acceptance criteria (or reference to `BACKLOG.md`).
**When:** After shell is approved. Once per feature.

Builds one complete feature from domain to UI with full TDD:
- Reads the shell's Feature Kickoff Summary — design tokens are locked in before a line of code is written
- Assesses whether domain and UI layers can be built in parallel; dispatches sub-agents via `superpowers:dispatching-parallel-agents` when they can
- Full TDD cycle per layer: domain entity → repository interface → data implementation → Riverpod provider → widget/screen. Each layer: write test (RED), implement (GREEN), commit
- Enforces code comment policy: every public symbol documents intent, parameters, return value, and failure modes — not what the code does
- UI polish gate: skeleton loading states, designed error/empty states, touch targets ≥ 48dp, theme tokens only, no hardcoded values, `StatelessWidget` extraction (no widget-returning methods), `ListView.builder` for lists
- Writes an integration test when the feature crosses layer boundaries
- Produces a **Review Skim** section at the top of its artifact — files changed, ACs delivered, test counts, key decisions, deferred items — so `flutter-review` can orient without re-reading code
- Checkpoints at the end: run the app, shows what changed since the last stop

**Expected output:** One complete, tested, committed feature. `.sessions/NNN-TIMESTAMP-feature-[slug].md` with Review Skim at top.

---

### `flutter-review`

**Invoke:** `/flutter-review` or `/flutter-review --wrap` (final pass).
**When:** After shell or any feature. Acts like a PR reviewer.

Spawns 4 parallel review agents and synthesizes findings ranked by criticality:
- Reads the latest feature artifact's **Review Skim** section for fast orientation
- Agents cover: UX/UI quality (Apple-level polish, widget methods, performance patterns), Accessibility (semantic labels, contrast, touch targets, text scaling), Security (OWASP Mobile, secure storage, input validation), SOLID + Coherence (layer boundaries, DIP/ISP violations, dead code, comment quality)
- All findings merge into one ranked table: **P0** (block — fix before next feature), **P1** (urgent — fix before final review), **P2** (soon), **P3** (notes)
- Each finding has a stable ID (e.g. `R004-001`), file path, and one-line fix — fully actionable: "fix R004-001 and R004-003"
- Cross-references recurring issues from prior reviews by their original IDs
- `--wrap` adds a production-readiness section: release config, coverage gaps, missing golden tests, unresolved prior findings, final ship verdict

**Expected output:** `.sessions/NNN-TIMESTAMP-review-[slug].md` — a ranked finding table. `--wrap` adds a READY TO SHIP / NEEDS FIXES verdict.

---

### `flutter-app-builder`

**Invoke:** `/flutter-app-builder`
**When:** Full app construction from scratch — multi-sprint, production-grade.

The comprehensive end-to-end app builder. Covers everything from permissions bootstrap to final PR:
- One-time setup: permissions, FVM + 3 flavors (dev/staging/prod), clean architecture scaffold, design system
- Sprint loop: brainstorm → TDD implementation → sprint verification → checkpoint (repeat)
- Cross-cutting: security tests wired into every auth/storage sprint, SOLID compliance from Sprint 1, performance constraints enforced throughout
- Final ship: 4 parallel review agents (Architecture, Security, Flutter/Dart quality, TDD coverage) then `gsd:ship` → PR
- Includes a `references/` folder with: permissions allow-list, FVM/flavor setup, clean architecture SOLID patterns, TDD patterns, security patterns

**Expected output:** A production-ready multi-screen Flutter app across multiple sprints, ending in a PR.

---

## Session Index & Context Recovery

All skills that produce artifacts write to `.sessions/INDEX.md` — a running index of every artifact produced in the session:

| ID | Timestamp | Type | Slug | Summary | File |
|----|-----------|------|------|---------|------|

This enables natural language recovery commands:
- `"execute the latest feature"` → loads last feature artifact, proceeds
- `"fix P0s from review 003"` → loads review 003, acts on P0 findings by ID
- `"recover intent from ~20 min ago"` → finds closest timestamp, **shows the candidate and asks for confirmation** before loading

---

## Skill Flow

```
/flutter-init
      ↓
/flutter-scope  ← paste raw description
      ↓ (approve plan)
/flutter-shell
      ↓ (run app, confirm structure)
/flutter-feature [feature A]
      ↓
/flutter-review           ← optional between features
      ↓
/flutter-feature [feature B]
      ↓
/flutter-review --wrap    ← final production check
```
