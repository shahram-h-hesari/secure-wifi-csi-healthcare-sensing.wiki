# Research Vision

**Toward trustworthy, reproducible, and safety-aware WiFi CSI sensing for human-centered and aging-in-place applications.**

---

## Vision Summary

The research vision is to advance WiFi Channel State Information (CSI) sensing from promising machine-learning demonstrations toward trustworthy, reproducible, and safety-aware research workflows.

WiFi CSI sensing has the potential to support privacy-preserving ambient sensing because it does not require cameras or wearable devices. This makes it relevant to aging-in-place research, smart environments, human-centered sensing, and future clinical-safety-adjacent monitoring concepts.

The central goal is not only to improve model accuracy. The broader goal is to evaluate whether WiFi CSI sensing systems remain reliable, interpretable, and safe-aware under realistic research challenges such as dataset limitations, room changes, subject variation, adversarial perturbation, and missing event-level metadata.

---

## Core Research Question

The guiding research question is:

**How can WiFi CSI sensing models be evaluated under clean, attacked, and defended conditions, and how can model degradation be translated into safety-aware metrics that are meaningful for aging-in-place research?**

This question connects four research layers:

1. WiFi CSI sensing and machine-learning prediction.
2. Adversarial robustness and wireless security evaluation.
3. Reproducible benchmark design.
4. Safety-aware metric translation.

The long-term objective is to build a research framework that helps WiFi sensing systems be evaluated with stronger technical rigor and clearer interpretation boundaries.

---

## Why WiFi CSI Sensing Matters

Many aging-in-place and human-centered sensing applications need technologies that are less intrusive than cameras and less dependent on wearable compliance. WiFi CSI sensing is attractive because it can use wireless signal changes caused by human movement, posture, breathing, and activity patterns.

Potential research directions include:

* fall-related activity sensing
* respiratory-rate sensing
* heart-rate sensing
* human activity recognition
* presence and movement sensing
* room-level ambient intelligence
* privacy-preserving sensing workflows

These applications require careful evaluation. A model that performs well in a clean benchmark may still fail under new subjects, new rooms, poor metadata, adversarial perturbation, or deployment-like uncertainty.

---

## The Research Gap

A common limitation in WiFi CSI sensing research is that results are often reported mainly with machine-learning metrics such as accuracy, F1-score, or classification error.

Those metrics are useful, but they do not fully explain safety-relevant consequences. For example, in a fall-related sensing task, an accuracy drop may correspond to more missed fall windows, more false fall alarms, or more high-confidence missed detections.

The research gap is the missing bridge between:

* technical model degradation
* adversarial robustness evaluation
* dataset and metadata quality
* clinically motivated safety-proxy metrics
* reproducible benchmark workflows
* responsible interpretation of claims

This project focuses on building that bridge.

---

## Security-First Sensing Evaluation

WiFi CSI sensing systems are built on wireless physical-layer measurements. That makes security and robustness central to trustworthy evaluation.

A security-first research workflow should ask:

* How does the model behave under clean conditions?
* How does the model behave under adversarial perturbation?
* Which classes or activities become confused under attack?
* Do defenses reduce unsafe error patterns?
* Do defenses restore recall, precision, or confidence behavior?
* What safety-proxy metrics change under attack?
* Which claims remain supported by the dataset, and which do not?

This framing helps move WiFi sensing robustness research beyond accuracy-only reporting.

---

## Safety-Aware Metric Translation

The project uses safety-aware metric translation to connect model outputs with clinically motivated research metrics.

For fall-vs-non-fall sensing, examples include:

* fall recall
* missed-fall rate
* false fall alarms
* precision
* F1-score
* balanced accuracy
* high-confidence missed-fall behavior
* clean-to-attacked safety-state transitions
* defended vs undefended safety-proxy comparison

These metrics do not make the current system clinically validated. They provide a research method for interpreting model errors in terms that are more meaningful for aging-in-place and safety-oriented sensing research.

---

## Reproducibility as a Design Principle

Reproducibility is a central part of the research vision.

A useful WiFi CSI research workflow should provide:

* clear dataset references
* documented model choices
* reproducible scripts
* saved clean predictions
* saved attacked predictions
* saved defended predictions
* transparent metric calculations
* notes explaining assumptions and limitations
* output tables and figures that can be reviewed independently

The flagship fall attack-safety demo follows this principle by saving scripts, results, notes, tables, and figures so the workflow can be inspected and extended.

---

## Metadata-Driven Evaluation

Dataset metadata strongly determines which safety-aware metrics can be evaluated.

Window-level labels are useful for initial research, but event-level safety analysis requires more information. Important metadata includes subject ID, session ID, room ID, timestamp per window, event ID, fall start time, fall impact time, activity start and end time, monitoring duration, sensor placement, annotation protocol, and train/test split documentation.

With stronger metadata, future research could evaluate event-level missed-fall rate, detection latency, delayed detection rate, false alarms per day, false alarms per user-day, long-lie risk proxy, subject generalization, room generalization, and session generalization.

This is one of the strongest collaboration opportunities for dataset owners and sensing research groups.

---

## Translational Direction

The translational direction is to create a pathway from reproducible WiFi CSI experiments toward stronger safety-aware research protocols.

This pathway includes:

1. Start with reproducible public datasets and baselines.
2. Export clean, attacked, and defended predictions.
3. Translate model behavior into safety-proxy metrics.
4. Identify what metadata is missing.
5. Define the next dataset or collaboration needed.
6. Avoid unsupported clinical or deployment claims.
7. Use the results to guide future research design.

This approach supports both academic research and early translational exploration while maintaining careful claim boundaries.

---

## Collaboration Vision

The project is designed to be collaboration-ready for multiple communities:

* WiFi sensing researchers can contribute datasets, baselines, and sensing expertise.
* RF and wireless researchers can contribute channel modeling and hardware insight.
* Adversarial ML researchers can contribute attack and defense methods.
* Wireless security researchers can contribute threat models and robustness framing.
* Dataset owners can help improve metadata and benchmark documentation.
* Aging-technology groups can help identify meaningful use cases and evaluation needs.
* Clinical-safety and human-factors researchers can help interpret safety-proxy metrics.
* Open-source contributors can improve reproducibility, scripts, documentation, and workflow quality.
* Translational partners can help identify future research pathways without overstating current readiness.

The goal is to create a shared research language between technical WiFi sensing and safety-aware evaluation.

---

## Claim Boundary

This research vision does not claim that the current workflow is a clinical system, medical device, diagnostic tool, real patient deployment, FDA-ready product, or validated fall-detection system.

The current work should be understood as a reproducible research implementation and window-level safety-proxy evaluation. It is intended to support future research, collaboration, dataset design, and responsible translational planning.

---

## Connection to the Flagship Demo

The WiFi CSI Fall Attack-Safety Demo is the first concrete implementation of this research vision.

It demonstrates how a public WiFi CSI activity-recognition baseline can be used to compare clean, attacked, and defended model behavior, then translate the results into fall-vs-non-fall safety-proxy metrics.

That case study is not the final goal. It is the first reproducible building block for a broader research program in trustworthy WiFi CSI sensing.