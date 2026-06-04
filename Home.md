# Secure WiFi CSI Sensing Collaboration Wiki

**An open research collaboration hub for WiFi CSI sensing, adversarial robustness, reproducible benchmarking, and safety-aware metric translation for aging-in-place and human-centered sensing.**

---

## Overview

This wiki presents a professional collaboration hub for secure WiFi Channel State Information (CSI) sensing research.

The project focuses on trustworthy WiFi sensing for human-centered and aging-in-place applications. The goal is to evaluate WiFi CSI sensing systems not only by machine-learning accuracy, but also by reproducibility, adversarial robustness, metadata quality, and safety-aware metric translation.

This wiki is designed for research collaboration across EECS, wireless sensing, adversarial machine learning, wireless security, aging technology, clinical safety, human factors, dataset development, open-source benchmarking, and translational research.

It is not a clinical product page, medical-device claim, or single-institution pitch.

---

## Research Focus

WiFi CSI sensing is promising because it may support ambient human sensing without cameras or wearable devices. This makes it relevant to privacy-preserving sensing, smart environments, aging-in-place research, and human-centered wireless intelligence.

However, trustworthy WiFi sensing requires more than clean-model accuracy. A strong research workflow should also examine dataset transparency, reproducible baselines, train/test split documentation, subject and room generalization, adversarial vulnerability, defense behavior, model confidence under failure, and clinically motivated safety-proxy metrics.

This wiki focuses on the bridge between technical WiFi sensing research and safety-aware translational evaluation.

---

## Core Theme

The core theme is:

**Security-first and safety-aware evaluation of WiFi CSI sensing models for human-centered and aging-in-place applications.**

The current work begins with fall-vs-non-fall sensing as a reproducible case study. The broader research direction also includes future heart-rate, respiratory-rate, activity, and human-presence sensing tasks.

The research workflow connects WiFi CSI data, machine-learning prediction, adversarial degradation analysis, defense evaluation, and safety-aware metric translation.

---

## Flagship Case Study

The current flagship case study is the **WiFi CSI Fall Attack-Safety Demo**.

Repository:

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

This standalone repository contains a completed research implementation using SenseFi, UT-HAR, and LeNet. It evaluates fall-vs-non-fall safety-proxy metrics under clean, attacked, and defended conditions.

The case study includes clean baseline evaluation, FGSM and PGD software-level adversarial perturbations, adversarial training defense, defended vs undefended comparison, confidence-safety analysis, paired safety-state transition analysis, thesis-ready tables and figures, and reproducible scripts, notes, results, and figures.

The purpose of the case study is to make WiFi CSI robustness analysis easier to inspect, reproduce, and extend.

---

## Safety-Aware Metric Translation

The flagship demo translates model behavior into fall-vs-non-fall safety-proxy metrics, including fall recall, missed-fall rate, false fall alarms, precision, F1-score, balanced accuracy, confidence patterns for missed falls, clean-to-attacked safety-state transitions, and defended vs undefended safety-proxy comparisons.

This translation is clinically motivated, but it remains a research evaluation. The current dataset supports window-level analysis, not real clinical event validation.

---

## Claim Boundary

The current work is a reproducible research implementation, a window-level safety-proxy evaluation, a software-level processed-tensor adversarial perturbation study, a clean vs attacked vs defended comparison, and an open research workflow for WiFi CSI robustness evaluation.

The current work is not clinical validation, medical-device validation, diagnostic capability, real patient deployment, regulatory approval, FDA readiness, event-level fall validation, long-lie validation, time-to-alarm validation, false alarms per hour or per day from the current dataset, physical-layer attack validation, SDR validation, packet-level attack validation, preamble-level attack validation, or over-the-air validation.

These boundaries are important because the current SenseFi / UT-HAR workflow supports window-level research analysis, not real-home clinical monitoring claims.

---

## Why Metadata Matters

The current workflow enables useful window-level evaluation. Stronger safety-aware evaluation requires richer dataset metadata.

Important future metadata includes subject ID, session ID, room or environment ID, timestamp per window, event ID, fall start time, fall impact time, recovery or help time if available, activity start and end time, monitoring duration, sensor placement, annotation protocol, train/test split documentation, and data license or reuse terms.

With stronger metadata, future work could evaluate event-level fall recall, event-level missed-fall rate, detection latency, delayed detection rate, false alarms per day, false alarms per user-day, long-lie risk proxy, subject generalization, room generalization, and session generalization.

This creates a clear collaboration opportunity for dataset owners, sensing researchers, aging-technology groups, and human-factors collaborators.

---

## Repository Ecosystem

### Main Research Repository

https://github.com/shahram-h-hesari/secure-wifi-csi-healthcare-sensing

This repository represents the broader research direction: secure WiFi CSI sensing, aging-in-place research, adversarial robustness, reproducibility, and safety-aware metric translation.

### Standalone Flagship Demo Repository

https://github.com/shahram-h-hesari/wifi-csi-fall-attack-safety-demo

This repository contains the completed WiFi CSI Fall Attack-Safety Demo, including scripts, notes, results, figures, thesis-ready tables, adversarial attack evaluation, defense comparison, and safety-proxy analysis.

### AI/ML WiFi Sensing Evidence Hub

https://github.com/shahram-h-hesari/ai-ml-wifi-sensing-hub

This repository organizes the broader evidence base for AI/ML WiFi sensing, datasets, code releases, reproducibility resources, adversarial impact papers, clinical-safety translation references, and research gaps.

---

## Collaboration Directions

This wiki supports collaboration in reproducible WiFi CSI benchmarking, dataset and metadata review, adversarial robustness evaluation, wireless security threat modeling, safety-aware metric translation, aging-in-place sensing research, human-centered ambient sensing, clinical-safety and human-factors input, open-source workflow improvement, and translational research planning.

Near-term collaboration opportunities include identifying datasets with event-level fall metadata, adding subject/room/session generalization analysis, extending the workflow to HR and RR sensing, comparing additional models and datasets, evaluating stronger defenses, and developing benchmark checklists for trustworthy WiFi sensing.

---

## How to Use This Wiki

Recommended starting points:

1. **Research Vision** — high-level motivation and research direction.
2. **Flagship Case Study** — completed fall attack-safety workflow.
3. **Technical Framework** — clean, attacked, defended, and safety-aware evaluation pipeline.
4. **Data and Metadata Needs** — dataset requirements and collaboration opportunities.
5. **Safety and Claim Boundaries** — interpretation limits and responsible language.
6. **Contact and Collaboration Requests** — ways to engage.

---

## Current Status

The first flagship workflow is complete as a window-level research implementation.

The next phase is to expand from one fall-focused reproducible workflow toward stronger metadata, additional datasets, HR/RR sensing tasks, event-level research protocols, and broader trustworthy WiFi sensing evaluation.

This wiki will evolve as the collaboration layer above the research repositories, evidence hub, and reproducible experimental artifacts.