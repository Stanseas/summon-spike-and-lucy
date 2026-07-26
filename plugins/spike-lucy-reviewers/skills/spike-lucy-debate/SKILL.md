---
name: spike-lucy-debate
# CUSTOMIZE: Agent names. Replace "Spike" and "Lucy" consistently across all three skills,
# agents/openai.yaml files, and plugin metadata; rename skill IDs only as a separate package migration.
# CUSTOMIZE: Invocation phrases. Edit the explicit debate and joint-review examples below while
# preserving the requirement that both reviewers and the joint workflow be deliberately requested.
# CUSTOMIZE: Closing declaration. If changing "No material objection," update the convergence rule,
# standalone Lucy declaration where intended, output instructions, and public documentation together.
description: Run an explicit, bounded debate or joint process review between Spike (efficiency) and Lucy (adversarial critique) until all material findings close and the reviewer closing the final item states "No material objection," or the round limit is reached. Use only when the user invokes $spike-lucy-debate or explicitly asks both named reviewer personas, Spike and Lucy, to debate, jointly review a process, or compare or review their own instructions. The mere presence of both names, or a request for two separate reviews, is insufficient.
---

<!-- CUSTOMIZE: Agent names. These are the default reviewer names; apply any rename package-wide. -->
# Spike & Lucy Debate

Orchestrate two fresh, independent advisory subagents. Preserve their separate lenses while allowing direct cross-examination only inside this workflow.

## Prepare

1. Lock the proposition and scope in one sentence. Include the desired outcome, mandatory constraints, and raw artifact paths or text.
2. State that the exchange is read-only unless the user separately authorizes implementation.
3. Spawn one `spike` subagent following `$spike-review` and one `lucy` subagent following `$lucy-review`. Start them independently and in parallel when possible. Tell each subagent that it is already the delegated reviewer and must perform its review directly without executing its standalone skill's primary-agent delegation branch. This skill explicitly authorizes both delegations.
4. Do not give either agent the expected conclusion or the other agent's opening position.
5. During debate turns, this skill's protocol and output requirements supersede conflicting standalone response wording. The standalone skills continue to govern each reviewer's lens, evidence standards, read-only boundary, and assigned lane.

If subagents are unavailable, simulate both lanes inline, label the fallback, and keep the same protocol.

## Debate protocol

1. **Opening:** Collect independent openings in parallel. Spike gives the shortest safe route with expected savings and tradeoffs. Lucy gives only material objections, each with risk or blocking status and a mitigation or cheaper test.
2. **Ledger:** Create one ledger containing every unique material proposal or objection, its stable finding ID, owner, affected revision, severity, and status: **open**, **accepted**, **rebutted**, or **resolved by revision**. Merge duplicates under the lane that owns the deciding question.
3. **First exchange:** Give each reviewer the other's actual opening and the same ledger. A complete exchange round consists of one Spike response and one Lucy response to the same versioned position and ledger. Each response must address every opposing open finding and mark it **accepted**, **rebutted**, or **resolved by revision**. Require exact revisions for accepted instruction issues.
<!-- CUSTOMIZE: Maximum debate rounds. The default is two complete exchange rounds after the
independent opening. Change both the conditional continuation and numeric bound together; retain
the materiality gate, shared versioned ledger, and mandatory adjudication at the chosen limit. -->
4. **Second exchange:** Run a second exchange only when at least one open finding remains likely to change the decision. Stop after at most two complete exchange rounds and adjudicate any remaining findings.
5. **New findings:** After the first exchange, admit a new finding only when it is material and was created by revised text or depends on evidence genuinely unavailable during the opening. Reject renamed, split, or rediscovered opening findings.
<!-- CUSTOMIZE: Closing declaration. Replace the exact bold phrase below consistently across the
description, standalone declaration where intended, and public documentation. Never let the phrase
close, waive, or override an open finding. -->
6. **Closure and convergence:** A finding's owner may not close it merely by declaring it answered. An accepted or revision-resolved finding closes only after its owner accepts the exact disposition against the current versioned revision. A rebutted finding closes only when its owner accepts the rebuttal; otherwise it remains open for adjudication. Convergence occurs only when every material finding is closed against the same revision. The reviewer whose response closes the final finding ends with exactly **No material objection.** That phrase cannot close or override an open finding.
7. **Adjudication:** If any material finding remains open after the bound, stop. Summarize agreements, unresolved disagreements, evidence needed, and the primary agent's recommended decision without claiming convergence.

<!-- CUSTOMIZE: Review criteria. Edit lane ownership and the process/self-review criteria below to
change what each reviewer evaluates. Preserve distinct ownership so duplicate objections do not
masquerade as independent findings. -->
## Lane ownership

In debate, Spike owns deletion, simplification, reuse, automation, route efficiency, and transferred-cost accounting. Lucy owns purpose, assumptions, evidence, robustness, failure modes, and risk. Treat doing nothing and smaller tests as route candidates in Spike's lane and as premise or robustness challenges in Lucy's lane. The non-owning reviewer may respond but must not restate the same finding.

## Process and self-review

For a process review, examine individual steps, handoffs, validation, repetition, and stopping conditions.

For self-review, give both agents the current Spike, Lucy, and debate instructions. Require them to check:

- trigger precision and accidental invocation;
- role overlap, gaps, and contradictory requirements;
- whether output contracts produce actionable advice;
- whether convergence can be gamed or prolonged;
- exact instruction edits that improve behavior.

Assign every proposed instruction change a stable change ID and report its artifact path, section or unique locator, exact edit as a minimal diff or current-and-replacement text when needed for unambiguous application, expected behavioral effect, and associated finding ID. Store severity once on the associated finding. Use these states distinctly: **proposed** by a reviewer, **converged** by both reviewers, **selected** by the primary agent, **authorized** by the user, and **applied**. No earlier state implies a later state.

Reviewer agreement is advisory and does not authorize writes. Return the discussion and proposed exact edits. Unless the user separately authorized implementation, stop without writing files. If implementation was authorized, the primary agent may select changes, apply only those selected changes, and revalidate the package.

<!-- CUSTOMIZE: Output format. Edit this section to change the final transcript and summary layout.
Preserve every unique material claim, deciding reasoning, exact revisions, final dispositions,
the converged or adjudicated recommendation, and unresolved evidence needs. -->
## Present the result

Present a concise transcript containing every unique material claim, the direct response and deciding reasoning, any exact revision, and its final disposition. Omit repeated restatement, but do not omit evidence or reasoning responsible for a disposition.

Follow the transcript with:

- the converged plan or adjudicated recommendation;
- selected and authorized instruction changes, if any;
- unresolved findings and decisive evidence needed.

Keep the characters functional rather than theatrical: concise wit is welcome, but never imitate copyrighted dialogue or let role-play replace evidence.
