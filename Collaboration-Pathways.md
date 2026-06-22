**Collaboration opportunities for WiFi CSI sensing researchers, wireless security researchers, dataset owners, aging-technology groups, human-factors researchers, open-source contributors, and translational partners.**

---

## Overview

This wiki is designed as a collaboration hub for trustworthy WiFi CSI sensing research.

The project connects secure WiFi CSI sensing, adversarial robustness, structured benchmark evaluation, metadata quality, and safety-aware metric translation for human-centered and aging-in-place applications.

The goal is to make it easier for different research and technical communities to contribute to a shared evaluation framework without overstating current readiness or making unsupported clinical claims.

---

## Collaboration Philosophy

The project is built around three principles:

1. **Technical rigor:** WiFi CSI sensing should be evaluated under clean, attacked, and defended conditions, not only under clean benchmark performance.
2. **Safety-aware interpretation:** Model errors should be translated into task-relevant safety-proxy metrics when the dataset supports that analysis.
3. **Responsible boundaries:** Claims should match the available data, metadata, evaluation level, and study design.

This collaboration model is intended for research development, not product validation or clinical deployment claims.

---

## Who This Wiki Is For

This collaboration hub is intended for:

* EECS faculty and research groups
* WiFi CSI sensing researchers
* RF and wireless sensing researchers
* adversarial machine-learning researchers
* wireless security researchers
* dataset and benchmark owners
* aging-technology researchers
* human-factors researchers
* clinical-safety collaborators
* open-source contributors
* aging-in-place, longitudinal sensing, and clinical-safety research collaborators
* SBIR/STTR and translational research partners
* early-stage partners interested in privacy-preserving ambient sensing

The strongest collaborations are those that improve the quality, interpretability, and extensibility of WiFi CSI sensing evaluation.

---

## Pathway 1: Dataset and Metadata Collaboration

Dataset and metadata collaboration is one of the most important next steps.

Potential collaborators can help by identifying, sharing, reviewing, or documenting datasets with stronger metadata, especially for fall, respiratory-rate, heart-rate, activity, or human-presence sensing.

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

This pathway is especially valuable for dataset owners, WiFi sensing groups, aging-technology groups, and research labs with real-world sensing experience.

---

## Pathway 2: Benchmark and Model Collaboration

Benchmark and model collaborators can help extend the current workflow to additional datasets, architectures, and evaluation settings.

Potential contributions include:

* testing additional WiFi CSI datasets
* comparing CNN, LSTM, BiLSTM, attention, transformer, or hybrid models
* improving baseline documentation
* adding subject-independent evaluation
* adding room-independent evaluation
* adding session-independent evaluation
* reviewing train/test split quality
* improving metric export and experiment tracking
* making results easier to inspect and compare

This pathway is useful for machine-learning researchers, WiFi sensing researchers, and open-source contributors.

---

## Pathway 3: Adversarial Robustness and Wireless Security

Security-focused collaborators can help strengthen the adversarial robustness and threat-modeling layer of the project.

Potential contributions include:

* reviewing the current software-level adversarial perturbation setup
* extending attack evaluation beyond FGSM and PGD
* testing additional defense strategies
* comparing defended and undefended safety-proxy behavior
* analyzing confidence under attack
* identifying realistic wireless threat assumptions
* separating software-level robustness from physical-layer validation
* defining future pathways toward SDR, packet-level, preamble-level, or over-the-air studies

The current flagship workflow is not a physical-layer attack validation. It is a software-level processed-tensor robustness study. Security collaborators can help define what would be required to move toward stronger physical-layer evaluation.

---

## Pathway 4: Safety-Aware Metric Translation

Safety-aware metric translation connects model outputs to more meaningful research metrics.

For fall-vs-non-fall sensing, the current workflow evaluates window-level safety-proxy metrics such as fall recall, missed-fall rate, false fall alarms, precision, F1-score, balanced accuracy, confidence behavior, and safety-state transitions.

Future collaboration can help extend this approach to:

* event-level fall recall
* detection latency
* delayed detection rate
* false alarms per day
* false alarms per user-day
* long-lie risk proxy
* respiratory-rate error windows
* heart-rate error windows
* missed abnormal-window detection
* false abnormal-window alerts

This pathway is especially relevant for clinical-safety researchers, human-factors researchers, aging-technology groups, and dataset owners.

---

## Pathway 5: Aging-in-Place and Human-Centered Sensing

Aging-in-place research requires careful alignment between technical sensing outputs and meaningful human-centered outcomes.

Potential collaboration topics include:

* defining realistic home-sensing scenarios
* identifying high-value sensing tasks
* reviewing safety-proxy metric relevance
* separating research metrics from clinical claims
* understanding alarm burden and alert trust
* identifying metadata required for real-world interpretation
* connecting sensing research to human-centered design constraints

