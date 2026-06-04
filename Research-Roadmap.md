# Research Roadmap

**A staged roadmap for advancing WiFi CSI sensing from benchmark-style model evaluation toward stronger robustness, metadata quality, safety-aware metrics, and translational research readiness.**

---

## Overview

This roadmap outlines the next research steps for secure WiFi CSI sensing, adversarial robustness, and safety-aware metric translation.

The roadmap is intentionally staged. The goal is not to jump from a public benchmark case study to clinical or deployment claims. The goal is to build a stronger research foundation step by step: first through inspectable experiments, then through richer metadata, broader datasets, stronger evaluation protocols, and clearer collaboration pathways.

The roadmap supports WiFi sensing researchers, wireless security researchers, adversarial machine-learning researchers, dataset owners, aging-technology collaborators, human-factors researchers, open-source contributors, and translational research partners.

---

## Roadmap Philosophy

The roadmap follows four principles:

1. **Start with public research workflows.** Use accessible datasets, documented baselines, and inspectable outputs.
2. **Evaluate robustness, not only accuracy.** Compare clean, attacked, and defended model behavior.
3. **Translate errors carefully.** Convert model degradation into safety-proxy metrics only when the data supports that interpretation.
4. **Respect claim boundaries.** Avoid clinical, medical-device, regulatory, or deployment claims until the required study design and metadata exist.

This staged approach helps keep the research useful, credible, and collaboration-ready.

---

## Current Foundation

The current foundation includes three connected repositories.

### Main Research Repository

https://github.com/shahram-h-hesari/secure-wifi-csi-healthcare-sensing

This repository represents the broader research direction for secure WiFi CSI sensing, aging-in-place applications, adversarial robustness, and safety-aware metric translation.

### Flagship Fall Attack-Safety Demo

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

This repository contains the completed fall-vs-non-fall case study using SenseFi, UT-HAR, and LeNet. It evaluates clean, attacked, and defended behavior under software-level processed-tensor perturbation and translates results into window-level safety-proxy metrics.

### AI/ML WiFi Sensing Evidence Hub

https://github.com/shahram-h-hesari/ai-ml-wifi-sensing-hub

This repository organizes research evidence, datasets, code releases, adversarial impact papers, clinical-safety translation references, and reproducibility resources.

---

## Phase 1: Stabilize the Collaboration Wiki

The first roadmap phase is to make the wiki a professional collaboration layer above the code repositories.

Key tasks:

* complete all core wiki pages
* keep language research-oriented and claim-safe
* link the three repositories clearly
* avoid personal, student-facing, or thesis-only language
* remove placeholder figure text until selected visuals are ready
* keep page structure readable and not overly fragmented
* make collaboration pathways easy to understand
* maintain clear safety and claim boundaries

Expected outcome:

A professional wiki that can be shared with EECS faculty, WiFi sensing groups, security researchers, dataset owners, aging-technology collaborators, open-source contributors, and translational partners.

---

## Phase 2: Strengthen the Flagship Fall Case Study

The second phase is to polish the completed fall attack-safety case study and make it easier for others to inspect.

Key tasks:

* review README structure in the standalone demo repository
* verify that scripts, notes, results, and figures are clearly indexed
* ensure all tables and figures have clear names and descriptions
* reduce any personal or thesis-only wording in public-facing documentation
* clarify the difference between window-level metrics and event-level metrics
* document the SenseFi / UT-HAR / LeNet workflow clearly
* explain the clean, attacked, and defended conditions
* identify which outputs are most useful for external review

Expected outcome:

A clean public research case study that shows the full evaluation workflow without overstating what the dataset supports.

---

## Phase 3: Improve Metadata Review

The third phase is to strengthen dataset and metadata analysis.

Key tasks:

* create a metadata checklist for WiFi CSI sensing datasets
* review available fall, HR, RR, and activity-recognition datasets
* identify whether datasets include subject ID, session ID, room ID, timestamps, event IDs, and monitoring duration
* document train/test split quality
* document license and reuse terms
* identify which datasets can support only window-level evaluation
* identify which datasets may support event-level evaluation
* prioritize datasets that enable stronger safety-aware metrics

Expected outcome:

A clearer dataset selection process that separates what can be evaluated now from what requires future data or collaboration.

---

## Phase 4: Add Subject, Room, and Session Generalization

The fourth phase is to move beyond simple random-split evaluation when metadata allows.

Key tasks:

* evaluate subject-level generalization
* evaluate room-level generalization
* evaluate session-level generalization
* compare random splits against more realistic split strategies
* identify whether attack and defense behavior changes across split types
* document performance gaps between easier and harder evaluation settings

Expected outcome:

A stronger understanding of whether WiFi CSI models are learning general sensing patterns or relying on subject, room, or session-specific artifacts.

---

## Phase 5: Extend Attack and Defense Evaluation

The fifth phase is to expand adversarial robustness analysis.

Key tasks:

* evaluate additional attack strengths
* compare additional attack methods where appropriate
* evaluate additional defense strategies
* compare clean accuracy trade-offs against attacked-condition behavior
* analyze confidence patterns under attack
* analyze persistent unsafe errors after defense
* separate software-level model-input robustness from physical-layer validation

