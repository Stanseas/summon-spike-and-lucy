# Project Viability Review - Spike & Lucy

*Independent, opt-in reviewers of project viability, risk, and practical paths forward.*

Ask Spike to simplify the work and improve the approach. Ask Lucy to stress-test assumptions and expose material failure risks. Use either alone, or request a bounded joint debate seeking closure on material objections; they advise, you decide, and nothing changes automatically.

Project Viability Review - Spike & Lucy is a high-rigor review plugin for Codex. It provides two independent advisory reviewers and a bounded joint-debate workflow:

- **Spike** examines efficiency: what can be deleted, merged, reused, automated, batched, deferred, or replaced with a smaller reversible test.
- **Lucy** examines validity and risk: whether the problem is worth solving, which assumptions lack evidence, how the proposal may fail, and whether the expected value justifies the effort.
- **Spike & Lucy Debate** lets the two reviewers cross-examine a shared proposal without collapsing their responsibilities into one generic critic.

The plugin is designed to improve decision quality and reduce avoidable work. It does not promise that an AI review will replace subject-matter expertise, testing, or accountable human judgment. Its stable package ID remains `spike-lucy-reviewers`.

## Why the pair is different

Efficiency review, adversarial critique, and multi-agent discussion are not individually unusual. This plugin combines them under a stricter operating contract:

1. **Opt-in participation.** Neither reviewer appears merely because criticism or optimization might be useful.
2. **Locked scope.** Reviewers examine only the project, artifact, plan, claim, or step the user names.
3. **Independent openings.** Spike and Lucy produce their first reviews without seeing each other's position.
4. **Separate lanes.** Spike owns route efficiency and transferred-cost accounting; Lucy owns premises, evidence, robustness, and risk.
5. **Materiality.** Neither reviewer invents findings to perform its persona.
6. **Auditable convergence.** A stable ledger records ownership, revision, severity, and disposition for every material finding.
7. **Bounded debate.** The default is an independent opening followed by at most two complete exchange rounds.
8. **Real closure.** A closing declaration cannot waive an unresolved finding. The owner of the final finding must accept its disposition before declaring **No material objection.**
9. **Read-only advice.** Reviewers do not edit files, alter plans, or take external action unless the user separately authorizes implementation.

## Included skills

| Skill | Purpose | Explicit invocation |
|---|---|---|
| `spike-review` | Find the shortest safe route and eliminate unnecessary work | `$spike-review` or a clear request for reviewer Spike |
| `lucy-review` | Challenge purpose, evidence, assumptions, risks, and failure modes | `$lucy-review` or a clear request for reviewer Lucy |
| `spike-lucy-debate` | Run a bounded joint review with tracked convergence | `$spike-lucy-debate` or an explicit request for both reviewers to debate |

References to real people named Spike or Lucy do not invoke the reviewers. Mentioning both names without requesting a joint review does not start a debate.

## Quick start

After installing the plugin, start a new Codex task so the refreshed skill catalog is loaded.

Try one of these:

> Bring Spike in on this plan.

> What does reviewer Lucy have to say about this step?

> Have Spike and Lucy debate this process.

The standalone reviews return only material findings. If the current approach is already proportionate, Spike may conclude **No material efficiency objection.** If Lucy finds no objection that could materially change the decision, she may conclude **No material objection.**

## How the debate works

### 1. Scope and independent openings

The primary agent locks the proposition, desired outcome, mandatory constraints, and relevant source material. Spike and Lucy then review it independently.

Spike proposes the shortest safe route, expected savings, and tradeoffs. Lucy identifies material objections, risk or blocking status, and a mitigation or cheaper decisive test.

### 2. Finding ledger

Every unique material proposal or objection receives a stable ID, owner, affected revision, severity, and status:

- `open`
- `accepted`
- `rebutted`
- `resolved by revision`

Duplicate findings are merged under the reviewer who owns the deciding question.

### 3. Exchange

Each reviewer receives the other's actual opening and the same versioned ledger. Each must address every opposing open finding. A second exchange occurs only when an unresolved issue is still likely to change the decision.

New findings after the first exchange are admitted only when a revision created them or genuinely unavailable evidence revealed them. Renamed or rediscovered opening objections do not prolong the debate.

### 4. Convergence or adjudication

