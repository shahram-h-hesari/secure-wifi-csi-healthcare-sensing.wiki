# Translational Opportunity

**A research pathway for moving secure WiFi CSI sensing toward stronger safety-aware evaluation, aging-in-place relevance, and future collaboration without overstating current readiness.**

---

## Overview

This page describes the translational opportunity around secure WiFi CSI sensing for human-centered and aging-in-place research.

The opportunity is not to claim that the current work is a clinical product, medical device, or validated monitoring system. The opportunity is to build a stronger research pathway from WiFi CSI sensing experiments toward safety-aware evaluation, better metadata, stronger benchmark design, and future collaboration with aging-technology, human-factors, clinical-safety, and translational research partners.

The current work provides a public research foundation. Future translational progress depends on better datasets, event-level metadata, broader validation protocols, and careful separation between research evidence and real-world deployment claims.

---

## Why This Area Has Translational Potential

Aging-in-place research needs sensing approaches that are useful, privacy-preserving, and practical in home environments.

Camera-based systems can raise privacy concerns. Wearable systems can depend on user compliance, charging, comfort, and consistent use. WiFi CSI sensing is attractive as a research direction because it may support ambient sensing without cameras or wearables.

Potential long-term research applications include:

* fall-related activity sensing
* respiratory-rate sensing
* heart-rate sensing
* human activity recognition
* movement and presence sensing
* room-level ambient intelligence
* privacy-preserving aging-in-place support

These opportunities are promising, but they require careful technical evaluation before any real-world claims can be made.

---

## The Translational Gap

A major gap between WiFi CSI sensing research and practical aging-in-place relevance is the difference between model performance and safety-aware interpretation.

A model may show strong accuracy in a benchmark, but that does not automatically answer questions such as:

* How often are fall events missed?
* How quickly could an event be detected?
* How many false alarms occur per day?
* Does the model generalize across people, rooms, and sessions?
* Does adversarial perturbation create unsafe error patterns?
* Does a defense reduce the most concerning errors?
* What metadata is missing for stronger evaluation?
* Which claims are supported by the dataset, and which are not?

This project focuses on closing part of that gap through security-first and safety-aware research evaluation.

---

## Current Starting Point

The current starting point is the WiFi CSI Fall Attack-Safety Demo.

Repository:

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

This case study uses SenseFi, UT-HAR, and LeNet to evaluate fall-vs-non-fall behavior under clean, attacked, and defended conditions.

The workflow translates model behavior into window-level safety-proxy metrics such as fall recall, missed-fall rate, false fall alarms, precision, F1-score, balanced accuracy, confidence behavior, and safety-state transitions.

This is an important first step, but it remains a window-level public research implementation. It does not support real-home monitoring claims, clinical validation, time-to-alert evaluation, long-lie validation, or false alarms per day from the current dataset.

---

## Translational Value of the Current Work

The current work has translational value because it creates a structured research method for asking better questions.

Instead of asking only whether a model is accurate, the workflow asks:

* What happens to fall-related errors under attack?
* Which safety-proxy metrics degrade?
* Which errors remain after defense?
* Does confidence behavior become more concerning?
* Which dataset limitations prevent stronger safety analysis?
* What metadata would be needed for future event-level evaluation?

This type of workflow can help collaborators design better datasets, stronger benchmarks, and clearer evaluation protocols.

---

## Near-Term Translational Opportunity

The near-term opportunity is to develop a research-grade evaluation framework for trustworthy WiFi CSI sensing.

Near-term work can focus on:

* improving dataset and metadata review
* testing additional WiFi CSI datasets
* adding subject-level generalization
* adding room-level generalization
* adding session-level generalization
* extending the workflow to HR and RR sensing
* improving safety-proxy metric definitions
* documenting unsupported claims clearly
* creating benchmark checklists
* preparing collaboration-ready research protocols

This stage is about strengthening research evidence, not making product or clinical claims.

---

## Medium-Term Translational Opportunity

The medium-term opportunity is to connect WiFi CSI sensing outputs to richer event-level research protocols.

This requires datasets or collaborations that provide:

* timestamps per window
* event IDs
* activity start and end times
* fall start time
* fall impact time
* recovery or help time, if available
* monitoring duration
* subject IDs
* session IDs
* room or environment IDs
* sensor placement documentation
* annotation protocols

With this information, future research could evaluate stronger metrics such as event-level fall recall, detection latency, delayed detection rate, false alarms per day, false alarms per user-day, and long-lie risk proxy.

This would represent a stronger research step toward aging-in-place relevance, but still not clinical validation by itself.

---

## Long-Term Translational Direction

The long-term direction is to define what would be required for trustworthy WiFi CSI sensing to move closer to real-world aging-in-place research.

Long-term work may require:

