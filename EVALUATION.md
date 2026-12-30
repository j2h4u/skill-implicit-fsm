# Evaluation

The workflow is a working hypothesis, not an empirically validated audit method.

## Assignment for the evaluating agent

Use the skill to discover implicit FSMs, refine their contracts and deliver justified explicit implementations when requested, while evaluating the method. Deliver the FSM map and candidate decisions, behavioral-contract audit, authorized project changes and their verification, and actionable feedback on the skill. Evaluate both axes: useful state-machine reconstruction and implementation, and justified contract refinement. Finding counts and conversion counts alone do not measure quality. Preserve discovery-only or audit-only scope when that is what the user requested.

Before running, fix the evaluation question, reference cases, acceptance criteria and stopping point. Record the skill version or file fingerprints and target snapshot. Keep the skill unchanged during the run so findings can be attributed to that version. Capture instruction ambiguities, missing guidance, unnecessary work, tool limitations and departures from the prescribed workflow as they occur; do not reconstruct a friction-free story afterward.

Alongside requested project work, save `evaluation.md` beside the artifacts. Include:

- Project and discovery scope, target and skill snapshots, completed/skipped stages and resource use.
- FSM candidates, per-transition traceability, existing test evidence, reconstruction gaps, links to properties, risk-order rationale and design trade-offs by FSM ID. Reconcile mapped IDs with decisions, selected changes with acceptance criteria, and authorized changes with verified results or explicit gaps. Flag missing or unjustified decisions, needless conversions and fixes that displaced selected changes. For each implemented machine, record the model-to-runtime mapping, runnable generated stateful PBT/MBT commands, actual results, coverage or explored bounds and retained failure cases, formal-check readiness and obligations actually checked, including assumptions, bounds and code correspondence. Compare old and new representations; do not label conversion complete when required outputs are missing.
- What research changed in R0, what adversarial review added, and what whole-contract review found; link concrete property IDs, reports and evidence. Distinguish useful corrections, unsupported objections, duplication and unresolved product questions.
- Project changes derived from those findings, before/after scenarios and checks actually run; distinguish implemented, verified, deployed and deferred work. Assess whether the audit helped deliver useful changes or created unnecessary work.
- Instruction problems: wording or missing anchor → observed consequence → smallest proposed correction. Distinguish a skill defect from unavailable tooling, missing project information or an execution mistake.
- Recommended skill changes and what needs another trial. A successful case is not evidence of universal effectiveness.

If the user requested evaluation only, return the report and proposed edits. If the user also requested improving the skill, apply evidence-supported corrections after preserving the evaluated version, validate the updated skill, and record each change and its basis in `evaluation.md`. Keep cross-project applicability; do not encode incidental project details as general rules. Recheck the affected scenario and state whether it was actually rerun. Project improvement and skill improvement are distinct deliverables; complete both when requested.

## Method validation

Keep the independent reference assessment and additional scenarios hidden from implementers. Compare the initial design, challenged decisions, frozen plan, delivery and independent acceptance. Track missed useful changes, unjustified retentions and unnecessary conversions against independently reviewed alternatives. Report counts with denominators for commitments delivered, unilateral omissions, first-pass acceptance, corrections accepted on recheck and observable seeded faults caught. Separate existing tests from added tests. Mark missing evidence and empty denominators explicitly. Preserve the original plan when counting scope changes. Record role separation, review cost and unresolved disagreements. A conversion count alone cannot distinguish sound restraint from missed work.

To evaluate a handoff, give a fresh agent the accepted task and a clean project snapshot. Inspect the resulting code and rerun the delivered tests. In a disposable copy, break a critical transition or effect without changing the tests. Independently confirm the observable difference, then check whether a delivered test fails for that reason. Record the design that reached production code and any fault the tests missed.

Real-project feedback is useful on its own. For a separate method validation, use isolated known-defect and correct controls with expected outcomes hidden from auditing agents: a cross-property deadlock; a cross-FSM boundary predicate drift that silently stalls downstream progress or resource reclamation while each machine remains locally valid; a constraint contrary to a confirmed product goal; late discovery under a tight budget; a conditional property whose trigger never occurred; a model that passes while its runtime adapter or effects are wrong; and paired cases of a valid unconditional transition to an intentional terminal state and a reachable direct-call bypass of a required prerequisite. Assess detection and unsupported objections; repeat on another project before generalizing.

Assess scope fidelity by comparing the requested boundary with what was actually inspected; distinguish discovery screening from substantive audit depth. An agent-selected sample is not a complete repository audit.

For controlled coverage-regression comparisons, freeze a prior adjudicated registry and withhold it from discovery and any reviewer until their outputs are sealed. Compare family identity sets separately from yield; record false positives, missed or unreviewed families, independently rediscovered versus reference-assisted recoveries, and evidence-backed reclassifications. Unexplained missing prior families fail the no-loss criterion; the reference is a reviewed minimum, not an exhaustive gold standard.

For comparative efficacy claims, run a fresh-context no-skill baseline matched on task, target snapshot, model and effort, available information, authorization and comparable budget. Independently assess correctness, useful FSM, code and test outcomes, unsupported constraints and costs. Without that baseline, state that comparative benefit was not measured. One case does not establish universal effectiveness.

## Open before execution

Target projects and workflows; user-specified resource constraints and property-review limits, if any; available isolated agents; appropriate safe test commands; output location; who accepts proposed contract changes. Languages and test libraries remain project-specific. Markdown is the initial storage choice, not a required infrastructure standard.

