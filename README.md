# Zalmen Cozocaru

**AI-assisted QA and test-evidence verification** — I define acceptance criteria, design negative controls, direct AI-assisted implementation, and require reproducible evidence before accepting a result. Based in Israel; interested in remote AI-assisted QA, test verification, and AI-output evaluation work.

## Featured project: Testrivex

[![Testrivex v0.4.1 Alpha](https://img.shields.io/badge/Testrivex-v0.4.1%20Alpha-orange)](https://github.com/zcozocaru-hash/testrivex/releases/tag/v0.4.1)
[![Main qualification workflow](https://github.com/zcozocaru-hash/testrivex/actions/workflows/qualification.yml/badge.svg?branch=main)](https://github.com/zcozocaru-hash/testrivex/actions/workflows/qualification.yml)
[![Testrivex license: MIT](https://img.shields.io/badge/Testrivex%20license-MIT-blue)](https://github.com/zcozocaru-hash/testrivex/blob/main/LICENSE)

A successful test run does not necessarily prove that all required tests were executed. A runner can exit successfully while a required test was deselected, a CI matrix job was omitted, or report counters disagree with the results inside.

[**Testrivex**](https://github.com/zcozocaru-hash/testrivex) verifies supplied JUnit XML test evidence — including reports produced by pytest — and supported Node.js reporter output against a test contract maintained separately from the candidate report and explicitly approved by the maintainer. It identifies missing required tests, inconsistent counters, nonpassing results, incomplete matrix evidence, and unapproved test removals. Existing CI reporters generally display or aggregate supplied results; Testrivex focuses on rejecting supplied evidence that does not satisfy the required-test contract. It complements, rather than replaces, the test runner and CI reporting.

Testrivex is an Alpha-stage, single-maintainer open-source project without established broad external adoption. Its current value is as a working, inspectable demonstration of contract-based test-evidence verification.

### See it fail

From the [v0.4.1 source](https://github.com/zcozocaru-hash/testrivex/releases/tag/v0.4.1) root, using a qualified Python 3.13 environment:

```bash
python guardian_check.py examples/passing.xml examples/contract.json   # expected exit 0
python guardian_check.py examples/missing.xml examples/contract.json   # expected exit 1: required test missing
python guardian_benchmark.py                                            # 60 labeled conformance cases
```

The examples are synthetic reports, labelled as such. An [example HTML FAIL report](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/examples/missing-report.html) shows the missing-evidence presentation.

### Verified release evidence — v0.4.1 Alpha

- [Alpha pre-release](https://github.com/zcozocaru-hash/testrivex/releases/tag/v0.4.1) at commit [`f733a98`](https://github.com/zcozocaru-hash/testrivex/commit/f733a984d62f50d7b45216e8bec1f692c1350e30)
- 213 unit tests passing and a 60-case maintainer-labelled conformance corpus matched, plus three integration qualification scripts. The corpus is a conformance/regression set, not an independent benchmark, and overlapping checks are not summed.
- Hosted qualification passed at the exact release commit on the [review branch](https://github.com/zcozocaru-hash/testrivex/actions/runs/52966086114) and on [main](https://github.com/zcozocaru-hash/testrivex/actions/runs/52966412847), exact CPython 3.13.18.
- Seven CLI entry points for single-report, matrix, regression, CI-gate, assertion-risk, benchmark, and unified workflows; the core verifier has zero mandatory runtime dependencies.
- Controlled NetworkX experiment: a required pytest test was deliberately deselected while the runner still exited successfully; Testrivex returned FAIL. That demonstrates the omission-detection mechanism — it was not a NetworkX defect or maintainer validation. [Reproduction instructions](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/EXTERNAL_QUALIFICATION.md).

Limits, stated plainly: the contract must be complete and maintained separately, and contract drift can cause false failures; Testrivex cannot authenticate that a supplied report came from a real execution; optional real-pytest probes were skipped on the hosted runner because pytest was unavailable there, so hosted evidence does not cover those probes. Scope and limits are documented in the [qualification record](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/QUALIFICATION.md) and [compatibility matrix](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/COMPATIBILITY.md).

### Case study: why exit codes were not enough

**Problem.** CI gates usually trust the runner's exit code and summary counts. Both can be green while required tests never ran.

**Alternatives considered.** Trusting exit codes and counters was rejected — those signals failed in the controlled omission experiment. Automatically approving a contract generated from a candidate report was rejected too: a generated draft inventory stays explicitly unapproved until the maintainer reviews it, because convenience is not authority. CI result publishers and coverage tools answer different questions (what ran and how it looked; what code was exercised) rather than whether supplied evidence satisfies a required-test contract.

**Selected architecture.** Deterministic, local verification of structured evidence against the separately maintained contract, with distinct verdicts for contract violations, invalid input, and unsupported formats. The CI gate separately requires the actual runner outcome to be successful, so evidence conformance cannot rescue a failed run and a green run cannot conceal missing evidence.

**Evaluation and release.** Negative controls cover missing identities, mutated counters, and unapproved removals; composite-action controls verify positive and expected-failure outcomes. Release readiness required the exact candidate to pass hosted qualification on the review branch and again on main before the Alpha pre-release was published. Decisions, alternatives, and limits are recorded in [DECISIONS.md](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/DECISIONS.md) and [ARCHITECTURE.md](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/ARCHITECTURE.md).

## Ownership and approach

I owned the problem definition, verification contract, acceptance criteria, negative-control design, and release decision. Implementation was AI-assisted; I reviewed changes against the contract and qualification evidence rather than accepting generated output, and the project history preserves that attribution. Python experience is practical and project-based — reading, reviewing, testing, and directing changes to Python tooling — not presented as senior Python development experience.

In practice: define acceptance criteria before implementation, test failure modes with negative controls, require evidence from the exact candidate revision, and document limitations that could invalidate a PASS.

## Background

Data Analyst in Israel's national civil service, September 2024–September 2026, working with SQL, Excel, and Power BI; completed professional data-analysis training in 2024. Current focus: AI-assisted development, automated QA, AI output evaluation, regression detection, and CI verification. Working tools include Git/GitHub, GitHub Actions, JUnit XML, pytest and unittest, Python packaging, and technical documentation.

## Explore Testrivex

[Source](https://github.com/zcozocaru-hash/testrivex) · [Release](https://github.com/zcozocaru-hash/testrivex/releases/tag/v0.4.1) · [Qualification](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/QUALIFICATION.md) · [Security](https://github.com/zcozocaru-hash/testrivex/blob/main/SECURITY.md) · [Example report](https://github.com/zcozocaru-hash/testrivex/blob/main/docs/examples/missing-report.html)
