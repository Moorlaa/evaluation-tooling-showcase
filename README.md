# QC Control & Reviewer

Private evaluation tooling for keeping technical review evidence tied to the exact files and revisions behind it.

I developed custom Python integration, validation and repair tools around the review workflow. The engineering work spans input delivery, artifact identity, evidence freshness and controlled revisions. External evaluation definitions and scoring remain separate from my tooling.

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

On **27 November 2026**, **729 synthetic software regression tests passed** across the adapter, reviewer, repair and construction packages, rerun in temporary copies of the installed tools.

An additional input-integrity check passed on **1,009 fixed and seeded UTF-8 payloads**. It checked lossless reconstruction, complete byte coverage, chunk boundaries and content hashes across long lines, mixed scripts, combining characters and emoji.

Claude integration package checks verified repeatable registration, preservation of unrelated settings and supplied source, local help-command handling and release integrity.

[Verification details](VERIFICATION.md) describe the exercised cases and observed software behavior.

Source code, skill instructions, evaluation rules and task material remain private.
