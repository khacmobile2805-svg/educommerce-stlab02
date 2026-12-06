# EduCommerce – Requirement-based Test Automation

[![tests](https://github.com/khacmobile2805-svg/educommerce-stlab02/actions/workflows/tests.yml/badge.svg)](https://github.com/khacmobile2805-svg/educommerce-stlab02/actions/workflows/tests.yml)

A data-driven test suite (Python, CSV, pytest) for an in-memory checkout service, built for the *Software Testing* course (MTH10332, VNU-HCM University of Science), lab **STLab02 – Test Case Execution**. Author: Nguyễn Khắc Trọng.

> **Provenance, stated plainly.** The application under test (`ecommerce_app.py`) and its requirements were provided by the instructor, and the app contains **intentionally seeded defects** for practice. The defect reported here (`DEF-PMS-001`) shares its root cause with one in the instructor's sample set (no stock rollback when checkout fails). This work shows that the same defect is triggered by a *new input class* (an unsupported payment method) that the sample suite did not cover. It is not presented as a bug found in production software.

## What it demonstrates

| Skill | Evidence |
|---|---|
| Test design from requirements | 5 requirements → 13 conditions → 13 scenarios → 22 test cases (15 negative/boundary), full REQ→COND→TS→TC→RUN traceability |
| Independent oracle | Expected results come from acceptance criteria, never from the application's current output |
| State assertions | Each case checks the return value **and** the state afterwards (orders, charges, stock delta, used voucher codes) |
| Defect analysis | Root cause traced to `Checkout.place()`: `reserve()` runs before `payments.collect()` and nothing calls `release()` (`Inventory.release()` exists but is dead code in the original) |
| Quality of the suite itself | **Mutation check: 9/9 seeded faults caught.** The first submitted version caught only 7/9 (it did not assert `total` and `discount` on the success path) – see below |
| Engineering discipline | pytest layer with `xfail(strict=True)` for the known defect, JUnit XML, GitHub Actions CI, the fix shipped as a reviewable patch |

## Results

| Run | Result |
|---|---|
| Original app, `pytest` | 28 passed, **2 xfailed** (the two cases exposing DEF-PMS-001); includes tests of the framework itself |
| Fixed copy, `APP_MODULE=ecommerce_app_fixed pytest` | 30 passed |
| Instructor's 12 sample cases on the fixed copy | 7 PASS / 5 FAIL → 9 PASS / 3 FAIL (both rollback cases fixed; the other 3 are unrelated seeded defects) |
| Coverage of `ecommerce_app.py` (line + branch) | 92 % |

### Mutation check

`python mutation_check.py` injects nine one-line faults into the fixed copy (wrong total, wrong discount rate, stock not deducted, `>` instead of `>=`, wrong COD status, voucher never marked as used, and three removed checks) and requires the suite to FAIL on each one.

```
Mutation score:  current suite 9/9 = 100%   |   first submitted suite 7/9 = 78%
Survivors of the first suite: M1 (total forgets shipping fee), M2 (wrong discount rate)
```

Lesson recorded: asserting only the error code or the order count on the success path lets calculation bugs through. The current suite asserts exact `total`, `discount`, `shipping` and stock delta.

## Design principles

- **Independent oracle** – a failing test is a finding; expected values are never edited to turn FAIL into PASS.
- **Isolation** – every case builds a fresh `Checkout` / `Customer` / `Cart`.
- **No silent skips** – malformed rows become `BLOCKED` with a reason (`UNKNOWN_FIXTURE`, `BAD_JSON`, `UNKNOWN_OP`), so `PASS + FAIL + BLOCKED` always equals the number of CSV rows. Covered by `tests/test_runner_behaviour.py`.
- **Known defects stay visible** – `xfail(strict=True)` breaks the build if the defect is fixed but the marker is not removed.

## The defect in one paragraph

`Checkout.place()` calls `inventory.reserve()` **before** `payments.collect()`. When the payment step raises (for example `method="WALLET"`), the reserved stock is never released: the call fails with the right error and creates no order, but stock drops from 20 to 17. `TC-PMS-002` and `TC-PMS-004` catch this by asserting that stock is unchanged after a rejection. The fix (`fixes/DEF-PMS-001.patch`) wraps `collect` in `try/except` and releases the stock before re-raising.

## Repository layout

| Path | Purpose |
|---|---|
| `ecommerce_app.py` | Application under test (provided by the instructor, **not modified**) |
| `ecommerce_app_fixed.py`, `fixes/DEF-PMS-001.patch` | Fixed copy, and the same change as a patch for review |
| `test_runner.py` | CSV reader, fixtures, dispatcher, assertions, PASS/FAIL/BLOCKED, CSV/Excel/HTML reports |
| `test_cases.csv` | The 22 test cases (preconditions, steps, input and expected as JSON) |
| `tests/` | pytest layer and tests of the framework itself |
| `mutation_check.py`, `docs/mutation_report.txt` | Mutation check and its recorded output |
| `part3_checks.py`, `regression_sample.py` | Verification of the Part 3 scenarios and regression on the instructor's sample suite |
| `reports/`, `reports_after_fix/` | Generated reports (CSV, Excel, HTML dashboard, chart) |
| `STLab02_EduCommerce.ipynb` | Google Colab notebook that reproduces everything |
| `samples/` | Instructor's sample runner and data, for comparison |

## Run it

```bash
python -m venv .venv && source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest                                                    # 28 passed, 2 xfailed (known defect)
APP_MODULE=ecommerce_app_fixed pytest                     # 30 passed
python test_runner.py reports                             # CSV/Excel/HTML reports
python mutation_check.py                                  # mutation score
```

Or open `STLab02_EduCommerce.ipynb` in Colab and choose *Runtime → Run all*.

## Limitations

- Service level only: no concurrency, no persistence, no UI/API layer.
- The expected result for a declined payment relies on reading the requirements together (REQ-08's rollback rule applied to REQ-16); the text does not say so explicitly, so it is recorded as an open question rather than a settled fact.
- Mutation testing uses nine hand-written mutants, not an automated tool such as `mutmut`.
- The Excel/HTML reporting in `test_runner.py` is exercised by CI but has no unit tests (about 70 % coverage for that file).
- Execution times are in microseconds and carry no performance meaning; they are recorded because the assignment asks for them.

## Project history

The version submitted to the instructor on 2026-11-02 is tagged `submitted-2026-11-02`. Later work (stronger assertions, the pytest layer, the mutation check, the patch file and CI) was merged afterwards. The full written report (Vietnamese, PDF) was submitted separately.

## Note on AI assistance

Developed with the assistance of Claude Code (Anthropic) for test design, runner code and documentation. Every number in this repository is reproducible with the commands above.
