# Nanny-Level Paper Writing Templates (English)

This file provides fill-in templates and sentence recipes. It is intentionally concrete and procedural.
Use it when you want “copy/paste + replace slots” guidance without changing the meaning of your original content.

## Title Template

Goal: clearly state **task + method name + key idea**.

- Common pattern: `ABC: Axx Bxx Cxx for [TASK]`
  - `ABC` = method acronym
  - `Axx Bxx Cxx` = full method name words that expand the acronym
  - `[TASK]` = the task you solve

## Abstract (7-Sentence Template)

Fill in the slots; keep the logic and meaning, then polish wording.

1. **Background / importance**: `[TASK] is important for [APPLICATION/IMPACT].`
2. **What prior work does + limitation**: `Existing methods typically [COMMON APPROACH], however they often overlook [LIMITATION].`
3. **Motivation / gap**: `This limitation leads to [NEGATIVE CONSEQUENCE / FAILURE MODE].`
4. **Core idea**: `To address this, we propose [METHOD NAME], a [HIGH-LEVEL DESCRIPTION] for [TASK].`
5. **Method summary (A)**: `Specifically, we design [MODULE A], which [USES/EXPLORES] [TECHNIQUE] to [BENEFIT].`
6. **Method summary (B)**: `We further introduce [MODULE B], which [USES/EXPLORES] [TECHNIQUE] to [BENEFIT].`
7. **Results**: `Experiments on [DATASETS] show that our method achieves [KEY RESULT], outperforming [BASELINES] by [METRIC DELTA].`

## Introduction (4-Paragraph Blueprint)

### Paragraph 1: Problem significance (high-level, broad)

- Purpose: explain why the task matters; end with one sentence pointing to your paper’s core.
- Template:
  - `[TASK] plays a critical role in [APPLICATION].`
  - `Recent progress has improved [WHAT], yet [HARD PART] remains challenging.`
  - `In particular, [CORE ISSUE] is a key factor for improving [TARGET METRIC/ROBUSTNESS/EFFICIENCY].`

### Paragraph 2: Prior work Category A (high-level summary + limitation)

- Template:
  - `A line of work focuses on [CATEGORY A IDEA], e.g., [REPRESENTATIVE WORKS].`
  - `These methods achieve [STRENGTH], but they are limited by [LIMITATION].`

### Paragraph 3: Prior work Category B (high-level summary + limitation)

- Template:
  - `Another line of work explores [CATEGORY B IDEA], e.g., [REPRESENTATIVE WORKS].`
  - `Despite promising results, they still suffer from [LIMITATION].`

### Paragraph 4: Our approach + contribution list

- Purpose: restate the motivation and contributions (similar to Abstract sentences 4–6, slightly expanded).
- Template:
  - `To overcome these limitations, we propose [METHOD NAME], which [ONE-SENTENCE CORE IDEA].`
  - `Our method is motivated by [MOTIVATION] and is designed to [ADVANTAGE].`
  - `The main contributions are as follows:`
    - `• We propose [CONTRIBUTION 1].`
    - `• We design [CONTRIBUTION 2] to [BENEFIT].`
    - `• Extensive experiments on [DATASETS] demonstrate [KEY RESULT / INSIGHT].`

## Related Work (Two-Subsection Pattern)

Guideline: usually write **2 subsections**, each with ~2 paragraphs.

1. Subsection A: work related to the task
2. Subsection B: work related to your key techniques/modules

End with a “turn back to ours” transition that sells your contribution:

- `Therefore, we aim to [GOAL], which is not fully addressed by existing approaches.`
- `Different from prior work that [PRIOR LIMITATION], our method [KEY DIFFERENCE].`
- `To achieve [GOAL], we introduce [METHOD/MODULE] that [BENEFIT].`

## Proposed Method (Writing Rules + Module Template)

### Rules

- Avoid concrete numeric results in Method; use symbols and definitions.
- Every equation should be surrounded by text that defines symbols and explains the intuition.
- Repeatedly connect design choices to motivation: “we do X because it helps Y”.

### Section skeleton

1. **Overview**: one paragraph summarizing the pipeline and where A/B modules fit.
2. **Module A**:
   - `Given [INPUT SYMBOL] = ..., we compute [INTERMEDIATE SYMBOL] = ...`
   - Explain: what the symbols mean + why this helps.
3. **Module B**:
   - Same structure: define symbols → equation → intuition → benefit.
4. **(Optional) Loss Function**: include only if you need page length or the loss is a contribution.

## Experiments and Analysis (Paragraph Recipes)

### Opening sentence for the section

`To validate the superiority of [METHOD], we compare it with state-of-the-art approaches on [DATASETS].`

### Datasets

Keep dataset descriptions similar in length and information density.

### Implementation Details

Include: input size, optimizer, learning rate schedule, batch size, training epochs, augmentations, hardware.

### SOTA comparison (3-sentence writing pattern)

For each dataset:

1. **Conclusion**: `As shown in Table [X], our method achieves the best [METRIC] on [DATASET].`
2. **Example**: `In particular, it improves [METRIC] from [BASELINE] by [DELTA] on [SUBSET/CLASS/SETTING].`
3. **Reason**: `We attribute this gain to [REASON LINKED TO MODULE], which [MECHANISM].`

### Ablation Studies (4-step template)

For each ablation:

1. **Purpose**: what you want to verify (`We study the effect of [COMPONENT]...`).
2. **Setup**: dataset/setting/baselines/what is held constant.
3. **Result**: where the numbers/figures are (`Results are reported in Table [X]...`).
4. **Takeaway**: one clear conclusion (`This indicates that [COMPONENT] is crucial for [BENEFIT].`).

### Visualization (minimum set)

Keep it simple and convincing:

- Row 1: Ground Truth
- Row 2: Baseline
- Row 3: Ours

## Conclusion (Past-Tense Template)

Rewrite the Abstract in past tense and add limitations + future work.

- `In this paper, we presented [METHOD NAME] for [TASK].`
- `The proposed approach addressed [LIMITATION] by [CORE IDEA].`
- `Experiments on [DATASETS] demonstrated [KEY RESULT].`
- `Limitations: [LIMITATION 1], [LIMITATION 2].`
- `Future work: we will explore [FUTURE DIRECTION].`

