---
name: flutter-feature
description: Use to build one complete feature end-to-end: domain entities, data layer, Riverpod providers, and polished UI with full TDD cycle, enforced code comments, and an integration test when the feature crosses layers. One invocation per feature. Registers the artifact in .sessions/INDEX.md.
version: 0.0.2
---

# Flutter Feature

Builds one feature from domain to UI with TDD throughout.
Produces an indexed, timestamped artifact capturing intent and output for future recovery.

**Input:** Feature name + acceptance criteria.
**Precondition:** Shell must exist and be running. `.sessions/INDEX.md` must have a `shell` entry.

---

## Step 0 — Read index and context

Read `.sessions/INDEX.md`. Find:
- Latest `shell` entry → read its **Feature Kickoff Summary** section — this is your primary context: design tokens, router file, stub providers, architecture dirs, UX constraints
- Latest `scope` entry → read for the full feature acceptance criteria and NFRs
- Any previous `feature` entries → understand what's already built, avoid duplication

The shell's Feature Kickoff Summary contains the design tokens you must use. Do not introduce new colors, durations, or spacing values outside `AppColors`, `AppSpacing`, and `AppMotion`.

Get next ID and timestamp:
```bash
date +"%Y-%m-%dT%H:%M"
```

Identify `parent_ids` = [scope-ID, shell-ID, ...any previous feature IDs this one depends on].

---

## Step 1 — Assess parallel opportunity

Check if the feature has a clearly independent domain layer and UI layer.

**Dispatch parallel sub-agents** (via `superpowers:dispatching-parallel-agents`) when ALL of these are true:
- Domain entity + repository interface are fully specifiable without knowing the UI
- Widget structure is fully specifiable without knowing the data implementation
- Neither agent writes to the same files

**Agent A — Domain + Data:**
> Build the domain entity, repository interface, and stub data implementation for [feature].
> Read `.sessions/INDEX.md` and load the scope artifact for context.
> TDD cycle: write tests first (RED), implement (GREEN).
> Comment every public class and method: intent, parameters, return value, failure modes.
> Do not touch any file under `presentation/`.

**Agent B — Widget skeleton:**
> Build the widget structure for [feature] using hardcoded placeholder data.
> Read `.sessions/INDEX.md` and load the scope artifact for screen/navigation context.
> Every sub-element must be an extracted `StatelessWidget` — no widget-returning methods.
> Use `const` constructors everywhere possible.
> Do not connect to any provider yet.
> Do not touch any file under `domain/` or `data/`.

After both complete: wire providers to widgets, run full test suite.

**Run sequentially** when: feature touches fewer than 3 files, or domain shape depends on UI decisions.

---

## Step 2 — TDD: domain layer

Invoke `tdd` skill.

```
test: unit test for entity validation and equality
RED:  fvm flutter test → must fail
impl: entity (pure Dart, zero Flutter imports)
GREEN: fvm flutter test → must pass
commit: "test(domain): add [Entity] tests"
        "feat(domain): implement [Entity]"
```

**Comment policy — enforced on every public symbol:**

```dart
/// Represents a single workout session logged by the user.
///
/// [id] Unique identifier, generated at creation time (UUID v4).
/// [startedAt] UTC timestamp of session start.
/// [exercises] Ordered list of exercises. May be empty if started
///   but no exercises were added before closing.
///
/// Construct via [WorkoutSession.create] to enforce invariants.
/// Throws [InvalidSessionException] if startedAt is in the future.
class WorkoutSession extends Equatable { ... }
```

Reject this pattern — describes *what*, not *why*:
```dart
final String id; // the id  ← useless comment
```

Usecase interface + failures:
```
test:   unit test against the abstract usecase interface (mock the datasource it needs)
RED:    fails (not implemented)
impl:   abstract usecase class (single method, single responsibility) + sealed failure hierarchy
        If the usecase is purely chaining domain operations with no external I/O,
        implement it directly here in domain/usecases/. Otherwise keep it abstract.
GREEN:  passes
commit: "feat(domain): [Feature] usecase interface and failures"
```

**SRP rule:** One usecase class = one operation. Never group `getX`, `createX`, `deleteX` into one class — each is its own usecase. If you feel the urge to write a second method, extract a second usecase.

---

## Step 3 — TDD: data layer

```
test:   unit test for the concrete usecase implementation
        mock the adapter/datasource it depends on — not a repository
RED:    fails
impl:   concrete usecase in data/usecases/
        it calls the adapter (or datasource directly if viable) to achieve its goal
GREEN:  passes
commit: "test(data): add [Feature] usecase tests"
        "feat(data): implement [Feature] usecase"

[if external service / ML / device API]
test:   unit test for the adapter (mock the platform/SDK client)
impl:   adapter in data/adapters/ that implements the domain datasource interface
        e.g. MLKitAdapter implements MLDataSource
        The adapter is localized — it knows only about one external concern
commit: "feat(data): implement [Feature] adapter"
```

**Adapter rule:** The adapter implements the domain datasource interface — it has no knowledge of usecases. The usecase knows about the datasource interface — it has no knowledge of the adapter. Wiring happens in DI only.

