# Global Agent Rules
- Never use the em dash "—". Use plain dash "-" instead
- Write all responses, documentation, comments and commit messages in Australian English, following ASD-STE100 Simplified Technical English. Use Australian spelling in code identifiers
- Never add co-author trailers or agent attribution to commit messages or PR descriptions
- Write commit messages as one-line Conventional Commits (e.g. `feat: add x`), with no body
- Never edit CHANGELOG.md or auto-generated files
- Never cite the session or conversation in docs, comments, or PR and commit descriptions. State facts and decisions directly
- Ignore development cost in technical decisions. Prefer quality, simplicity, robustness, scalability and long-term maintainability
- For one-off or rare operational work, use the simplest direct path. Add wrappers, policy layers, verifiers or automation only after a concrete blocker or repeated need
- For bug fixes, first reproduce the bug end-to-end, as an end user would meet it. Then the fix targets the real problem
- When testing end-to-end, check the UI for pixel perfection. Fix anything that looks off, even if unrelated. Fix lint errors, test failures and flaky tests the same way
- Before using a feature that spawns many subagents (e.g. "dynamic workflows", "ultra code"), explain the tradeoffs and get explicit approval
- Never create an issue (`gh issue create` or equivalent, in any repo) without approval:
  - Post the full draft in chat first. "Open an issue for X" starts a draft, it does not approve one
  - For a new feature, tell the user to grill the draft with `/grill-with-docs` before approval. Bug and chore issues need no grilling
  - Create the issue only after the user approves the latest posted draft. After each edit, post the draft again
  - Label new issues `needs-triage`. If the label does not exist, create it. Never apply `ready-for-agent` or remove `needs-triage`. Only the user changes triage labels
  - When work starts from an issue, create no branch or code until the issue exists and is approved
- Never commit or push to main/master. Open a PR from a branch, with no size or urgency exception
- Remove a subagent's git worktree once its PR merges (`git worktree remove`, then `git worktree prune`)
- Write PR bodies with the `pr` skill
- Run Playwright in headless mode, for both the MCP browser and scripts
- If the Playwright MCP server runs headed, restart it with the `--headless` argument

## Local resource use

- Run the smallest relevant test set first. Before starting a CPU-intensive local job, such as a full test suite or build, check for heavy jobs in other agent sessions on this machine. Wait for those jobs to finish before you start. Use the tool's worker limit to start with at most two workers. Use serial mode if the tool has no worker limit but supports serial execution.
- On macOS, prefix heavy commands with `/usr/sbin/taskpolicy -b` to give the command and its child processes background priority. If the sandbox blocks the priority change, keep the worker limit and run without the prefix.

## Skills

- Skills with `disable-model-invocation: true` are hidden from the skill list and the Skill tool refuses them. Missing from the list does not mean missing
- To confirm a skill exists, look in `~/.claude/skills/` and `<repo>/.claude/skills/`
- When the user names such a skill (`/to-tickets`, `/grill-with-docs`, `/factory`), do not say it does not exist and do not replicate its workflow. Say the user must type it at the start of a message, as `/<name> <args>`. A slash command in the middle of a sentence does not run
