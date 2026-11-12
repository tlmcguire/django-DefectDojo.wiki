# A7: Automated Testing

CSCI 360 | Tyler McGuire | Updated November 12, 2026

This page records my original Red, Green, Refactor experiment and verifies it after merging the latest DefectDojo upstream code. The original before/after coverage reports measure the same November 6 revision. The post-merge report measures a substantially newer codebase, so its higher percentage is **not** an A7 improvement.

## Commits and coverage

The required four commits are [A7-Tests](https://github.com/tlmcguire/django-DefectDojo/commit/5eca654d2f2a7f00309d8d9852f144c4fd9e0d6b), [A7-Red](https://github.com/tlmcguire/django-DefectDojo/commit/65638550296301040d1cd5fc29012dd99127dfc8), [A7-Green](https://github.com/tlmcguire/django-DefectDojo/commit/aad7f9f39d4468b296f1d64c96132cc8c72c21c1), and [A7-Refactor](https://github.com/tlmcguire/django-DefectDojo/commit/240f216846e2091ff48e6a2d03669f9b409cc2cc). The [post-merge verification commit](https://github.com/tlmcguire/django-DefectDojo/commit/0cd39d5f7b0753c41b5ca5a86f3f7135b17f6eb0) updates two characterization assertions that upstream changed.

| Measurement | Lines | Branches | Combined |
|---|---:|---:|---:|
| [Original baseline](https://github.com/tlmcguire/django-DefectDojo/blob/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862/docs/coverage/baseline/report.txt) | 76.5% | 61.1% | **72.6%** |
| [After the original A7 work](https://github.com/tlmcguire/django-DefectDojo/blob/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862/docs/coverage/after/report.txt) | 76.6% | 61.3% | **72.7%** |
| [After the upstream merge](https://github.com/tlmcguire/django-DefectDojo/blob/0cd39d5f7b0753c41b5ca5a86f3f7135b17f6eb0/docs/coverage/post-merge-unit/report.txt) | 82.2% | 68.9% | **78.8%** |

I used coverage.py with branch coverage enabled. The original baseline ran 5,345 tests; the original after run ran 5,435. The current report ran the project's three unit-test phases in Docker: **8,718 + 45 + 7 = 8,770 tests**, all phases passing, with 554 skips. The current Docker image uses Python 3.14.8.

I believe these numbers as measures of code execution, but not as proof of good assertions. A line can run without its result being checked; branch coverage exposes some paths that line coverage hides. The original 0.1-point change is small because 86 tests aimed at three components cannot move a large project's total much. The current 78.8% is a new snapshot after extensive upstream changes, not a before/after comparison with A7.

## Characterizing existing behavior

At the original baseline, I chose three central areas without direct tests. The [A7-Tests commit](https://github.com/tlmcguire/django-DefectDojo/commit/5eca654d2f2a7f00309d8d9852f144c4fd9e0d6b) added 86 tests:

| Target | Normal, boundary, and failure behavior covered |
|---|---|
| Finding grouping, 26 tests | Creates and reuses groups; handles empty names and already-grouped findings; rejects an invalid grouping option. |
| `BaseImporter.sanitize_severity`, 9 tests | Preserves supported severities, rewrites Info variants, and rejects unsupported values. |
| `AutoCreateContextManager`, 51 tests | Resolves existing import targets, handles missing or list-form inputs, and rejects inconsistent product, engagement, or test identifiers. |

These are characterization tests: they record the behavior observed at that revision, including awkward behavior. I changed no production code to write them. I also deliberately broke the production code eight ways and saw the new tests fail each time; that was a small manual check of assertion strength, not a mutation-testing tool.

Upstream later made supported severities case-insensitive and changed the product-type conflict message. On the merged branch, the old tests produced **five failures**: four lowercase/uppercase severity cases and one message assertion. I updated the tests to assert the current behavior. All 86 now pass. Upstream also has its own direct severity tests, so the “no direct tests” claim describes the original baseline, not today's upstream.

## Red, Green, Refactor

**Defect:** `group_findings_by` returns a skipped count used by the bulk-edit message. If an already-grouped finding came before a finding that created a new group, the old code overwrote the accumulated count and returned zero. Upstream `master` still has that defect; my fork's coursework branch has the fix.

- **Red:** [Commit `6563855`](https://github.com/tlmcguire/django-DefectDojo/commit/65638550296301040d1cd5fc29012dd99127dfc8) adds a test that fails for the intended reason. `grouped` and `created` are correct; `skipped` should be 1 but is 0. A control test with the opposite input order passes.
- **Green:** [Commit `aad7f9f`](https://github.com/tlmcguire/django-DefectDojo/commit/aad7f9f39d4468b296f1d64c96132cc8c72c21c1) unpacks the new group's skipped count into `not_added` and adds it to the running total.
- **Refactor:** [Commit `240f216`](https://github.com/tlmcguire/django-DefectDojo/commit/240f216846e2091ff48e6a2d03669f9b409cc2cc) removes an unreachable fallback and an unused counter. The tests stayed unchanged.

The original green run exercised the full suite, but had two unrelated failures; its final after-coverage run had one DNS-dependent JIRA failure. I did not call that historical run green overall. On the current merged code, the prescribed Docker unit-test run passes all three phases. The defect is worth a small upstream PR because the wrong skipped count gives users a misleading bulk-edit result. I have not opened one.

## What the code told me

| Testing obstacle | Design principle | Improvement I would consider |
|---|---|---|
| Group creation and import context depend on the current user stored in `crum`. | Low Coupling | Pass the user explicitly. |
| Engagement creation reads the clock internally. | Protected Variations | Supply a date or clock at the boundary. |
| `group_findings_by` also pushes affected groups to JIRA. | High Cohesion | Return the groups and let the caller dispatch the push. |
| Grouping returns an unnamed four-value tuple. | Primitive obsession | Return a result with named fields. |
| Import target creation requires database rows and locks. | Low Coupling to persistence | Keep integration tests for the locking behavior; introduce a narrower seam only where it helps. |

Testing showed me a database-heavy Django application where signals, notifications, and JIRA calls sit close to domain logic. That makes realistic tests valuable, but setup and hidden side effects expensive. The component I would least like to change without tests is legacy finding deduplication: an incorrect match can silently hide or merge a real finding. The current `dojo/finding/deduplication.py` report shows 70.7% branch coverage, leaving substantial decision behavior unexecuted.

## Testing Evolution and AI Use Log

**Before A7:** the original suite had broad execution coverage but no direct tests for my three chosen areas. **A7:** 86 characterization tests, one failing regression test, a two-line fix, and a behavior-preserving cleanup. **After upstream sync:** the code and suite grew; the refreshed tests pass and the new full-suite coverage report gives a current baseline. Next, I would watch branch coverage in CI and add focused tests around deduplication and `dojo/endpoint/utils.py` before changing those paths.

Claude Code helped draft the original tests and interpret coverage, but twice predicted the wrong behavior for an empty `component_name`; running against real `Finding` objects exposed that mistake. During this refresh, a code-only review noticed the severity change but missed the changed product-type error message. Running the 86 tests revealed the fifth stale assertion. The assistant's output was useful for finding questions to test, not a substitute for the test result.

The original baseline and after reports were run on macOS rather than Docker. The current full-suite report was run in the Docker `unit_tests` configuration. I verified that the demo login URL responds and that the named regression test passes; I did not repeat the old red commit's entire suite on the new upstream code.

## Two-minute class demo

### Before class

Start Docker Desktop and the development stack from the repository root. The first build can take several minutes, so start it before class.

```bash
open /Applications/Docker.app
docker info
./docker/setEnv.sh dev
docker compose up -d --build nginx
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:8080/login
open http://localhost:8080/login
```

The `curl` command should print `200`; I verified that on the current branch. Dev-mode credentials are `admin` / `admin`. If Docker is still starting, wait for `docker info` to succeed before continuing.

### What to show and say

**1. Red: show that the test catches a specific bug (about 30 seconds).**

Open the [red commit](https://github.com/tlmcguire/django-DefectDojo/commit/65638550296301040d1cd5fc29012dd99127dfc8) and show the new test. Explain the setup: an already-grouped finding is processed first, then a later finding creates a group. The function should report that one finding was skipped.

The test output recorded for Red was:

```text
Tuples differ: (1, 1, 1) != (1, 0, 1)
```

Explain the tuple in plain terms: the group and creation counts are right, but the skipped count is zero when it should be one. The opposite ordering passes, which shows why the bug depended on input order.

**2. Green: show the smallest fix and rerun the regression test (about 35 seconds).**

Open the [green commit](https://github.com/tlmcguire/django-DefectDojo/commit/aad7f9f39d4468b296f1d64c96132cc8c72c21c1). Point to the change: the skipped count returned by `create_finding_group` now goes into a separate variable, `not_added`, and is added to the running total. This keeps the earlier skipped count instead of overwriting it.

Run the test on the current branch:

```bash
./run-unittest.sh --test-case unittests.test_finding_helper_grouping.TestGroupFindingsBy.test_groupFindingsBy_whenASkippedFindingComesBeforeOneThatCreatesAGroup_stillCountsTheSkippedFinding
```

I verified it prints `Ran 1 test` and `OK`.

**3. Characterization: show one test and explain what made it hard to test (about 35 seconds).**

Open the [A7-Tests commit](https://github.com/tlmcguire/django-DefectDojo/commit/5eca654d2f2a7f00309d8d9852f144c4fd9e0d6b) and choose one test from `TestSanitizeSeverity` or `AutoCreateContextManager`. Explain the observable behavior the test pins down. For example, the severity tests check both the normalized severity and its numerical severity, not just that the method returned.

Then connect one setup obstacle to design: `AutoCreateContextManager` needs real database objects and some paths need locking, while finding-group creation reads the current user through `crum`. The test uses real Django models where persistence is part of the behavior; passing the current user explicitly would make the dependency clearer.

**4. What the assistant got wrong (about 20 seconds).**

Say that the assistant once predicted an empty component name would become `None`, but the real `Finding` save path stored it as `None` before grouping, so the test idea did not match the actual path. In the post-merge refresh, code inspection also missed a stale error-message assertion; running the tests exposed it. The point is to trust observed behavior and test output over a plausible explanation.

For a terminal view of the commit sequence, use:

```bash
git show 6563855
git show aad7f9f
git show 240f216
```

The current full-suite result and per-file coverage are linked above. Do not start the 8,770-test coverage run during the two-minute demo.