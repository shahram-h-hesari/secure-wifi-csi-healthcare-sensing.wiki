# # \# Secure WiFi CSI Sensing Collaboration Wiki

# # 

# # \*\*An open research collaboration hub for WiFi CSI sensing, adversarial robustness, reproducible benchmarking, and safety-aware metric translation for aging-in-place and human-centered sensing.\*\*

# # 

# # \---

# # 

# # \## Purpose of This Wiki

# # 

# # This wiki introduces a collaboration-ready research direction centered on \*\*secure WiFi Channel State Information (CSI) sensing\*\* for human-centered and aging-in-place applications.

# # 

# # The goal is to connect researchers, technical contributors, dataset owners, security experts, clinical-safety collaborators, aging-technology groups, and translational partners around a shared question:

# # 

# # > How can WiFi CSI sensing systems be evaluated not only by machine-learning accuracy, but also by security robustness, reproducibility, metadata quality, and safety-aware metric translation?

# # 

# # This wiki is designed as a broad collaboration hub. It is not limited to one institution, one dataset, one demo, one clinical partner, or one investment audience. It is intended to support serious research conversations with EECS faculty, WiFi sensing researchers, RF and wireless sensing researchers, adversarial ML researchers, wireless security researchers, aging-technology groups, clinical-safety and human-factors researchers, dataset owners, open-source contributors, OHSU / ORCATECH / CART-style collaborators, SBIR/STTR translational partners, and early-stage partners interested in privacy-preserving aging technology.

# # 

# # \---

# # 

# # \## Research Positioning

# # 

# # WiFi CSI sensing has attracted growing interest because existing wireless signals can potentially support \*\*privacy-preserving ambient sensing\*\* without requiring cameras or wearable devices.

# # 

# # However, moving from promising WiFi sensing demonstrations toward trustworthy real-world research requires more than clean-model accuracy. It requires attention to reproducible benchmark workflows, dataset and metadata quality, adversarial robustness, wireless security assumptions, cross-subject and cross-room generalization, safety-aware evaluation metrics, clinically motivated interpretation of model errors, and careful claim boundaries.

# # 

# # This project focuses on the research layer between technical WiFi sensing and safety-aware translational evaluation.

# # 

# # \---

# # 

# # \## Core Research Theme

# # 

# # The central research theme is:

# # 

# # > \*\*Security-first and safety-aware evaluation of WiFi CSI sensing models for human-centered and aging-in-place applications.\*\*

# # 

# # Current work emphasizes fall-vs-non-fall sensing as the first reproducible case study, while the broader research direction also includes future heart-rate, respiratory-rate, activity, and human-presence sensing tasks.

# # 

# # The technical workflow connects:

# # 

# # ```text

# # WiFi CSI sensing data

# # → machine-learning prediction

# # → clean baseline evaluation

# # → adversarial degradation analysis

# # → defense evaluation

# # → safety-aware metric translation

# # → metadata-driven research roadmap

# # ```

# # 

# # > \*\*Planned figure:\*\* System-level research workflow diagram showing WiFi CSI sensing → ML prediction → adversarial degradation → defense evaluation → safety-aware metric translation.

# # 

# # \---

# # 

# # \## Flagship Reproducible Case Study

# # 

# # The current flagship reproducible case study is the:

# # 

# # \*\*WiFi CSI Fall Attack-Safety Demo\*\*

# # 

# # Repository:

# # 

# # https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

# # 

# # This standalone demo uses \*\*SenseFi / UT-HAR / LeNet\*\* to evaluate fall-vs-non-fall safety-proxy metrics under clean baseline evaluation, FGSM software-level adversarial perturbation, PGD software-level adversarial perturbation, adversarial training defense, defended vs undefended comparison, confidence-safety analysis, paired safety-state transition analysis, and thesis-ready tables and figures.

# # 

# # The demo is a research implementation designed to make WiFi CSI robustness analysis more reproducible and easier to inspect.

# # 

# # It translates model degradation into clinically motivated safety-proxy metrics such as fall recall, missed-fall rate, false fall alarms, precision, F1-score, balanced accuracy, confidence patterns for missed falls, and clean-to-attacked safety-state transitions.

# # 

# # > \*\*Planned figure:\*\* Selected summary visual from the standalone demo, such as the safety translation pipeline, matched attack-defense comparison, confidence-safety map, or paired safety-state transition heatmap.

# # 

# # \---

# # 

# # \## Current Claim Boundary

# # 

# # The current work is:

# # 

# # \* a reproducible research implementation

# # \* a window-level safety-proxy evaluation

# # \* a software-level processed-tensor adversarial perturbation study

# # \* a clean vs attacked vs defended comparison

# # \* a clinically motivated metric translation workflow

# # \* an open research workflow for WiFi CSI robustness and safety-aware evaluation

