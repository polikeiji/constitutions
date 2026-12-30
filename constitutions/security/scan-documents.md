# Scan documents

What a project writes down about each security scan it uses: what it costs, how long it
takes, and how to run it.

## Where they live

Security is a top-level folder of the documentation tree, in the flat shape and the
[grouped](../documentation/tree-shape-grouped.md) one alike:

```text
docs/security/
    README.md                          (every scan type: used or not, solution, frequency, last run)
    sast.md                            (one document per scan type in use)
    dast.md
    cloud-resources.md
    findings.md                        (how findings are handled, where the types share it)
    scan-reports/
        README.md                      (every report, newest first)
        2026-12-30-123-dast.html
```

`README.md` has a row for every type in [Scan types](scan-types.md), including those not used,
because this table is where the decision [Running scans](running-scans.md) requires is
recorded. A row for a type in use links its document, which carries the reasons, and its
latest report. A row for a type not used gives the reason in the row, since it has no document:

```markdown
| Type | Decision | Solution | Frequency | Last run |
|---|---|---|---|---|
| [DAST, active](dast.md) | Used | ZAP API scan | After a batch of releases | [2026-12-30](scan-reports/2026-12-30-123-dast.html) |
| Container image | Not used: the project builds no images | — | — | — |
```

Passive and active DAST have a row each and share `dast.md`. A type that runs only as a gate
has no report, so its last run links the pipeline.

## What a scan document carries

Every scan type in use has one document, with these six sections:

1. **What it covers** — the target, the checks, and what it doesn't cover. The gap is the
   part a reader can't work out from a clean result.
2. **The solution and the frequency**, with the reason for each. Where an ADR holds the
   reasoning, the document links it.
3. **Cost estimate** — licence or subscription, compute and CI minutes, cloud charges the
   scan causes, and model tokens or plan allowance for an agent-driven scan. It shows what it
   was worked out from, and its date. A free scan says it is free, because a blank reads as a
   cost nobody looked up.
4. **Time estimate** — how long the run takes and, separately, how long a person spends
   starting it and reading the results. The second is usually what decides whether a scan
   keeps being run.
5. **How to execute it** — prerequisites, the access needed, the exact commands or the
   workflow to dispatch, the [safety limits](running-scans.md#safety-limits) that apply, and
   how to stop it. Someone who has never run the scan can run it from this section, and can
   end it when it misbehaves.
6. **How findings are handled** — the severity scale, which severities get a ticket, and who
   is told first about an urgent one. Where every type shares these, they live once in
   `findings.md` and each document links it. They stay out of `README.md`, which
   [indexes and doesn't explain](../documentation/file-organization.md).

> **Cost estimate** — free licence; about 40 CI minutes a run, within the plan's included
> minutes. Worked out from the run of 2026-12-30.

not

> **Cost estimate** — low.

## Kept true by each run

After each run, the estimates are compared with the actual time and cost in the
[report](scan-reports.md), and corrected when they are clearly off. An estimate no run has
checked says so.
