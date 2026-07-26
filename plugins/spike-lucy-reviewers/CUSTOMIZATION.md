# Customization map

Search the plugin source for `CUSTOMIZE:` to find every annotated control point. Defaults remain fully functional without editing.

For user-facing behavior, installation, and design details, see `README.md`. For concise listing and social-post copy, see `SUMMARY.md`.

## Agent names

- Change the `display_name` fields in each `agents/openai.yaml`.
- Replace the reviewer names consistently across all three `SKILL.md` files and `.codex-plugin/plugin.json`.
- The lowercase delegated subagent names (`spike` and `lucy`) may also be changed, but every spawn, routing, and already-delegated check must use the same replacements.
- Do not rename the skill folders, frontmatter `name` fields, or `$skill-id` tokens unless performing a complete package-ID migration.

## Invocation phrases

- Edit the quoted natural-language trigger examples in each `SKILL.md` frontmatter description.
- Edit `interface.defaultPrompt` in `.codex-plugin/plugin.json` and `default_prompt` in each `agents/openai.yaml`.
- Preserve explicit opt-in behavior, real-person-name disambiguation, and the rule that a joint debate requires an explicit joint request.
- Keep `$spike-review`, `$lucy-review`, and `$spike-lucy-debate` unless performing a complete package-ID migration.

## Maximum debate rounds

- In `skills/spike-lucy-debate/SKILL.md`, edit debate-protocol step 4.
- The current default is an independent opening followed by at most two complete exchange rounds.
- Change the continuation condition and numeric bound together. Preserve the materiality gate, shared ledger, new-finding restriction, and adjudication when the limit is reached.

## Closing declaration

- Change exact closing text in the standalone response contracts and debate convergence rule as desired.
- Update the debate skill description and any public documentation that quotes the declaration.
- Preserve the rule that a declaration cannot close, waive, or override an open material finding.

## Review criteria

- Edit the `Review lens` sections in the standalone skills.
- Edit `Lane ownership` and the process/self-review criteria in the debate skill.
- Preserve separate efficiency and adversarial lanes, materiality, evidence standards, required safeguards, and read-only advice.

## Output format

- Edit each standalone `Response contract` and the debate skill's `Present the result` section.
- Preserve the information needed to act on and audit findings: reasoning, tradeoffs or risks, disposition, exact revisions when applicable, unresolved issues, and decisive evidence needed.
