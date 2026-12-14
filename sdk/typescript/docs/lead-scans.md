# Check alerts during a Standard scan

Two applications use the same vulnerable decoder. One decodes only bundled
assets. The other accepts user uploads. Can an attacker reach the flaw?

Use `--include-dependencies` to investigate that question alongside a local
Standard scan. If you already have alerts, pass a SARIF file with `--leads`.
A separate team checks the alerts while Standard reviews the application.

## Choose a workflow

| Goal                                                           | Command                              |
| -------------------------------------------------------------- | ------------------------------------ |
| Find bugs across the application                               | `cs scan .`                          |
| Check [dependencies with local source](#prepare-local-source)  | `cs scan . --include-dependencies`   |
| Investigate alerts in a [SARIF report](#review-a-sarif-report) | `cs scan . --leads ../results.sarif` |

For a verdict on one advisory, use [`cs exploitability check`](dependency-exploitability.md).

You can combine both flags and repeat `--leads` for additional SARIF files.
To reuse the same inputs, save them in
[`scan.inputs`](https://github.com/openai/codex-security/blob/main/docs/project-configuration.md#settings). A dry run
previews SARIF paths, hashes and active alert counts offline. Dependency
checks stay pending until you run the scan.

```sh
cs scan . --include-dependencies --leads ../results.sarif --dry-run --json
```

## Run both reviews in parallel

With usable alerts, Standard gets its usual prompt and one extra tool,
`announce_review_team_size`. The coordinator sends its planned worker
count to the SDK and continues reviewing the application. Only the Leads
team sees the alerts. It runs in a separate session with the same scope
and exclusions, without plugins, apps, web search or the scan workbench.

If Standard skips the announcement, the SDK counts the workers it has
seen when the coordinator first reports a reviewed file, or when Standard
finishes if it never reports progress. The SDK warns when it uses this count.

For dependency alerts, Leads also waits for Standard's first available
threat model. It uses the model to decide which packages to investigate
first. If Standard finishes without a readable model, the SDK warns and
starts the review without it. A SARIF-only review can start as soon as the
worker count is available. The original investigation deadline still applies.

If no alerts are usable, Standard runs as usual.

### Size the Leads team

`--lead-workers` sets a whole percentage across all inputs (default `20%`).
Count the initial Standard workers, including the independent reviewer
and excluding the Standard coordinator. Multiply by the percentage and
round to the nearest integer, with halves rounded up.

**The Leads coordinator counts as the first extra reviewer.** It reviews
usable alerts even when the count is zero. It can launch workers if there
are enough distinct leads and available slots.

| Standard workers | `--lead-workers` | Leads team                             |
| ---------------: | ---------------: | -------------------------------------- |
|               10 |            `20%` | Coordinator + 1 worker                 |
|                3 |            `50%` | Coordinator + 1 worker (1.5 rounds up) |
|                2 |            `20%` | Coordinator alone (0.4 rounds to zero) |
|               10 |             `0%` | Coordinator alone                      |

To skip Leads, omit the alert flags and corresponding project settings.
Setup, both reviews and matching share `--max-cost`. The
[investigation allowance](cli.md#set-investigation-time) starts after setup.

## Match dependency advisories

`--include-dependencies` checks installed and vendored packages in the
checkout. The SDK builds the inventory without a model. It searches
hidden and Git-ignored directories, skips excluded paths and doesn't
follow directory links. A lockfile or a dependency declaration in the
application's manifest is insufficient, even with an exact version.

For example, an application might request `decoder@^2.0.0`. If the
installed decoder's `package.json` says `2.3.1` and a nested copy says
`2.4.0`, the SDK checks both versions against OSV. It counts multiple
copies of the same release once.

The SDK recognizes these forms of package metadata.

- **npm** — `package.json` in `node_modules` or `vendor`, including
  scoped packages and nested copies.
- **PyPI** — `METADATA` in `*.dist-info` or `*.egg-info`, and
  `PKG-INFO` in `*.egg-info`.
- **Go** — versioned modules in `vendor/modules.txt` with at least one
  vendored package.
- **crates.io** — `Cargo.toml` in vendored crates or a local
  `registry/src` tree.
- **Maven** — `pom.xml` under `vendor` or `.m2/repository`, and
  `pom.properties` under `META-INF/maven`, including inside JARs.

Packages with missing or unrecognized metadata can go undetected.
The scanner includes active OSV advisories for each affected release
at every severity, including unrated entries. A Moderate advisory for
a decoder on a public upload path can matter more to your application
than a Critical advisory in a tool used only during development.

The scanner downloads public archives by ecosystem from
`osv-vulnerabilities.storage.googleapis.com` and matches versions locally.
It sends no package names or versions to OSV and never installs or downloads
packages. An unavailable archive stops the scan. To use alerts you already
have, run `cs scan . --leads ../results.sarif` without `--include-dependencies`.

### Prepare local source

Keep source for the installed releases in the checkout. For example, a
JAR can identify a release, but the agent also needs readable source for
that release. The agent looks for implementation files only for versions
that matched an advisory.

The CLI reports how many distinct versions it found, how many matched
and how many matches have readable source. If it found no packages,
check that the checkout contains the installed dependencies or
[supply a SARIF report](#review-a-sarif-report).

By default, the scan warns and skips matches without usable source.
To stop before Standard if any match lacks source, run

```sh
cs scan . --include-dependencies --on-lead-resolution-failure=fail
```

The SDK verifies that the selected file is readable, inside the checkout
and outside excluded paths. It relies on the agent to identify the correct
implementation. Reviewers check which copy the application calls and cite
lines in **both the in-scope caller and the affected implementation**.
They trace attacker-controlled input through the caller's options and
guards to the advisory's trigger.

For the decoder, could a small upload exhaust memory despite size limits
and cleanup? If the upload handlers are in `src/uploads`, focus both
reviews there.

```sh
cs scan . --path src/uploads --include-dependencies
```

### How Leads prioritizes dependencies

The coordinator uses the repository's threat model to identify the
application's most security-critical paths. It checks which dependencies
those paths actually call and prioritizes their advisories when assigning
work. The model guides the order of review. It does not exclude alerts.
More matches can increase token use even with the same worker allowance.

For dependency leads with CVEs, the scanner downloads the previous UTC
day's [FIRST EPSS file](https://github.com/empiricalsec/epss_scores)
from `raw.githubusercontent.com` and matches CVEs locally.
[EPSS](https://www.first.org/epss/data) estimates the chance of exploitation
in the wild over 30 days. It breaks ties between similarly exposed,
reachable paths. Low or unavailable scores never exclude alerts.

## Review a SARIF report

Supply a self-contained SARIF 2.1.0 report from a [previous scan](cli.md#export-findings)
or another scanner such as [OSV-Scanner](https://google.github.io/osv-scanner/output/#sarif).

```sh
osv-scanner scan -r --format sarif --output-file ../results.sarif .
cs scan . --leads ../results.sarif
```

OSV-Scanner can exit with code `1` when it finds vulnerabilities. Check
that it wrote the file. Keep it outside the checkout so Standard cannot
encounter it as repository content. A SARIF-only scan uses your configured
model and skips dependency setup, including OSV and EPSS downloads.

Reviewers check whether scoped code can trigger active `fail` (default)
or `review` results at any severity. The scanner skips absent results and
accepted suppressions. Malformed JSON and unsupported SARIF versions
stop the scan. Rules, metadata and embedded code can reach your model
provider.
Try the [example with two callers](https://github.com/openai/codex-security/blob/main/evals/lead-scan/README.md).

## Read the combined report

**The SDK appends findings to Standard's draft.** It checks that each
proposal cites an active alert and includes inline code evidence.
After applying scope, it groups proposals with the same rule, source ranges,
control anchor and instance. A matching title alone is insufficient.

If a remaining proposal shares a file with a Standard finding, the SDK
reuses its [read-only matcher](cli.md#matching-saved-scans) in one fresh
model turn without tools. It asks whether the findings describe the same
broken control and need the same fix. Two callers of one library can
expose different bugs. If matching fails, the SDK warns and keeps the
findings separate.

An interrupted write can leave a saved checkpoint ahead of the draft.
If they disagree, the SDK warns and skips the append so Standard can
recover its work. With custom validation enabled, the scan stops before
validating a stale draft.

- **New issue.** The SDK appends the finding to `findings.json` with
  `provenance.lead`.
- **Existing issue.** The original record stays intact. The SDK lists
  the supporting alert under **Corroborating alerts** in `report.md`
  and in `scan.extensions.corroboratingLeads` in `scan-manifest.json`,
  keyed by `findingId`.

Each citation includes the staged report name, original zero-based `run`
and `result`, and alert `ruleId` (`null` if absent). Supplied SARIF includes
the file's `sha256`. Use that digest to identify the original report.
For automatic OSV leads, the citation keeps the `package`, advisory
`ruleId` and matched `versions` with local source. Read the finding to
see which release the application actually calls.
The staged report is temporary. The finding's own `ruleId` names the
vulnerability family.

```sh
jq '.findings[] | select(.provenance.lead) | {title, lead: .provenance.lead}' findings.json
jq '.scan.extensions.corroboratingLeads // {}' scan-manifest.json
```

[Custom validation](cli.md#custom-validation), if requested, can revise or
dismiss either team's findings before sealing. Matching can miss duplicates,
and an unreported alert is inconclusive. See the
[benchmark results and limitations](https://github.com/openai/codex-security/blob/main/evals/lead-scan/RESULTS.md).

[Resume](cli.md#resuming-an-interrupted-scan) keeps the deadline and
checks SARIF hashes. If OSV is unavailable during resume, retry the same
command when service returns. Start a new scan to switch to a SARIF file
or if local dependency files changed.
