# Individual Report: Lab 3 - Chatbot vs ReAct Agent

- **Student Name**: Phạm Thanh Lam
- **Student ID**: 2A202600491
- **Date**: 2026-04-06

---

## I. Technical Contribution (15 Points)

- **Modules Implemented**:
  - `src/tools/suggest_substitutions.py`
  - `src/tools/utils.py`
  - `src/tools/models.py`

- **Code Highlights**:
  - `suggest_substitutions()`: Internally calls `check_allergens()` to collect all
    violations, then iterates over each violation to find a safe dish via
    `find_safe_substitute()`, computing delta cost and nutrition for every swap.
  - `find_safe_substitute()`: Filters the catalog by matching category, excludes the
    original dish ID, rejects any dish whose allergens intersect the forbidden set,
    then returns the cheapest safe candidate sorted by `(cost_per_serving_vnd, id)`.
  - Pydantic models (`Dish`, `MenuDay`, `WeeklyMenu`, `AllergyGroup`, etc.) enforce
    strict structural validation: category matching per slot, unique day labels,
    allergen/tag normalization via `_normalize_string_list()`, and non-empty
    ingredient lists.

- **Documentation**:
  In the ReAct loop, `suggest_substitutions` acts as a **composite action tool**:
  it wraps two sub-operations (allergen check → substitution search) into one call,
  returning a structured `SuggestSubstitutionsOutput`. The agent reads the
  `data.suggestions` list and `warnings` field as an **observation**, then decides
  in the next `Thought` whether the menu is safe to finalize or if unresolved
  violations need to be escalated to the user.

---

## II. Debugging Case Study (10 Points)

- **Problem Description**:
  `find_safe_substitute()` returned `None` for 2 violations because the catalog had
  no allergen-free dish in that category. The agent entered an infinite loop,
  re-calling `suggest_substitutions` with the same inputs on every step.

- **Log Source** (`logs/2026-04-06.log`):
- **Diagnosis**:
  The system prompt had no instruction for the agent to handle a **permanently
  unresolvable state**. When `unresolved_violations` was non-empty, the LLM
  interpreted it as a transient error and retried — a prompt design gap, not a
  logic bug in the tool itself. The tool behaved correctly; the agent's reasoning
  policy was incomplete.

- **Solution**:
  Added an explicit stopping rule to the system prompt:
  > _"If `suggest_substitutions` returns `unresolved_violations` with the same
  > content across two consecutive observations, stop retrying, report the
  > unresolved items to the user, and terminate the loop."_
  > Additionally added a hard `max_steps = 10` guard in the ReAct loop controller
  > as a safety net against any future infinite-loop edge cases.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

1. **Reasoning**: The `Thought` block made the agent's decision process explicit and
   traceable. For example, before calling `suggest_substitutions`, the agent would
   state: _"check_allergens returned 3 violations on Wednesday and Thursday, so I
   need to find substitutes before the menu can be approved."_ A plain chatbot would
   produce a menu answer directly from learned patterns without ever verifying
   allergen safety against real catalog data — it could confidently return an unsafe
   menu with no indication of error.

2. **Reliability**: The ReAct agent performed _worse_ than a chatbot on simple,
   self-contained queries such as _"List all dishes in the soup category."_ The
   multi-step overhead — tool invocation, JSON parsing, observation formatting,
   loop iteration — introduced noticeable latency and occasional output-parse
   failures. For these cases, a direct chatbot answer from training knowledge was
   faster and equally accurate.

3. **Observation**: Environmental feedback from tool outputs directly shaped the
   agent's next action in a measurable way. When `check_allergens` returned zero
   violations, the agent correctly skipped `suggest_substitutions` entirely and
   moved to constraint checking. When violations existed, the `matched_allergens`
   list from the observation was passed verbatim into the next tool call's
   parameters — demonstrating genuine grounding in live data rather than relying
   on the LLM's internal assumptions.

---

## IV. Future Improvements (5 Points)

- **Scalability**: Replace synchronous sequential tool calls with an **async task
  queue** (e.g., Celery + Redis). When multiple violations exist across different
  days, substitution lookups can run in parallel, significantly reducing total
  response time for large weekly menus.

- **Safety**: Introduce a **Supervisor LLM** layer that inspects each `Action`
  before execution. It would reject malformed tool inputs, flag repeated identical
  calls (the infinite-loop pattern above), and enforce a policy that the agent must
  report to the user when a violation cannot be resolved — preventing silent failure.

- **Performance**: Replace the linear catalog scan in `find_safe_substitute()` with
  a **vector database** (e.g., Qdrant or Weaviate) that stores dish embeddings with
  allergen metadata as filterable fields. At query time, the system retrieves the
  top-K semantically similar dishes in the correct category with allergen filters
  applied at the index level, reducing lookup from O(n) to sub-millisecond at scale.

---

> [!NOTE]
> Submit this report by renaming it to `REPORT_PhamThanhLam.md` and placing it in this folder.
