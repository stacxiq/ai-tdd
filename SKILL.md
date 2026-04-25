---
name: ai-tdd
description: "AI-optimized Test-Driven Development. Research-first TDD that eliminates wasted iterations by deeply understanding codebase patterns, auth flows, and conventions BEFORE writing tests or code. Produces correct tests and production-quality implementations in minimal round-trips. Use when: implementing new features, adding database columns, scoping resources, building API endpoints, fixing bugs, or any task where automated tests should verify the work. Covers Laravel (Nova, Sanctum, API), Flutter, and general backend development."
---

# AI-TDD — Research-First Test-Driven Development

AI-optimized TDD methodology that replaces the human-centric "minimal code + many iterations" cycle with a research-heavy, write-once approach. The insight: AI doesn't need small cognitive steps — it needs **complete context** to write correct code on the first pass.

## Core Philosophy

Traditional TDD for humans:
```
Write minimal test → Watch fail → Write minimal code → Watch pass → Refactor → Repeat
```

AI-TDD (this skill):
```
Deep research → Write complete tests → Confirm red → Write production code → Confirm green → Done
```

**Why:** Every AI iteration is a mutation risk. Extra round-trips don't build AI confidence — they introduce chances for regression, context confusion, and drift. The goal is **fewest possible iterations with highest correctness**.

## When to Activate

Use this skill when:
- Implementing any new feature that needs tests
- Adding columns/relationships to existing models
- Building or modifying API endpoints
- Scoping resources (warehouse, tenant, user)
- Fixing bugs (write regression test first)
- Any task where the user says "TDD", "test-driven", or "write tests"

## The AI-TDD Cycle

### Phase 1: RESEARCH (Most Critical — Spend 60% of Effort Here)

Before writing a single line of test or code, build **complete understanding** of:

#### 1.1 Pattern Archaeology
- Find 2-3 existing implementations of the same pattern in the codebase
- Study them line-by-line: what fields, what boot methods, what scopes, what Nova queries
- Note the EXACT approach — don't assume, read the code

```
Example: Adding warehouse_id to a model?
→ Read DamagedItem, Cashier, Order models
→ Read their Nova resources (indexQuery pattern)
→ Read their controllers (how they filter)
→ Read their migrations (nullable? constrained?)
→ Read their tests (how they set up auth)
```

#### 1.2 Auth & Context Flow
This is the #1 source of wasted iterations. Before writing tests, answer:
- What auth guard does the endpoint use? (`web`, `sanctum`, `cashier_api`)
- What model is the authenticated user? (`User`, `Cashier`, `Customer`)
- What property holds the warehouse/tenant ID on that model? (`current_working_warehouse_id` vs `warehouse_id`)
- How do existing tests authenticate for this guard? (`actingAs`, `Sanctum::actingAs`)

```
Example: Testing a cashier API endpoint?
→ Route uses auth:sanctum
→ Authenticated model is Cashier (not User)
→ Cashier has warehouse_id (not current_working_warehouse_id)
→ Tests use Sanctum::actingAs($cashier)
```

#### 1.3 Database Schema Context
- Read existing migrations for the table you're modifying
- Check column types, nullable status, foreign key conventions
- Check if the table uses soft deletes
- Check factory definitions for required fields

#### 1.4 Test Infrastructure
- Read existing test files for the feature area
- Note the setUp() method — what's already bootstrapped?
- Note what traits are used (RefreshDatabase, CreatesProduction, etc.)
- Note assertion patterns the codebase prefers

### Phase 2: WRITE COMPLETE TESTS

Write tests that are **correct on the first attempt**. No "minimal" versions.

#### Rules:
1. **One test per behavior** — but write the FULL test, not a skeleton
2. **Use the correct auth** — from Phase 1 research, not guessing
3. **Use the correct model properties** — from Phase 1 research
4. **Follow existing test style** — match setUp patterns, assertion style, naming conventions
5. **Include edge cases** — if you know them from research, write them now

#### Test Naming Convention:
```
test_{feature}_{expected_behavior}
test_{feature}_{edge_case_description}
```

#### Test Structure:
```php
public function test_[what_it_does]()
{
    // Arrange — set up preconditions (use factories, follow existing patterns)
    // Act — perform the action
    // Assert — verify the outcome
}
```

### Phase 3: CONFIRM RED

Run the tests. They MUST fail. But verify they fail **for the right reason**:

