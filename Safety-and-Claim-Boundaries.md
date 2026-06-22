## Overview

This page defines how the current WiFi CSI sensing work should and should not be interpreted.

Clear claim boundaries are essential because WiFi CSI sensing is connected to sensitive application areas such as aging-in-place, fall-related sensing, respiratory-rate sensing, heart-rate sensing, and ambient human monitoring.

The current work is a public research implementation and safety-proxy evaluation workflow. It is not a clinical system, medical device, diagnostic tool, real patient deployment, or regulatory validation.

---

## Why Claim Boundaries Matter

WiFi CSI sensing research can be technically promising, but responsible interpretation requires careful separation between:

* model evaluation and clinical validation
* window-level classification and event-level detection
* software-level perturbation and physical-layer attack validation
* safety-proxy metrics and real-world safety outcomes
* research workflow and deployable monitoring system
* translational potential and product readiness

Without these distinctions, research results can be overstated. Clear boundaries make the work more credible, easier to review, and more useful for collaboration.

---

## Current Work: What It Is

The current work should be described as:

* a public research implementation
* a window-level safety-proxy evaluation
* a clean vs attacked vs defended model comparison
* a software-level processed-tensor adversarial perturbation study
* a clinically motivated metric translation workflow
* a structured research artifact for inspection and extension
* a foundation for future dataset and collaboration work

The current flagship case study uses SenseFi, UT-HAR, and LeNet to evaluate fall-vs-non-fall model behavior under clean, attacked, and defended conditions.

The goal is to understand how adversarial degradation changes model behavior and how those changes can be translated into safety-aware research metrics.

---

## Current Work: What It Is Not

The current work should not be described as:

* clinical validation
* medical-device validation
* diagnostic capability
* real patient deployment
* regulatory approval
* FDA readiness
* clinical fall detection
* validated patient monitoring
* validated home monitoring
* event-level fall validation
* long-lie validation
* time-to-alarm validation
* false alarms per hour from the current dataset
* false alarms per day from the current dataset
* false alarms per user-day from the current dataset
* physical-layer attack validation
* SDR validation
* packet-level attack validation
* preamble-level attack validation
* over-the-air validation

These items require additional data, metadata, protocols, validation design, and in some cases regulatory review.

---

## Window-Level Evaluation Boundary

The current flagship workflow supports window-level evaluation.

This means the model is evaluated on labeled windows or samples. The workflow can estimate whether individual windows are classified as fall or non-fall, and how those classifications change under clean, attacked, and defended conditions.

Window-level evaluation can support metrics such as:

* fall recall
* missed-fall window rate
* false fall alarm count
* precision
* F1-score
* balanced accuracy
* clean-to-attacked degradation
* defended vs undefended comparison
* confidence behavior
* safety-state transitions

Window-level evaluation does not automatically support event-level claims.

---

## Event-Level Boundary

Event-level fall analysis requires metadata that connects windows to real events.

Required metadata may include:

* event ID
* timestamp per window
* fall start time
* fall impact time
* activity start and end time
* monitoring duration
* recovery or help time, if available
* annotation protocol

Without this information, the current workflow cannot responsibly claim:

* event-level fall recall
* event-level missed-fall rate
* detection latency
* delayed detection rate
* time-to-alert performance
* long-lie detection
* false alarms per day
* false alarms per user-day
* real-home monitoring performance

A missed window is not always the same as a missed fall event. A false alarm window is not always the same as a false alarm event.

---

## Clinical Boundary

The current work uses clinically motivated language only to make model errors more interpretable for safety-aware research.

Terms such as missed-fall rate, false fall alarm, and safety-proxy metric are used in a research sense. They do not mean that the system has been clinically validated.

The current work does not establish:

* clinical sensitivity
* clinical specificity
* clinical reliability
* diagnostic performance
* patient safety effectiveness
* clinical workflow suitability
* alarm-management readiness
* medical-device performance
* regulatory readiness

Clinical validation would require appropriate study design, population definition, ground truth, event-level annotation, prospective or controlled validation, human-subjects considerations, and relevant regulatory review.

---

## Medical-Device Boundary

The current work should not be presented as a medical device or medical-device prototype.

It does not claim to diagnose, prevent, treat, monitor, or manage a medical condition.

It does not claim to provide patient monitoring, clinical alerting, emergency response, or validated fall detection.

The current work is a research workflow for evaluating WiFi CSI sensing models and translating model behavior into safety-proxy metrics.

---

## Regulatory Boundary

The current work is not FDA-ready and does not claim regulatory approval.

It does not include the evidence package that would be required for regulatory evaluation, such as:

* intended-use definition
* risk analysis
* clinical validation
* device performance validation
* software lifecycle documentation
* cybersecurity documentation
* usability validation
* human-factors validation
* quality-system documentation
* real-world performance evidence

Any future regulatory pathway would require a separate and much more formal process.

---

## Attack-Model Boundary

The current flagship case study evaluates software-level adversarial perturbations applied to processed CSI tensors.

This means the attack is applied to model-ready input data in the research workflow. It is useful for studying model robustness, but it is not the same as validating a real physical wireless attack.

The current work does not validate:

