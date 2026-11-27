# Evaluation tooling

Private Python tools for keeping technical reviews traceable as requirements, inputs and deliverables change.

I developed the custom integration and validation layers described here, with external review standards kept separate from the tooling.

## QC Control

A runtime adapter around an externally defined evaluation instrument. It preserves the original definitions and scoring while handling input delivery, file identity, execution records and report validation.

Reviews are tied to the exact input files and execution records they used.

## Reviewer

Custom tools for tracking evidence across related artifacts and reviewing the effect of a change. Supporting repair tools compare revisions, protect unrelated content and retain the reason for each edit.

Together, they provide a traceable path from input files through review evidence to checked reports.

**Stack:** Python, standard library, JSON, automated tests.

## Verification

On 27 November 2026, **729 synthetic software regression tests passed** across the adapter, reviewer, repair and construction tools, rerun in temporary copies of the installed packages.

A separate input-integrity check passed on **1,009 fixed and seeded UTF-8 payloads**, verifying lossless reconstruction, complete byte coverage and content hashes across long lines, mixed scripts, combining characters and emoji.

Claude integration package checks verified repeatable registration, preservation of unrelated settings and supplied source, local help-hook handling and release integrity.

Source code, skill instructions and task material remain private. This repository documents the engineering work and its verified software checks.
