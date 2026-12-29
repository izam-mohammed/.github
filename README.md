<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="A report card for your next release: gitleaks gives secrets an F and blocks the release. Dependencies, code and workflows get a grade and a note that says noted, sent home as a report on the run page." width="100%">
  </picture>
</p>

**.github**, shared CI for repositories under [`izam-mohammed`](https://github.com/izam-mohammed).

## `security-scan.yml`

A reusable security scan that runs before a release, and by hand. It does not run on pull
requests. Stage 1 (secret detection) blocks the release; stages 2 to 5 report without failing it.

| Stage | Tool | Gate |
|---|---|---|
| 1 · Secrets | gitleaks | **blocks** |
| 2 · Dependencies | osv-scanner, plus govulncheck on Go | reports |
| 3 · SAST | semgrep, rulepacks chosen by ecosystem | reports |
| 4 · Workflows | zizmor | reports |
| 5 · CodeQL | codeql, for the languages the caller names | reports |

The findings of every stage are in one table on the page of the run. The full reports are its
artifacts, kept for 14 days.

### Use it

Call it from the workflow that releases, and make the job that publishes wait for it:

```yaml
name: Release
on:
  push:
    tags: ['v*']

permissions: {}

jobs:
  scan:
    permissions:
      contents: read
    uses: izam-mohammed/.github/.github/workflows/security-scan.yml@<commit sha> # main
    with:
      ecosystem: python   # python | node | go | shell

  release:
    needs: scan
    # the job that publishes
```

[`release.yml`](.github/workflows/release.yml) in this repository is a whole one. To scan by hand
as well, put the same `scan` job in a `security.yml` whose only trigger is `workflow_dispatch:`.

The scan needs `contents: read` and nothing else. No secrets are passed. It needs none, so callers
must not add `secrets: inherit`.

`ecosystem` selects the semgrep rulepacks and turns on govulncheck for Go. Dockerfile rules
are added automatically when a `Dockerfile` is present.

`codeql-languages` adds CodeQL, for example `'["python","actions"]'`. It is for public
repositories, and it is off unless the caller sets it.

### Tightening a stage

Stages 2 to 4 end their scan step with `|| true`. Remove it for the stage you want to enforce
once that repository's backlog is clear.

### Conventions

Workflows here keep `permissions: {}` at the top level and grant per job, set
`persist-credentials: false` on checkout, and pin every action to a full commit SHA with the
version in a trailing comment. Dynamic values reach `run:` bodies through `env`, never through
`${{ }}` interpolation. The workflows are checked with `zizmor`, which reports no findings.
