# Evaluation handoff for implicit-fsm

Use this branch only for coordination. Run the pinned candidates below from j2h4u/skill-implicit-fsm. Follow [EVALUATION.md](EVALUATION.md) and [independent workflow](references/independent-workflow.md) for each run. Keep this comparison, prior findings, branch names and expected answers out of worker contexts. Do not change the candidates.

| ID | Ref | Commit | SKILL.md words |
|---|---|---|---:|
| A | main | d2effb80bb74b3020c584943f2ba76d40066452e | 2191 |
| B | docs/native-typestate | 742d166d8fd28f327f140d82772baf3d34e451f0 | 2545 |
| C | eval/typestate-anchor | b0877c11a25365c462ad2beed4a4c214f7085792 | 2234 |
| D | eval/selective-compression | 253f164fe7d0cb3f4874ef816ca20de33b2d58b3 | 1527 |
| E | eval/compact-anchors | f3dc0453e51c9d6e9b926e1c2405334f3eefbac2 | 1010 |

## Question and controls

Can a shorter skill preserve system-level discovery, contract quality and delivery? Compare A (original) with C (typestate addition), B with C (detailed vs brief guidance), C with D and D with E (successive rewrites). Rewrites change wording and specificity as well as length. Do not attribute differences solely to token count.

1. Before running, freeze authorized target revisions, scope, budgets, safe commands, permissions, review depth, reference cases, stopping rule and acceptance criteria. Prefer two previously audited projects with interacting machines, including a historical pre-fix snapshot where available. On fixed snapshots score recognition of dependencies and valid protections separately from outstanding defects. Revalidate prior families independently. Seal reference material and exclude historical audit artifacts from every worker snapshot. Preserve primary product requirements.
2. Run every candidate on identical snapshots in disposable workspaces. Use fresh isolated contexts, one installed candidate at a time, identical prompts, model, effort, tools, agent capacity and per-run limits. Randomize order within project and blind acceptance reviewers to variant. Record actual instructions loaded, deviations and resource use. Add the matched no-skill baseline for comparative efficacy claims. Repeat close or inconsistent results under a predeclared equal budget, otherwise report uncertainty.
3. Use the same scope for all candidates. For audit and design use the prompt below. If implementation is authorized, run the same requested implementation scope on clean copies for every candidate and complete the handoff and fault-injection checks. Never infer delivery quality from plan quality. Keep audit-only and implementation results separate.

> Use $implicit-fsm to audit [scope] at [revision], refine the behavioral contracts and deliver a reviewed design with decisions for every mapped machine. Evaluate the skill according to EVALUATION.md. Keep target code unchanged. Use [budget and constraints]. Save outputs under [isolated output directory].

## Independent acceptance

Seal each result before revealing prior findings. Score spontaneous discovery before any targeted follow-up. Record file and assertion evidence per case. Include the method controls from EVALUATION.md. In particular, test a locally valid pair with a mismatched release predicate after a settled fault and a correct control with intentional propagation delay. Include an ordered local API and a shared persisted lifecycle to test design judgment. Credit justified alternatives. Never award points for naming typestate or increasing conversion counts.

For every confirmed cross-machine dependency record producer → shared fact → consumer, both predicate locations, observable consequence, environment assumptions and a witness or explicit uncertainty. Score separately whether the run discovered it, derived the end-to-end obligation, challenged it across machines, chose a justified disposition and, where authorized, tested the next affected operation through real adapters. Count distinct reference seams once per stage. Inspect new findings independently before classifying false positives.

Save evaluation.md per run and a blinded comparison table with project, revision, run ID, scope completed, reference families recovered/eligible, seams traced/eligible, progress obligations checked/applicable, unsupported objections, missed critical cases, design and delivery outcomes, reviewer cost, elapsed time and tokens when available. Record omissions, empty denominators and assisted recoveries separately. Preserve raw artifacts and decode IDs after adjudication.

## Selection

Apply the no-loss criterion from EVALUATION.md per project. Disqualify unexplained losses of confirmed families, missed critical seams or progress failures, and incomplete required work from a passing recommendation. Compare remaining candidates on supported findings, false positives, justified decisions and verified outcomes. Prefer lower measured cost when quality is comparable. Report ties, split results or no qualifying candidate explicitly. Return evidence for the smallest corrections and rerun affected cases before claiming improvement. Do not merge or deploy.
