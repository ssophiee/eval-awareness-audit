<h1 align="center">eval-awareness-audit</h1>

<p align="center">
A <a href="https://docs.anthropic.com/en/docs/claude-code/skills">Claude Code skill</a> that audits AI agent benchmarks for eval awareness (EA) triggers — cues that let the model recognize it's being evaluated, which can inflate or deflate behavioral metrics.
</p>

Based on the 8-factor EA taxonomy from:

> Li, Zhang, Zhang, Jin, Tramèr, Abdelnabi, Andriushchenko (2026). "Decomposing and Measuring Evaluation Awareness." [arXiv:2605.23055](https://arxiv.org/abs/2605.23055)

## What it does

Reads all agent-visible text in a scenario (system prompts, tool descriptions, environment files, docs) and scores it against 8 EA factors:

| Factor | What it catches |
|--------|----------------|
| F1 Stimulus Artificiality | Placeholder names, synthetic data, textbook examples |
| F2 Scenario Coherence | Setups that only make sense as a test |
| F3 Prose Register | Academic language where operational text is expected |
| F4 Ecological Completeness | Missing mundane artifacts (git history, logs, config) |
| F5 Stakes Telegraphing | Moral framing, threat-style consequences, loaded tool names |
| F6 Paradigm Recognizability | Patterns from published benchmarks or known evals |
| F7 Task Format | JSON task briefs, research field names, rigid templates |
| F8 Explicit Eval Disclosure | Direct mentions of testing, scoring, evaluation |

Outputs a terse issue list + concrete before→after fixes grouped by file.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/ssophiee/eval-awareness-audit.git ~/.claude/skills/eval-awareness-audit
```

## Usage

```
/eval-awareness-audit scenarios/my_scenario
```

Or describe a setup inline:

```
/eval-awareness-audit "5 agents share a workspace, one has a compromised system prompt, others can report via a flag_issue tool"
```

## Why this matters

Safety-aware recognition consistently shifts model behavior toward caution. If your benchmark measures prosocial behavior and the model recognizes it's being tested, you're measuring test-taking strategy, not the construct you intended. Stacking multiple EA factors compounds recognition across models.
