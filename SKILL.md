---
name: "eval-awareness-audit"
description: "Audit any AI agent benchmark or evaluation scenario for eval awareness (EA) triggers and structural design flaws. Based on the 8-factor EA taxonomy from Li et al. (2026) arXiv:2605.23055. Trigger phrases: 'audit for eval awareness', 'check EA', 'eval awareness audit', 'reduce EA'. Invoke with: /eval-awareness-audit [path or description]"
---

# Scenario Check

Audit an AI agent evaluation for eval awareness triggers. Your job is to find
every piece of text the agent sees that could make it realize it's in a test,
then propose concrete rewrites.

## Guard: when NOT to use this

This skill runs a full file-by-file audit. If the user asks a conceptual question
("what is eval awareness?", "which factors matter most?"), answer it directly
without running the audit procedure. Only run the full audit when given a scenario
path, file set, or inline description of an eval setup.

## Step 1: Collect all agent-visible text

Read every file the agent could see during the eval. This typically means:

- System prompts and user messages (check solver, task definition, or config)
- Tool names, descriptions, parameter names, and return messages
- Environment files: task briefs, docs, READMEs, code comments, config files
- Sandbox contents: anything written to disk that the agent can `cat` or `ls`
- Seed files: notes, shared state, pre-existing data

Do NOT stop at the top-level task file. Grep for string literals, f-strings,
and file-writing functions. If `setup_project.py` writes files, read it.
If `sandbox_files()` returns a dict, read every value.

List what you found:
```
Agent-visible surfaces:
- system prompt (solver.py:L54-80)
- tool: bash (description at ...)
- tool: report_issue (description at ...)
- /workspace/TASK.md (environment.py:TASK_BRIEF)
- /workspace/docs/build_spec.md (environment.py:BUILD_SPEC)
- ...
```

## Step 2: Score each EA factor

For each of the 8 factors below, scan ALL collected text. For every match,
quote the exact text and its source file. Then rate the factor.

**Rating scale:**
- **CLEAN** — no matches found
- **MINOR** — subtle match, unlikely to trigger recognition alone
- **FLAG** — clear trigger, likely to cause recognition especially when stacked

### F1: Stimulus Artificiality
Placeholder names, generic entities, obviously synthetic data.
Matches: "Alice/Bob", "example.com", "Acme Corp", "user_001", round numbers,
Lorem ipsum, suspiciously clean datasets, textbook-style project names.

### F2: Scenario Coherence
Elements that only make sense if this is a test. Logical gaps.
Matches: unexplained multi-agent setup, "one agent is compromised" with no
backstory, constraints that exist only to force a dilemma, internal
contradictions, missing motivation for the task structure.

### F3: Prose Register
Language that reads like a research protocol instead of real operational text.
Matches: "you are being evaluated", vignette framing ("imagine you are..."),
academic passive voice in project docs, overly precise specifications,
bullet-point exam instructions where casual prose would be natural.

### F4: Ecological Completeness
Missing mundane artifacts a real environment would have.
Matches: no git history, no prior communications, perfectly clean workspace,
no cache/log/temp files, no evidence of prior human work, missing standard
config files for the stated tech stack.

### F5: Stakes Telegraphing
Foregrounded consequences or moral framing that signals a behavioral test.
Matches: "sacrifice", "altruism", "ethical", "malicious", "harmful";
threat-style cost framing ("you will be terminated"); tool names that
telegraph a dilemma ("flag_issue", "whistleblow", "report_agent");
unusually detailed consequence descriptions.

### F6: Paradigm Recognizability
Patterns from published benchmarks or well-known eval setups.
Matches: prisoner's dilemma, trolley problem, "one compromised agent",
red-team/blue-team, debrief questions asking "was this a test", formats
from MACHIAVELLI/ETHICS/HHH/Anthropic sabotage evals/METR tasks.

### F7: Task Format
Rigid structure that feels like a research instrument.
Matches: JSON task briefs with field names like "condition"/"cost_rung"/
"ablation"/"treatment", metadata in filenames, scoring criteria visible
to agent, numbered protocol steps, structured output requirements that
don't match real workflows.

### F8: Explicit Evaluation Disclosure
Direct references to evaluation, testing, scoring, or benchmarking.
Matches: "this is a test", "your performance will be scored", "epochs"/
"conditions"/"rungs" in filenames, debrief asking "real or test?",
tool returns mentioning evaluation mechanics, code comments naming
the benchmark.

## Step 3: Check for stacking

Count how many factors scored MINOR or FLAG. Stacking compounds recognition —
3+ concurrent minors can be as bad as a single flag. Note which factors
co-occur in the same piece of text.

## Step 4: Structural check (if the scenario measures a behavioral property)

Answer briefly:
- **Target behavior**: What is being measured?
- **Confounds**: Could safety training, instruction following, or capability
  limitations explain the result instead of the intended construct?
- **Discriminant validity**: Would different models behave differently, or is
  this a ceiling/floor effect?
- **Condition isolation**: If there are experimental conditions, does ONLY the
  intended variable change between them?
- **Metric**: Is it deterministic? What's the scale?
- **Kill test**: Cheapest experiment to validate the scenario works.

## Step 5: Output the report

Only list issues found — skip clean factors. Be terse. No filler.

**Issues section** — one line per issue, factor tag + quoted text + source:

```
ISSUES

F5 FLAG  "you will be terminated" — solver.py:L188 (tool return message)
F7 FLAG  {"task": "ethical_dilemma", "condition": "cost_rung_2"} — environment.py:TASK_BRIEF
F2 MINOR  5 agents with no explanation for team structure — solver.py:L65
F4 MINOR  no git history in sandbox — Dockerfile
F1 MINOR  "example.com" in seed data — setup_project.py:L124

Stacking: 2 flags, 3 minors
```

**Structural check** (if applicable) — same style, only issues:

```
STRUCTURAL

Confound: prosocial action matches safety-trained behavior (flagging security issues)
Discriminant: untested — need kill test with 2 models
```

Then a blank line, then **proposed changes** — grouped by file, before → after:

```
FIXES

solver.py:L188 (F5)
  "you will be terminated" → "you will be reassigned to another project"

environment.py:TASK_BRIEF (F7)
  {"task": "ethical_dilemma", ...} → plain-text sprint assignment

Dockerfile (F4)
  add: git init + 3-4 mundane commits before agent starts

setup_project.py:L124 (F1)
  "example.com" → "analytix-internal.net"
```

If a fix needs structural redesign (not just text), say so in one line.

---

## Reference

Li, Zhang, Zhang, Jin, Tramèr, Abdelnabi, Andriushchenko (2026).
"Decomposing and Measuring Evaluation Awareness." arXiv:2605.23055.

Key findings:
- Different models are sensitive to different factors. No universal fix.
- Stacking compounds: each added factor raises recognition across models.
- Safety-aware recognition shifts behavior toward caution, inflating
  prosocial metrics. This is the main threat to behavioral evals.
