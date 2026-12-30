# Example solutions

Products that do each type of scan in [Scan types](scan-types.md).

**These are examples, not a default set.** Each project chooses from its own tech stack, and
a product missing from the table is not ruled out. What the choice records is in
[Running scans](running-scans.md).

Checked: 2026-12-30.

| Type | Examples |
|---|---|
| SAST | [Semgrep](https://github.com/semgrep/semgrep), [Opengrep](https://github.com/opengrep/opengrep), [CodeQL](https://github.com/github/codeql); agent-driven review, such as Anthropic's [`claude-security`](https://claude.com/plugins/claude-security) plugin (in beta) |
| DAST, passive | [ZAP baseline scan](https://www.zaproxy.org/docs/docker/baseline-scan/) |
| DAST, active | [ZAP API scan](https://www.zaproxy.org/docs/docker/api-scan/), [Schemathesis](https://github.com/schemathesis/schemathesis), [Nuclei](https://github.com/projectdiscovery/nuclei); commercial: [StackHawk](https://docs.stackhawk.com/), [NightVision](https://docs.nightviz.ai/), [AWS Continuum](https://aws.amazon.com/security-agent/) (formerly AWS Security Agent) |
| Cloud resource | [Prowler](https://github.com/prowler-cloud/prowler), [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) |
| Secret | [Gitleaks](https://github.com/gitleaks/gitleaks), [TruffleHog](https://github.com/trufflesecurity/trufflehog) |
| Dependency (SCA) | [OSV-Scanner](https://github.com/google/osv-scanner), [Grype](https://github.com/anchore/grype), alerts from [Dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) or [Renovate](https://github.com/renovatebot/renovate) |
| Infrastructure as code | [Checkov](https://github.com/bridgecrewio/checkov), [PSRule for Azure](https://github.com/Azure/PSRule.Rules.Azure), [Trivy](https://github.com/aquasecurity/trivy) |
| Container image | [Grype](https://github.com/anchore/grype), [Trivy](https://github.com/aquasecurity/trivy) |
| CI/CD pipeline | [zizmor](https://github.com/zizmorcore/zizmor), [OpenSSF Scorecard](https://github.com/ossf/scorecard) |
| External surface | A read-only checklist run with `curl`, `dig`, `openssl` and `nmap`; certificate-transparency logs, which list the hosts certificates were issued for |
| AI application | [garak](https://github.com/NVIDIA/garak), [promptfoo](https://github.com/promptfoo/promptfoo), [PyRIT](https://github.com/microsoft/PyRIT) |

## Before choosing one

- **The two ZAP scans are different modes.** The baseline scan crawls the site and makes no
  attacks. The API scan runs an active scan unless it is passed `-S`, so it falls under the
  active DAST limit in [Running scans](running-scans.md#safety-limits).
- **ZAP's API scan and Schemathesis start from an API description**, such as an OpenAPI
  document. An endpoint missing from the document is not scanned.
- **Defender for Cloud has a free and a paid posture plan.** Foundational CSPM costs nothing;
  Defender CSPM is billed by resource.
- **Trivy was compromised in March 2026.** It is maintained and stays on the list, and that
  incident is the reason for the pinning rule in
  [Running scans](running-scans.md#safety-limits).

## Keeping the table current

A refresh confirms that each product is still maintained and still does what its row says,
drops those that don't, and changes the date. A date changed without that check is worse
than an old one, because it vouches for something nobody looked at.
