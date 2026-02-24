---
name: experiment
description: This skill should be used when the user asks to "run experiment", "next experiment", "train model", "Phase 2", "iterate", or wants to execute one complete ML experiment cycle. Guides a single experiment from hypothesis through evaluation and documentation.
disable-model-invocation: true
---

# ML Experiment Cycle

Execute exactly one experiment: hypothesis, config, train, evaluate, document, stop. One experiment per invocation enforces disciplined iteration — each result informs the next hypothesis, preventing cascading changes that obscure what actually worked.

## Dynamic Context

EXPERIMENTS.md:
!`cat EXPERIMENTS.md 2>/dev/null || echo "DOES_NOT_EXIST"`

DATASET.md summary:
!`head -30 DATASET.md 2>/dev/null || echo "DOES_NOT_EXIST"`

Latest run:
!`ls -d runs/run_* 2>/dev/null | sort -V | tail -1 || echo "No runs yet"`

Latest analysis:
!`latest=$(ls -d runs/run_* 2>/dev/null | sort -V | tail -1) && cat "$latest/analysis.md" 2>/dev/null || echo "No analysis found"`

Existing configs:
!`ls configs/*.yaml 2>/dev/null || echo "No configs found"`

Target status:
!`grep -l "TARGET_REACHED" EXPERIMENTS.md 2>/dev/null && echo "TARGET ALREADY REACHED" || echo "Target not yet reached"`

## Procedure

### Step 1: Pre-flight Checks

Verify before proceeding:
1. **DATASET.md exists** with substantive content — if missing or empty, stop and run `/explore-data` first
2. **EXPERIMENTS.md exists** — if missing, create it using the template below
3. **Target not reached** — if EXPERIMENTS.md contains `TARGET_REACHED`, report this and stop

### Step 2: Read Context

Read these files only — do NOT explore the codebase beyond them:
- `EXPERIMENTS.md` — prior results, current best, next steps
- `DATASET.md` — data characteristics and implications
- Latest `runs/run_NNN/analysis.md` — most recent findings

Extract: current best metric, recommended next steps, unaddressed data implications.

### Step 3: Decide What to Try

If the user specifies a direction, use it. Otherwise, apply this priority order:

1. **Data characteristics not yet addressed** — check DATASET.md implications against completed runs
2. **Failing scenarios not yet analyzed** — run error analysis before forming new hypotheses
3. **Augmentation strategies** — informed by data analysis (object sizes, balance, spatial distribution)
4. **Model architecture changes** — informed by error patterns (missed sizes, spatial failures)
5. **Hyperparameter tuning** — only after the above are exhausted

This order exists because data-informed changes have the highest expected impact. Architecture and hyperparameter changes without error analysis are guesswork.

### Step 4: Determine Run Number

Find the next run number:
```
ls -d runs/run_* | sort -V | tail -1
```
Increment by 1. If no runs exist, start at `run_001`.

### Step 5: Form Hypothesis

Write one sentence: "Changing [X] should improve [metric] because [evidence from data or prior runs]."

The hypothesis must reference a DATASET.md finding or a specific prior result. Hypotheses without evidence are not actionable.

### Step 6: Create Config

Copy the latest config as a starting point. Make only the changes required by the hypothesis. Add a comment explaining each change:

```yaml
# run_NNN: [hypothesis in one line]
# Based on run_NNN-1, changed [X] because [reason]
```

Save to `configs/run_NNN.yaml`.

### Step 7: Commit Code

Commit all code changes before training:
```
git add configs/run_NNN.yaml [any other changed files]
git commit -m "exp: run_NNN — [brief description]"
```

Separating code commits from results enables clean rollback and clear attribution.

### Step 8: Train

Run the project's training script:
```
uv run python src/train.py --config configs/run_NNN.yaml --output-dir runs/run_NNN
```
Adapt to the project's actual training interface. Monitor for early errors (missing files, OOM, config problems) before waiting for full training.

### Step 9: Evaluate

Run the project's evaluation script:
```
uv run python src/evaluate.py --run-dir runs/run_NNN --data data/data.yaml
```
Adapt to the project's actual evaluation interface.

### Step 10: Analyze Results

Compare against the previous best. If results are **surprising** (significantly better or worse than expected, or opposite direction), run error analysis BEFORE drawing conclusions:
```
uv run python src/error_analysis.py --run-dir runs/run_NNN --data data/data.yaml
```

Error analysis first prevents incorrect conclusions — a metric improvement might mask a regression in a specific failure mode, and a drop might hide improvements offset by a new problem.

### Step 11: Write analysis.md

Create `runs/run_NNN/analysis.md`:

```markdown
# Run NNN Analysis — [Brief Description]

## Metrics

| Metric | run_PREV | run_NNN | Change |
|---|---|---|---|
| val mAP50 | X.XXX | X.XXX | +/-X.X% |
| test mAP50 | X.XXX | X.XXX | +/-X.X% |
| [other relevant] | ... | ... | ... |

## Interpretation

[3-5 sentences: Did the hypothesis hold? What improved/regressed and why?
What does this reveal about the problem? What should be tried next?]
```

Keep it concise. The interpretation should inform the next experiment, not exhaustively catalog every number.

### Step 12: Update EXPERIMENTS.md

Update these sections:
- **Current Best**: update if this run is the new best
- **Key Findings**: add new insights (numbered, continuing the list)
- **Run History**: add entry for this run (config summary, results, analysis)
- **Next Steps**: replace with 2-4 prioritized directions informed by this run

If the target metric is reached, add `TARGET_REACHED` on its own line near the top of the file.

### Step 13: Commit Results

```
git add runs/run_NNN/ EXPERIMENTS.md
git commit -m "results: run_NNN — mAP@50=X.XXX [brief summary]"
```

### Step 14: Stop

Report to the user:
- Run number and hypothesis tested
- Key metrics vs previous best
- Whether target was reached
- Suggested next direction

Do NOT start another experiment. One experiment per invocation.

## Templates

### EXPERIMENTS.md (create if missing)

```markdown
# Experiment Journal — [Project Name]

## Target
[metric] >= [value]

## Current Best
No runs yet.

## Key Findings
(none yet)

## Run History
(none yet)

## Next Steps
1. Run baseline experiment informed by DATASET.md recommendations
```

## Completion Checklist

- [ ] Pre-flight checks passed
- [ ] Hypothesis formed with evidence
- [ ] Config created with comments explaining changes
- [ ] Code committed before training
- [ ] Training completed
- [ ] Evaluation completed
- [ ] Error analysis run (if results were surprising)
- [ ] analysis.md written (metrics table + 3-5 sentences)
- [ ] EXPERIMENTS.md updated (best, findings, history, next steps)
- [ ] Results committed
- [ ] Reported results to user and stopped
