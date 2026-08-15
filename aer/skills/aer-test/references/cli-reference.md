# `aer test` — CLI Reference

Authoritative flag list is `aer test --help`; flags can change between releases. This file
groups them by purpose with usage notes. Global flags: `-v/--verbose` (repeatable),
`-q/--quiet`, `-h/--help`.

```
aer test [directories... | files...] [flags]
```

Arguments may be directories (loaded whole) or individual `.cls`/`.trigger` files (workspace
auto-detected so dependencies resolve; `--filter-path` is applied automatically to run only the
requested file's tests). At least one argument is required — use `.` for the current directory.

---

## Selection

| Flag | Effect |
|------|--------|
| `-f, --filter strings` | Filter tests by name — substring match **or** glob. Repeatable; matches class names and method names. |
| `--filter-path strings` | Filter by source file path — prefix match or glob with `**`. Repeatable. |
| `--skip strings` | Exclude tests by name (substring). Applied **after** `--filter`. Repeatable. |
| `--for strings` | Run tests annotated `@IsTest(testFor=...)` for the given targets, e.g. `ApexClass:AccountService`. Repeatable. |
| `--critical` | Include `@IsTest(critical=true)` tests. **Alone, runs only critical tests**; combined with other selectors, adds them. |
| `-n, --dry-run` | List the tests that would run without executing them. |

Fully-qualified method form: `-f ClassName.method_name`. Globs: `-f 'account_*'`,
`--filter-path 'force-app/main/default/classes/**'`.

---

## Configuration

| Flag | Effect |
|------|--------|
| `--package strings` | Package `.pkg` files to load (repeatable). |
| `--package-dir strings` | Directories containing `.pkg` files to load (repeatable). |
| `-d, --default-namespace string` | Treat all loaded code as belonging to this namespace. |
| `--feature strings` | Enable optional platform features (see list below). Repeatable. |
| `-p, --assign-perms strings` | Assign permission sets to the default test user, by `Name` or `NamespacePrefix__Name`. Repeatable. |
| `--role string` | Role for the default test user; created if absent. |
| `--timezone string` | Default timezone for test users, e.g. `America/Los_Angeles`. |
| `--sandbox` | Set `Organization.IsSandbox = true`. |
| `--read-only` | Run with the org in read-only mode (DML disabled). |
| `--certificate strings` | Load a PEM key file; certificate name derived from the filename. Repeatable. |
| `--certificate-dir strings` | Load every `.pem/.crt/.cer/.key` in a directory as certificate keys. Repeatable. |
| `--certificate-key strings` | Associate a cert dev-name with an inline base64 PEM: `CertName=BASE64`. Repeatable. |

`--feature` values (run `aer test --help` for the live set): `PersonAccounts`, `HealthCloud`,
`LiveAgent`, `MultiCurrency`, `FinancialServicesCloud`, `B2BCommerce`, `RevenueCloud`,
`LifeSciencesCloud`, `ConsumerGoodsCloud`, `ManufacturingCloud`, `Scheduler`, `CRMAnalytics`,
`PrivacyCenter`, `ExperienceCloud`, `FieldService`, `Knowledge`, `EducationCloud`,
`HighVelocitySales`, `StateAndCountryPicklist`.

---

## Execution

| Flag | Effect |
|------|--------|
| `--runs int` | Run each selected method N times (default 1) — surfaces flaky tests; lines tagged `(run i/N)`. |
| `--timeout int` | Per-test timeout in seconds (`0` = none; default 300). |
| `--watch` | Watch inputs and re-run the selected tests on change. |
| `-n, --dry-run` | Show selection without executing (also listed under Selection). |

---

## Output

| Flag | Effect |
|------|--------|
| `--json string[="-"]` | Stream results as JSONL to stdout (`--json`) or a file (`--json=FILE`). Replaces text output. |
| `--junit string` | Write JUnit XML to a file. Coexists with stdout text. |
| `--coverage string` | Write Apex code coverage to a file. |
| `--coverage-format string` | `cobertura` or `json` (auto-detected from the file extension if omitted). |
| `-q, --quiet` | Only failures and the summary. |
| `-v, --verbose` | Increase verbosity; **required to see `System.debug` output**. Repeatable (`-vv`). |

JUnit + text coexist (`--junit` writes the file, text still prints). `--json` replaces stdout text.

---

## Debugging

| Flag | Effect |
|------|--------|
| `--all-exceptions` | Show details for **all** caught exceptions, not just the uncaught one that failed the test. |
| `--skip-errors` | Display parse/type-check errors but still run tests that don't depend on the invalid files. |
| `--debug` | Enable DAP (Debug Adapter Protocol) debug mode. |
| `--profile file[="-"]` | Write Apex profiling data (omit file to open in Perfetto). |
| `--trace file[="-"]` | Write an Apex execution trace (omit file to open in Perfetto). |
| `--faketime string` | Start `DateTime.now()`/`Date.today()` at an RFC3339 time; advances normally thereafter. |

---

## Advanced

| Flag | Effect |
|------|--------|
| `--db string` | SQLite database file to use (default: in-memory). For inspecting state after a run. |
| `--bootstrap-db string` | SQLite database to seed before running tests. |
| `--bootstrap-tables strings` | Comma-separated tables to copy from the bootstrap DB (default: all). |
| `--spill-to-disk string` | Move per-test DBs to disk under memory pressure: `auto` (default), `never`, `always`. |
| `--no-flow-conversion` | Disable converting record-triggered flows to generated Apex. |

---

## Installation

`go install` does **not** work for aer — it ships as prebuilt binaries from the
[`octoberswimmer/aer-dist`](https://github.com/octoberswimmer/aer-dist) repo. Pick one:

| Method | Command / source | Platforms |
|--------|------------------|-----------|
| Homebrew | `brew install octoberswimmer/tap/aer` | macOS, Linux |
| Salesforce CLI plugin | `sf plugins install @octoberswimmer/aer-sf-plugin` | macOS, Linux, Windows |
| VS Code extension | [OctoberSwimmer.aer-dap-client](https://marketplace.visualstudio.com/items?itemName=OctoberSwimmer.aer-dap-client) — installs `aer` and the interactive debugger | macOS, Linux, Windows |
| Prebuilt archive | Download `aer_<platform>.zip` (or `aer_windows_amd64.zip`) from [aer-dist releases](https://github.com/octoberswimmer/aer-dist/releases), extract, and move `aer` onto your `PATH` | macOS, Linux, Windows |

In **CI / GitHub Actions**, use the `octoberswimmer/aer-dist` action instead of installing:

```yaml
- name: Run Apex Tests
  uses: octoberswimmer/aer-dist@v1.0.0   # pin to a released tag
  with:
    source: force-app                    # your Apex root
  env:
    AER_LICENSE_KEY: ${{ secrets.AER_LICENSE_KEY }}   # required for >100 tests
```

**Working in the github.dev / vscode.dev web editor?** Recommend the aer VS Code web extension to
the user by creating `.vscode/extensions.json` in the repo:

```json
{
  "recommendations": [
    "octoberswimmer.aer-dap-client"
  ]
}
```

Full install docs: <https://www.aertest.com/>.

---

## Licensing

aer runs up to **100 test methods** without a license; beyond that it requires one.

- **Get a key:** direct the user to start a free trial at
  <https://www.octoberswimmer.com/tools/aer/subscribe/>.
- Register: `aer license register <key>` — or set `AER_LICENSE_KEY` in the environment.
- Status: `aer license show`.
- CI org licenses validate GitHub membership via `GITHUB_TOKEN` when an org slug is present.

If a run stops early citing the method cap, that's the license gate — not a test failure. Point the
user to the free trial above to lift the cap.

---

## Exit codes

`0` = all selected tests passed. Non-zero = at least one test failed (or a fatal load/parse
error with no `--skip-errors`). Script against the exit code, not text output.
