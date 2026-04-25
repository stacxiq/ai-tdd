# AI-TDD: Research-First Test-Driven Development for Claude Code

A Claude Code skill that replaces the traditional "minimal code + many iterations" TDD cycle with a **research-heavy, write-once approach** optimized for AI-assisted development.

## The Problem

Traditional TDD was designed for humans who benefit from small cognitive steps:

```
Write minimal test → Fail → Write minimal code → Pass → Refactor → Repeat
```

When AI follows this cycle, every iteration is a **mutation risk** — each round-trip introduces chances for regression, context confusion, and drift. The extra iterations don't build AI confidence; they waste tokens and introduce errors.

## The Solution

AI-TDD shifts the safety mechanism from **iteration** to **research**:

```
Deep research → Write complete tests → Confirm red → Write production code → Confirm green → Done
```

| | Traditional TDD | AI-TDD |
|---|---|---|
| **Safety from** | Small steps + refactoring | Deep research before writing |
| **Test style** | Minimal skeleton first | Complete and correct first try |
| **Implementation** | Minimal code to pass | Production-quality in one pass |
| **Iterations** | 5-8 typical | 2-3 max (red → green → verify) |
| **Refactor phase** | Always needed | Rarely needed |
| **Error source** | Under-tested code | Under-researched context |

## The AI-TDD Cycle

### Phase 1: RESEARCH (60% of effort)

Before writing any code, build complete understanding:

- **Pattern Archaeology** — Find 2-3 existing implementations of the same pattern. Read them line-by-line.
- **Auth & Context Flow** — What guard? What model? What property holds the tenant/warehouse ID? How do tests authenticate?
- **Database Schema** — Read migrations, check column types, nullable status, FK conventions.
- **Test Infrastructure** — Read setUp(), traits, assertion patterns.

### Phase 2: WRITE COMPLETE TESTS

Write tests that are correct on the first attempt. Not skeletons. Not minimal. Complete.

### Phase 3: CONFIRM RED

Run tests. Verify they fail for the **right reason** (missing feature, not broken test).

### Phase 4: WRITE PRODUCTION CODE

Complete, correct implementation in one pass following patterns found in research.

### Phase 5: CONFIRM GREEN

All new tests pass. No regressions in existing tests.

## Installation

### Option A: Global (all projects)

```bash
# Clone this repo
git clone https://github.com/stackx/ai-tdd.git

# Symlink into Claude Code skills
ln -s "$(pwd)/ai-tdd" ~/.claude/skills/ai-tdd
```

### Option B: Per-project

```bash
# From your project root
mkdir -p .claude/skills/ai-tdd
cp SKILL.md .claude/skills/ai-tdd/SKILL.md
```

### Option C: Direct copy

```bash
mkdir -p ~/.claude/skills/ai-tdd
curl -o ~/.claude/skills/ai-tdd/SKILL.md \
  https://raw.githubusercontent.com/stackx/ai-tdd/main/SKILL.md
```

## Usage

The skill auto-activates when you mention TDD, test-driven, write tests, implement feature, add column, scope resource, build API endpoint, or fix bug with test.

You can also invoke it manually:

```
/ai-tdd add warehouse_id to invoices table with scoping
```

## Real-World Example

**Task:** Scope food menus by warehouse in a Laravel + Nova project.

**Without AI-TDD (6 iterations):**
1. Write minimal test → fails (wrong auth guard)
2. Fix auth → fails (wrong property name)
3. Fix property → fails (scope method doesn't work with sanctum)
4. Switch to explicit where → fails (Cashier vs User model)
5. Fix model → passes
6. Refactor

**With AI-TDD (2 iterations):**
1. Research: read DamagedItem/Order/Cashier patterns, discover auth:sanctum uses Cashier model with `warehouse_id` (not `current_working_warehouse_id`), read existing test setUp
2. Write complete tests + complete implementation → all pass first try

**Result:** 3x fewer iterations, 0 wasted debugging cycles.

## Key Anti-Patterns It Prevents

| Anti-Pattern | What Happens | AI-TDD Fix |
|---|---|---|
| Auth Guessing | Wrong guard → 3 debug iterations | Research route middleware first |
| Pattern Assumption | Wrong property name → rework | Read 3 existing models first |
| Iteration Addiction | Skeleton → add line → add line | Write complete code from research |
| Premature Implementation | Skip research → wrong assumptions | 60% effort on research phase |

## Tech Stack Coverage

Built and tested with:
- **Laravel** (Nova 5, Sanctum, API resources)
- **Flutter** (Provider, GetX, Retrofit)
- **General backend** (any framework with testable patterns)

## License

MIT