This pathway is suitable for aging-technology groups, human-factors researchers, smart-home researchers, and organizations working on privacy-preserving ambient sensing.

---

## Pathway 6: HR and RR Sensing Extension

The current flagship case study focuses on fall-vs-non-fall sensing. A future extension is to apply the same security-first and safety-aware evaluation approach to heart-rate and respiratory-rate sensing.

Potential collaboration topics include:

* identifying public WiFi CSI HR/RR datasets
* reviewing available ground-truth signals
* evaluating MAE, RMSE, bias, and error distribution
* translating errors into abnormal-window safety-proxy metrics
* evaluating attack-driven HR/RR degradation
* testing defense behavior
* documenting metadata requirements
* defining responsible interpretation boundaries

This pathway can connect WiFi sensing researchers, biomedical signal processing researchers, and aging-technology collaborators.

---

## Pathway 7: Open-Source Documentation and Workflow Improvement

Open-source contributors can help improve the quality and usability of the research workflow.

Useful contributions include:

* improving README structure
* reviewing scripts for clarity
* improving experiment organization
* adding configuration files
* improving result indexing
* adding dataset cards
* improving table and figure naming
* adding issue templates
* improving wiki navigation
* reviewing claim-boundary language
* making outputs easier for collaborators to inspect

This pathway is valuable because strong documentation makes research easier to review, critique, and extend.

---

## Pathway 8: Translational Research Planning

The project is not presented as a clinical product or medical device. However, it can support early translational research planning when claims are handled carefully.

Potential translational collaboration topics include:

* defining research milestones
* identifying dataset gaps
* designing metadata collection plans
* preparing benchmark-style evaluation protocols
* exploring SBIR/STTR-aligned research directions
* identifying aging-in-place use cases
* reviewing privacy-preserving sensing opportunities
* separating technical feasibility from clinical validation
* defining what future validation would require

This pathway is relevant for translational research partners, early-stage research organizations, and collaborators interested in responsible ambient sensing technology.

---

## What Collaborators Can Contribute

Collaborators may contribute:

* datasets
* metadata documentation
* model baselines
* attack and defense methods
* evaluation protocols
* human-factors insight
* safety-proxy metric feedback
* code review
* documentation review
* benchmark design feedback
* research references
* issue discussions
* roadmap suggestions

Small contributions are valuable when they improve clarity, reduce ambiguity, or make the workflow easier to review.

---

## What This Project Offers Collaborators

This project offers:

* a structured public research workflow
* a completed fall attack-safety case study
* clean, attacked, and defended comparison logic
* safety-proxy metric translation
* documented claim boundaries
* a growing evidence hub
* a wiki-based collaboration roadmap
* a practical starting point for additional datasets and sensing tasks

The project is intended to provide a common technical language for collaboration across WiFi sensing, security, aging technology, and safety-aware evaluation.

---

## Preferred Collaboration Style

The preferred collaboration style is:

* specific
* evidence-based
* respectful of claim boundaries
* clear about dataset limitations
* focused on reviewable improvements
* open to critique
* careful with clinical language
* aligned with public research integrity

Examples of strong collaboration questions include:

* Does this dataset contain event IDs or timestamps?
* Can this workflow be tested on another WiFi CSI dataset?
* Are the train/test splits subject-independent?
* Does the defense reduce unsafe error patterns?
* Which safety-proxy metrics are supported by the available metadata?
* What would be required to evaluate detection latency?
* What would be required to evaluate false alarms per user-day?
* How should physical-layer threat assumptions be documented?

---

## Current Priority Areas

Current high-priority collaboration areas include:

1. Identifying WiFi CSI datasets with stronger event-level metadata.
2. Extending the workflow beyond one fall-focused dataset.
3. Adding subject, room, and session generalization analysis.
4. Extending safety-aware evaluation to HR and RR sensing.
5. Reviewing adversarial robustness assumptions.
6. Improving documentation and benchmark checklists.
7. Connecting window-level results to future event-level research protocols.
8. Defining responsible translational research milestones.

These priorities are intended to strengthen the research foundation before making broader application claims.

---

## Claim Boundary for Collaboration

This project welcomes collaboration, but the current work should not be described as:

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

The current work should be described as a public research implementation, window-level safety-proxy evaluation, software-level processed-tensor adversarial perturbation study, and clean vs attacked vs defended comparison workflow.

---

## Suggested Next Step

The most useful first step for a potential collaborator is to identify which pathway matches their expertise:

* dataset or metadata review
* benchmark and model extension
* adversarial robustness
* wireless security
* safety-aware metrics
* aging-in-place research
* HR/RR sensing
* open-source workflow improvement
* translational research planning

From there, the collaboration can begin with a focused issue, dataset suggestion, code review, metric review, or research discussion.