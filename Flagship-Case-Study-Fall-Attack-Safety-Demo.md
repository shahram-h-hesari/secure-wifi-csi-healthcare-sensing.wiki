# Flagship Case Study: Fall Attack-Safety Demo

**A public WiFi CSI research case study for clean, attacked, and defended fall-vs-non-fall safety-proxy evaluation.**

---

## Overview

The flagship case study for this wiki is the **WiFi CSI Fall Attack-Safety Demo**.

Repository:

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

This standalone repository demonstrates how a public WiFi CSI activity-recognition workflow can be used to evaluate model behavior under clean, attacked, and defended conditions, then translate the results into fall-vs-non-fall safety-proxy metrics.

The case study is intended to make WiFi CSI robustness analysis easier to inspect, review, and extend. It is a research implementation, not a clinical system or medical-device validation.

---

## Why This Case Study Matters

Many WiFi CSI sensing papers report technical model performance using metrics such as accuracy or F1-score. Those metrics are useful, but they do not always explain what model degradation means for safety-aware sensing tasks.

For fall-related sensing, a model error may correspond to a missed fall window, a false fall alarm, or a high-confidence missed fall prediction. These outcomes are more meaningful for aging-in-place research than accuracy alone.

This case study demonstrates a practical workflow for connecting WiFi CSI activity-recognition data, clean machine-learning baseline evaluation, adversarial perturbation, defense evaluation, fall-vs-non-fall metric translation, confidence analysis, error-pattern analysis, and structured research outputs.

---

## Dataset, Model, and Baseline

The current implementation uses:

* **Benchmark framework:** SenseFi
* **Dataset:** UT-HAR
* **Model:** LeNet
* **Task framing:** fall vs non-fall safety-proxy evaluation
* **Evaluation level:** window-level
* **Attack setting:** software-level perturbation of processed CSI tensors
* **Defense setting:** adversarial training baseline
* **Execution environment:** Python/PyTorch workflow

The UT-HAR multiclass labels are converted into a binary fall-vs-non-fall framing for safety-proxy evaluation.

The binary mapping is:

* **Fall:** fall class
* **Non-fall:** all other activity classes

This allows the workflow to report both standard machine-learning metrics and fall-related safety-proxy metrics.

---

## Experimental Workflow

The completed workflow includes:

1. Clean baseline training and evaluation.
2. Clean prediction export.
3. Clean fall-vs-non-fall safety-proxy metric calculation.
4. FGSM attacked prediction export.
5. FGSM safety-proxy metric calculation.
6. FGSM epsilon sweep.
7. PGD attacked prediction export.
8. PGD safety-proxy metric calculation.
9. PGD epsilon sweep.
10. FGSM vs PGD comparison.
11. Adversarial training defense baseline.
12. Defended vs undefended attack comparison.
13. Confidence-safety analysis.
14. Multiclass error-pathway analysis.
15. Paired safety-state transition analysis.
16. Structured table and figure generation.
17. Documentation of limitations and claim boundaries.

The workflow is designed so that outputs can be inspected independently instead of relying only on final summary claims.

---

## Safety-Proxy Metrics

The case study translates model behavior into fall-vs-non-fall safety-proxy metrics, including:

* fall recall
* missed-fall rate
* detected fall count
* missed fall count
* false fall alarm count
* false positive rate
* specificity
* precision
* F1-score
* balanced accuracy
* clean-to-attacked degradation
* defended vs undefended comparison
* high-confidence missed-fall behavior
* paired clean/attacked/defended safety-state transitions

These metrics are clinically motivated, but they are not clinical validation metrics. They are used here to make model errors more interpretable for aging-in-place and safety-aware sensing research.

---

## Main Research Contribution

The main contribution of this case study is not the creation of a new fall detector. The contribution is a reviewable method for evaluating how adversarial degradation changes safety-relevant model behavior.

The workflow shows how to move from machine-learning prediction results to fall-vs-non-fall safety-proxy interpretation.

This is important because a technically small or abstract model degradation can correspond to a meaningful change in missed-fall behavior, false alarm behavior, or confidence under failure.

---

## Clean, Attacked, and Defended Conditions

The case study compares three broad conditions.

### Clean Condition

The clean condition evaluates the baseline model without adversarial perturbation. This establishes the starting point for fall-vs-non-fall safety-proxy metrics.

### Attacked Condition

The attacked condition evaluates the model under software-level adversarial perturbation applied to processed CSI tensors. The completed workflow includes both FGSM and PGD attack evaluations.

This is not a physical-layer, over-the-air, SDR, packet-level, or preamble-level attack validation. It is a software-level adversarial robustness experiment on processed model inputs.

### Defended Condition

The defended condition evaluates an adversarial training defense baseline and compares defended attacked behavior against undefended attacked behavior.

