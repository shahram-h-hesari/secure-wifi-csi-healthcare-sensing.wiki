**A security-first and safety-aware evaluation framework for WiFi CSI sensing models under clean, attacked, and defended conditions.**

---

## Overview

This page describes the technical framework behind the WiFi CSI sensing research workflow.

The framework is designed to evaluate WiFi CSI models beyond clean-model accuracy. It connects model prediction, adversarial robustness, defense behavior, metadata quality, and safety-aware metric translation.

The goal is to create a reviewable research workflow that can be inspected, extended, and adapted to additional datasets, models, sensing tasks, and collaboration settings.

---

## Framework Purpose

The technical framework addresses a core problem in WiFi CSI sensing research:

A model may perform well under clean benchmark conditions, but its behavior under adversarial perturbation, dataset shift, missing metadata, or safety-relevant failure modes may be much less understood.

This framework asks:

* How does the model perform under clean conditions?
* How does performance change under adversarial perturbation?
* Which safety-relevant errors increase under attack?
* Does a defense reduce unsafe behavior?
* Which errors remain after defense?
* What metadata is required for stronger event-level evaluation?
* Which claims are supported by the current experiment, and which are not?

This framing helps connect technical sensing results to responsible safety-aware interpretation.

---

## High-Level Pipeline

The framework follows a structured pipeline:

1. Select a public WiFi CSI dataset and baseline model.
2. Run a clean baseline evaluation.
3. Export clean predictions and model scores.
4. Convert task labels into a safety-aware framing when appropriate.
5. Compute clean safety-proxy metrics.
6. Apply software-level adversarial perturbation to processed model inputs.
7. Export attacked predictions and model scores.
8. Compute attacked safety-proxy metrics.
9. Compare clean vs attacked behavior.
10. Add a defense baseline.
11. Compare defended vs undefended behavior.
12. Analyze confidence patterns and error pathways.
13. Identify dataset and metadata limitations.
14. Document supported and unsupported claims.

The first completed case study applies this pipeline to fall-vs-non-fall sensing using SenseFi, UT-HAR, and LeNet.

---

## Input Layer: WiFi CSI Data

The input layer begins with WiFi Channel State Information data.

WiFi CSI captures changes in wireless channel measurements that may be associated with human motion, posture, breathing, or activity. In machine-learning workflows, CSI data is usually preprocessed into tensors, features, spectrogram-like representations, or other model-ready formats.

In the current flagship demo, adversarial perturbations are applied to processed CSI tensors used by the model. This is important because the attack setting is a software-level model-input perturbation, not a physical-layer or over-the-air attack validation.

---

## Model Layer: Prediction and Scoring

The model layer produces predictions and model scores for each evaluated sample or window.

For a sensing task, the model may output:

* predicted class label
* true class label
* prediction confidence
* class probability scores
* clean prediction
* attacked prediction
* defended prediction

Saving these outputs is important because safety-aware metrics cannot be calculated from final accuracy alone. The workflow needs per-window or per-sample predictions so that errors can be mapped into task-specific safety-proxy categories.

---

## Task Translation Layer

The task translation layer converts model outputs into a safety-aware evaluation framing.

For the flagship fall case study, the original multiclass activity-recognition task is converted into a binary fall-vs-non-fall task.

This enables interpretation of model behavior in terms of:

* detected fall windows
* missed fall windows
* false fall alarms
* correctly rejected non-fall windows

This translation does not create clinical validation. It creates a research-level safety-proxy interpretation that is more informative than accuracy alone.

Future versions of the framework can apply similar translation logic to respiratory-rate, heart-rate, activity, or abnormal-event sensing tasks.

---

## Clean Evaluation Layer

The clean evaluation layer establishes the baseline model behavior before adversarial perturbation.

Clean evaluation includes:

* standard machine-learning metrics
* confusion matrix review
* fall-vs-non-fall metric calculation
* prediction export
* score export
* documentation of dataset assumptions
* documentation of label mapping

The clean condition provides the reference point for later attacked and defended comparisons.

---

## Attack Evaluation Layer

The attack evaluation layer studies how model behavior changes under adversarial perturbation.

In the current workflow, attacks are applied at the software level to processed CSI tensors. The completed flagship case study includes FGSM and PGD attack evaluations.

This layer evaluates:

* clean-to-attacked accuracy change
* clean-to-attacked recall change
* missed-fall rate change
* false alarm change
* precision and F1-score change
* prediction change rate
* confidence behavior under attack
* safety-state transitions under attack

