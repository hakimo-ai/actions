# security-scan

Language-aware security scan: detects what's actually in the target repo and runs the matching open-source scanner, with no GitHub Advanced Security dependency.

## What it does

Auto-detects Python, Node/JS/TS, Rust, C#/.NET, and Dockerfile/Terraform/K8s manifests in the target repo, then runs the scanners that apply — no per-language configuration needed in the caller. Built around fully open-source tooling (Grype, Trivy, Semgrep) because the org does not have a GitHub Advanced Security license — this deliberately avoids CodeQL and never uploads SARIF to the Security tab.

## How it works

| Step | What happens |
|---|---|
| 1. Detect project languages | A `find`-based helper checks the target `path` for Python/Node/Rust/C# manifest files and IaC markers (`Dockerfile`, `*.tf`, `kustomization.y*ml`), and sets a boolean per language plus a combined `sast` flag (true if any of Python/Node/Rust/C# is present). |
| 2. Map severity threshold | Converts the single `severity-cutoff` input into the uppercase, comma-separated list Trivy expects (Grype takes the same value directly), and separately into a ready-to-use, repeated `--severity` flag string for Semgrep's own `ERROR`/`WARNING`/`INFO` levels — Semgrep previously ran fully unfiltered regardless of `severity-cutoff`. Semgrep only has 3 native levels against our 5-level scale, so `critical`/`high` both collapse to `ERROR`-only and `low`/`negligible` both collapse to everything, same collapsing pattern as Trivy's own mapping. |
| 3. Run Grype | `anchore/scan-action` in path-scan mode by default — dependency CVEs. Auto-detects Python, npm/yarn, Cargo, and NuGet manifests via Syft's catalogers, but a plain `requirements.txt` with unresolved/range versions is often invisible to it. When `image` is set, scans that container image instead (installed site-packages, base OS layer included) - configures AWS credentials and logs into ECR first if the image is in a private registry. Trivy and Semgrep are unaffected either way; they always scan `path` - IaC misconfig, secrets, and SAST are about source, not the built image. Matches the tool already used for image scanning in this org's release workflows, so there's one CVE-scanning tool org-wide instead of introducing a second. |
| 4. Summarize Grype findings | Parses the JSON report into a finding count; if Grype crashed (not "found nothing," an actual tool error), marks the lane as failed instead of reporting a false zero. |
| 5. Run Trivy | `fs` scan with `scanners: secret,misconfig` — secrets and IaC/Dockerfile/K8s misconfig in one pass (vuln scanning is Grype's job, so Trivy's `vuln` scanner is intentionally not enabled). This is what actually covers a Kustomize/K8s-YAML-only consuming repo. |
| 6. Summarize Trivy findings | Same crash-vs-clean distinction as step 4. |
| 7-9. Semgrep SAST | Only runs if `sast` is true (Python/Node/Rust/C# detected). The Semgrep Docker image is cached (`actions/cache`, keyed on the pinned version) and loaded via `docker load` instead of pulled fresh every run — a cold image pull was the single largest per-run cost outside the scans themselves. Runs `semgrep scan --config <semgrep-config> --severity <level> [--severity <level> ...] --json` — the repeated `--severity` flags come from step 2's mapping. On `pull_request` events, when `semgrep-diff-aware: true` (the default), also passes `--baseline-commit <PR base SHA>` so only findings introduced since the PR's base commit are reported, instead of every pre-existing finding in the repo on every PR. Checked on the host (not inside the Semgrep image, which isn't guaranteed to have git) with `git cat-file -e <base SHA>` first — if the base commit isn't available locally (shallow checkout, no `fetch-depth: 0`), falls back to a full scan with a `::warning::` rather than failing outright. No effect on `push`/`schedule` events, which always do a full scan. |
| 10. Summarize Semgrep findings | Same crash-vs-clean distinction, skipped entirely (not just "0 findings") when `sast` was false. |
| 11. Run yarn audit | Only runs when `yarn.lock` is detected and `yarn-audit` is in `scanners` (opt-in - excluded by default so existing callers are unaffected). Queries the npm advisory DB directly - some advisories land there weeks before they reach GHSA/NVD (Grype's source), so this is complementary to Grype, not redundant. `yarn-audit-ignore` suppresses specific advisory IDs, each with a mandatory expiry date so a suppression can't be forgotten forever. On `pull_request`/`push` events, when `yarn-audit-diff-aware: true` (the default), only net-new advisories vs the base/before commit fail the job - pre-existing ones are suppressed as notices, same fallback-on-missing-history behavior as the other diff-aware inputs. |
| 12. Summarize yarn audit findings | Same crash-vs-clean distinction as the other scanners. |
| 13. Run Gitleaks | Opt-in (excluded by default, like yarn-audit) - secret scanning via git history, not just the working tree, which is Trivy's blind spot (a key committed and later removed is invisible to Trivy's `fs` scan but still in git log). Gitleaks' report has no severity field at all, so a `severity-cutoff: critical` excludes all its findings (treated as `high` by convention) rather than silently ignoring the input. On `pull_request`/`push` events, when `gitleaks-diff-aware: true` (the default), scans only the commit range since the base/before commit via `--log-opts`, with the same fallback-to-full-scan behavior as the other diff-aware inputs. |
| 14. Summarize Gitleaks findings | Same crash-vs-clean distinction as the other scanners. |
| 15. Evaluate findings (gate) | Sums all five counts. **Fails the job unconditionally if any scanner crashed**, regardless of `fail-on-findings` — a crash is never allowed to look like a clean scan. Only fails on findings (not crashes) when `fail-on-findings: true`. Independently, `fail-on-secrets: true` fails the job if Trivy's or Gitleaks' secrets count is nonzero — lets a repo make just the secrets lanes blocking once it scans clean, without needing `fail-on-findings` to cover Grype/misconfig/Semgrep too. |
| 16. Upload scan reports | The five JSON reports (`grype-results.json`, `trivy-results.json`, `semgrep-results.json`, `yarn-audit-results.json`, `gitleaks-results.json`) as a `security-scan-reports` artifact — skipped when there's nothing to show, so a clean run doesn't burn artifact storage. |
| 17. Post PR comment | On `pull_request`/`pull_request_target` only (no-op otherwise). Reads the same JSON files back off disk, builds a compact per-scanner count table plus the top `max-comment-findings` findings (most severe first) in a collapsed `<details>` block, and upserts a single comment (matched via an HTML marker, paginating through all existing comments so it never misses its own prior comment on an active PR). The marker includes the scan target (`image` if set, else `path`), so calling this action more than once on the same PR/push (e.g. a path-mode scan plus a separate image-mode `security-scan-image` job) posts one distinct comment per call instead of racing to overwrite a single shared one - same fix as `lint-check`'s path-suffixed marker. |

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `path` | no | `.` | Root path to scan. Used by Trivy and Semgrep always; used by Grype only when `image` is not set |
| `image` | no | `''` | Full image reference (e.g. `<registry>/<repo>:<tag>`) for Grype to scan instead of `path` — finds real dependency CVEs in installed site-packages/base OS layers that a directory scan misses. Requires `role-to-assume` and `aws-region` if the image is in a private registry |
| `role-to-assume` | no | `''` | IAM role ARN to assume via OIDC, for pulling `image` from a private registry. Only used when `image` is set |
| `aws-region` | no | `''` | AWS region for the ECR login. Only used when `image` is set |
| `severity-cutoff` | no | `high` | Minimum severity to treat as a finding (`negligible`, `low`, `medium`, `high`, `critical`) — drives Grype's cutoff, Trivy's severity list, and Semgrep's `--severity` flags. Gitleaks' report has no native severity field, so its findings are treated as `high`: included at every cutoff except `critical` |
| `semgrep-config` | no | `auto` | Semgrep ruleset config (e.g. `auto`, `p/python`, `p/ci`) |
| `fail-on-findings` | no | `false` | Fail the job if any scanner reports findings (a scanner crash always fails the job regardless of this setting) |
| `fail-on-secrets` | no | `false` | Fail the job if Trivy or Gitleaks finds any secrets, independent of `fail-on-findings`. For making just the secrets lanes blocking (e.g. once a repo scans clean) while everything else stays monitoring-only |
| `scanners` | no | `grype,trivy,semgrep` | Comma-separated allow-list of which scanners to run (`grype`, `trivy`, `semgrep`, `yarn-audit`, `gitleaks`). `yarn-audit` and `gitleaks` are opt-in - add them explicitly to enable. `yarn-audit` is still a no-op on non-yarn repos even if listed. An excluded scanner shows as "not run (scanners input)" in the summary/comment, never a misleading "0 findings" |
| `semgrep-diff-aware` | no | `true` | On `pull_request` events, scan only the diff since the PR's base commit instead of the whole repo. Requires enough git history in the caller's checkout to include the base commit (e.g. `fetch-depth: 0`) - falls back to a full scan with a warning otherwise. No effect on `push`/`schedule` events |
| `grype-diff-aware` | no | `true` | On `pull_request` events (path-scan mode only, not `image`), suppress CVEs already present on the base branch so they don't block unrelated PRs - pre-existing ones still surface as `::notice::` annotations. Same missing-history fallback as `semgrep-diff-aware`. No effect on `push`/`schedule` events or `image` mode |
| `yarn-audit-diff-aware` | no | `true` | On `pull_request`/`push` events, fail only on net-new HIGH/CRITICAL advisories introduced since the base/before commit - pre-existing ones surface as notices. Same missing-history fallback as the other diff-aware inputs. Only relevant when `yarn-audit` is in `scanners` and `yarn.lock` is detected |
| `yarn-audit-ignore` | no | `''` | Comma/newline-separated list of npm advisory IDs to suppress, each with a mandatory expiry date (`ID:YYYY-MM-DD`). Unexpired entries are suppressed as `::notice::`; expired ones become real findings again with a `::warning::`, so a suppression can't silently outlive its intended window |
| `gitleaks-diff-aware` | no | `true` | On `pull_request` events, scan only the commit range since the PR's base commit (`--log-opts`); on `push`, since the previous commit. Same missing-history fallback as the other diff-aware inputs. Only relevant when `gitleaks` is in `scanners` |
| `comment-on-pr` | no | `true` | Post/update a PR comment with the findings summary. No-op outside `pull_request`/`pull_request_target` events |
| `max-comment-findings` | no | `10` | Max number of individual findings (most severe first) to list in the PR comment's collapsed detail section |

## Outputs

| Output | Description |
|--------|--------------|
| `findings-count` | Total number of findings across all scanners |
| `any-failed` | Whether any enabled scanner crashed/failed to install, independent of `findings-count` (`'true'`/`'false'`) |
| `failed-scanners` | Comma-separated list of scanners that crashed/failed to install, when `any-failed` is `'true'` |
| `grype-ran` / `trivy-ran` / `semgrep-ran` / `yarn-audit-ran` / `gitleaks-ran` | Whether that scanner actually ran — `'false'` when excluded via `scanners` (or, for semgrep/yarn-audit, when no eligible language/lockfile was detected), `'true'` otherwise regardless of success. Distinguishes "excluded" from "ran clean", which the `*-failed`/`*-count` outputs alone cannot (both report `failed=false`, `count=0`) |
| `grype-failed` / `trivy-failed` / `semgrep-failed` / `yarn-audit-failed` / `gitleaks-failed` | Whether that scanner ran but crashed/failed to install (`'true'`/`'false'`). Only meaningful when the matching `*-ran` output is `'true'` |
| `grype-count` / `trivy-count` / `semgrep-count` / `yarn-audit-count` | Number of findings from that scanner at or above `severity-cutoff` |
| `gitleaks-count` | Number of Gitleaks secret findings. Gitleaks has no native severity field, so this is 0 at `severity-cutoff: critical` and the full count at every other cutoff - see the `severity-cutoff` input |
| `trivy-secrets-count` | Number of Trivy secret findings specifically (subset of `trivy-count`) |

## Example

```yaml
permissions:
  contents: read
  pull-requests: write   # required for the PR comment (comment-on-pr, default true)

steps:
  - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262  # v4.4.0
    with:
      fetch-depth: 0

  - uses: hakimo-ai/actions/security-scan@v1
    with:
      path: .
      severity-cutoff: 'high'
      fail-on-findings: 'false'
```

> Set `comment-on-pr: 'false'` and drop `pull-requests: write` for workflows that only ever run on `push` (no PR to comment on), or that just want the step summary / artifact without a PR comment.

Scanning a private-registry image additionally needs `permissions: id-token: write` (for the OIDC role assumption) alongside `image`, `role-to-assume`, and `aws-region`:

```yaml
permissions:
  contents: read
  pull-requests: write
  id-token: write   # required when image + role-to-assume are set

steps:
  - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262  # v4.4.0

  - uses: hakimo-ai/actions/security-scan@v1
    with:
      image: 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-app:latest
      role-to-assume: arn:aws:iam::123456789012:role/my-scan-role
      aws-region: us-west-2
      severity-cutoff: 'high'
```

## Known, accepted tradeoffs

- **Secrets scanning only covers the current working tree, not git history.** A key that was committed and later removed will not be caught. Revisit if this gap ever causes a real incident.
- **No CodeQL, no SARIF upload to the Security tab.** The org does not have GitHub Advanced Security. Do not add `github/codeql-action` to this action — see the root README's guardrails section for why.

## Security guardrails

- **All three scanners are static analysis — they read files, they don't execute your code.** This makes `security-scan` meaningfully lower-risk than [`lint-check`](../lint-check/README.md), which does execute target-repo code as part of linting. Still pull Grype/Trivy/Semgrep only from the pinned SHA/digest in this repo — don't relax pinning to a floating tag.
- **This action posts PR comments using a token with `pull-requests: write`.** If a caller ever runs this on `pull_request_target` while also checking out an untrusted fork's PR head in the same job, that fork's content could influence what ends up in a comment posted with your repo's credentials. Prefer plain `pull_request` (which runs with the fork's own reduced-permission token and no secrets) unless you specifically need `pull_request_target`'s access to secrets/write permissions — and if you do, don't combine it with checking out fork content.
- **A finding IS a disclosure.** If Trivy's secret scanner finds a live credential, the PR comment and the uploaded artifact both now say so, and both are visible to anyone with read access to the repo/PR — which, once this repo (or the calling repo) is public, may be more people than you expect. Treat "found a secret" as "this secret is now compromised": rotate it immediately, don't just delete the comment or the commit.
- **This action does not modify anything in the target repo.** It only reads files and posts a comment; it has no write access to code, so it cannot itself be a vector for tampering with the repo it scans.
- **When `image` and `role-to-assume` are both set, this action assumes an AWS IAM role and logs into ECR** to pull the image for Grype to scan — a genuinely different trust profile than the pure static-analysis path-scan mode above. Scope `role-to-assume` to the minimum needed to pull from the specific registry/repo being scanned; don't reuse a broad deploy role just because it's already configured elsewhere in the caller workflow. Leave `role-to-assume` unset to scan a public image with no AWS auth at all.
