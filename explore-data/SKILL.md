---
name: explore-data
description: This skill should be used when the user asks to "explore data", "analyze dataset", "understand the data", "Phase 1", or when DATASET.md is empty or needs to be created. Guides systematic data exploration and documentation for ML projects.
disable-model-invocation: true
---

# Data Exploration for ML Projects

Systematically explore and document a dataset to inform modeling decisions. Every recommendation in the final DATASET.md must trace to a specific data finding — no unsupported claims.

## Dynamic Context

Current DATASET.md:
!`cat DATASET.md 2>/dev/null || echo "EMPTY_OR_MISSING"`

Data config:
!`cat data/data.yaml 2>/dev/null || cat data/*.yaml 2>/dev/null | head -30 || echo "No data config found"`

Analysis scripts:
!`find analysis/ -name "*.py" -type f 2>/dev/null || echo "No analysis/ directory"`

## Procedure

### Step 1: Assess Current State

Check DATASET.md. If it already contains substantive findings, confirm with the user before overwriting. If empty or missing, proceed.

### Step 2: Run Existing Analysis Scripts

Look for analysis scripts in the project (e.g., `analysis/explore_dataset.py`, `analysis/visualize_samples.py`, or similar). Run any that exist:

```
uv run python analysis/explore_dataset.py
uv run python analysis/visualize_samples.py
```

If no scripts exist, proceed to manual exploration.

### Step 3: Manual Exploration (if no scripts)

Investigate the dataset directly. Collect all of these:

1. **Image/sample counts** — total, per-split (train/val/test), split ratios
2. **Class distribution** — names, counts per class, balance ratio (min/max class count)
3. **Object sizes** — median, mean, P5/P95 in pixels and as % of image area
4. **Spatial distribution** — where objects appear (5x5 grid of normalized cx, cy counts)
5. **Annotation format** — bbox vs polygon, normalized vs absolute, mixed formats
6. **Image properties** — resolution(s), aspect ratio(s), color space
7. **Annotation density** — avg objects per image, min/max, any empty-label images

### Step 4: Review Outputs

Examine all generated statistics and plots. Focus on these modeling-critical signals:

- **Object scale vs model stride**: Median object size compared to detection head strides (P3=8px, P4=16px, P5=32px). Objects smaller than 2x the finest stride are at risk of being missed.
- **Spatial concentration**: Highly concentrated objects may benefit from spatial priors or targeted crop augmentation. Sparse regions risk false negatives.
- **Dataset size vs complexity**: <500 images with pretrained weights = viable. <500 without = high overfitting risk. <100 = consider few-shot approaches.
- **Class imbalance**: Ratio >10:1 between largest/smallest class needs focal loss, oversampling, or class weights.
- **Annotation quality**: Mixed formats, missing labels, or inconsistent labeling — quantify the scope before training.

### Step 5: Write DATASET.md

Create `DATASET.md` at the project root using this structure:

```markdown
# Dataset Analysis — [Project Name]

## Summary
- **Total images**: N (N train, N val, N test)
- **Classes**: N classes (list them)
- **Detection task**: [single/multi]-object, avg N annotations/image
- **Resolution**: [Fixed WxH | Variable range]

## Key Characteristics

### 1. [Most Important Finding]
- Quantitative details with specific numbers
- Comparison to typical detection benchmarks

### 2. [Second Finding]
...

(Rank by importance to modeling decisions)

## Implications for Modeling

### Critical
1. **[Implication]**: [data finding] -> [what it means for training]
   - Need: [specific technique/setting]
   - Consider: [alternatives]

### Secondary
N. **[Implication]**: [data finding] -> [what it means]

## Recommended Starting Point

**Model**: [choice] — justified by [data finding]

**Critical hyperparameters**:
- `imgsz`: [value] — justified by [object sizes]
- `batch`: [value] — justified by [memory/dataset constraints]
- [Other settings tied to specific data findings]

**Training strategy**:
- [Pretrained weights?] — justified by [dataset size]
- [Augmentation approach] — justified by [data characteristics]
- [Epochs / early stopping] — justified by [overfitting risk]
- Target: [metric] >= [value]
```

### Step 6: Verify Traceability

Review the completed DATASET.md. Every recommendation in "Implications" and "Recommended Starting Point" must reference a specific finding from "Key Characteristics". Remove any that lack grounding.

## Completion Checklist

- [ ] All existing analysis scripts run (or manual exploration completed)
- [ ] DATASET.md written with all template sections filled
- [ ] Key characteristics ranked by modeling importance
- [ ] Every recommendation traces to a data finding
- [ ] Recommended starting point includes model, hyperparams, and strategy
- [ ] DATASET.md committed to git