- Missing column → correct (we haven't migrated yet)
- Missing method → correct (we haven't implemented yet)  
- Auth error → WRONG (our test setup is incorrect — fix before proceeding)
- "Table not found" → WRONG (migration issue — fix before proceeding)
- Syntax error → WRONG (our test code is broken — fix before proceeding)

**STOP RULE:** If tests fail for the WRONG reason, fix the test first. Do NOT proceed to implementation with a broken test. A test that fails for the wrong reason proves nothing when it passes.

### Phase 4: WRITE PRODUCTION CODE

Write the **complete, correct implementation** in one pass. Not minimal. Not scaffolding. Production-quality.

#### Rules:
1. **Follow the patterns found in Phase 1** — use the same approach as existing code
2. **Implement everything the tests expect** — migration, model changes, controller changes, Nova changes
3. **Don't add what tests don't cover** — no speculative features
4. **Match existing code style exactly** — indentation, spacing, ordering of methods

#### Implementation Order (for typical feature):
```
1. Migration (database layer)
2. Model (fillable, boot, relationships, casts)
3. Controller/Service (business logic)
4. Nova Resource (admin UI scoping)
5. Translations (if applicable — ar.json, en.json)
```

### Phase 5: CONFIRM GREEN

Run tests. All new tests must pass. All existing tests must not regress.

**If a test fails:**
1. Read the error carefully — don't guess
2. Identify if it's a test issue or implementation issue
3. Fix the ROOT CAUSE, not the symptom
4. Re-run

**If existing tests break:**
1. This is a regression — take it seriously
2. Understand WHY they broke before fixing
3. The fix should not compromise your new feature

### Phase 6: VERIFY (Optional but Recommended)

- Verify existing tests still pass: `php artisan test` (full suite)
- For UI changes: check the browser
- For API changes: quick manual test with curl/httpie if helpful

## Anti-Patterns to Avoid

### 1. Iteration Addiction
```
BAD:  Write skeleton test → fail → add one line → fail → add another → pass
GOOD: Write complete test → fail for right reason → write complete implementation → pass
```

### 2. Auth Guessing
```
BAD:  Use actingAs($user, 'web') for an API endpoint → debug for 3 iterations
GOOD: Research the route middleware first → use correct auth → works first try
```

### 3. Pattern Assumption
```
BAD:  "I think models use warehouse_id" → write code → wrong property name
GOOD: Read 3 existing models → confirm exact property → write correct code
```

### 4. Premature Implementation
```
BAD:  "I know how to do this" → write code → tests reveal wrong assumptions
GOOD: Research first → confirm assumptions → write code that matches reality
```

### 5. Test-After Rationalization
```
BAD:  Write implementation → write tests that pass → never saw them fail
GOOD: Always write tests first → always see red → then green
```

## Checklist (Use Before Starting Every Task)

```
RESEARCH:
[ ] Found 2-3 existing examples of same pattern
[ ] Know the auth guard and authenticated model
[ ] Know the correct property names (warehouse_id vs current_working_warehouse_id)
[ ] Read existing test setUp() for the feature area
[ ] Read relevant migrations for schema context

TESTS:
[ ] Tests written completely (not minimal skeletons)
[ ] Tests use correct auth method
[ ] Tests follow existing naming/style conventions
[ ] Tests ran and failed for the RIGHT reason

IMPLEMENTATION:
[ ] Follows patterns found in research phase
[ ] Migration + Model + Controller + Nova all done
[ ] No speculative code beyond what tests verify

VERIFICATION:
[ ] All new tests pass
[ ] No regressions in existing tests
```

## Quick Reference: Common Laravel Patterns

### Adding a column scoped to warehouse:
```
Research: Read DamagedItem, Cashier, Order for the pattern
Migration: nullable foreignId with constrained + nullOnDelete
Model: Add to fillable, boot() creating callback, belongsTo relationship
Controller: where('warehouse_id', auth()->user()->warehouse_id)
Nova: indexQuery with Warehouse::currentId()
```

### Adding an API endpoint:
```
Research: Read routes/api.php for middleware, read existing controller
Route: Add to correct middleware group
Controller: Follow existing response format
Test: Use correct auth (Sanctum::actingAs for API, actingAs for web)
```

### Adding a Nova resource:
```
Research: Read 2-3 existing Nova resources for field patterns
Resource: Follow existing field order, permission keys, search fields
Scoping: indexQuery if warehouse-scoped
Translations: Add labels to ar.json and en.json
```
