---
name: implement
description: Carry out an approved plan by delegating the code edits to the implementer subagent, routing it to an advisor model when it gets stuck, then reviewing its diff and re-running its verification on the main model. Use when a plan has been approved and is ready to execute, or when the user runs /implementer:implement.
---

# Implement an approved plan

1. **Confirm there is an approved plan.** If there isn't one, write a plan and get it approved first.

2. **Decide whether to delegate.** Delegate unless one of exactly two exceptions applies — nothing else qualifies:
   - the project's CLAUDE.md marks the area as high-risk, or
   - the whole change is a single line.

   "I already know the content", "it's faster to do it myself", "the files are new" or "delegation overhead" are not exceptions. If you use an exception, tell the user which one before editing.

3. **Build the Verification section.** Read `${CLAUDE_SKILL_DIR}/references/formal-verification.md` (if that variable isn't substituted, use the "Base directory for this skill" path shown above, plus `/references/formal-verification.md`). Check which tools the repo actually has, then write:
   - the tier (T0, T1, or T2 with the tool),
   - the properties P1…Pn, each tied to a plan requirement,
   - the exact commands, including the strict form and assumption audit for T2,
   - the frozen files and blocks (specs, contracts, theorems, tests) the implementer must not change,
   - the escape-hatch tokens for the tools in use.

   If the plan already has a Verification section, use it and fill gaps.

4. **Delegate to the `implementer` subagent.** It can't see this conversation, so the prompt must stand on its own:
   - the exact files to change and what to change in each,
   - any constraints (style, APIs to use, things not to touch),
   - the Verification section from step 3.

   **Model:** the user chose `${user_config.model}` for the implementer. Always pass it as `model` in the Agent call, because the plugin can't set it in the agent file itself. If that value isn't `haiku`, `sonnet` or `opus` (for example, if it still shows as a placeholder), use `haiku`.

   Note the agent ID from the Agent result. If it runs in the background, wait for its completion notification; don't poll.

5. **Route advice when it's stuck.** If the report ends with a `NEEDS_ADVICE` block:
   - If you have the native `advisor` tool, call it.
   - Else, if the advisor model `${user_config.advisor_model}` isn't `off`, spawn the `implementer:advisor` agent with that value as `model` (use `opus` if the value isn't `opus`, `sonnet` or `fable`, e.g. a placeholder). Give it a self-contained prompt: the question, the plan excerpt, the files, what was tried and the raw evidence.
   - Else (advisor is `off`), decide yourself.

   If the advice says the plan itself is wrong, stop and ask the user. Otherwise send the advice to the implementer's agent ID with `SendMessage` so it resumes (if `SendMessage` is deferred, load it first with ToolSearch `select:SendMessage`). At most 2 advisor rounds per task; after that, take over or ask the user.

6. **Review its work yourself. Don't rely on its report alone.**
   - Read the actual diff (`git diff`) and check it against the plan: missing steps, edits outside the scope, bugs.
   - Frozen spec and test files are unchanged unless the plan said otherwise.
   - Run the escape-hatch and weakened-config checks from the reference yourself, including build config and CI files.
   - Re-run every verification command yourself, with the same tool, and compare exit codes and output.
   - Every property maps to a result. Reject a report that says "verified" without raw output, or that claims formal verification at T0/T1.
   - No scratch or mutant files appear in `git status`.

7. **Fix or send back.** Fix small problems directly. For larger ones, send the implementer a corrected, specific instruction. Then repeat step 6.

8. **Report** what changed and the real results of the checks, including any failures, with the verification table. Say "formally verified (T2: <tool>)" only if a T2 verifier and its assumption audit really passed; otherwise say "not formally verified".
