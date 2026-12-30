# Scan reports

The HTML report every scan run leaves behind: what it carries, what stays out of it, and how
the history is kept.

## When a report is required

Every **scan run** leaves one report. A run that finds nothing leaves one too, because the
record is that the scan ran.

A **gate** leaves none. Its result is the pipeline run, and a report per pull request would
bury the ones worth reading. A project that wants a history from a type it runs as a gate
also schedules a full scan run of it. [Running scans](running-scans.md) has the difference
between the two.

## What a report carries

A report is a single self-contained `.html` file, with its styles and images inlined and no
external references, for the reasons in
[UI test reports](../documentation/ui-test-reports.md). It carries:

- the date the scan ran, its type, the ticket, and who or what ran it;
- the target, and the commit or deployed version scanned;
- the solution, its version and its settings, and the model for an agent-driven scan;
- the actual time and cost, beside the estimate in the [scan document](scan-documents.md);
- what was covered, and what was skipped or failed;
- the findings by severity, each with where it is, its impact, the recommended fix, and its
  ticket;
- what changed since the previous report of the same type: fixed, still open, new.

The skipped and failed parts matter most in a report with no findings. A scan that couldn't
log in finds nothing either, and only that line tells the two apart.

## Keeping the history

Reports live in `security/scan-reports/`, in one flat folder. A folder per type would be a
third level, which [file-organization.md](../documentation/file-organization.md) rule 5
doesn't allow, so the type goes in the file name instead:

```text
YYYY-MM-DD-<ticket>-<type>.html
2026-12-30-123-dast.html
```

- The date is the day the scan ran, and the type is the name of its scan document.
- Each report is listed in `scan-reports/README.md` in the commit that adds it, newest first,
  with its finding counts by severity. The last-run cell in `security/README.md` changes in
  that same commit.
- **A report is never edited or deleted after it merges.** It says what was true on its date.
  A fix is recorded in the next report, under what changed. The one exception is removing
  what should never have been in it, under [What stays out](#what-stays-out).
- Machine output such as SARIF or JSON isn't committed. The report is the record.

**There is no retrofit.** Reports written before a project adopts these rules keep their
original format and move to `scan-reports/` unchanged. Rewriting one would put a new
document under an old date.

## What stays out

No secret, token, cookie, personal data or step-by-step exploit appears in a report. A
finding names where a credential was found and what kind it is, never its value. This is
checked before the merge, because git history keeps whatever was merged.

Where one of these is found in a merged report, it is removed and nothing else changes. The
report's row in `scan-reports/README.md` records the date and what kind of thing was removed.
A secret is also rotated, since removing it from the file leaves it in the history.

## Never published publicly

**Reports are published only on a site behind access control, from a private repository.** An
open finding on a public page is a guide for an attacker. Both halves are needed: a report
committed to a public repository is published there, whatever protects the docs site.

A project with a public repository or a public site keeps its reports in a private place, and
its `security/README.md` says that they are held elsewhere, with the last-run cell giving the
date and no link. The tickets for open findings
follow the reports, since a public issue describing one gives away the same thing.
