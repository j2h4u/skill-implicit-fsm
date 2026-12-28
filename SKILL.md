---
name: implicit-fsm
license: LICENSE.md
description: Discover implicit finite-state machines, refine their behavioral contracts, and implement justified explicit state machines with independent verification. Use only when the user explicitly requests FSM discovery, analysis or conversion, extraction or audit of implicit or explicit invariants, or creation of an invariant registry. General code review, refactoring, debugging, specification recovery, and incidental mentions of states or invariants do not trigger this skill.
---

# Implicit FSM Discovery, Contract Refinement and Implementation


Reconstruct → challenge → design → implement → verify. Treat implementation as evidence. Discovery alone returns a map and preliminary decisions. For invariant work reconstruct the relevant FSM context. Full FSM work starts with discovery. Keep audit artifacts separate and target code unchanged until implementation is authorized. Use isolated fixtures. Live operation requires explicit authorization.

For contract audits, design and implementation, follow the [independent workflow](references/independent-workflow.md) within the stages below. The coordinator tracks obligations in the FSM map and registry.

1. **Discovery → map.** Establish goals, contracts, scope and revision. Inspect all in-scope first-party code including auxiliary paths. Justify exclusions. Risk orders work. Separate screening, discovery coverage and property depth. Trace flags, lifecycle owners, callers and writers. Per stable FSM ID record purpose, implicit/explicit representation, representable vs reachable vs permitted states, hypotheses, source/event/guard/destination/effects, entry and mutation file:line, test assertions and gaps.
   - **Implicit persistent lifecycles.** Treat multi-step persistent mutations as potential state machines, even within a single request. Examine intermediate durable states, partial failure, crash recovery and how downstream consumers interpret incomplete results.
   - **System view.** Step back from individual machines. Trace end-to-end workflows across owners, adapters and storage. Inventory cross-FSM seams on the map. For each, identify the producer, consumer and predicates controlling admission, progress or reclamation. Include dependencies mediated by queries or shared state.

2. **Specification mining → R0.** Link invariants, safety, liveness and assumptions to machines, seams and product. Separate observations, inferred and required behavior. Preserve scope, populations, trigger activation, evidence and implications. Challenge necessity, sufficiency, exceptions, bypasses, races, recovery, conflicts and omissions.
   - **Composition.** State end-to-end progress obligations under explicit environmental assumptions, including bounded retention or reclamation after settled faults. Trace both sides of each handoff for disagreement even when each machine is locally valid.

3. **R1.** One independent researcher per property with full product and requirements access. Trace producers through breakers. Seek disconfirmation and held-out executions. Reconcile evidence and gaps.

4. **Adversarial audit → R2.** Assign a new adversarial reviewer to each R1 property. Challenge actual compliance, required scenarios the constraint blocks and invalid scenarios its relaxation admits. Assign a separate fresh-context review of the entire registry as one contract, including cross-group conflicts, cross-machine seams (whether a terminal or settled state in one machine silently blocks progress or resource reclamation in another, and whether boundary predicates are duplicated or drifted across adapters or storage queries), and requirements absent from R1; use related groups and end-to-end scenarios to check compatibility, reachability and progress. Findings are not mandatory. Reconcile into R2.

   - **Mechanical verification.** Before accepting a mechanically checkable finding, run the smallest decisive check with the project’s declared toolchain. Record versions, command, expected and observed outcomes. If blocked, mark the claim unverified. Independent agreement cannot replace execution.

5. **Rfinal.** Adjudicate by evidence. Separate compliance from relevance / redundancy / conflict with goals / unresolved. Record missing requirements, counterexamples and dependent revisions. Preserve requirements despite logical redundancy. Distinguish observations, bounded checks and proofs. Failed obligations may be unreachable.

6. **Design.** Architect and independent critic compare current design, simplification and smallest explicit machine per ID against map, contract and code. Weigh clarity, correctness, extensibility, testability and migration. Challenge deferrals and needless work.
   - **Typestate.** Prefer native typestate, phantom types or state-specific APIs where they make illegal transitions unrepresentable. Distinguish transition legality from ownership and aliasing guarantees. Verify static enforcement with positive and negative compiler or type-checker tests. Keep runtime guards for external or shared state.
   - Justify CONVERT / SIMPLIFY / RETAIN / INVESTIGATE against strongest alternative. Resolve available evidence. Require one authoritative predicate or handoff per seam and observable stalls.
   - Freeze reviewed Rfinal.md before implementation. Rank by benefit, risk and uncertainty. Preserve IDs, decisions, current → target, dependencies, structural and behavioral acceptance across handoffs. Record approved revisions.

## Evidence and stopping

Fresh external audit directory per run. Pin revision and dirty state or fingerprint. Preserve initial map, immutable R0/R1/R2/Rfinal Markdown registries, separate reports and append-only journal. Coordinator alone records claim lineage, assumptions, evidence for/against with locations, coverage, dependencies, verdict changes, rationale and actual reviews. Reconcile prior families and distinguish assisted recovery.

Complete scope without invented caps. Reserve whole-contract review. Revisit concrete conflicts or new evidence. Report blockers and gaps. For trials or skill improvements complete [EVALUATION.md](EVALUATION.md). Independently accept audits after plan review.

## Authorized implementation

Follow frozen plan or accepted task. Fix root causes. Separate requirement changes. For each CONVERT distinguish observable outcomes and subsequent operations including shared state after local exits. Require all three deliverables.

1. **Runtime.** Explicit states, events, guards and transitions on real call paths. Map model elements to owners, callers and effects. Prefer pure decisions.
2. **Checkable specification.** Initial states, transition relation, assumptions, properties and exact procedure for applicable safety, reachability, deadlock and conditional progress. Report inputs, bounds, omissions and proof status. Show reachable triggers and detection of a violating trace or mutation per check. Verify eventual progress on every admissible run, including stalls and avoidance cycles despite unrelated enabled work.
3. **Generated stateful PBT/MBT.** Compare real behavior with a separate model and independent contract assertions. Reset and shrink. Exercise valid paths, rejections, initial/terminal states, overlapping guards and effect order. Pin boundaries and regressions. Control clocks, failures and async interleavings or document exclusions. Consider Hypothesis stateful or Schemathesis for Python.

**Test across operations.** For each distinct consequence, drive the real caller to that outcome and try the next affected operation. Include both continued processing and terminal exits where applicable. Choose inputs for which losing the update would change the next result. Fake external dependencies while preserving internal decisions and effects. Assert the observable result beyond the callback or state snapshot. For interacting FSMs, generate composite sequences through real adapters or isolated persistence and assert end-to-end progress.

Report per ID revision, before/after, model mapping, commands, results, outcome → assertion, observed transition and sequence coverage, bounds and gaps. Missing deliverables or missing, unrun or failing required tests block completion. Independent acceptance checks original commitments, real callers and obsolete paths, reruns checks and injects a transition or effect fault in a disposable copy. Only reviewed passing changes count.
