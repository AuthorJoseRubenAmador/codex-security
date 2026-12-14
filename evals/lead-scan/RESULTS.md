# What does a second review add?

A dependency alert tells you which version you have. To decide whether
to act, you need to know who can trigger the bug through your application.
The [two-caller example](README.md) shows why the same alert can have
different consequences in two applications.

## Does advisory severity predict application impact?

We compared two ways to assign the same 20% Leads allowance. Both
started from installed packages and checked local source. The earlier
version kept High and Critical advisories, plus unrated entries with
affected functions. The new version considers every severity and uses
Standard's threat model to choose which application paths to investigate.

| Five scans per setting | Ordinary | Added | Added High or Critical | Total | Historical matches |
| --- | ---: | ---: | ---: | ---: | ---: |
| Earlier severity filter | 28 | 11 | 11 | 39 | 10 |
| All severities with the threat model | 28 | 20 | 13 | 48 | 7 |

Each setting ran once on the same five development apps. Both used eight
Leads reviewers in total. Eight distinct additions came from newly
eligible Moderate advisories and appeared nowhere else in this comparison.
Six of the nine additional findings came from one app. The earlier
version found more bugs on the frozen historical list.

Dependency work cost about 34% more. Total estimated cost fell 11% because
the ordinary teams happened to use fewer workers. A worker percentage
does not fix token use. This pilot changed both the filter and the review
instructions, so it cannot tell us which change helped more.

## What happened with installed packages and the earlier filter?