The defense analysis is interpreted carefully. A defense may reduce some unsafe confidence patterns or false alarm behavior while still failing to restore fall recall under attack. The goal is to understand the trade-off, not to claim clinical defense effectiveness.

---

## Confidence-Safety Analysis

The case study includes confidence-safety analysis to examine not only whether the model is wrong, but also how confident it is when it is wrong.

This is important because high-confidence missed fall predictions are more concerning than low-confidence errors in a safety-aware research setting.

The analysis includes model-reported confidence patterns for missed fall windows and compares confidence behavior across clean, attacked, and defended conditions.

This is not calibrated clinical confidence. It is model-reported confidence used for research interpretation.

---

## Paired Safety-State Transition Analysis

The case study also includes paired safety-state transition analysis.

This analysis compares how the same fall and non-fall windows move between safety-relevant states across clean, attacked, and defended conditions.

Examples of safety-state transitions include:

* detected fall to missed fall
* missed fall to detected fall
* correct non-fall to false alarm
* false alarm to correct non-fall

This helps explain not only aggregate metric changes, but also how individual windows change state across experimental conditions.

---

## Structured Research Outputs

The standalone repository contains a structured set of research outputs generated from the completed experiment workflow.

These outputs support review of:

* baseline model behavior
* attack-driven degradation
* defense behavior
* safety-proxy metric changes
* confidence-safety patterns
* multiclass error pathways
* paired safety-state transitions
* dataset and metadata limitations
* output indexing and documentation status

The wiki does not duplicate every table, figure, script, and note. The standalone repository remains the complete artifact archive. This wiki summarizes the case study and connects it to the broader research and collaboration roadmap.

This structure allows collaborators to inspect the workflow, review the assumptions, evaluate the outputs, and identify opportunities for extension to additional datasets, sensing tasks, and robustness methods.

---

## Review and Extension Value

The case study is designed as a public research workflow that can be inspected, reviewed, and extended by collaborators.

It includes:

* scripts for running experiments
* saved prediction outputs
* saved metric summaries
* generated tables
* generated figures
* notes explaining methods and limitations
* README documentation
* claim-boundary documentation

This structure makes the work easier for collaborators to inspect, critique, extend, or adapt to additional datasets and models.

---

## Current Limitations

The current case study is limited by the available dataset metadata.

The current workflow supports window-level safety-proxy evaluation, but it does not yet support:

* event-level fall validation
* time-to-alert evaluation
* long-lie validation
* false alarms per day
* false alarms per user-day
* real-home monitoring outcomes
* recovery or help-time analysis
* physical-layer adversarial validation
* over-the-air attack validation

Those analyses require richer metadata such as timestamps, event IDs, fall start time, fall impact time, activity start and end time, monitoring duration, subject/session/room identifiers, and annotation protocols.

---

## Claim Boundary

This case study is:

* a public research implementation
* a window-level safety-proxy evaluation
* a clean vs attacked vs defended model comparison
* a software-level processed-tensor adversarial perturbation study
* a clinically motivated metric translation workflow
* a foundation for future dataset and collaboration work

This case study is not:

* clinical validation
* medical-device validation
* diagnostic capability
* real patient deployment
* regulatory approval
* FDA readiness
* event-level fall validation
* long-lie validation
* time-to-alarm validation
* false alarms per hour or per day from the current dataset
* physical-layer attack validation
* SDR validation
* packet-level attack validation
* preamble-level attack validation
* over-the-air validation

These boundaries are central to the responsible interpretation of the work.

---

## How Collaborators Can Build on This Case Study

This case study can be extended in several directions:

* evaluate additional WiFi CSI datasets
* compare additional models
* test stronger adversarial defenses
* add subject-level generalization analysis
* add room-level generalization analysis
* add session-level generalization analysis
* identify datasets with event-level fall metadata
* extend the workflow to respiratory-rate sensing
* extend the workflow to heart-rate sensing
* improve benchmark documentation
* develop metadata checklists for trustworthy WiFi sensing
* connect window-level evaluation to future event-level research protocols

The most valuable next step is not simply adding more figures. The strongest next step is improving dataset metadata and expanding the workflow to additional datasets and sensing tasks.

---

## Connection to the Larger Research Vision

The WiFi CSI Fall Attack-Safety Demo is the first concrete implementation of the broader research vision described in this wiki.

It demonstrates how WiFi CSI sensing can be evaluated with a security-first and safety-aware workflow. It also shows why metadata quality, inspectable outputs, and claim boundaries are essential for trustworthy WiFi sensing research.

The case study is a starting point for broader collaboration in secure WiFi CSI sensing, aging-in-place research, adversarial robustness, dataset design, and safety-aware metric translation.