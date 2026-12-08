# QC Control & Reviewer

Private evaluation tooling for keeping technical review evidence tied to the exact files and revisions behind it.

I developed custom Python integration, validation and repair tools around the review workflow. The engineering work spans input delivery, artifact identity, evidence freshness and controlled revisions. External evaluation definitions and scoring remain separate from my tooling.

<a name="professional-frontier-model-evaluation"></a>

## Professional evaluation of frontier AI models

As an **Outlier L10 Super Reviewer**, I contribute benchmark tasks, reference solutions and quality feedback to **training and evaluation of frontier AI models**, across expert STEM reasoning and **CUA V3 agents for computer use**. I develop and validate ground truths, review and refine rubric criteria and scoring weights, and test automated verifiers against model and agent outputs.

I investigate false passes, false rejections and disputed scores by checking the reference solution, scoring rules and recorded actions. I check whether low scores reflect real task difficulty or grading errors, while preserving valid alternative solutions. Professional tasks and model/client identities remain confidential; this repository presents my own tooling around that work.

My responsibilities include final QC, task remediation and contributor calibration. My workflow uses blind, independent checks from the original inputs, reproduces calculations with different methods and includes separate rendering checks. I test rubrics against valid alternatives and plausible incorrect outputs, then rerun the checks after revisions.

## The engineering problem

A technical review connects several moving parts: source requirements, input files, reference artifacts, reviewer evidence and a final report. Each can change independently. The tooling checks those relationships explicitly so that a result remains traceable through an edit or a new review run.

| Requirement | Engineering approach |
|---|---|
| Review the complete current input | Bind delivered content and its records to the source bytes; check complete coverage and content identity |
| Keep evidence current | Bind evidence to the reviewed artifact state and check those bindings again after changes |
| Preserve the intended edit scope | Compare before/after files, surrounding content and metadata against the declared revision |
| Retain source provenance | Verify received source packages against their recorded identities while keeping custom integration separate |

## The tools

**QC Control** is a runtime adapter around an externally defined evaluation instrument. My contribution is the custom delivery and execution layer: input integrity, review records and validation around the original scoring process.

**Reviewer** provides custom checks across artifacts and their supporting evidence. The repair and construction tools add revision comparison, preservation checks and regression coverage for related records.

The package includes a Codex adapter and portable ChatGPT workflow documents. The retained Claude integration package provides workspace registration and local command handling. Verification exercises the Python packages and their integration boundaries.

**Stack:** Python, standard library, JSON, content hashing, automated tests.

## Verified work

Local verification on **27 November 2026** checked rejection of changed file identities, stale evidence, revisions outside their declared scope and inconsistent input delivery. The **729 synthetic software regression tests** passed across the adapter, reviewer, repair and construction packages. This is a tooling test count, separate from professional model evaluation work.

A separate deterministic check verified exact reconstruction and complete byte coverage across long lines, mixed scripts, combining characters, emoji and chunk boundaries.

Claude integration package checks verified repeatable registration, preservation of unrelated settings and supplied source, local help command handling and release integrity.

[Verification details](VERIFICATION.md) record the exercised invariants, test totals and observed software behavior.

Source code, skill instructions, evaluation rules and task material remain private.
