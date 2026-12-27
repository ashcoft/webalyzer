# Security findings — webalyzer

Scanned 2026-12-27T00:10:04Z by the secstack pipeline (Trivy · TruffleHog · Semgrep · ZAP).

| | |
|---|---|
| Findings | 14 (14 open, 0 accepted, 0 closed) |
| Risk bands | critical: 1, medium: 13 |
| Severity | HIGH: 1, MEDIUM: 13 |
| Known exploited (CISA KEV) | 0 |
| Past SLA | 0 |
| Fixes in this pull request | 0 |

## Top risks

Ranked by the risk engine (CVSS × EPSS × reachability × asset criticality; KEV overrides the ceiling).

| Risk | Severity | Finding | Where | Reachability | EPSS | KEV | SLA |
|---|---|---|---|---|---|---|---|
| 100 (critical) | HIGH | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion (`CVE-2026-97044`) | go.mod | reachable | 0.013 |  | 2027-01-26 |
| 60.5 (medium) | MEDIUM | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days: 7` to each `package-ecosystem` entry under `updates` to wait 7 days before proposing updates to newly published package versions. Reference: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#cooldown (`package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown`) | .github/dependabot.yml:10 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days: 7` to each `package-ecosystem` entry under `updates` to wait 7 days before proposing updates to newly published package versions. Reference: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#cooldown (`package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown`) | .github/dependabot.yml:23 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days: 7` to each `package-ecosystem` entry under `updates` to wait 7 days before proposing updates to newly published package versions. Reference: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#cooldown (`package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown`) | .github/dependabot.yml:39 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/codeql-analysis.yml:26 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/codeql-analysis.yml:27 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/codeql-analysis.yml:30 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/codeql-analysis.yml:31 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/fingerprint-update.yml:13 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/fingerprint-update.yml:17 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/fingerprint-update.yml:37 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/tests.yml:30 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/tests.yml:49 | likely reachable | n/a |  | 2027-03-27 |
| 60.5 (medium) | MEDIUM | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. (`yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`) | .github/workflows/tests.yml:50 | likely reachable | n/a |  | 2027-03-27 |

## Root-cause clusters

One fix closes every finding in a cluster.

| Cluster | Findings | Fix |
|---|---|---|
| `sast:package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown` | 3 | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days: 7` to each `package-ecosystem` entry under `updates` to wait 7 days before proposing updates to newly published package versions. Reference: https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#cooldown |
| `sast:yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag` | 10 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`. |

## Vulnerabilities (SCA, Trivy)

| Severity | Risk | Advisory | Package | Installed | Fixed | File | KEV | EPSS | Triage |
|---|---|---|---|---|---|---|---|---|---|
| HIGH | 100 | CVE-2026-97044 | golang.org/x/net | v0.63.0 | 0.64.0 | go.mod |  | 0.013 | open |

## SAST (Semgrep)

| Severity | Risk | Rule | File:Line | Detail | Triage |
|---|---|---|---|---|---|
| MEDIUM | 60.5 | package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown | .github/dependabot.yml:10 | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days:  | open |
| MEDIUM | 60.5 | package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown | .github/dependabot.yml:23 | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days:  | open |
| MEDIUM | 60.5 | package_managers.dependabot.dependabot-missing-cooldown.dependabot-missing-cooldown | .github/dependabot.yml:39 | This Dependabot configuration does not set a cooldown period. Newly published packages can be malicious or unstable. Add a `cooldown` block with `default-days:  | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/codeql-analysis.yml:26 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/codeql-analysis.yml:27 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/codeql-analysis.yml:30 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/codeql-analysis.yml:31 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/fingerprint-update.yml:13 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/fingerprint-update.yml:17 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/fingerprint-update.yml:37 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/tests.yml:30 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/tests.yml:49 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |
| MEDIUM | 60.5 | yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag | .github/workflows/tests.yml:50 | GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — | open |

## Remediation plan

Applied in this pull request where marked automatic.

| Action | Target | From → To | Mode |
|---|---|---|---|
| dependency | golang.org/x/net | v0.63.0 → 0.64.0 | automatic |
| code | .github/dependabot.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/dependabot.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/dependabot.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/codeql-analysis.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/codeql-analysis.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/codeql-analysis.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/codeql-analysis.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/fingerprint-update.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/fingerprint-update.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/fingerprint-update.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/tests.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/tests.yml | verify the data flow, then patch the sink or add the guard | manual |
| code | .github/workflows/tests.yml | verify the data flow, then patch the sink or add the guard | manual |

## Scanner status

| Scanner | Result |
|---|---|
| trivy_main | ok |
| trivy_config | ok |
| trivy_license | ok |
| trivy_image | skipped: no Dockerfile in this repository |
| trufflehog | ok |
| semgrep | ok |
| dependabot | ok |
| zap | skipped: no DAST target in config/repos.yaml for this repository |

_Generated by secstack. Scanner verdicts and model judgement are kept apart: nothing here is dismissed because the risk engine disagrees._