Expected outcome:

A stronger robustness evaluation workflow that explains not only whether performance drops, but how safety-proxy behavior changes under attack and defense.

---

## Phase 6: Expand Beyond Fall Sensing

The sixth phase is to extend the framework to additional WiFi CSI sensing tasks.

Priority sensing tasks:

* respiratory-rate sensing
* heart-rate sensing
* activity recognition
* human presence sensing
* posture or motion-state sensing

For HR and RR sensing, future evaluation may include:

* MAE
* RMSE
* bias
* error distribution
* abnormal-window detection
* missed abnormal-window rate
* false abnormal-window alert rate
* attack-driven estimation error
* defended vs undefended error behavior

Expected outcome:

A broader WiFi CSI evaluation framework that can support multiple human-centered sensing tasks while maintaining task-specific claim boundaries.

---

## Phase 7: Move Toward Event-Level Evaluation

The seventh phase requires datasets with richer metadata.

Key tasks:

* identify datasets with event IDs and timestamps
* map windows to events
* distinguish missed windows from missed events
* evaluate event-level fall recall
* evaluate event-level missed-fall rate
* evaluate detection latency
* evaluate delayed detection rate
* estimate false alarms per day or per user-day when monitoring duration is available
* define how long-lie risk proxy could be evaluated

Expected outcome:

A transition from window-level safety-proxy analysis toward stronger event-level research protocols.

This phase cannot be completed responsibly without event-level metadata, timestamps, monitoring duration, and clear annotation protocols.

---

## Phase 8: Develop Benchmark Checklists

The eighth phase is to turn lessons from the case study into reusable benchmark checklists.

Potential checklists include:

* WiFi CSI dataset metadata checklist
* train/test split documentation checklist
* clean evaluation checklist
* attack evaluation checklist
* defense evaluation checklist
* safety-proxy metric checklist
* claim-boundary checklist
* artifact review checklist

Expected outcome:

A practical review framework that helps collaborators evaluate whether a WiFi CSI study is transparent, reviewable, and appropriately interpreted.

---

## Phase 9: Explore Physical-Layer Research Pathways

The current flagship case study uses software-level processed-tensor perturbation. It does not validate physical-layer attacks.

A future physical-layer pathway may include:

* wireless threat-model review
* packet-level assumptions
* preamble-level assumptions
* SDR feasibility analysis
* over-the-air experiment design
* channel and hardware constraints
* attacker capability definition
* separation of simulation, software attack, and physical attack evidence

Expected outcome:

A clearer research plan for what would be required to move from software-level adversarial robustness toward physical-layer validation.

This phase should be handled carefully and should not be implied by the current workflow.

---

## Phase 10: Translational Research Preparation

The final roadmap phase is early translational preparation, not product validation.

Key tasks:

* define use-case-specific research questions
* identify data and metadata gaps
* define future study design requirements
* identify safety-aware metrics that matter to stakeholders
* review privacy and human-centered design considerations
* prepare SBIR/STTR-aligned research milestones where appropriate
* separate technical feasibility from clinical validation
* identify what future validation would require

Expected outcome:

A responsible translational research pathway that can support future collaboration without overstating current readiness.

---

## Near-Term Priorities

The strongest near-term priorities are:

1. Complete and polish the collaboration wiki.
2. Review the standalone fall case study for public-facing clarity.
3. Improve dataset and metadata documentation.
4. Identify additional datasets for fall, HR, and RR sensing.
5. Add subject, room, and session generalization where possible.
6. Extend safety-aware metric translation beyond the first dataset.
7. Maintain clear claim boundaries across all public documentation.

These priorities strengthen the research foundation before broader application claims are considered.

---

## What Is Intentionally Not Claimed

This roadmap does not claim that the current work is:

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

These items are future research directions only if the required data, metadata, protocols, and study designs become available.

---

## Collaboration Opportunities by Phase

Different collaborators can contribute at different roadmap phases.

Dataset owners can help with metadata documentation, event IDs, timestamps, and split definitions.

WiFi sensing researchers can help extend the workflow to additional datasets, models, tasks, and environments.

Adversarial ML researchers can help evaluate stronger attacks, defenses, and robustness metrics.

Wireless security researchers can help refine threat models and define physical-layer research requirements.

Aging-technology and human-factors researchers can help identify meaningful safety-proxy metrics and responsible interpretation boundaries.

Open-source contributors can help improve workflow clarity, documentation, scripts, issue templates, and artifact organization.

Translational research partners can help define future milestones while maintaining careful separation between research evidence and clinical claims.

---

## Roadmap Summary

The roadmap begins with a completed fall-focused public research case study and expands toward broader WiFi CSI sensing evaluation.

The central direction is to move from isolated benchmark performance toward a more complete framework that considers robustness, metadata, safety-aware interpretation, and collaboration readiness.

The long-term goal is not simply to add more models or more figures. The long-term goal is to improve how WiFi CSI sensing research is evaluated, documented, challenged, and responsibly translated.