# # 

# # The current work is not:

# # 

# # \* clinical validation

# # \* medical-device validation

# # \* diagnostic capability

# # \* real patient deployment

# # \* regulatory approval

# # \* FDA readiness

# # \* event-level fall validation

# # \* long-lie validation

# # \* time-to-alarm validation

# # \* false alarms per hour/day from the current dataset

# # \* physical-layer attack validation

# # \* SDR validation

# # \* packet-level attack validation

# # \* preamble-level attack validation

# # \* over-the-air validation

# # 

# # These boundaries are important because the current dataset and workflow support \*\*window-level research analysis\*\*, not real-home clinical event evaluation.

# # 

# # \---

# # 

# # \## Why Metadata Matters

# # 

# # The current SenseFi / UT-HAR workflow enables useful window-level evaluation. However, stronger safety-aware evaluation requires richer dataset metadata.

# # 

# # Important future metadata needs include subject ID, session ID, room or environment ID, timestamp per window, event ID, fall start time, fall impact time, recovery or help time if available, activity start and end time, monitoring duration, sensor placement, annotation protocol, train/test split documentation, and data license and reuse terms.

# # 

# # With stronger metadata, future work could evaluate event-level fall recall, event-level missed-fall rate, detection latency, delayed detection rate, false alarms per day, false alarms per user-day, long-lie risk proxy, subject generalization, room generalization, and session generalization.

# # 

# # > \*\*Planned figure:\*\* Metadata-to-metrics diagram showing how timestamps, event IDs, subject IDs, room IDs, and monitoring duration enable stronger safety-aware evaluation.

# # 

# # \---

# # 

# # \## Repository Ecosystem

# # 

# # This collaboration wiki connects three related repositories.

# # 

# # \### Main Research Repository

# # 

# # https://github.com/shahram-h-hesari/secure-wifi-csi-healthcare-sensing

# # 

# # This is the main research and thesis-oriented repository. It represents the broader vision for secure WiFi CSI sensing, aging-in-place research, adversarial robustness, reproducibility, and safety-aware metric translation.

# # 

# # \### Standalone Flagship Demo Repository

# # 

# # https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

# # 

# # This repository contains the completed reproducible WiFi CSI Fall Attack-Safety Demo, including scripts, notes, results, figures, thesis-ready tables, adversarial attack evaluation, defense comparison, and safety-proxy analysis.

# # 

# # \### AI/ML WiFi Sensing Evidence Hub

# # 

# # https://github.com/shahram-h-hesari/ai-ml-wifi-sensing-hub

# # 

# # This repository organizes the broader evidence base for AI/ML WiFi sensing, reproducibility resources, adversarial impact papers, clinical-safety translation references, datasets, code releases, and research gaps.

# # 

# # \---

# # 

# # \## Collaboration Direction

# # 

# # This wiki is intended to support collaboration in reproducible WiFi CSI benchmarking, dataset and metadata review, adversarial robustness evaluation, wireless security threat modeling, safety-aware metric translation, aging-in-place sensing research, human-centered ambient sensing, clinical-safety and human-factors input, open-source workflow improvement, and translational research planning.

# # 

# # The strongest near-term collaboration opportunities are around improving the bridge between technical WiFi sensing outputs and safety-aware evaluation metrics.

# # 

# # Examples include identifying datasets with event-level fall metadata, adding subject/room/session generalization analysis, extending the workflow to HR and RR sensing, comparing additional models and datasets, evaluating stronger defenses, connecting window-level results to event-level research protocols, and developing benchmark checklists for trustworthy WiFi sensing.

# # 

# # \---

# # 

# # \## How to Use This Wiki

# # 

# # Start with:

# # 

# # 1\. \*\*Research Vision\*\* — for the high-level research motivation.

# # 2\. \*\*Flagship Case Study\*\* — for the completed fall attack-safety workflow.

# # 3\. \*\*Technical Framework\*\* — for the clean/attack/defense/safety-metric pipeline.

# # 4\. \*\*Data and Metadata Needs\*\* — for dataset collaboration opportunities.

# # 5\. \*\*Safety and Claim Boundaries\*\* — for careful interpretation of the work.

# # 6\. \*\*Contact and Collaboration Requests\*\* — for suggested ways to engage.

# # 

# # \---

# # 

# # \## Current Status

# # 

# # The first reproducible flagship workflow is complete as a window-level research implementation.

# # 

# # The next collaboration phase is to expand from a single reproducible fall-focused workflow toward stronger metadata, additional datasets, HR/RR sensing tasks, event-level research protocols, and broader trustworthy WiFi sensing evaluation.

# # 

# # This wiki will evolve as a collaboration layer above the code repositories, evidence hub, and thesis-ready experimental artifacts.

