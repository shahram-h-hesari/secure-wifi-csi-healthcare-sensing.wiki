**A practical guide to the dataset information needed for stronger WiFi CSI sensing evaluation, safety-aware metrics, and future collaboration.**

---

## Overview

Data quality and metadata quality determine what a WiFi CSI sensing study can responsibly claim.

A dataset may be useful for window-level machine-learning evaluation, but still be insufficient for event-level safety analysis, time-to-alert evaluation, long-lie analysis, or real-home monitoring claims.

This page explains the metadata needed to move from basic model evaluation toward stronger safety-aware research.

---

## Why Metadata Matters

WiFi CSI sensing models are often evaluated using labels attached to windows, samples, or activity segments. This is useful for training and testing machine-learning models, but it does not always provide enough information to evaluate safety-relevant outcomes.

For example, a fall-related dataset may allow a model to classify a window as fall or non-fall. However, without timestamps, event IDs, fall start time, fall impact time, recovery time, or monitoring duration, the dataset cannot support stronger event-level metrics such as detection latency, long-lie risk proxy, or false alarms per day.

Metadata defines the boundary between what can be evaluated and what should remain a future collaboration goal.

---

## Current Evaluation Level

The current flagship case study uses SenseFi, UT-HAR, and LeNet for fall-vs-non-fall safety-proxy evaluation.

The current evaluation level is:

* window-level
* benchmark-style
* fall-vs-non-fall label translation
* clean vs attacked vs defended comparison
* software-level processed-tensor adversarial perturbation
* model-reported confidence analysis
* safety-proxy metric interpretation

This supports useful research analysis, but it does not support clinical event validation or real-home monitoring claims.

---

## Metadata Needed for Stronger Evaluation

Future datasets and collaborations should prioritize richer metadata.

Important metadata fields include:

* subject ID
* session ID
* room or environment ID
* timestamp per window
* event ID
* fall start time
* fall impact time
* recovery or help time, if available
* activity start time
* activity end time
* monitoring duration
* sensor placement
* transmitter and receiver placement
* device type
* sampling configuration
* preprocessing steps
* annotation protocol
* train/test split documentation
* data license and reuse terms

These fields make it possible to evaluate whether model errors are isolated window-level mistakes or part of larger event-level safety failures.

---

## Subject Metadata

Subject metadata is important for evaluating whether a model generalizes across people.

Useful subject-level information includes:

* subject ID
* age range, when appropriate and ethically documented
* mobility status, when appropriate and ethically documented
* session participation
* activity participation
* train/test split assignment

Subject metadata enables analysis such as:

* subject-independent evaluation
* leave-one-subject-out testing
* subject generalization
* repeated-session consistency
* performance variation across participants

Without subject identifiers, a model may appear strong while partially relying on subject-specific patterns.

---

## Session Metadata

Session metadata is important because WiFi CSI measurements can change across recording days, device placement, room conditions, and environmental factors.

Useful session-level information includes:

* session ID
* recording date or sequence number
* recording duration
* activity order
* room condition
* sensor configuration
* device placement
* train/test split assignment

Session metadata enables analysis such as:

* session generalization
* same-subject different-session testing
* robustness to environmental change
* stability of model behavior over time

Without session metadata, it is difficult to know whether the model is learning general sensing patterns or session-specific artifacts.

---

## Room and Environment Metadata

Room metadata is essential for WiFi CSI sensing because wireless channel behavior is strongly shaped by the physical environment.

Useful room-level information includes:

* room or environment ID
* room layout description
* transmitter placement
* receiver placement
* distance between devices
* line-of-sight or non-line-of-sight condition
* furniture or obstacle information
* environment change notes
* train/test split assignment

Room metadata enables analysis such as:

* room generalization
* cross-environment evaluation
* deployment-scenario comparison
* sensitivity to sensor placement
* robustness to room layout changes

Without room metadata, it is difficult to evaluate whether a model can transfer beyond the original recording setup.

---

## Timing Metadata

Timing metadata is one of the most important requirements for safety-aware evaluation.

Useful timing fields include:

* timestamp per CSI window
* activity start time
* activity end time
* fall start time
* fall impact time
* recovery time
* help arrival time, if applicable
* monitoring start time
* monitoring end time
* total monitoring duration

Timing metadata enables metrics such as:

* detection latency
* delayed detection rate
* time-to-alert analysis
* false alarms per day
* false alarms per user-day
* long-lie risk proxy
* event duration analysis

Without timing metadata, the current workflow cannot responsibly report time-to-alert, long-lie, or false alarm rate per monitoring duration.

---

## Event Metadata

Event metadata is needed to move from window-level classification to event-level safety analysis.

Useful event-level information includes:

* event ID
* event type
* event start time
* event end time
* fall impact time, when applicable
* number of windows in the event
* event severity label, if available
* recovery or assistance label, if available
* annotation confidence or reviewer agreement, if available

Event metadata enables analysis such as:

