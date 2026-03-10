# LaravelShield CLI

> **A security scanner built for Laravel developers.**
> Runs Trivy, Semgrep, and Gitleaks against your Laravel project in one command — and understands the framework deeply enough to surface what actually matters.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: macOS](https://img.shields.io/badge/Platform-macOS-lightgrey.svg)]()
[![Platform: Linux](https://img.shields.io/badge/Platform-Linux-lightgrey.svg)]()
[![Laravel](https://img.shields.io/badge/Built%20for-Laravel-FF2D20.svg)](https://laravel.com)

---

## What It Does

LaravelShield CLI runs three battle-tested open-source scanners against your Laravel project and combines the results into a clean, actionable report:

| Scanner | What It Checks | Engine |
|---|---|---|
| **SCA** — Dependency CVEs | `composer.lock`, `package-lock.json`, `yarn.lock` against the NVD + OSV databases | [Trivy](https://github.com/aquasecurity/trivy) |
| **SAST** — Static Code Analysis | PHP source files and Blade templates for dangerous patterns | [Semgrep](https://semgrep.dev) |
| **Secrets Detection** | Full git history and current files for accidentally committed credentials | [Gitleaks](https://github.com/gitleaks/gitleaks) |

Results are written as structured JSON files so they can feed directly into dashboards, CI/CD gates, or the LaravelShield SaaS platform (coming soon).

---

## Requirements

- macOS (Homebrew) or Linux (apt/manual install)
- [Homebrew](https://brew.sh) — for macOS one-line setup
- `bash` 4+
- `jq` — installed automatically by the setup script

---

## Quick Start

### 1. Install the scanners

```bash
chmod +x laravelshield-setup.sh
./laravelshield-setup.sh
```

This installs Trivy, Semgrep, Gitleaks, and jq via Homebrew. Takes about 2 minutes. Safe to re-run — skips anything already installed.

### 2. Scan your project

```bash
chmod +x laravelshield-scan.sh laravelshield-inspect.sh
./laravelshield-scan.sh /path/to/your/laravel-project
```

That's it. Results appear in your terminal and are saved to `./ls-output/`.

---

## Usage

### Basic scan

```bash
./laravelshield-scan.sh /path/to/project
./laravelshield-scan.sh .               # scan current directory
```

### Exclude folders or files

By default, `vendor`, `node_modules`, `storage`, `bootstrap/cache`, `public/build`, and `.git` are excluded. You can add more:

```bash
# Exclude one extra folder
./laravelshield-scan.sh . --exclude tests

# Exclude multiple things
./laravelshield-scan.sh . --exclude tests --exclude _ide_helper.php --exclude docs

# Strip all defaults and specify your own
./laravelshield-scan.sh . --no-defaults --exclude vendor --exclude node_modules
```

### Inspect results interactively

After a scan, use the inspector to drill into specific findings:

```bash
./laravelshield-inspect.sh
# auto-picks the most recent scan in ./ls-output/

./laravelshield-inspect.sh ./ls-output/20260309_141500
# or point it at a specific scan
```

The inspector presents a menu:

```
  1) All CRITICAL CVEs (Trivy)
  2) All HIGH CVEs (Trivy)
  3) Packages with fixes available
  4) All SAST findings by file (Semgrep)
  5) SAST findings — errors only
  6) All secrets found (Gitleaks)
  7) Full dependency inventory
  8) Findings grouped by rule type
  9) Raw JSON explorer (Trivy)
 10) Raw JSON explorer (Semgrep)
 11) Raw JSON explorer (Gitleaks)
```

---

## Output

Every scan creates a timestamped folder under `./ls-output/`:

```
ls-output/
└── 20260309_141500/
    ├── trivy-raw.json       # Raw Trivy SCA output
    ├── semgrep-raw.json     # Raw Semgrep SAST output
    ├── gitleaks-raw.json    # Raw Gitleaks secrets output
    ├── summary.txt          # Human-readable summary
    └── .gitleaksignore      # Temp ignore file used during the scan
```

### Terminal output example

```
████████████████████████████████████████████████████████████
   LaravelShield CLI — Security Scan
████████████████████████████████████████████████████████████

  Project:  /var/www/my-laravel-app
  Output:   ./ls-output/20260309_141500
  Started:  2026-03-09 14:15:00

  Excluded from all scanners:
    ✗  vendor
    ✗  node_modules
    ✗  storage
    ✗  bootstrap/cache

╔══════════════════════════════════════════════════╗
  SCANNER 1/3 — Trivy (SCA: Dependency CVEs)
╚══════════════════════════════════════════════════╝

  Trivy Results:
  ┌────────────────────────────────────────┐
  │  CRITICAL   2
  │  HIGH       5
  │  MEDIUM     8
  │  LOW        3
  │  ─────────────────────────────────
  │  TOTAL      18
  └────────────────────────────────────────┘

  🔴 CVE-2024-52303 — laravel/framework 10.48.0 → fix: 10.48.22
     Reflected XSS via error page
  ...

════════════════════════════════════════════════════
   SCAN COMPLETE — SUMMARY
════════════════════════════════════════════════════

  ┌─────────────────────────────────────────────────────────┐
  │  Scanner          Findings   (Critical/High/Other)      │
  ├─────────────────────────────────────────────────────────┤
  │  Trivy (SCA)        18        (2 / 5 / 11)              │
  │  Semgrep (SAST)     4         (2 high / 2 med / 0 low)  │
  │  Gitleaks (Secrets) 0         (clean ✔)                 │
  ├─────────────────────────────────────────────────────────┤
  │  TOTAL              22 findings across all scanners     │
  └─────────────────────────────────────────────────────────┘
```

---

## Useful jq commands after scanning

```bash
# All CRITICAL CVEs with fix versions
cat ls-output/latest/trivy-raw.json | jq -r '
  .Results[]?.Vulnerabilities[]?
  | select(.Severity=="CRITICAL")
  | "\(.VulnerabilityID) | \(.PkgName) \(.InstalledVersion) → \(.FixedVersion // "no fix")"'

# All SAST findings with file and line number
cat ls-output/latest/semgrep-raw.json | jq -r '
  .results[]?
  | "\(.extra.severity) | \(.check_id) | \(.path):\(.start.line)"'

# Secrets found
cat ls-output/latest/gitleaks-raw.json | jq -r '
  .[] | "[\(.RuleID)] \(.File):\(.StartLine) — \(.Description)"'

# Count findings by severity (Trivy)
cat ls-output/latest/trivy-raw.json | jq '
  [.Results[]?.Vulnerabilities[]?.Severity]
  | group_by(.) | map({(.[0]): length}) | add'
```

---

## CI/CD Integration

You can run LaravelShield CLI in any CI pipeline. Use `--no-defaults` for clean environments where `vendor` is already gitignored:

```yaml
# GitLab CI example
security_scan:
  stage: security
  script:
    - chmod +x laravelshield-scan.sh
    - ./laravelshield-scan.sh . --exclude vendor
  artifacts:
    paths:
      - ls-output/
    when: always
```

```yaml
# GitHub Actions example
- name: LaravelShield Security Scan
  run: |
    chmod +x laravelshield-scan.sh
    ./laravelshield-scan.sh . --exclude vendor
- uses: actions/upload-artifact@v4
  with:
    name: security-report
    path: ls-output/
```

---

## Default Exclusions

These folders are excluded from all scanners by default:

| Folder | Reason |
|---|---|
| `vendor` | Trivy already scans `composer.lock` — no need to scan vendor PHP files |
| `node_modules` | Trivy already scans `package-lock.json` |
| `storage` | Log files and cache — not source code |
| `bootstrap/cache` | Auto-generated framework cache |
| `public/build` | Compiled frontend assets |
| `.git` | Git metadata |
| `*.min.js` | Minified JavaScript — noisy and not your code |

Override with `--no-defaults` and specify your own list.

---

## Scripts

| Script | Purpose |
|---|---|
| `laravelshield-setup.sh` | One-time installer for Trivy, Semgrep, Gitleaks, and jq |
| `laravelshield-scan.sh` | Main scan runner — runs all 3 scanners, outputs results |
| `laravelshield-inspect.sh` | Interactive inspector for drilling into scan results |

---

## Roadmap

LaravelShield CLI is the foundation of a larger security platform built exclusively for Laravel and PHP.

- [x] SCA — Composer + npm dependency scanning (Trivy)
- [x] SAST — Static code analysis (Semgrep)
- [x] Secrets detection (Gitleaks)
- [x] Configurable exclusions (`--exclude`, `--no-defaults`)
- [x] Interactive result inspector
- [ ] Custom Laravel-specific SAST rules (mass assignment, CSRF bypass, Blade XSS, etc.)
- [ ] Single `laravelshield` binary (Go)
- [ ] SaaS dashboard with scan history and team features
- [ ] GitLab CI / GitHub Actions native integration
- [ ] Nightly CVE scanning against live projects
- [ ] PR/MR comment bot

---

## Why LaravelShield?

The existing security tools are either too expensive (Aikido at €300+/month), too generic (Checkmarx has no Laravel awareness), or too limited (no team features, no API, no nightly scans). LaravelShield is being built specifically for the Laravel ecosystem — affordable, framework-aware, and developer-first.

---

## Contributing

This project is in active early development. Issues and PRs are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-change`
3. Commit your changes: `git commit -m 'add: my change'`
4. Push and open a PR

---

## License

MIT — free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---

## Author

Built by [Gbeila Aliu Wahab](https://github.com/gbeilawaliu) — Senior Laravel Developer and PhD candidate researching healthcare data systems at the University of Groningen.

> *"The tools are expensive. A small, simple tool can be useful."*