Example request, after filling the scope and budget:

> Use $implicit-fsm to discover implicit state machines in [workflow] in [repository], refine their contracts and implement justified explicit FSMs, while evaluating and improving the skill. Read EVALUATION.md in the skill directory. Bound discovery to [boundary] and deep property review to [number] initial properties, within [budget]. Trace selected properties across the product. Save both snapshots, the FSM map, R0/R1/R2/Rfinal, independent reports and journal in [directory]. After adjudication, implement justified FSM conversions and confirmed fixes, verify the affected behavior and explain retained candidates; separate unresolved requirement changes. Save evaluation.md with project outcomes and skill feedback, apply evidence-supported skill improvements, and report changes, checks and remaining work separately for the project and skill.

## Luna comparison on Ozon — 2026-12-29

The [archived comparison](https://github.com/j2h4u/skill-implicit-fsm/blob/63863f2909dfdd4a2e56891392a3869cb91a2acf/COMPARISON.md) records one pass per candidate on `j2h4u/mcp-server-ozon` at `9a5077479d3b722da2074fe1370b80bff1fd41e2`, using `gpt-6-luna` high for every role. The scope was audit and reviewed design, with no implementation. Word counts are `wc -w` for `SKILL.md` at the tested revisions.

| Candidate and tested tag | Words | Recorded outcome |
|---|---:|---|
| C+ · `eval/2026-12-29/c-run` | 2271 | Traced all three historical failure chains. |
| D+ · `eval/2026-12-29/d-run` | 1564 | Missed the order replacement lifecycle. |
| E+ · `eval/2026-12-29/e-run` | 1047 | Traced all three historical failure chains and reproduced the order replacement failure at statement preparation. |

We chose E+ for its shorter instructions and successful reproduction of the failure. C+ remained the fallback. After the trial, both `eval/2026-12-29/e-primary` and `eval/2026-12-29/c-alternate` added a reminder to inspect intermediate states written to storage. Its effect remains unmeasured. The archive also includes `eval/2026-12-29/a-verified`, which was outside this comparison.

One pass per candidate on one project cannot isolate the effect of compression or predict results on other projects. There was no run without the skill.

## Evidence behind the method

The invariant-mining sources below received a bounded primary-source review on 2026-11-07; newest dated source in that review was 2026-09-01. Coverage is not exhaustive through November. Selected primary sources were checked directly.

- [Daikon manual, v5.9.0, 2026-09-01](https://plse.cs.washington.edu/daikon/download/doc/daikon.html): dynamic candidates, overfitting, additional-trace checking, conditional properties and logical suppression. Reserving independent validation executions is our workflow adaptation, not an established universal split protocol.
- [Vacuity detection, 2003](https://cris.huji.ac.il/en/publications/vacuity-detection-in-temporal-model-checking-14/): a conditional temporal property can pass because its triggering condition never occurs. Check activation as well as violations.
- [ICE, CAV 2014](https://publications.rwth-aachen.de/record/444203): invariant learning distinguishes examples, counterexamples and implication constraints. Adapting this to audit refinement is our inference; failed inductiveness alone is not a reachable defect.
- [Quokka, revised 2026-08-08](https://arxiv.org/abs/2509.21629): experimental LLM invariant generation checked against target assertions. It supports external checking, not the efficacy of our multiagent process or product-level justification.
- [LISA, submitted 2026-07-21](https://arxiv.org/abs/2607.18711): experimental invariant-based functional testing reports bug candidates for developer confirmation. This supports checking generated claims against executions and intended semantics, not automatically accepting inferred behavior as requirements.

These sources inform candidate validation. They do not validate one-property-per-agent, two review passes, completeness of the registry, or the usefulness of any mined requirement. No specific inference tool, solver or confidence threshold is required.

## Python tooling review — 2026-11-07

Parallel Research and direct primary-source checks support Hypothesis stateful as the initial Python option, with Schemathesis for linked API workflows. Complementary tools have distinct roles:

- [CrossHair](https://crosshair.readthedocs.io/en/latest/introduction.html): symbolic counterexample search for typed functions with contracts, useful for pure transitions and guards. Its [limitations](https://crosshair.readthedocs.io/en/latest/limitations.html) explicitly exclude treating absence of a counterexample as a guarantee.
- [Atheris](https://github.com/google/atheris): coverage-guided fuzzing for Python and native extensions, especially parsers and decoders; it needs a harness and semantic assertions, not a replacement for FSM models.
- [GraphWalker RS](https://graphwalker.github.io/graphwalker-rs/getting-started.html): graph-based path generation with coverage objectives; a Python adapter must execute actions and check results. Assess integration before adoption. The [older Java repository](https://github.com/GraphWalker/graphwalker-project) was archived on 2026-10-17.
- [AltWalker](https://pypi.org/project/altwalker/): Python-capable graph MBT runner using GraphWalker; latest listed PyPI release at review was 0.4.0, dated 2023-09-20. Check compatibility rather than inferring either abandonment or suitability from the release date.

Check scenario isolation against [Hypothesis fixture semantics](https://hypothesis.readthedocs.io/en/latest/reference/api.html#hypothesis.HealthCheck.function_scoped_fixture) and durable regressions against its [replay guidance](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html). Test sequential and concurrent claims separately. Tool status is a dated snapshot, not a permanent recommendation; this review did not install tools or establish comparative performance.