* event-level fall recall
* event-level missed-fall rate
* partial detection vs full missed event
* number of detected windows per event
* detection consistency across an event
* delayed detection rate
* event-level false alarm review

Without event IDs, multiple missed windows may belong to one fall event, or one missed event may be counted incorrectly as many separate errors.

---

## Annotation Metadata

Annotation quality strongly affects the reliability of sensing evaluation.

Useful annotation documentation includes:

* who annotated the data
* annotation protocol
* label definitions
* activity boundaries
* fall definition
* non-fall activity definitions
* handling of ambiguous windows
* handling of transition windows
* inter-rater agreement, if available
* label quality notes

Annotation metadata helps collaborators understand what each label means and how reliable it is.

For fall-related sensing, it is especially important to know whether labels refer to fall initiation, fall impact, post-fall posture, recovery, or a broader fall activity segment.

---

## Train/Test Split Documentation

Train/test split documentation is essential for interpreting model performance.

Useful split information includes:

* subject-dependent or subject-independent split
* room-dependent or room-independent split
* session-dependent or session-independent split
* random seed
* training subjects
* validation subjects
* test subjects
* training sessions
* validation sessions
* test sessions
* data leakage prevention steps

Without split documentation, performance metrics can be misleading. A model may appear strong if similar windows, subjects, sessions, or rooms appear in both training and testing.

---

## License and Reuse Terms

Dataset license and reuse terms are essential for open research collaboration.

Useful documentation includes:

* dataset license
* code license
* citation requirements
* redistribution permissions
* commercial-use restrictions
* derivative-work permissions
* privacy restrictions
* data access process
* contact person or group
* required acknowledgments

This information helps determine whether a dataset can be used for public benchmarking, collaborative research, publication, or translational exploration.

---

## Metrics Enabled by Better Metadata

With richer metadata, future work can evaluate stronger safety-aware metrics.

Examples include:

* event-level fall recall
* event-level missed-fall rate
* detection latency
* delayed detection rate
* false alarms per day
* false alarms per user-day
* long-lie risk proxy
* subject generalization
* room generalization
* session generalization
* cross-environment robustness
* repeated-session reliability
* event-level confidence behavior

These metrics are not currently available from the flagship workflow because the required metadata is not available in the current processed evaluation setup.

---

## Current Metrics Supported

The current flagship workflow supports window-level safety-proxy metrics, including:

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

These are useful for research interpretation, but they should not be described as clinical validation metrics.

---

## Current Metrics Not Supported

The current flagship workflow does not support:

* event-level fall validation
* long-lie validation
* time-to-alert validation
* detection latency
* delayed detection rate
* false alarms per hour
* false alarms per day
* false alarms per user-day
* real-home monitoring outcomes
* recovery or help-time analysis
* clinical escalation analysis

These metrics require event-level metadata, timestamps, monitoring duration, and annotation protocols that are not available in the current workflow.

---

## Collaboration Opportunities

The strongest collaboration opportunities around data and metadata include:

* identifying WiFi CSI datasets with event-level fall metadata
* reviewing available HR and RR datasets for timing and subject metadata
* documenting train/test split quality
* creating metadata checklists for WiFi sensing benchmarks
* adding subject-level generalization analysis
* adding room-level generalization analysis
* adding session-level generalization analysis
* creating event-level evaluation protocols
* connecting sensing outputs to safety-aware research metrics
* building shared benchmark documentation for trustworthy WiFi sensing

Dataset owners and research groups can contribute significantly by documenting metadata that may already exist but is not fully exposed in public releases.

---

## Recommended Metadata Checklist

A strong future dataset card should answer:

1. What sensing task does the dataset support?
2. What CSI hardware or device configuration was used?
3. How many subjects are included?
4. How many sessions are included?
5. How many rooms or environments are included?
6. Are timestamps available per window?
7. Are event IDs available?
8. Are activity start and end times available?
9. Are fall start and impact times available?
10. Is monitoring duration documented?
11. Is sensor placement documented?
12. Is the annotation protocol documented?
13. Are train/test splits clearly defined?
14. Are subject-independent splits possible?
15. Are room-independent splits possible?
16. Are session-independent splits possible?
17. Is the license clearly stated?
18. Are reuse and redistribution terms clear?

This checklist can guide future dataset review, collaboration discussions, and benchmark design.

---

## Responsible Interpretation

Metadata limitations should be stated clearly and early.

A dataset that supports window-level classification may still be valuable. However, it should not be used to claim event-level detection, time-to-alert performance, long-lie detection, false alarms per day, clinical validation, medical-device readiness, or real-home deployment performance unless the required metadata and study design support those claims.

Clear metadata documentation protects research integrity and makes collaboration more productive.

---

## Connection to the Larger Research Direction

Data and metadata quality are central to trustworthy WiFi CSI sensing.

The current flagship case study demonstrates a useful window-level safety-proxy workflow. The next research step is to identify datasets and collaborators that can support stronger metadata-driven evaluation.

This page defines what information is needed to move from window-level analysis toward stronger event-level and safety-aware research protocols.