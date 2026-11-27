# Software verification

Verified on **27 November 2026** using local Python execution and disposable copies of the packages.

## Regression suites

| Package | Synthetic unit tests | Result |
|---|---:|---|
| QC Control adapter | 14 | Passed |
| Reviewer | 482 | Passed |
| Repair tools | 213 | Passed |
| Construction tools | 20 | Passed |
| **Total** | **729** | **Passed** |

The suites exercise file identity, structured record validation, evidence freshness, revision scope and source preservation. The test counts refer to software checks.

## Exercised invariants

| Test condition | Observed behavior |
|---|---|
| A source or input changes after its review record is created | The recorded file identity no longer validates |
| Evidence belongs to an earlier artifact state | The stale state binding is rejected |
| A revision changes neighboring text, metadata or order outside its declared scope | The preservation check rejects the change |
| A record contains duplicate JSON keys or non finite numeric values | The structured input check rejects it |
| Content delivery is partial, its index changes or source bytes drift | The delivery check rejects the inconsistent record |
| A received source package is checked against its retained manifest | File and archive identities match |

## Additional input integrity test

A separate deterministic check exercised **1,009 fixed and seeded UTF-8 payloads**, covering **2,674 chunks** and **24,949,751 input bytes**.

All exercised cases preserved exact input bytes through reconstruction, contiguous coverage, bounded chunks, sequential numbering and matching content hashes. Cases included empty input, long lines, mixed scripts, combining characters, emoji and boundary length content.

## Claude integration package

Successful local checks verified registration targets, repeated install idempotency, preservation of unrelated settings and supplied source bytes, local help command handling, generated file consistency and release manifest integrity.

These results describe package and integration behavior. Source, private test fixtures and execution records are retained privately.
