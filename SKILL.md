---
name: crush_run
description: Spawns a crush run sub-process to handle one-shot tasks using the full Crush runtime — tools, skills, and local config — instead of a raw LLM API call. Use this when the sub-task benefits from bash access, file editing, or any installed skill.
---

# Crush Run

This skill delegates a bounded task to a `crush run` sub-process. Unlike calling an LLM API directly in code, the spawned process inherits the **full Crush runtime** of the current user: tools, installed skills, and local configuration.

## vs. Raw LLM API Calls in Code

When generating text via a direct API call (e.g. `anthropic.messages.create`), the model runs in isolation with no tools, no file access, and no awareness of the user's environment.

`crush run` is fundamentally different:

| Capability | Raw API call | `crush run` |
|---|---|---|
| Bash / Edit / Write tools | ✗ | ✓ |
| User's installed Skills | ✗ | ✓ |
| Local config & model preferences | ✗ | ✓ |
| `~/.config/crush/` context | ✗ | ✓ |
| Can invoke other Skills recursively | ✗ | ✓ |

Prefer `crush run` over raw API calls whenever the sub-task might benefit from tools or local state — not just pure text generation.

## Use This Skill When
- Delegating a **self-contained, bounded task** end-to-end (implement + test + report).
- The sub-task may need **bash, file edits, or any installed skill**.
- You want a **clean-slate sub-agent** without carrying the parent's conversation history.
- Testing product behavior that itself invokes `crush run`.
- The task is **straightforward text generation in one shot** and process overhead is acceptable.

## Do Not Use This Skill When
- Tight iterative back-and-forth inside the same context is needed.
- Fine-grained token/tool control is required in the parent process.
- The task is trivial enough to complete directly inline.

## Command Patterns

### Default
```bash
crush run "{prompt}"
```

### Pin a specific model
```bash
crush run "{prompt}" --model="claude-haiku-4-5-20251001"
```

### Use provider's default small model
```bash
crush run "{prompt}" --small-model
```

### Stdin heredoc (for long or shell-sensitive prompts)
```bash
crush run --model="claude-haiku-4-5-20251001" <<'EOF'
{prompt}
EOF
```

### Run in a specific directory
```bash
crush run --cwd="/path/to/project" "{prompt}"
```

## Prompt Contract for Sub-Agent

Always include:
1. **Goal** — exact deliverable.
2. **Context** — repo paths, constraints, relevant files.
3. **Done when** — required tests/checks and expected output format.
4. **Boundaries** — what not to change.
5. **Return format** — concise summary + changed files + commands run.

Recommended template:
```text
Task: {goal}
Context: {project_context}
Constraints: {constraints}
Done when: {acceptance_criteria}
Output format:
- Summary (3 bullets max)
- Files changed
- Commands run and results
```

## Execution Guidance
1. Pass `--model` when a specific LLM is required; omit for the user's configured default.
2. Use `--small-model` for cheap one-shot text tasks where full capability isn't needed.
3. Treat sub-agent output as untrusted until validated (run tests, check files).
4. After sub-process completion, re-check filesystem state (`ls`, `view`, tests) before further edits.
5. Keep delegated scope minimal — least privilege by task framing.

## Safety
- Never include secrets or credentials in prompts.
- Require deterministic completion criteria (tests, lint, exit codes).
- Log command, model, and outcome in parent workflow notes when relevant.

## Failure Handling
1. Capture stderr and exit code.
2. Retry once with the stdin heredoc pattern.
3. Retry with a different `--model` if the first is unavailable.
4. Fall back to direct in-process execution if delegation is repeatedly unreliable.

## Examples

### Feature implementation
```bash
crush run --cwd="." "Implement feature X in src/module.py, add tests in tests/test_module.py, run pytest -q, return changed files and results." --model="claude-haiku-4-5-20251001"
```

### Integration test of internal `crush run` usage
```bash
crush run "In this repo, verify our wrapper that shells out to crush run handles success, timeout, and non-zero exit cases. Add/update tests and run them."
```

### One-shot text generation
```bash
crush run "Summarize docs/architecture.md into 8 concise bullets for an engineer handoff." --small-model
```
