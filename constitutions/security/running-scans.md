# Running scans

What a project decides about each type of security scan, and the safety limits every run
stays inside.

## A decision for every type

For every type in [Scan types](scan-types.md), the project's documentation records one of
two things:

- **used** — the solution, the target and the frequency, with the reason for each; or
- **not used** — with the reason.

A type is never left out silently. A type nobody considered and a type that was ruled out
look the same to a later reader unless the second one is written down.

> **Container image** — not used: the project builds no images; the host runs its functions
> from source.

not

> *(no entry for container images)*

[Example solutions](scan-solutions.md) lists products for each type. A choice between
solutions is recorded in an [ADR](../adrs/README.md) where it costs money, sends source code
to a third party, or is hard to reverse.

An agent-driven review is nondeterministic: two runs over the same code can report different
findings. It complements a rule-based scanner and doesn't replace one.

## Frequency

These rules set no frequency, because the right one differs by project and by type. The
project chooses it from:

- its budget;
- how often it releases;
- the data it holds;
- how exposed the target is;
- how long a run takes, counting the time a person spends reading the results.

A frequency can be a trigger instead of an interval: *after a batch of releases*, or *when a
new host goes live*. A trigger suits a target that changes in bursts, where a monthly run
would scan the same thing twice and then miss the week it changed.

## Gates and scan runs

A scan takes one of two forms:

- a **gate** is run by a pipeline on every change, and blocks the merge on a finding;
- a **scan run** covers a whole target, at the frequency the project chose.

Which gates a repository carries is defined in
[The pipeline set](../ci-cd/pipeline-set.md), and how they block in
[Writing a workflow](../ci-cd/writing-a-workflow.md). One type can take both forms. A gate
checks what a change brings in, so it says nothing about what was there before it was
switched on, or about a vulnerability published since the last change.

## Safety limits

1. **A target is one the project owns or has written permission to test.** A host run by a
   supplier is the supplier's, even under the project's domain name, and a cloud provider's
   testing policy still applies to the project's own account.
2. **Active DAST runs only against a disposable environment holding test data, never
   production.** Its payloads write, delete and send.
3. **Paid or metered calls are stubbed in that environment**, model APIs among them, since a
   scanner repeats a request thousands of times. An AI application scan whose target is the
   model itself can't stub it, so it runs under a spending cap set before it starts.
4. **A scan of production is read-only and rate-limited, and stops at the first proof of a
   finding.** One record read shows that records can be read; a second one only adds to the
   exposure.
5. **Credentials given to a scanner are read-only and scoped to its target.** A test account
   used by active DAST needs to write, and exists only in the disposable environment.
6. **A scanner the project runs is pinned to a commit SHA, a digest or a checksum**, never to
   a tag, and so is whatever it downloads to run. A scanner is itself a supply-chain risk,
   because it runs with access to what it scans. In March 2026 attackers published malicious
   Trivy releases and moved the version tags of its GitHub Actions to code that stole
   credentials
   ([CVE-2026-33634](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)).
   Some projects that had pinned the action were still exposed, because the pinned commit
   fetched a second action by tag. For a scanner's action this replaces the major-version pin
   [Writing a workflow](../ci-cd/writing-a-workflow.md) gives other actions, since a major
   version is a tag that can be moved the same way. A hosted scanner can't be pinned, so what
   limits it is the access it is given.
7. **Where a solution sends code or findings to a third party, the project records what is
   sent and to whom.** A list of unfixed findings is as sensitive as the code.
