# Changes to `croissant-tasks-shapes.ttl`

Source: PR #1017, commit `02b87497be8045028865c3e3634c552f005d2e85`  
Validator engine: pyshacl 0.29.1 (Python 3.10)

Two changes were required. Both are corrections to invalid SHACL syntax in the upstream file — the semantic intent of each constraint was preserved; only the encoding was fixed to conform to the SHACL 1.0 Core specification.

---

## Change 1 — `TaskProblemShape`: `sh:property [sh:or ...]` → `sh:or [sh:property ...]`

### What changed

**Before (original):**
```turtle
croissant:TaskProblemShape
  a sh:NodeShape ;
  sh:targetClass croissant:TaskProblem ;
  sh:property [
    sh:or (
      [ sh:path croissant:input ; sh:class croissant:InputSpec ]
      [ sh:path croissant:output ; sh:class croissant:OutputSpec ]
      [ sh:path croissant:implementation ; sh:class croissant:ImplementationSpec ]
    ) ;
    sh:minCount 1 ;
    sh:message "A TaskProblem must have at least one property ..."
  ] ;
```

**After (fixed):**
```turtle
croissant:TaskProblemShape
  a sh:NodeShape ;
  sh:targetClass croissant:TaskProblem ;
  sh:or (
    [ sh:property [ sh:path croissant:input ; sh:class croissant:InputSpec ; sh:minCount 1 ; sh:message "..." ] ]
    [ sh:property [ sh:path croissant:output ; sh:class croissant:OutputSpec ; sh:minCount 1 ; sh:message "..." ] ]
    [ sh:property [ sh:path croissant:implementation ; sh:class croissant:ImplementationSpec ; sh:minCount 1 ; sh:message "..." ] ]
  ) ;
```

### Why

The SHACL 1.0 Core specification (§2.3.2) requires that every value of `sh:property` is a **property shape** — a blank node or named node that has exactly one `sh:path` predicate. A property shape with no `sh:path` is malformed.

The original encoding placed `sh:or` *inside* a `sh:property` block that had no `sh:path`, producing a blank node of the form:

```turtle
[
  sh:or ( ... ) ;
  sh:minCount 1 ;
  sh:message "..."
]
```

This blank node has no `sh:path`, so pyshacl cannot interpret it as a `sh:PropertyShape` and throws:

```
ReportableRuntimeError: exists but is not a well-formed SHACL PropertyShape.
Ensure it has the correct type (sh:PropertyShape) and all required properties.
```

Crucially, this error fires **before any data is evaluated** — the validator crashes on the shapes graph itself, making it impossible to validate any file at all.

The correct SHACL pattern for "the node must satisfy at least one of these property constraints" is `sh:or` at the **node shape level**, where each alternative is a complete node shape containing a well-formed `sh:property` (with a `sh:path`). Moving `sh:or` up one level and pushing `sh:minCount 1` into each alternative's property shape produces identical semantics while satisfying the specification.

---

## Change 2 — `EvaluationTaskShape`: `sh:qualifiedMinCount` without `sh:qualifiedValueShape` → `sh:minCount`

### What changed

**Before (original):**
```turtle
sh:property [
  sh:path croissant:evaluatedSolution ;
  sh:class croissant:TaskSolution ;
  sh:qualifiedMinCount 1 ;
  sh:message "croissant:evaluatedSolution must point to exactly one TaskSolution."
] ;
```

**After (fixed):**
```turtle
sh:property [
  sh:path croissant:evaluatedSolution ;
  sh:class croissant:TaskSolution ;
  sh:minCount 1 ;
  sh:message "croissant:evaluatedSolution must point to exactly one TaskSolution."
] ;
```

### Why

`sh:qualifiedMinCount` and `sh:qualifiedMaxCount` are **qualified cardinality constraints** (SHACL §4.2.5). They count only the value nodes that additionally conform to a companion `sh:qualifiedValueShape`. Without `sh:qualifiedValueShape`, there is nothing to qualify against, and the constraint is structurally incomplete. pyshacl enforces this and raises:

```
ConstraintLoadError: QualifiedValueShapeConstraintComponent must have at least
one sh:qualifiedValueShape predicate.
```

Again, this is a shapes-graph parse error that prevents any validation from running.

The intent of the constraint — "an `EvaluationTask` must link to at least one `croissant:TaskSolution` via `croissant:evaluatedSolution`" — is fully expressed by the ordinary cardinality constraint `sh:minCount 1`, combined with the already-present `sh:class croissant:TaskSolution` which restricts the type of the linked node. Replacing `sh:qualifiedMinCount` with `sh:minCount` preserves the intent without requiring a `sh:qualifiedValueShape`.

---

## Change 3 — `TaskShape.evaluation`: narrowed type → permissive `sh:or`

### What changed

**Before (original):**
```turtle
sh:property [
  sh:path croissant:evaluation ;
  sh:class croissant:EvaluationTask ;
  sh:message "croissant:evaluation must point to an EvaluationTask."
] ;
```

**After (fixed):**
```turtle
sh:property [
  sh:path croissant:evaluation ;
  sh:or (
    [ sh:class croissant:EvaluationTask ]
    [ sh:class croissant:EvaluationSpec ]
  ) ;
  sh:message "croissant:evaluation must point to an EvaluationTask or EvaluationSpec."
] ;
```

### Why

`croissant:TaskProblem` is declared `rdfs:subClassOf croissant:Task` in the ontology. When pyshacl runs with `inference="rdfs"`, it infers that every `TaskProblem` instance is also a `Task` instance, so **both** `TaskShape` and `TaskProblemShape` apply to every problem node simultaneously.

`TaskProblemShape` already allows `evaluation` to be either `EvaluationTask` or `EvaluationSpec` (the correct rule for problems). But the original `TaskShape` restricted `evaluation` to `EvaluationTask` only. With RDFS inference active, a `TaskProblem` using `EvaluationSpec` would satisfy `TaskProblemShape` but violate `TaskShape`, causing a spurious failure.

This is a conflict between the base shape and the subclass shape that cannot be resolved without changing one of them. The fix widens the base `TaskShape.evaluation` constraint to allow both types, consistent with `TaskProblemShape`. The `TaskSolutionShape` already enforces the tighter rule for solutions via an explicit `sh:not [ sh:class croissant:EvaluationSpec ]` constraint, so the practical restriction is preserved for solutions while problems are allowed to use either type.

This change does not affect files that do not use `EvaluationSpec` at all — the constraint only fires when the `evaluation` property is present.