This layer does not claim physical-world attack validation. It does not validate SDR attacks, packet-level attacks, preamble-level attacks, or over-the-air attacks.

---

## Defense Evaluation Layer

The defense evaluation layer compares defended and undefended model behavior under attack.

In the flagship case study, adversarial training is used as the first defense baseline. The purpose is to evaluate whether defense changes safety-relevant error patterns, not to claim that the system is clinically protected.

A defense may improve one safety-related metric while failing to restore another. For example, a defense may reduce overconfident missed-fall behavior while still failing to recover fall recall under a strong attack.

The framework therefore examines defense behavior across multiple metrics instead of relying on a single success measure.

---

## Safety-Proxy Metric Layer

The safety-proxy metric layer translates model predictions into task-relevant research metrics.

For fall-vs-non-fall sensing, the current framework includes:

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
* paired safety-state transitions

These metrics help explain the safety-relevant meaning of model degradation.

They remain research metrics. They are not clinical validation metrics, diagnostic metrics, regulatory metrics, or real-home monitoring outcomes.

---

## Confidence and Error-Pathway Layer

The confidence and error-pathway layer provides a deeper view of model failures.

This layer asks:

* When the model misses a fall window, how confident is it?
* Does attack increase high-confidence missed-fall behavior?
* Does defense reduce confidence in unsafe errors?
* Which multiclass labels are involved in fall-related confusion?
* Which individual windows change from safe to unsafe states?
* Which errors remain persistent across conditions?

This analysis is useful because two models may have similar aggregate performance but very different failure patterns.

The current confidence analysis uses model-reported confidence. It should not be interpreted as calibrated clinical confidence.

---

## Metadata and Dataset-Limitation Layer

The metadata layer identifies what the current dataset can and cannot support.

Window-level labels can support window-level safety-proxy metrics. However, stronger event-level analysis requires richer metadata.

Important metadata includes:

* subject ID
* session ID
* room or environment ID
* timestamp per window
* event ID
* fall start time
* fall impact time
* recovery or help time, if available
* activity start and end time
* monitoring duration
* sensor placement
* annotation protocol
* train/test split documentation
* data license and reuse terms

Without this metadata, the current workflow cannot support event-level fall validation, detection latency, long-lie analysis, false alarms per day, or false alarms per user-day.

---

## Supported Outputs

The framework supports a structured set of research outputs, including:

* prediction files
* metric tables
* clean vs attacked comparisons
* defended vs undefended comparisons
* confidence summaries
* error-pathway tables
* safety-state transition summaries
* dataset limitation notes
* figures for reviewing metric behavior
* documentation of assumptions and claim boundaries

These outputs are intended to make the workflow easier to inspect, critique, and extend.

---

## Current Implementation Boundary

The current implementation supports:

* public research evaluation
* window-level fall-vs-non-fall safety-proxy analysis
* clean vs attacked comparison
* defended vs undefended comparison
* software-level processed-tensor perturbation
* model-reported confidence analysis
* structured experiment documentation

The current implementation does not support:

* clinical validation
* medical-device validation
* diagnostic capability
* real patient deployment
* FDA readiness
* event-level fall validation
* long-lie validation
* time-to-alert validation
* false alarms per hour or per day from the current dataset
* physical-layer attack validation
* SDR validation
* packet-level attack validation
* preamble-level attack validation
* over-the-air validation

This boundary is essential for responsible interpretation.

---

## Extension Path

The framework can be extended in several directions:

* additional WiFi CSI datasets
* additional model architectures
* respiratory-rate sensing
* heart-rate sensing
* human activity recognition
* subject-level generalization
* room-level generalization
* session-level generalization
* stronger adversarial defenses
* physical-layer threat-model studies
* richer metadata collection
* event-level evaluation protocols
* collaboration with dataset owners and aging-technology researchers

The strongest next step is to pair the current framework with datasets that contain richer metadata, especially timestamps, event IDs, subject IDs, room IDs, and monitoring duration.

---

## Connection to the Wiki

This technical framework connects the main parts of the collaboration wiki.

The **Research Vision** page explains why the framework matters.

The **Flagship Case Study** page shows the first completed implementation.

The **Data and Metadata Needs** page explains what information is required for stronger future evaluation.

The **Safety and Claim Boundaries** page defines how the results should and should not be interpreted.

Together, these pages describe a careful research pathway for trustworthy WiFi CSI sensing.