---

## Step 4 — TDD: Riverpod provider

```
test:   ProviderContainer unit test
RED:    fails
impl:   provider that executes the usecase via ref.watch (usecase injected, not repository)
GREEN:  passes
commit: "test(providers): add [Feature] provider tests"
        "feat(providers): implement [Feature] provider"
```

Provider comment template:
```dart
/// Provides [ReturnType] for [feature].
///
/// Watches [OtherProvider] for [reason].
/// Emits AsyncLoading while fetching, AsyncError<[FailureType]>
/// on usecase failure, AsyncData on success.
@riverpod
Future<List<WorkoutSession>> workoutSessions(Ref ref) async { ... }
```

---

## Step 5 — TDD: presentation

Invoke `tdd` skill.

```
test:   widget test — pump with mock provider, assert all UI states
        (loading skeleton, error + retry, data rendered, empty state)
RED:    fails
impl:   screen + widgets
        - Every sub-element is a StatelessWidget (no Widget _buildX())
        - const constructors on every qualifying widget
        - ListView.builder / GridView.builder for any list
        - FadeTransition not Opacity for animated transparency
        - RepaintBoundary around independently-animated subtrees
        - Image: always width/height + cacheWidth/cacheHeight
GREEN:  passes
commit: "test(ui): add [Feature] widget tests"
        "feat(ui): implement [Feature] screen and widgets"
```

UI polish gate (required before marking done):
- [ ] Loading → skeleton/shimmer, not bare spinner
- [ ] Error → message + retry action
- [ ] Empty → designed state, not blank screen
- [ ] Touch targets ≥ 48×48dp
- [ ] Typography uses theme text styles only
- [ ] Colors use theme tokens only
- [ ] Spacing on a 4/8dp scale

---

## Step 6 — Integration test (conditional)

Write when feature crosses two or more of: UI → Provider → Repository → Datasource → Network/DB, or triggers navigation.

```dart
// integration_test/[feature]_test.dart
void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  testWidgets('[Feature] end-to-end flow', (tester) async {
    // boot real app with test overrides for network/db
    // exercise the full user flow
    // assert final UI state
  });
}
```

Commit: `"test(integration): add [Feature] e2e test"`

---

## Step 7 — Update BACKLOG.md

Mark the feature done:
```markdown
- [x] [Feature name]
```

---

## Step 8 — Write artifact and update index

Write `.sessions/[ID]-[TIMESTAMP]-feature-[slug].md`:

```markdown
---
id: [ID]
timestamp: [TIMESTAMP]
type: feature
slug: [feature-slug]
parent_ids: [[scope-ID], [shell-ID], [any-previous-feature-IDs]]
summary: [Feature name] — [N unit tests, N widget tests, N integration tests]
---

## Review Skim

> Fast-read section for flutter-review. Contains everything needed to orient a review
> without reading code. Keep this section accurate and complete.

- **Feature:** [name]
- **Acceptance criteria:** [N delivered / N total — list any not delivered]
- **Files changed:** [list of file paths added or modified]
- **Tests:** [N unit / N widget / N integration]
- **Key design decisions:** [e.g. "used BottomSheet instead of full screen for add form — scope allowed this"]
- **Deferred to backlog:** [list or "none"]
- **Known risks:** [e.g. "provider rebuilds on every keystroke — deferred optimisation"]

---

## Context Recovery

**App:** [one line from scope] (see ID [scope-ID])
**Built on:** Shell (ID [shell-ID])[, Feature X (ID Y)]
**This artifact:** [Feature name] feature, completed at [TIMESTAMP]

To resume: the feature is complete and committed. Run `fvm flutter run` and
navigate to [screen name]. All [N] tests pass.
To re-execute this feature from scratch: read the acceptance criteria below
and invoke `/flutter-feature [feature name]`.

---

## What was built

### Acceptance criteria delivered
[List from scope, checked off]

### Entities
[Entity names and their key fields]

### Provider
[Provider name, what it returns, what it watches]

### Screens / widgets
[Screen name → key widgets extracted]

### Tests
- Unit: [N] (domain + data + provider)
- Widget: [N] (screen states covered)
- Integration: [N or "none — feature is self-contained"]

### Commits in this feature
[git log --oneline since shell commit]

### Known gaps / deferred to backlog
[anything discovered but not implemented]
```

Append to `.sessions/INDEX.md`:
```
| [ID] | [TIMESTAMP] | feature | [slug] | [summary] | .sessions/[filename] |
```

---

## Step 9 — Checkpoint

```
Feature: [name] — complete (ID: [ID])

Since the last stop:
- [entity/entities added]
- [provider behavior]
- [screens/widgets built]
- Tests: [N unit / N widget / N integration]

Run the app → navigate to [screen]. You should be able to:
- [user action 1]
- [user action 2]

Next in backlog: [Feature B]
→ /flutter-review to review this iteration
→ /flutter-feature [Feature B] to continue
```

**Stop. Wait for the user.**
