# ADR-0006: Estimate off-menu foods with the LLM and save them on commit

- **Status**: Accepted 2026-12-27 (records decisions made 2026-03-03 and 2026-03-07)
- **Area**: data, llm
- **Deciders**: Dolev (with Claude as discussion partner)

## Context

When a food was missing from the database, the logging pipeline failed with `NO_MATCH` and the user could not log it.

The first fix had the LLM estimate the macros, but logged the entry with `food_id=NULL`. That lost the food's name, dropped the entry from stats queries that join `daily_logs` to `food_items`, and meant the same food was estimated again every time.

## Decision

When search finds no match, the LLM estimates the macros through the `MacroEstimation` schema, and the item is tagged `source="estimated"`. Estimated items go through the same confirmation step as every other item. Once the user confirms, `commit_node` creates a `FoodItem` with values converted to per-100g, scoped to that user, and links the log entry to it.

`search_food` looks at shared database foods first, and falls back to the user's own estimated foods only when there is no match.

## Alternatives considered

- **Fail on `NO_MATCH`** (the original behavior). Rejected because the user cannot log the food at all.
- **Log estimates with `food_id=NULL`** (the first version). Rejected because it breaks joins, loses the name and prevents reuse.
- **Create the `FoodItem` when estimating.** Rejected because a rejected confirmation would leave an orphaned row.

## Consequences

### What this makes easier

- Any food can be logged, and a confirmed estimate can be reused.
- Stats queries treat estimated and database foods the same way.
- Per-100g values let the macros be recalculated for a different amount.

### What this makes harder

- An inaccurate estimate is reused until someone corrects it.
- The same food can be saved more than once with different estimates. Deduplication was left out of scope.

### What we are committing to

- Every `FoodItem` has a `source`, and estimates are labeled as such in the confirmation preview.
- Nothing is written to the database before the user confirms.

## Revisit trigger

Reopen this when duplicate or inaccurate estimates cause wrong totals for a real user, or when estimated foods need to be shared between users.

## Related

- `docs/plans/hitl-batch-confirmation-and-off-menu.md`
- `docs/plans/estimated-food-item-persistence.md`
- `docs/patterns/hitl-confirmation.md`
- `src/agents/nodes/calculate_macros_node.py`, `src/agents/nodes/commit_node.py`, `src/services/food_service.py`
