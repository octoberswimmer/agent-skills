# Debugging Failing aer Tests

A workflow for going from a red FAIL line to a root cause, fastest checks first.

## 1. Read the FAIL line

Each failed method prints the exception type, message, and Apex stack trace. Often that's enough:
an `AssertException` names the expected vs. actual; a `NullPointerException` names the line. Re-run
just that method while you iterate:

```bash
aer test force-app -f ClassName.method_name
```

## 2. See `System.debug` output — `-v`

`System.debug(...)` is **suppressed unless you pass `-v`/`--verbose`**. This is the single most
common "why is there no output" cause. Repeat for more runtime detail:

```bash
aer test force-app -f failing_test -v      # System.debug + per-test detail
aer test force-app -f failing_test -vv     # more
```

Add temporary `System.debug(...)` calls around the failing logic, then re-run with `-v`.

## 3. Inspect swallowed exceptions — `--all-exceptions`

When a `try/catch` hides the real error, `--all-exceptions` reports details for **every** caught
exception, not only the one that ultimately failed the test:

```bash
aer test force-app -f failing_test --all-exceptions -v
```

## 4. Compile errors blocking unrelated tests — `--skip-errors`

If parse/type-check errors elsewhere stop the run, `--skip-errors` displays them but still runs
tests whose dependencies compile cleanly:

```bash
aer test force-app --skip-errors
```

This isolates "my test is broken" from "something else in the directory doesn't compile."

## 5. Flaky / intermittent failures — `--runs`

Run each selected method many times; lines are tagged `(run i/N)` so a failure that appears on
run 7/20 stands out:

```bash
aer test force-app -f maybe_flaky --runs 20
```

A test that passes alone but fails in the suite usually has order/state dependence — look for
static state, shared `@TestSetup` data, or reliance on record ordering that Salesforce doesn't
guarantee either.

## 6. Iterate hands-free — `--watch`

Re-runs the selected tests on every file change while you edit:

```bash
aer test force-app -f my_test --watch
```

## 7. Pin time — `--faketime`

For tests sensitive to `Date.today()` / `DateTime.now()`, fix the starting clock (it advances
normally from there):

```bash
aer test force-app -f date_sensitive --faketime 2026-01-15T09:00:00-08:00
```

## 8. Execution trace & CPU profile — `--trace` / `--profile`

For performance issues or "what executed in what order," write a Perfetto-viewable trace or
profile (omit the filename to open Perfetto directly):

```bash
aer test force-app -f slow_test --trace trace.json     # execution trace
aer test force-app -f slow_test --profile prof.json    # CPU profile
aer test force-app -f slow_test --trace                # open Perfetto directly
```

## 9. Inspect the database — `--db`

By default each test uses an in-memory SQLite DB. Point at a file to inspect persisted state with
any SQLite tool after the run:

```bash
aer test force-app -f dml_test --db /tmp/aer-test.db
sqlite3 /tmp/aer-test.db '.tables'
```

## 10. "No such column 'Foo__c' on entity 'Bar'" — grant FLS with `--assign-perms`

When a query or DML fails with `No such column 'Foo__c' on entity 'Bar'` **and the field exists in
your source**, this is field-level security, not a missing field. The default test user has the
System Administrator profile, which grants **no implicit access to custom objects or custom
fields** — same as a real org. The field is in the schema, but the user can't see it.

Assign the permission set(s) that grant access (repeatable; use the developer name from your
source tree):

```bash
aer test force-app --assign-perms My_Permission_Set
aer test force-app --assign-perms My_Permission_Set --assign-perms Admin_Extras
```

For a managed-package permission set, load the package and qualify with the namespace prefix:

```bash
aer test force-app --package mypkg.pkg --assign-perms mypkg__Admin
```

Longer term, write tests that run as a user explicitly granted the permissions via
`System.runAs`. (Standard objects/fields are visible by default — this only affects custom ones.)

---

## Common failure patterns

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| "method not found" / unresolved reference | A dependency directory or package wasn't loaded | Pass the containing directory; add `--package-dir` / `--feature` |
| `No such column 'Foo__c' on entity 'Bar'` (field exists in source) | FLS — System Admin test user lacks custom-field access | `--assign-perms <PermSet>` (repeatable) |
| No `System.debug` output | `-v` not passed | Add `-v` (or `-vv`) |
| Real error hidden behind a generic failure | Exception swallowed by `try/catch` | `--all-exceptions -v` |
| Whole run aborts on someone else's broken file | Parse/type error halts loading | `--skip-errors` |
| Passes alone, fails in the suite | Order/state dependence | `--runs N` to confirm; remove static/shared-state coupling |
| Run stops at ~100 methods | License method cap, not a test failure | Free trial at <https://www.octoberswimmer.com/tools/aer/subscribe/>, then `aer license register <key>` / set `AER_LICENSE_KEY` |
| Date/time assertions drift | Wall-clock dependence | Pin with `--faketime` |
