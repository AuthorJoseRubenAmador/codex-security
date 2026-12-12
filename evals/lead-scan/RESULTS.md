# What does a second review add?

A dependency alert names a vulnerable version. An application owner
needs to know whether a user can trigger the flaw through a real call
site. Can a separate team use those alerts to find bugs that ordinary
review misses?

## Source review on an earlier prototype

We ran each setting once on the same 15 applications, with local
dependency sources and fixed OSV and EPSS data. These 75 scans used
the default reasoning effort with no benchmark time or cost cap. The
prototype used a model to locate dependencies. The current
[`--include-dependencies` workflow](../../sdk/typescript/docs/lead-scans.md#match-dependency-advisories)
reads installed and vendored package metadata directly.

Two reviewers independently checked anonymized reports against source.
Both had to agree that the application could trigger the issue. We
counted duplicate reports once per scan. Severity came from the scanner.

| Setting | Ordinary | Added by Leads | Total | High or critical | Estimated cost change |
| --- | ---: | ---: | ---: | ---: | ---: |
| Upstream Standard | 75 | 0 | 75 | 39 | +11.3% |
| Prototype Standard | 84 | 0 | 84 | 48 | Baseline |
| Leads +20% | 80 | 22 | 102 | 56 | +9.6% |
| Leads +50% | 57 | 17 | 74 | 48 | +36.8% |
| Leads +100% | 82 | 26 | 108 | 65 | +41.7% |

At 20%, the extra team added 22 issues across 10 of 15 applications.
The overall gain over a separate Standard scan was 18 because the
ordinary team found four fewer issues. At 50%, the extra team added
17 issues, yet the total fell below Standard. Each setting started a
fresh scan, so ordinary findings can vary.

These counts measure source support. We did not reproduce exploits in
this comparison. One run per application leaves considerable uncertainty.
Cost changes use the lower estimate for recorded usage relative to
prototype Standard. Some usage records were incomplete.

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
