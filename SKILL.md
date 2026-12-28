---
name: implicit-fsm
license: LICENSE.md
description: Discover implicit finite-state machines, refine their behavioral contracts, and implement justified explicit state machines with independent verification. Use only when the user explicitly requests FSM discovery, analysis or conversion, extraction or audit of implicit or explicit invariants, or creation of an invariant registry. General code review, refactoring, debugging, specification recovery, and incidental mentions of states or invariants do not trigger this skill.
---

# Implicit FSM Discovery, Contract Refinement and Implementation



Reconstruct → challenge → design → implement → verify. Treat implementation as evidence. Discovery alone returns a map and preliminary decisions. For invariant work reconstruct the relevant FSM context. Full FSM work starts with discovery. Keep audit artifacts separate and target code unchanged until implementation is authorized. Use isolated fixtures. Live operation requires explicit authorization.

For contract audits, design and implementation, follow the [independent workflow](references/independent-workflow.md) within the stages below. The coordinator tracks obligations in the FSM map and registry.

1. **Discovery → FSM map.** Establish goals, contracts, scope and revision. Inspect all first-party code within scope, including auxiliary paths. Justify generated/vendor exclusions. Risk sets order. Separate screening, discovery coverage and review depth. Property limits do not narrow discovery. Trace flag clusters, status writers, guards, callers and owners. Give each implicit candidate or explicit machine a stable ID, purpose, representation, representable combinations, evidenced reachability, permitted states and uncertainties. Factor large spaces. Map source → destination, event, guard, effects, mutation and entry file:line, test assertions and gaps. Optional Mermaid stateDiagram-v2 views reference the map and disclose omissions.
   - **System view.** Step back from individual machines. Trace end-to-end workflows across owners, adapters and storage. Inventory cross-FSM seams on the map. For each, identify the producer, consumer and predicates controlling admission, progress or reclamation. Include dependencies mediated by queries or shared state.

2. **Specification mining and invariant refinement → R0.** Link safety, liveness and assumptions to FSMs, seams and product-wide obligations. Separate requirements, inference, observations and implementation guarantees. Record preconditions, sampled populations and trigger activation. Challenge necessity, sufficiency, exceptions, conflicts and omissions. Preserve provenance for implications under matching assumptions. Adjudicate product value separately. Check invalid combinations, direct-call bypass, recovery, concurrency and required reachability against intentional terminals and allowed delays.
   - **Composition.** State end-to-end progress obligations under explicit environmental assumptions, including bounded retention or reclamation after settled faults. Trace both sides of each handoff for disagreement even when each machine is locally valid.

3. **Independent research → R1.** Assign a separate researcher to each R0 property. Include definitions, assumptions and access to the entire product and primary requirements. Trace producers, mutators, consumers and breakers across the product. Where feasible, validate trace-derived candidates on executions or inputs not used for inference; independent agent context is not independent data. Return supporting and opposing evidence, exceptions, dependencies, consequences, actual coverage and gaps. The coordinator reconciles reports into R1.

4. **Adversarial audit → R2.** Assign a new adversarial reviewer to each R1 property. Challenge actual compliance, required scenarios the constraint blocks and invalid scenarios its relaxation admits. Assign a separate fresh-context review of the entire registry as one contract, including cross-group conflicts, cross-machine seams (whether a terminal or settled state in one machine silently blocks progress or resource reclamation in another, and whether boundary predicates are duplicated or drifted across adapters or storage queries), and requirements absent from R1; use related groups and end-to-end scenarios to check compatibility, reachability and progress. Findings are not mandatory. Reconcile into R2.

   - **Mechanical verification.** Before accepting a mechanically checkable finding, run the smallest decisive check with the project’s declared toolchain. Record versions, command, expected and observed outcomes. If blocked, mark the claim unverified. Independent agreement cannot replace execution.

5. **Adjudicate → Rfinal.** Resolve by evidence. Record compliance separately from relevant / redundant / contrary to confirmed goals / unresolved. List missing requirements. Separate implementation, formulation and requirement defects. Preserve counterexamples and revisit dependencies. Unknown purpose or implication alone cannot justify removal. Distinguish observations, tests and proofs with assumptions and bounds. Failed proof obligations may be unreachable.