* multi-room datasets
* multi-subject datasets
* repeated-session datasets
* real-home or realistic-home data collection
* stronger ground-truth annotation
* event-level protocols
* human-factors review
* privacy and acceptability review
* clinical-safety consultation
* wireless security threat modeling
* physical-layer robustness studies
* prospective study design
* regulatory and ethical review if moving toward clinical use

The current work does not claim this level of readiness. It helps define the path toward it.

---

## Relevance to Aging-Technology Collaborators

Aging-technology collaborators can help identify which sensing tasks are meaningful and which metrics are most relevant.

Potential collaboration topics include:

* what fall-related outcomes matter in aging-in-place research
* how false alarms affect trust and usability
* what metadata is needed for event-level interpretation
* how privacy-preserving sensing should be evaluated
* what home-environment variation should be tested
* how human-centered design constraints should shape benchmark design

This input can help keep the technical workflow aligned with realistic aging-in-place research needs.

---

## Relevance to Clinical-Safety and Human-Factors Collaborators

Clinical-safety and human-factors collaborators can help interpret safety-proxy metrics responsibly.

Potential collaboration topics include:

* missed-event interpretation
* false alarm burden
* alert trust
* delayed detection relevance
* long-lie risk framing
* usability concerns
* risk communication
* responsible language
* study design requirements for future validation

This project does not claim clinical validation, but safety-oriented collaborators can help define what stronger future evaluation would require.

---

## Relevance to Dataset Owners

Dataset owners are central to the translational pathway because metadata determines what can be evaluated.

A dataset owner may help by documenting:

* subject IDs
* session IDs
* room IDs
* timestamps
* event IDs
* monitoring duration
* sensor placement
* annotation protocols
* train/test splits
* license and reuse terms

Even when raw data cannot be broadly shared, improved metadata documentation can make a dataset more useful for benchmark review, collaboration planning, and safety-aware research.

---

## Relevance to Security and Robustness Researchers

Security and robustness researchers can help define how WiFi CSI sensing models should be evaluated under adversarial conditions.

Potential contributions include:

* reviewing software-level attack assumptions
* testing additional adversarial methods
* evaluating stronger defense strategies
* analyzing confidence under attack
* separating model-input perturbation from physical-layer attack validation
* defining requirements for future SDR or over-the-air studies
* improving threat-model documentation

This helps ensure that future WiFi sensing systems are not evaluated only under ideal clean conditions.

---

## Relevance to Translational Research Partners

Translational research partners may be interested in the long-term possibility of privacy-preserving ambient sensing for aging-in-place.

The appropriate near-term role is not product deployment. The appropriate role is research planning.

Potential translational activities include:

* defining research milestones
* identifying dataset gaps
* preparing SBIR/STTR-style research questions
* building benchmark evaluation plans
* connecting technical outputs to safety-aware metrics
* reviewing privacy and usability considerations
* identifying future validation requirements
* separating technical feasibility from clinical readiness

This allows early translational exploration while preserving responsible claim boundaries.

---

## Responsible Innovation Boundary

The translational opportunity should be understood carefully.

The current work is:

* a public research implementation
* a window-level safety-proxy evaluation
* a clean vs attacked vs defended comparison
* a software-level processed-tensor adversarial perturbation study
* a clinically motivated metric translation workflow
* a foundation for future dataset and collaboration work

The current work is not:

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

These boundaries protect the credibility of the work and make collaboration more productive.

---

## Practical Translational Milestones

A responsible translational pathway could follow these milestones:

1. Complete the public collaboration wiki.
2. Polish the flagship fall attack-safety case study.
3. Review available WiFi CSI datasets for metadata quality.
4. Identify datasets that support subject, room, and session generalization.
5. Extend the workflow to additional datasets.
6. Extend the workflow to HR and RR sensing.
7. Identify datasets with event-level metadata.
8. Define event-level evaluation protocols.
9. Review human-factors and safety-proxy metric relevance.
10. Explore translational research proposals only after the research foundation is stronger.

This sequence keeps the work grounded in evidence rather than premature claims.

---

## What Would Make the Opportunity Stronger

The translational opportunity becomes stronger if future work can add:

* richer metadata
* event-level labels
* timestamps
* monitoring duration
* subject-independent evaluation
* room-independent evaluation
* session-independent evaluation
* HR/RR sensing extensions
* stronger defense comparisons
* real-home or realistic-home datasets
* human-factors input
* privacy and acceptability review
* external dataset validation

These additions would improve the research foundation and make the project more useful to collaborators.

---

## Summary

The translational opportunity is not that the current work is ready for clinical deployment.

The opportunity is that secure WiFi CSI sensing can be studied through a more responsible research pathway: one that combines technical performance, adversarial robustness, metadata quality, safety-aware metric translation, and careful claim boundaries.

This wiki and the connected repositories provide the starting point for that pathway.