* physical-layer attacks
* SDR attacks
* packet-level attacks
* preamble-level attacks
* over-the-air attacks
* real attacker hardware
* real-time wireless manipulation
* in-home wireless attack scenarios

Future physical-layer work would require a separate threat model, hardware setup, channel assumptions, attacker capability definition, and experimental validation.

---

## Defense Boundary

The current defense analysis evaluates adversarial training as a research baseline.

The defense results should not be interpreted as clinical protection, deployment protection, or security certification.

A defense may improve some metrics while failing to restore others. For example, a defense may reduce some false alarm behavior or confidence patterns while still failing to recover fall recall under attack.

Defense evaluation should therefore be interpreted as robustness research, not as proof of safe deployment.

---

## Confidence Boundary

The current workflow includes model-reported confidence analysis.

This is useful for understanding whether errors are low-confidence or high-confidence from the model’s perspective.

However, model-reported confidence is not the same as calibrated clinical confidence. It should not be interpreted as a validated measure of clinical certainty, patient risk, or real-world alert reliability.

Confidence analysis is used here as a research tool for inspecting model behavior under clean, attacked, and defended conditions.

---

## Safety-Proxy Metric Boundary

Safety-proxy metrics are used to make model errors more interpretable.

For the current fall-vs-non-fall case study, safety-proxy metrics include:

* fall recall
* missed-fall rate
* false fall alarms
* precision
* F1-score
* balanced accuracy
* confidence patterns for missed falls
* safety-state transitions

These metrics are useful for research interpretation. They are not clinical validation metrics unless the dataset, metadata, ground truth, and study design support clinical validation.

The term safety-proxy should be understood as a research translation layer, not as proof of real-world safety.

---

## Dataset Boundary

The current flagship workflow depends on the available dataset and metadata.

The current dataset supports window-level analysis, but does not provide all information needed for stronger safety-aware event analysis.

Missing or limited metadata may include:

* event IDs
* timestamps per window
* fall start time
* fall impact time
* recovery time
* help time
* monitoring duration
* real-home deployment context
* detailed annotation protocol
* complete subject, room, and session metadata

Because of these limitations, the current work should not be used to claim real-world monitoring performance.

---

## Language to Use

Preferred language:

* public research implementation
* window-level safety-proxy evaluation
* clean vs attacked vs defended comparison
* software-level processed-tensor perturbation
* safety-aware metric translation
* clinically motivated research metrics
* aging-in-place research relevance
* human-centered sensing research
* trustworthy WiFi sensing evaluation
* collaboration-ready research workflow
* structured research outputs
* inspectable evaluation workflow

These terms keep the work professional while avoiding unsupported claims.

---

## Language to Avoid

Avoid language such as:

* clinical-grade
* medical device
* diagnostic system
* patient monitoring system
* proven fall detector
* validated fall detection
* FDA-ready
* regulatory-ready
* deployment-ready
* real-home validated
* institution-backed
* institution-approved
* clinical alerting system
* guaranteed safety
* investor-ready product

These phrases can overstate the current evidence and weaken research credibility.

---

## Responsible Summary Statement

A safe summary of the current work is:

**This project provides a public WiFi CSI research workflow for evaluating clean, attacked, and defended model behavior and translating window-level model errors into safety-aware research metrics. The current results are useful for robustness analysis and collaboration planning, but they do not constitute clinical validation, medical-device validation, real patient deployment, event-level fall validation, or physical-layer attack validation.**

This type of statement should guide public-facing documentation, collaboration discussions, and future research summaries.

---

## What Future Work Would Require

Future work could support stronger claims only if the required data, metadata, and study design become available.

For event-level fall evaluation, future work would need:

* event IDs
* timestamps
* fall start time
* fall impact time
* activity start and end time
* monitoring duration
* annotation protocol
* event-level ground truth

For time-to-alert evaluation, future work would need:

* timestamped predictions
* event timing
* alert rule definition
* latency threshold definition
* monitoring duration

For false alarms per day or per user-day, future work would need:

* monitoring duration
* subject or user-day definition
* event-level false alarm grouping
* alert rule definition

For long-lie analysis, future work would need:

* fall event timing
* post-fall state annotation
* recovery time
* help arrival time, if available
* long-lie threshold definition

For physical-layer attack validation, future work would need:

* wireless threat model
* attacker capability definition
* hardware setup
* SDR or equivalent equipment, if applicable
* packet, preamble, or channel manipulation method
* over-the-air experiment design
* repeatability analysis

---

## Connection to Collaboration

Clear boundaries make collaboration easier.

Dataset owners can see what metadata is needed. Security researchers can see which attack assumptions are currently supported. Aging-technology and human-factors researchers can see where safety-proxy metrics are useful and where stronger validation is needed. Translational partners can see what remains research-stage and what would be required for future development.

The goal is not to limit the ambition of the work. The goal is to make the research stronger, clearer, and more credible.

---

## Final Boundary

The current project is best understood as a research foundation for trustworthy WiFi CSI sensing evaluation.

It is valuable because it creates an inspectable workflow for clean, attacked, and defended model comparison, safety-aware metric translation, metadata-gap identification, and future collaboration planning.

It should not be presented as a validated clinical system, medical device, patient monitoring system, regulatory-ready product, or physical-layer attack demonstration.