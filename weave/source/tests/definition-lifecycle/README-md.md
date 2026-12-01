---
title: "tests/definition-lifecycle/README.md"
noindex: true
---

```md
# Separate writers

These are planned acceptance cases, not passing tests. Apply the [shared case requirements](../README.md) to each branch.

**The three kinds of change.** Exercise each: an ordinary-data change, a new definition version and a managed-constitution change, including recovery from a partly materialised change. Comments need no recompilation, and new definitions never rewrite old records.

**Applied policy.** Change a tunable policy value without changing the domain version; retain both in transition history. Run an experiment whose subject is a rule set. Make the assigned experiment arm unavailable, and prove that an allowed fallback records the revision and arm actually used, with the failed assignment visible on its own. A rejected fallback must produce no transition. Compare what the transition history records with the evaluator's actual inputs, rather than checking only that labels were written.
```