6. **Design and challenge the plan.** Give the architect and plan critic the map, adjudicated properties and code. For each ID, compare the current representation, a concrete simplification and the smallest explicit machine. Actively seek duplicated transitions, scattered writes, redundant state and coupled lifecycles. Weigh clarity, extensibility, testability, correctness and migration cost. A demonstrated defect is optional.
   - **Typestate.** Prefer native typestate, phantom types or state-specific APIs where they make illegal transitions unrepresentable. Distinguish transition legality from ownership and aliasing guarantees. Verify static enforcement with positive and negative compiler or type-checker tests. Keep runtime guards for external or shared state.
   - Choose `CONVERT` when explicit transitions offer a clear net benefit. `SIMPLIFY` by removing or deriving state, consolidating transitions or isolating owners. Preserve coordination through one authoritative predicate or explicit handoff per boundary. Make stalls observable in unattended work.
   - For each `RETAIN`, explain the specific cost or negligible benefit of the strongest alternative. Rejecting an elaborate FSM still leaves simpler changes to consider. For `INVESTIGATE`, identify the missing fact and how to obtain it. Resolve questions answerable from available evidence now.
   - The plan critic challenges every deferral and retention and flags unnecessary conversions. Use no conversion quota.
   - **Freeze the plan before implementation.** Reconcile every mapped ID in `Rfinal.md`, rank decisions by benefit, risk and uncertainty, and record the review. Carry each selected ID into the plan or ticket with decision, current → target design, contract dependencies, a structural acceptance check and observable behavior to preserve or change. Preserve these commitments across handoffs and grouped fixes.

## Artifacts and stopping

Use a new audit directory per run, outside target source by default. Record the revision and dirty changes; without Git, record a content fingerprint of the inspected snapshot. Do not initialize Git. Do not silently combine evidence from different code versions.

Keep the initial FSM map, immutable `R0.md`, `R1.md`, `R2.md`, `Rfinal.md`, separate agent reports and an append-only `journal.md`. Each registry entry needs: stable ID and statement; linked FSM IDs; scope, assumptions and kind; factual status; product category and basis; evidence for/against with source locations and evidence strength; dependencies/conflicts; coverage/gaps; proposed disposition; review history. Preserve lineage when splitting or merging properties. Journal: old claim/verdict → new claim/verdict → evidence → reason → report. Agents return reports; only the coordinator writes registry generations. Record later model and implementation changes without overwriting the initial map.

Reconcile prior families against current evidence. Distinguish independent rediscovery from assisted recovery. Preserve actual review history of late discoveries.

Respect scope and resource constraints. Reserve whole-contract review and adjudication. No invented caps or sampling in place of full review. Complete all in-scope work unless blocked. Report gaps and reasons. One research and adversarial pass each, revisit concrete conflicts or new evidence. For skill trials, evaluation or improvement complete [EVALUATION.md](EVALUATION.md) alongside requested work.

## Project improvement — when requested

For an audit alone, have the acceptance reviewer check the final registry and any requested recommendations after plan review. For authorized implementation, give the implementer the frozen plan or existing accepted task, code and contract. Fix confirmed in-scope defects at their source. Keep requirement changes separate. Record approved revisions against the original FSM IDs.

For each `CONVERT`, start from the accepted contract. Group transition outcomes by what the caller observes and what can happen next. Include exits that end one operation while shared state still governs others. Use these distinctions in all three deliverables:

1. **Runtime.** Explicit states, events, guards and transitions on real call paths. Map model elements to owners, callers and effects. Prefer pure decisions.
2. **Checkable specification.** Initial states, transition relation, assumptions, properties and exact procedure for applicable safety, reachability, deadlock and conditional progress. Report inputs, bounds, omissions and proof status. Show reachable triggers and detection of a violating trace or mutation per check. Verify eventual progress on every admissible run, including stalls and avoidance cycles despite unrelated enabled work.
3. **Generated stateful PBT/MBT.** Compare real behavior with a separate model and independent contract assertions. Reset and shrink. Exercise valid paths, rejections, initial/terminal states, overlapping guards and effect order. Pin boundaries and regressions. Control clocks, failures and async interleavings or document exclusions. Consider Hypothesis stateful or Schemathesis for Python.

**Test across operations.** For each distinct consequence, drive the real caller to that outcome and try the next affected operation. Include both continued processing and terminal exits where applicable. Choose inputs for which losing the update would change the next result. Fake external dependencies while preserving internal decisions and effects. Assert the observable result beyond the callback or state snapshot. For interacting FSMs, generate composite sequences through real adapters or isolated persistence and assert end-to-end progress.

**Show the evidence per ID.** Report the changed revision, before → after design, model mapping, commands and results. Link each distinct outcome to a test and its observable assertion. Report any untested outcome explicitly. Record observed state, transition and sequence coverage, exploration bounds, observability and gaps. Generation settings alone do not establish coverage. Missing runtime changes, specification, checking procedure or mapping, or absent, unrun or failing required tests leave the conversion incomplete. Passing tests do not prove model-code equivalence.

**Independent acceptance.** Check each ID against the original plan and approved revisions. Trace real callers, verify removal of obsolete paths and rerun structural and behavioral checks. Automate objective checks where feasible. Break a transition or effect in a disposable copy to test detection. Only reviewed, passing changes count as accepted. Report gaps per ID.
