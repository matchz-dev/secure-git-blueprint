# secure-git

A blueprint repository with security guardrails built in:

- **Local:** a [gitleaks](https://github.com/gitleaks/gitleaks) pre-commit hook that blocks commits containing secrets.
- **CI:** a GitHub Actions security pipeline running Gitleaks, Semgrep, Trivy, npm audit, composer audit, pip-audit, govulncheck and cargo audit. Gitleaks runs in CI too, so secrets are still caught when someone skips or never installs the local hook.
- **Hygiene:** a strict `.gitignore` and an ignore file for every scanner, empty by default, so you can extend them as you go.

## What's in here

| File | Purpose |
| --- | --- |
| `.githooks/pre-commit` | Runs gitleaks on staged changes before every commit |
| `.github/workflows/security.yml` | The security pipeline |
| `.gitignore` | Keeps secrets, keys, state files, dependencies and build output out of git |
| `.gitleaks.toml` | gitleaks config (extends the default rules, holds allowlists) |
| `.gitleaksignore` | gitleaks: individual findings to ignore, by fingerprint |
| `.semgrepignore` | Semgrep: paths to skip |
| `.trivyignore` | Trivy: CVE / misconfig / secret IDs to ignore |
| `.audit-ci.jsonc` | npm audit (via [audit-ci](https://github.com/IBM/audit-ci)): advisory allowlist |
| `.composer-audit-ignore` | composer audit: advisory IDs to ignore |
| `.pip-audit-ignore` | pip-audit: vulnerability IDs to ignore |
| `.govulncheck-ignore` | govulncheck: Go vulnerability IDs to ignore |
| `.cargo/audit.toml` | cargo audit: RustSec advisory IDs to ignore |

## Using this blueprint

1. On GitHub, open this repo's **Settings → General** and tick **Template repository**.
2. Create new projects with **Use this template**, or copy the files into an existing repo.
3. Set up the pre-commit hook (below). Every developer does this once per clone.
4. Recommended: in **Settings → Rules**, protect `main` and require the **Security** checks to pass before merging.

## Pre-commit hook (gitleaks)

### 1. Install gitleaks

```bash
brew install gitleaks
```

Other platforms: download a binary from the [gitleaks releases page](https://github.com/gitleaks/gitleaks/releases), or use `docker pull zricethezav/gitleaks`. You need v8.19 or newer:

```bash
gitleaks version
```

### 2. Enable the hook

The hook lives in the repo, under `.githooks/`, so everyone shares the same version. Point git at it:

```bash
git config core.hooksPath .githooks
```

On macOS/Linux, make sure it is executable (it already is if you cloned it from git):

```bash
chmod +x .githooks/pre-commit
```

### 3. Check it works

This generates a random fake token. A hard-coded one would get this README blocked too, and gitleaks ignores obviously fake values.

```bash
echo "api_token = \"$(openssl rand -hex 20)\"" > leak-test.txt
```

```bash
git add leak-test.txt && git commit -m "should be blocked"
```

The commit should fail with `leaks found`. Clean up afterwards:

```bash
git rm --cached leak-test.txt && rm leak-test.txt
```

### When the hook blocks you

- **A real secret:** remove it from the file, then rotate it. Assume anything that reached a commit is compromised.
- **A false positive:** copy the `Fingerprint:` line from the output into `.gitleaksignore`, or add a path/regex allowlist to `.gitleaks.toml`.
- `git commit --no-verify` skips the hook. Avoid it. The CI Gitleaks job scans the full git history anyway, so a skipped hook still gets caught, but only after the secret has been pushed. At that point it must be rotated.

### Alternative: the pre-commit framework

If your team already uses [pre-commit](https://pre-commit.com), skip `core.hooksPath` and add this to `.pre-commit-config.yaml` instead:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

Then run `pre-commit install`.

## Security pipeline (GitHub Actions)

`.github/workflows/security.yml` runs on pushes to `main`, on every pull request, weekly on Monday (to catch CVEs published against unchanged code), and on demand from the Actions tab.

| Job | Tool | Runs when | Fails on |
| --- | --- | --- | --- |
| Gitleaks | [gitleaks](https://github.com/gitleaks/gitleaks) over the full git history, the server-side twin of the pre-commit hook | always | any secret in any commit |
| Semgrep (SAST) | [Semgrep](https://semgrep.dev) `p/default` ruleset | always | any finding |
| Trivy | [Trivy](https://trivy.dev) filesystem scan: dependencies, secrets, IaC misconfigs (Dockerfile, Terraform, k8s…) | always | HIGH/CRITICAL with a fix available |
| npm audit | `npm audit` via audit-ci | `package-lock.json` exists | high/critical |
| composer audit | `composer audit` | `composer.lock` exists | any advisory |
| pip-audit | [pip-audit](https://github.com/pypa/pip-audit), the Python equivalent of npm/composer audit | `requirements.txt` or `pyproject.toml` exists | any known vulnerability |
| govulncheck | [govulncheck](https://go.dev/doc/tutorial/govulncheck), the official Go vulnerability checker | `go.mod` exists | vulnerabilities your code actually calls |
| cargo audit | [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit) against the RustSec database | `Cargo.lock` exists | any vulnerability (unmaintained/yanked crates only warn) |

The ecosystem jobs are skipped automatically when their lockfile is missing, so the same workflow works for Node, PHP, Python, Go, Rust or mixed repos.

Notes:

- **Lockfiles only in the repo root.** For a monorepo, extend the `detect` job and add `working-directory:` to the audit jobs.
- **pip-audit** prefers `requirements.txt`. If you only have `pyproject.toml`, it builds the project in a temporary virtualenv. Pinned requirements (`pip freeze` or `uv pip compile`) give the most accurate results.
- **Gitleaks** scans every commit, not just the latest files. Deleting a secret in a follow-up commit does **not** make the job pass, because the secret is still in history. Rotate it, then add the fingerprint from the job log (`<commit>:<file>:<rule>:<line>`) to `.gitleaksignore`. Gitleaks runs from a checksum-verified binary rather than `gitleaks-action`, which needs a paid license key for organization accounts.
- **govulncheck** traces your call graph, so it only fails on vulnerable functions you actually reach. Vulnerable modules you import but never call show up in the log without failing the job. Trivy still reports those at the module level.
- **Rust:** commit `Cargo.lock`, even for libraries, otherwise cargo audit is skipped.
- **Semgrep rules:** add language packs with extra `--config` flags, e.g. `--config p/php --config p/nodejs --config p/python`. To use Semgrep AppSec Platform instead, replace the command with `semgrep ci` and add a `SEMGREP_APP_TOKEN` secret.
- **Pinned actions:** every third-party action is pinned to a commit SHA, because tags can be moved (this happened to `trivy-action` in 2026). Let Dependabot keep them current: add `.github/dependabot.yml` with the `github-actions` ecosystem.
- **Permissions:** the workflow only has `contents: read`, and checkout doesn't keep the token around.

## Ignoring findings

Each ignore file ships with only a commented-out example, so nothing is ignored until you decide it should be. When you add an entry:

1. **Fix first.** Upgrade the dependency or change the code if you can.
2. **Leave a reason** on the line (or the line above, for `.trivyignore`).
3. **Add an expiry** where the tool supports it (`.trivyignore` accepts `exp:YYYY-MM-DD`).

| Tool | Where | Entry looks like |
| --- | --- | --- |
| gitleaks | `.gitleaksignore` | the `Fingerprint:` from the output: `path/to/file.php:generic-api-key:12` (hook) or `<commit>:path/to/file.php:generic-api-key:12` (CI) |
| gitleaks | `.gitleaks.toml` | `[[allowlists]]` with `paths` / `regexes` |
| Semgrep | `.semgrepignore` | `tests/fixtures/`, or inline `// nosemgrep: <rule-id>` |
| Trivy | `.trivyignore` | `CVE-2024-12345 exp:2027-01-31` |
| npm | `.audit-ci.jsonc` | `"GHSA-xxxx-xxxx-xxxx"` in `allowlist` |
| Composer | `.composer-audit-ignore` | `CVE-2024-12345  # reason` |
| Python | `.pip-audit-ignore` | `PYSEC-2024-123  # reason` |
| Go | `.govulncheck-ignore` | `GO-2024-1234  # reason` |
| Rust | `.cargo/audit.toml` | `"RUSTSEC-2024-0001",` in `[advisories] ignore` |

`composer audit`, `pip-audit` and `govulncheck` have no ignore file of their own, so the workflow reads these plain-text files and applies the IDs itself: Composer gets them through `config.policy.advisories.ignore-id` (needs Composer 2.10+), pip-audit through `--ignore-vuln`, and govulncheck's JSON output is filtered against the list.

## Running the scanners locally

```bash
gitleaks git --redact --verbose
```

```bash
docker run --rm -v "$PWD:/src" -w /src semgrep/semgrep semgrep scan --config p/default --metrics=off
```

```bash
docker run --rm -v "$PWD:/repo" -w /repo aquasec/trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .
```

```bash
npx audit-ci --config .audit-ci.jsonc
```

```bash
composer audit
```

```bash
pipx run pip-audit -r requirements.txt
```

```bash
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

```bash
cargo install cargo-audit --locked && cargo audit
```