Convergence requires every material finding to close against the same revision. An agent cannot close its own issue merely by declaring it answered.

If the bound is reached with an issue still open, the primary agent reports the agreement, unresolved disagreement, decisive evidence needed, and recommended decision. It does not falsely claim convergence.

## Review boundaries

Spike and Lucy are advisory reviewers, not automatic project participants.

- They do not receive project context until invoked.
- They receive only the context and artifacts needed for the named scope.
- Their advice is read-only unless implementation is separately authorized.
- Spike may not remove safety, security, provenance, backups, validation, accessibility, legal constraints, or approval boundaries to save effort.
- Lucy must tie objections to evidence or explicit reasoning and distinguish blockers from cautions and preferences.
- Both may recommend doing nothing or running a smaller reversible test.

When subagents are unavailable, the primary agent may perform the same roles inline and must disclose that fallback.

## Customization

The source contains `CUSTOMIZE:` annotations beside every supported control point. See [CUSTOMIZATION.md](CUSTOMIZATION.md) for exact files, dependencies, and invariants.

Supported customization categories:

- Agent names
- Invocation phrases
- Maximum debate rounds
- Closing declaration
- Review criteria
- Output format

The defaults remain functional without editing. Avoid renaming skill folders, frontmatter IDs, or `$skill-id` tokens unless performing a complete package-ID migration.

## Package structure

```text
spike-lucy-reviewers/
├── .codex-plugin/
│   └── plugin.json
├── skills/
│   ├── spike-review/
│   │   ├── SKILL.md
│   │   └── agents/openai.yaml
│   ├── lucy-review/
│   │   ├── SKILL.md
│   │   └── agents/openai.yaml
│   └── spike-lucy-debate/
│       ├── SKILL.md
│       └── agents/openai.yaml
├── CHANGELOG.md
├── CUSTOMIZATION.md
├── LICENSE.md
├── README.md
└── SUMMARY.md
```

The plugin contains no MCP server, external app connection, executable hook, or bundled action. Its capabilities come from the three skills and the collaboration facilities available in the host Codex environment.

## Local installation

For a personal local marketplace:

1. Place the plugin folder under the directory referenced by your personal marketplace.
2. Add a `spike-lucy-reviewers` entry to `~/.agents/plugins/marketplace.json` with a local source path, installation policy, authentication policy, and Productivity category.
3. Install it from that marketplace:

```text
codex plugin add spike-lucy-reviewers@personal
```

4. Start a new Codex task.

When distributing through a workspace, users can install it from the Plugins Directory after it has been shared with them.

## Public GitHub installation

The public marketplace repository is:

<https://github.com/Stanseas/summon-spike-and-lucy>

Add the marketplace and install the plugin:

```text
codex plugin marketplace add Stanseas/summon-spike-and-lucy
codex plugin add spike-lucy-reviewers@summon-spike-and-lucy
```

Start a new Codex task after installation so the refreshed skill catalog is loaded.

## Validation

Before packaging a modified release:

1. Validate each skill with the Codex skill validator.
2. Validate the complete plugin with the Codex plugin validator.
3. Compare the canonical, staging, and installed trees by file count, byte total, and SHA-256 hashes.
4. Update the plugin cachebuster.
5. Reinstall from the marketplace.
6. Start a new task and test all three invocation paths.

## License

Project Viability Review - Spike & Lucy is available under the [Creative Commons Attribution–NonCommercial 4.0 International license](LICENSE.md).

Noncommercial sharing and modification are permitted when users give appropriate credit, retain the license notice, link to CC BY-NC 4.0, and identify their changes. The preferred attribution is:

> Project Viability Review - Spike & Lucy. Original concept and prompt design by Stanseas. Licensed under CC BY-NC 4.0. Changes, if any, were made by [modifier name].

## Before public release

The behavioral package is publicly available from GitHub under the publisher name **Stanseas**. Before submission to OpenAI's universal public directory, supply the remaining release metadata:

- Support or issue-reporting location
- Privacy policy and terms links if future versions add apps, actions, or external services
- Icon, logo, screenshots, and brand color if desired

Do not claim guaranteed superior outcomes without evaluation evidence. “High-rigor review system for high-standard work” accurately describes the mechanism without overstating its results.
