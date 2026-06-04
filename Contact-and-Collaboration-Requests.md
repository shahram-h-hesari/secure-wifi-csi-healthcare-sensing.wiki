# Contact and Collaboration Requests

**How to start a focused collaboration discussion around secure WiFi CSI sensing, adversarial robustness, metadata quality, and safety-aware evaluation.**

---

## Overview

This page explains how researchers, dataset owners, open-source contributors, aging-technology groups, security researchers, and translational partners can engage with this project.

The goal is to support focused collaboration around trustworthy WiFi CSI sensing research. The most useful requests are specific, evidence-based, and connected to one of the collaboration pathways described in this wiki.

This project welcomes research discussion, critique, dataset suggestions, benchmark extensions, code review, documentation review, and safety-aware metric feedback.

---

## Main Project Links

### GitHub Profile

https://github.com/shahram-h-hesari

### Main Research Repository

https://github.com/shahram-h-hesari/secure-wifi-csi-healthcare-sensing

### Flagship Fall Attack-Safety Demo

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

### AI/ML WiFi Sensing Evidence Hub

https://github.com/shahram-h-hesari/ai-ml-wifi-sensing-hub

---

## Preferred Collaboration Topics

The most relevant collaboration topics include:

* WiFi CSI sensing datasets
* fall, HR, RR, activity, and human-presence sensing
* dataset metadata review
* subject, room, and session generalization
* clean, attacked, and defended model evaluation
* adversarial robustness for WiFi sensing
* wireless security threat modeling
* safety-aware metric translation
* human-centered sensing for aging-in-place research
* clinical-safety and human-factors feedback
* open-source workflow and documentation improvement
* translational research planning

Collaboration requests are strongest when they identify a specific dataset, method, metric, repository section, or research question.

---

## Recommended Ways to Engage

The preferred starting points are:

1. Open an issue in the most relevant repository.
2. Suggest a dataset, paper, benchmark, or code resource.
3. Review an existing workflow and identify a limitation.
4. Propose an extension to another dataset or sensing task.
5. Suggest improvements to metadata documentation.
6. Comment on claim-boundary language or safety-proxy metrics.
7. Propose a focused research discussion around a specific evaluation gap.

For broad research discussion, the main research repository is usually the best starting point.

For implementation-specific questions, use the flagship fall attack-safety demo repository.

For literature, dataset, and evidence suggestions, use the AI/ML WiFi Sensing Evidence Hub.

---

## Good Collaboration Requests

Good collaboration requests are specific and actionable.

Examples:

* I know a WiFi CSI fall dataset that includes timestamps and event IDs. Would it be useful for event-level analysis?
* Can this workflow be extended to another WiFi CSI dataset?
* Are the current train/test splits subject-independent, room-independent, or session-independent?
* Could the safety-proxy metrics be extended to respiratory-rate or heart-rate sensing?
* How should false alarms per user-day be defined if monitoring duration is available?
* Can the current attack/defense workflow be tested with another model architecture?
* What would be required to move from software-level perturbation to physical-layer validation?
* Can I suggest a paper, dataset, or codebase for the evidence hub?

These types of requests help move the project forward.

---

## Less Useful Requests

Less useful requests are vague or overstate the current work.

Examples to avoid:

* Is this ready for clinical deployment?
* Can this be described as a medical device?
* Can this be marketed as a validated fall detector?
* Can this be called FDA-ready?
* Can we claim real-home monitoring performance from the current dataset?
* Can we claim false alarms per day without monitoring duration?
* Can we claim physical-layer attack validation from software-level perturbation?

These questions are important, but the current answer is no unless the required data, metadata, study design, and validation evidence are available.

---

## Dataset Collaboration Requests

Dataset collaboration is one of the highest-value areas.

A useful dataset-related message should include as much of the following as possible:

* dataset name
* sensing task
* link to dataset or paper
* available code, if any
* subject count
* session count
* room or environment count
* whether timestamps are available
* whether event IDs are available
* whether fall start or impact time is available
* whether monitoring duration is available
* annotation protocol
* train/test split information
* license and reuse terms

This information helps determine which safety-aware metrics the dataset can support.

---

## Benchmark and Model Extension Requests

Benchmark and model collaboration can help extend the current workflow.

A useful benchmark request should include:

* dataset name
* model architecture
* sensing task
* expected input format
* label format
* clean baseline status
* whether predictions can be exported
* whether attack evaluation is feasible
* whether defense evaluation is feasible
* expected comparison target

The strongest extensions are those that improve generalization analysis, add richer metadata, or test the workflow on a new sensing task.

---

## Security and Robustness Requests

Security-focused collaboration requests should clearly separate software-level, simulation-level, and physical-layer assumptions.

A useful security request should explain:

* attack type
* attacker capability
* attack target
* input level
* perturbation level
* whether the attack is software-level or physical-layer
* whether SDR, packet-level, preamble-level, or over-the-air validation is involved
* expected evaluation metrics
* expected safety-proxy interpretation

The current flagship demo evaluates software-level perturbations on processed CSI tensors. Physical-layer validation would require a separate experimental design.

---

## Safety-Aware Metric Requests

Safety-aware metric collaboration is welcome, especially when it improves interpretation without overstating claims.

A useful metric request should specify:

* sensing task
* available labels
* available metadata
* target metric
* why the metric matters
* whether the metric is window-level or event-level
* what assumptions are required
* what cannot be claimed from the metric

Examples of useful metric topics include missed-fall rate, false fall alarms, detection latency, false alarms per user-day, long-lie risk proxy, HR/RR abnormal-window errors, and confidence under failure.

---

## Open-Source Contribution Requests

Open-source contributors can help improve the project by working on:

* README clarity
* wiki navigation
* issue templates
* dataset cards
* metric documentation
* script organization
* result indexing
* table and figure descriptions
* naming consistency
* claim-boundary language
* code readability
* experiment configuration

Small documentation improvements are valuable because they make the research easier to inspect and extend.

---

## Translational Research Requests

Translational research requests are welcome when they are framed as research planning rather than deployment claims.

Useful translational requests may focus on:

* aging-in-place research use cases
* privacy-preserving sensing needs
* safety-aware metric selection
* human-factors concerns
* alarm burden and alert trust
* dataset gaps
* future study design
* SBIR/STTR-aligned research milestones
* responsible research-to-prototype planning

The current work is not a clinical product or validated monitoring system. It can support early research planning and help identify what future validation would require.

---

## Information Not to Share Publicly

Do not share private, sensitive, or restricted information in public GitHub issues.

Avoid posting:

* protected health information
* identifiable participant information
* private patient data
* confidential dataset access credentials
* unpublished restricted data
* private institutional documents
* security-sensitive operational details
* proprietary information without permission

For sensitive topics, start with a general public issue or request a private discussion channel where appropriate.

---

## Suggested Issue Format

A strong GitHub issue can use this format:

```text
Title:
Short description of the dataset, method, metric, or collaboration idea.

Collaboration type:
Dataset / benchmark / model / security / metadata / safety metrics / documentation / translational research.

Relevant repository:
Main research repo / fall attack-safety demo / evidence hub.

Summary:
Briefly explain the idea.

Why it matters:
Explain how it improves WiFi CSI sensing evaluation, robustness, metadata quality, or safety-aware interpretation.

Available resources:
Links to dataset, paper, code, documentation, or related issue.

Metadata available:
Subject IDs, session IDs, room IDs, timestamps, event IDs, monitoring duration, annotation protocol, train/test splits, license.

Expected next step:
Review, discussion, dataset card, code extension, metric addition, documentation update, or research planning.