The [`--include-dependencies` workflow](../../sdk/typescript/docs/lead-scans.md#match-dependency-advisories)
reads installed and vendored package metadata. With a 20% worker
allowance, the extra team added **37 supported findings** across 30
scans. The merge preserved all 568 ordinary reports. The combined
scans scored **180 versus 163** for independent Standard runs, a 10%
gain at 23% higher estimated cost.

| Setting | Ordinary | Added | Total | High or critical | Distinct across runs |
| --- | ---: | ---: | ---: | ---: | ---: |
| Upstream Standard | 143 | 0 | 143 | 76 | 118 |
| Branch Standard | 163 | 0 | 163 | 83 | 143 |
| Leads +20% | 143 | 37 | 180 | 113 | 149 |

Why did 37 additions produce a gain of 17? The ordinary reviewers in
guided scans earned credit for 20 fewer issues than the independent
Standard scans. Each scan starts with a fresh plan.

Across both runs, 28 distinct issues appeared only in the extra team’s
credited findings. All 28 cited an advisory. Nine appeared in both runs.
Of the 28, 22 affected availability.

We ran the default twice on 15 apps and reused the corresponding
Standard controls. The first pass scored 96 at 20% and 95 at 50%,
versus 84 for Standard. We repeated only 20%, which scored 84 versus
79. Across both passes, the default led on 10 of 15 apps. The gain was
0.57 issues per scan (95% interval −1.20 to +2.07). The uncertainty
includes a decline.

We used these apps while developing the scanner. This follow-up changed
both package discovery and how reviewers pass along evidence. It cannot
isolate the effect of either change.

## What did five runs on the earlier prototype show?

The earlier prototype used a model to locate dependencies. Our main
comparison tested the default 20% worker allowance against Standard
on the same branch and on upstream. We ran each setting five times on
the same 15 apps. The estimates use replacement runs for the effort
differences below.

**The extra team found 46 distinct issues that no ordinary team received
credit for** in that comparison. Every one cited a dependency advisory.
Of the 41 absent from our historical reference list, 15 appeared in
multiple runs. Fourteen of those affected availability. An issue missing
from the list may already be publicly known.

We counted a bug once per scan to measure how much a user could expect
from one run. The default setting averaged **6.36 supported issues per
scan**, compared with **5.20 for Standard**. Counting each bug only once
across all five runs gave 278 distinct issues versus 253. The default
had fewer matches against the historical list, 142 versus 149.

### How much extra work is worthwhile?

We also tested 50% and 100%, for 375 completed scans across five settings.
**Added** counts supported issues absent from the same scan’s ordinary
report. Compare **Total** with a separate Standard scan to see how much
the whole report improved.

| Setting | Ordinary | Added | Total | High or critical | Estimated cost change |
| --- | ---: | ---: | ---: | ---: | ---: |
| Upstream Standard | 340 | 0 | 340 | 179 | +2.5% |
| Prototype Standard | 390 | 0 | 390 | 200 | Baseline |
| Leads +20% | 389 | 89 | 478 | 275 | +16.4% |
| Leads +50% | 353 | 95 | 448 | 264 | +33.9% |
| Leads +100% | 371 | 119 | 490 | 283 | +40.3% |

The 100% team added 30 more issues than the 20% team, but the final
reports differed by just 12 in total. Ordinary discovery varied across
runs. At 50%, the extra team added more than at 20% and the overall
score fell. We kept 20% as the default. We did not test whether the
same number of extra reviewers without alerts would do as well.

In the original three-setting comparison, upstream scored 339,
Standard scored 390 and 20% scored 477. When the reviewers grouped
duplicates across all five settings, the upstream and 20% totals each
rose by one. The count unique to the 20% team changed from 46 to 48.

### How reliable is the difference?

In the three-setting comparison, 20% led Standard on 13 of 15 apps.
We averaged the five runs within each app and resampled whole apps 5,000 times.
The gain was 1.16 issues per scan (95% interval +0.07 to +2.17).

Three scans used a lower reasoning effort for some validation work.
We retained the originals and used separate runs at the requested effort
in the table. Two affected the Standard controls on one app. The third
affected 100% on another app. We also retried nine failed scans.
Two checks show how these choices affect the three-setting comparison.

- Excluding the app with the two affected controls, 20% scored 441
  versus 365 across 14 apps (+1.09 per scan, interval −0.07 to +2.16).
- Giving zero credit to failed first attempts instead of counting their
  retries, 20% scored 454 versus 390 (+0.85, interval −0.23 to +1.84).

## How did we score the reports?

All settings used the same application snapshots, local dependency
sources and fixed OSV and EPSS data. Scans used the same model with
extra-high reasoning effort and no benchmark time or spending limit.
Two independent reviewers checked anonymized reports against source.
Both had to support the caller path and its consequences. We did not
run exploits. The scanner assigned severity. A separate check matched
reports against 261 historical issues, which cannot credit new discoveries.

Cost changes use the lower estimate for observed usage relative to
the same branch’s Standard runs. They exclude failed attempts. Some
usage records were incomplete. The percentages control the
[worker allowance](../../sdk/typescript/docs/lead-scans.md#size-the-leads-team).
Actual spend depends on the work each team does.

## Earlier sandbox evaluation

A separate experiment tested whether a sandbox could reproduce the
reported effects. It used a different prototype, scan budget and
grading method. Its scores cannot be compared directly with the table
above.

We selected 25 self-hostable applications with public source and a
commercial offering. Six use Python, six JavaScript, seven TypeScript
and six Java. We pinned each application and prepared local source for
its dependencies. Every setting sees the same files. The scanner warns
and skips alerts without usable source.

Five scans per application and setting give 625 scans. We shuffle the
order and hold the model, reasoning effort, advisory data, six-minute
investigation target and $12 estimated spending limit constant. Setup
and reporting take additional time. Actual usage can exceed the estimate.

- **Upstream** runs Standard on the base revision.
- **Standard** runs the same command on the prototype revision.
- **Leads** reviews dependency alerts. We test the default of 20% and
  two larger teams with `--lead-workers=50%` and `--lead-workers=100%`.
  The percentage sets a team allowance. The Leads coordinator counts as
  one reviewer, so small teams can have the same size at different settings.

A run with no usable alerts still counts. We make two comparisons.

1. **What did Leads contribute to this scan?** Save the ordinary team's
   draft before adding any findings. Finalize a copy through the same SDK
   and check every original finding against the combined report.
2. **Would another Standard scan do as well?** Compare the issues a
   second Standard scan and a guided scan each add to the first Standard
   report. Repeat for all 20 ordered pairs of different passes per application.

The first check catches changes during merging. It cannot tell us how
the ordinary team would have behaved without the tool that announces
its size. Independent runs help measure that difference.

### How a finding earns credit in the sandbox

We pool reports by application and hide the setting, pass, reviewer and
price. We group claims that share a broken control, attacker requirements
and consequence. A candidate can come from any report.

Each test runs application code in a fresh offline sandbox with synthetic
data. For example, two requests might differ only in which account owns
the requested object. The test must demonstrate the unauthorized effect
twice and show it absent in two matched controls.

Two independent model reviewers check whether the attacker can reach
the code and whether the test replaces any essential logic. A mock can
record a final outbound call. It cannot decide whether the application
authorizes that call. An outage test must show how a small input disrupts
another request or terminates the service. A callback error alone earns
no credit.

Both reviewers must agree on the demonstrated effect and the claims it
supports. This approach can miss real bugs that need a full deployment
or a sustained workload. The application set, reports and tests stay
private.

### Counting reproduced issues

Count each reproduced defect once per scan and once across all five
passes when measuring distinct discoveries. An alert that corroborates
an existing finding earns no additional point.

“New” means no ordinary review reported the issue in any setting or
pass. We exclude possible paraphrases in ordinary reports, even if they
were too vague to score. This comparison says nothing about prior
public knowledge.

The [two-account example](README.md) shows how the same vulnerable
release can expose data in one caller and keep it private in another.
See [when to use Leads](../../sdk/typescript/docs/lead-scans.md) for
setup and commands.
