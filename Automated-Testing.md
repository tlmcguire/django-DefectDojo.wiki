CSCI 360: Software Architecture, Security, and Testing | Fall 2026 - Tyler McGuire

Upstream had 1k commits since September.

**Commits** (all in my fork, branch `coursework/a7-tdd`)

- A7-Tests: [`5eca654`](https://github.com/tlmcguire/django-DefectDojo/commit/5eca654d2f2a7f00309d8d9852f144c4fd9e0d6b) - Characterize finding grouping, sanitize_severity and AutoCreateContextManager
- A7-Red: [`6563855`](https://github.com/tlmcguire/django-DefectDojo/commit/65638550296301040d1cd5fc29012dd99127dfc8) - Failing test for lost skipped count in group_findings_by
- A7-Green: [`aad7f9f`](https://github.com/tlmcguire/django-DefectDojo/commit/aad7f9f39d4468b296f1d64c96132cc8c72c21c1) - Fix lost skipped count in group_findings_by
- A7-Refactor: [`240f216`](https://github.com/tlmcguire/django-DefectDojo/commit/240f216846e2091ff48e6a2d03669f9b409cc2cc) - Clean up finding grouping helpers
- Coverage: [baseline `b237e8e`](https://github.com/tlmcguire/django-DefectDojo/commit/b237e8edea8f167893fe1731060c8d9448668a98) and [after `54cd5f6`](https://github.com/tlmcguire/django-DefectDojo/commit/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862)

## Part 1: Coverage, before and after

DefectDojo has no coverage tooling, so I added the minimum: a coverage.py config with **branch coverage on**, and a script that runs the suite in the same three phases as the project's own `docker/entrypoint-unit-tests.sh`. Reports: [baseline](https://github.com/tlmcguire/django-DefectDojo/blob/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862/docs/coverage/baseline/report.txt), [after](https://github.com/tlmcguire/django-DefectDojo/blob/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862/docs/coverage/after/report.txt), and a [README](https://github.com/tlmcguire/django-DefectDojo/blob/54cd5f6b91d75ef0f4642ce2ec59118dfcfdb862/docs/coverage/README.md).

| | Before | After |
|---|---|---|
| Lines | 51,202 / 66,907 (76.5%) | 51,273 / 66,905 (76.6%) |
| Branches | 14,038 / 22,974 (61.1%) | 14,072 / 22,974 (61.3%) |
| **Combined (what coverage.py reports)** | **72.6%** | **72.7%** |
| `dojo/finding/helper.py` | 76.9% | 83.6% |
| `dojo/importers/auto_create_context.py` | 90.4% | 98.8% |

**Do I believe the number?** Only partly. It says 72.6% of the code *ran*, not that any test checked a result. `auto_create_context.py` was 90% covered, yet no test targeted it. It was only reached through REST API tests that check the HTTP status, so its error paths were the lines that never ran. The line figure (76.5%) is also well above the branch figure (61.1%): a line that ran once counts as covered even if only one side of its `if` was ever taken. The project total moved only 0.1 points because 86 tests aimed at three components cannot shift 66,907 statements. The per-file rows are the honest measure.

## Part 2: What I characterized, and why these three

I picked these from the coverage data, not by what looked easy.

1. **Finding grouping** (`dojo/finding/helper.py`: `get_group_by_group_name`, `create_finding_group`, `group_findings_by`) had **zero executed lines**, although grouping drives the bulk-edit screen and JIRA grouped pushes. 26 tests.
2. **`BaseImporter.sanitize_severity`** is the gate every parsed finding passes through. Its "rewrite to Info" and "reject" lines never ran. 9 tests.
3. **`AutoCreateContextManager`** decides which product, engagement and test an import lands in, and whether missing ones are created. 51 tests.

Each has normal, boundary and failure cases, with names that state behaviour (`test_getTargetEngagementIfExists_whenIdBelongsToAnotherProduct_raisesValueError`). I changed no production code to write them. Quirks are recorded as they are, with the name saying so: a Python `None` severity raises `AttributeError` even though the docstring says "None" becomes Info, any word starting "info" is treated as Info, and a list of IDs skips the numeric check a plain string gets.

To check the tests actually assert something, I broke the production code eight different ways (drop the Info rewrite, never reject, off-by-one on a date, invert a conflict check, and so on). The new tests failed every time. That is a small manual check, not a mutation-testing tool.

## Part 3: Red, Green, Refactor

**The defect.** `group_findings_by` returns how many findings it skipped because they were already in a group; the bulk-edit screen turns that into "Skipped N findings when grouping... already in an existing group". At `dojo/finding/helper.py:345` the result of `create_finding_group` is unpacked straight into the running `skipped` total, overwriting it, and line 348 (`skipped += skipped`) then doubles the overwritten value. So a finding skipped *before* a later finding that creates a group is never counted.

**How I found it.** While reading the code to choose characterization targets I noticed the shared name, then wrote the test to confirm it. Writing characterization tests is also what exposed it: the lost count only shows for some input orders.

**Red** ([`6563855`](https://github.com/tlmcguire/django-DefectDojo/commit/65638550296301040d1cd5fc29012dd99127dfc8)). It fails for the right reason, because `grouped` and `created` are correct and only `skipped` is wrong:

```
FAIL: test_groupFindingsBy_whenASkippedFindingComesBeforeOneThatCreatesAGroup_stillCountsTheSkippedFinding
AssertionError: Tuples differ: (1, 1, 1) != (1, 0, 1)
```

A control test with the opposite order (create first, skip last) passes, which shows why the loss only appears for some inputs.

**Green** ([`aad7f9f`](https://github.com/tlmcguire/django-DefectDojo/commit/aad7f9f39d4468b296f1d64c96132cc8c72c21c1)). Smallest change: unpack into its own name and add it to the total (2 lines changed).

```python
finding_group, added, not_added = create_finding_group([find], group_name)
...
skipped += not_added
```

Full suite after the fix, run locally in the project's three phases:

```
phase 1: Ran 5383 tests, FAILED (failures=2, skipped=498)
phase 2: Ran 45 tests, OK (skipped=32)
phase 3: Ran 7 tests, OK (skipped=7)
```

The two failures were already failing at baseline (see below). The red test now passes.

**Refactor** ([`240f216`](https://github.com/tlmcguire/django-DefectDojo/commit/240f216846e2091ff48e6a2d03669f9b409cc2cc)). Removed two pieces of dead code, with the tests unchanged and passing (56 tests in the grouping and finding-group modules): an unreachable `else "None"` in the `vuln_id_from_tool` branch, and a `groups_existing` counter that was incremented but never read. I did not invent a bigger restructuring.

**Tests that failed at baseline, none caused by me:** `test_add_jira_instance_unknown_host` fails every time here because it needs real DNS resolution of a fake hostname. Two authorization tests failed only in the parallel run and passed when run alone (order-dependent). In the final run only the DNS one failed.

## Part 4: What the code told me (testability findings)

| Obstacle I hit | Where | Principle it violates | What I would introduce |
|---|---|---|---|
| Hidden dependency on the current user via a thread-local (`crum`) | `create_finding_group`, `get_or_create_engagement` | Low Coupling | Pass `creator` / `lead` in as parameters |
| Hidden dependency on the clock (`timezone.now()` inside the method); my patch had to replace the global Django clock | `get_or_create_engagement` | Low Coupling, Protected Variations | Inject a `today` value or a clock |
| A grouping function that also pushes to JIRA, so a "group these findings" call reaches an outside system | `group_findings_by` | High Cohesion | Return the affected groups and let the caller push |
| Constructor does real work: building a `DefaultImporter` needs a user, lead, environment, engagement and scan type, although `sanitize_severity` never reads any of them | `ImporterOptions.__init__` | Low Coupling | Make severity normalization a plain function (it never uses `self`) |
| `Finding.save()` silently rewrites data (blank `component_name` becomes `None`), which made two of my first-draft tests wrong | `dojo/finding/models.py:586` | Information Expert (normalization is hidden in `save`, not visible where the value is used) | Normalize in a validator or setter so it is visible |
| Unnamed 4-tuple return `(groups, grouped, skipped, created)` whose order differs from the internal variable names | `group_findings_by` | Primitive obsession, root cause of the defect | A small result object with named fields |
| Stringly-typed option dispatched by an `if/elif` chain | `get_group_by_group_name` | Protected Variations (adding an option edits the function; this is the same shape I replaced with Strategy in A8) | A dictionary of strategies |
| Needs a real database and row locks (`select_for_update`), so no fakes | `AutoCreateContextManager` | Low Coupling to persistence | A repository seam, though for this code the real database is a fair price |

The "created by a racing request" branch of `get_or_create_engagement` stays at 0% because it can only be reached with two concurrent threads.

**Is the defect worth reporting upstream?** Yes, as a small, low-severity PR (cosmetic, not security). I checked the upstream code on `dev` and `master` through the GitHub API: the identical lines are still there (`master` lines 371-374), unchanged since the finding-groups feature was added in 2021, and I found no existing issue. The fix is two lines and comes with a test. I have not opened an issue or PR.

## Part 5: Write-up

**What testing this code told me about how the project is built.** The project is a big, heavily database-coupled Django app: almost nothing can be tested without a database, a logged-in user, and often fixtures. Business logic sits next to side effects (JIRA pushes, notifications, signals), and thread-local state (`crum`) and `Finding.save()` carry hidden behaviour that tests have to learn the hard way. The REST API tests give good *coverage* but weak *pinning*: error paths in code like `AutoCreateContextManager` ran for years without any test asserting them.

**The defect, how I found it, the smallest fix.** The lost skipped count in `group_findings_by`, described in Part 3. Found by reading, confirmed with a failing test, fixed by giving one variable its own name (2 lines).

**Where the AI helped and where it misled me.** It was useful for reading the coverage data to pick untested-but-central code, for noticing the shared variable name, and for producing the large, repetitive boundary tests quickly. It misled me in two concrete ways, both caught because I ran the tests:

- It wrote a test asserting that an empty-string `component_name` makes `get_group_by_group_name` return `None`. The real behaviour is that it returns `""` (only the other options turn empty into `None`).
- It then predicted that `group_findings_by` would create a group with an empty name for such a finding. Wrong again: `Finding.save()` stores blank as `None`, so the finding is skipped. I only learned this by probing the real object.

Neither was a vacuous test that passes without checking anything; the eight-way breakage check found none. But it shows the pattern to watch for: an assistant that sounds sure about what code does and has not run it.

**The component I would least like to change without tests.** `get_matches_from_legacy_candidates` in `dojo/finding/deduplication.py`. 24 of its 57 statements never run in the suite, and it decides whether a new finding is treated as a duplicate of an old one, so a silent change would quietly hide or merge real findings. Close behind is `dojo/endpoint/utils.py` at 37% covered.

## Testing Evolution

*(The handout does not define this heading, so this is how I read it: where testing stood, what A7 changed, and what should come next.)*

**Before.** About 4,400 test functions across the `unittests` directory, running as 5,345 tests, built on Django's `TestCase`, JSON fixtures, VCR-recorded HTTP for JIRA-style integrations, one parser test per scanner with sample scan files, and REST API tests. No coverage tooling in the repo. Measured at 72.6% combined, 61.1% on branches.

**A7.** Added reproducible coverage measurement (config, script and committed baseline and after reports); 86 characterization tests for three central components that had no direct tests; one regression test that reproduces a real defect, with the fix and a cleanup.

**Next.** Run coverage in CI and report the change on each pull request, so a drop is visible; track branch coverage, not just lines; and write characterization tests for `get_matches_from_legacy_candidates` and `dojo/endpoint/utils.py` before anyone touches them.

## AI Use Log

**Tool:** Claude Code (Anthropic), run in this clone on branch `coursework/a7-tdd`.

**What I asked it to do, and what it did:**

1. Read the assignment `.docx`, build a local environment (virtualenv, local PostgreSQL), and run the suite under coverage.py for the baseline.
2. Choose three components from the coverage data, write characterization tests, and check them by breaking the code eight ways.
3. Find a defect, write the failing test, fix it, run the full suite, and refactor.
4. Check upstream `dev` and `master` for the same bug and look for an existing issue.
5. Re-run coverage for the "after" numbers and draft this page.

**Honest limits, not smoothed over:**

- **Not run in Docker.** Everything ran on macOS arm64, Python 3.14.4 (the project image pins 3.14.6), a local PostgreSQL 18.4, `psycopg[binary]` instead of `psycopg[c]`, and without `uwsgi` (it does not build here and no test imports it). 537 tests were skipped by the suite itself; I did not investigate why.
- **Baseline failures.** Three tests did not pass at baseline (explained in Part 3); none are related to my change.
- **The upstream check was reading, not running.** I read the upstream code through the GitHub API and searched issues and PRs; I did not run upstream.
- **The UI message was read, not exercised.** I read the bulk-edit view that shows the "Skipped N findings" text (`dojo/finding/ui/views.py` around line 2808) but did not click through it.
- **The eight-way breakage check is small and manual**, not a mutation-testing tool.
- **"Testing Evolution" is my interpretation** of an undefined heading.
- The tests and this write-up were drafted by the AI and need my review before the demo.
