# Scan types

The types of security scan a project considers, what each one finds, and what it can't see.

A project decides on every type below, and [Running scans](running-scans.md) says what that
decision records. Products that do each one are in [Example solutions](scan-solutions.md).

| Type | Looks at | Finds | Can't see |
|---|---|---|---|
| **SAST** | Source code | Injection, missing authorization, unsafe patterns | How the application is configured and deployed |
| **DAST, passive** | The running application's responses to ordinary requests | Missing headers, unsafe cookies, leaked detail in errors | Anything that shows only under attack |
| **DAST, active** | The running application's responses to attack payloads | Injection and broken input handling that can be exploited | Pages and endpoints it was never pointed at, and why the code fails |
| **Cloud resource** | The live cloud account | Public storage, broad roles, missing encryption or logging, drift from the infrastructure code | Flaws in the application running there |
| **Secret** | The repository and its whole git history | Committed credentials | Credentials leaked anywhere else, or in a format it has no pattern for |
| **Dependency (SCA)** | Lockfiles | Packages known to be vulnerable or malicious | Flaws nobody has published, and often whether the vulnerable code is ever called |
| **Infrastructure as code** | Bicep, Terraform, Dockerfiles | Misconfiguration before it is deployed | Changes made by hand in the live account |
| **Container image** | Built images | Vulnerable OS packages, and layers no lockfile lists | Flaws in the project's own code |
| **CI/CD pipeline** | Workflow files and repository settings | Unpinned actions, script injection, over-broad tokens | What a pinned action does once it runs |
| **External surface** | Every internet-facing host, seen from outside | Forgotten hosts, dangling DNS, weak TLS, open ports, ways around the access proxy | Anything behind a login |
| **AI application** | Features that call a model | Prompt injection, data leakage, excessive agency, unbounded consumption | Flaws in the ordinary code around the model |

**AI application is conditional.** It applies only where the project has a feature that calls
a model. Every other type is considered by every project, and one with no target, such as
container image in a project that builds none, is recorded as not used for that reason.

A manual penetration test is not a scan type: a person's judgement drives it, and no scan
here stands in for one.

## Why SAST and DAST are not enough

The [OWASP Top 10:2025](https://top10.owasp.org/2025/0x00_2025-Introduction) ranks Security
Misconfiguration second and Software Supply Chain Failures third. Scanning the code and the
running application covers little of either. The cloud resource, infrastructure-as-code and
external surface scans look for the first; the dependency, container image and CI/CD
pipeline scans look for the second.

Model features have risks of their own, which OWASP lists separately for
[LLM applications](https://genai.owasp.org/top-10-for-llm-applications-2026/) and
[agentic applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/).

## Broken access control needs the project's own cases

Broken Access Control is first in that Top 10, and generic scanners often miss it. A
response carrying another customer's record looks like any other successful response, and
only the project knows whose record it was. A project with user accounts adds its own DAST
cases, in which one test account requests another's records and is refused.

## Pairs that look alike

- **Passive and active DAST** are decided separately, because their risk differs. Passive
  observes what the application returns; active sends attack payloads, which can change or
  destroy data, so the environment it may run in is limited by
  [Running scans](running-scans.md#safety-limits).
- **Infrastructure as code and cloud resource** don't replace each other. One reads what is
  meant to be deployed, the other what is. A setting changed by hand in a portal shows only
  in the second.
- **Dependency and container image** overlap on application packages, but only the image
  scan sees what the base image brought in.
- **External surface and passive DAST** both look from outside. DAST starts from one
  application the project already knows about; external surface starts from every host the
  project owns, which is how it finds the one everybody forgot.
