# Contributing

## Before Editing

1. Read the README, [`AGENTS.md`](AGENTS.md) and the affected API contract.
2. Start with `go test ./...` or a focused package/test selector.
3. Inspect direct consumers when changing a public or composition contract.
4. Preserve unrelated work and generated/corpus provenance.

An ordinary fix stays in this repository. It does not require sibling
checkouts or changes in any other repository.

## Changes

Keep commits focused and conventional. Update changelogs for material public
behavior, compatibility or adoption changes, not CI-only administration.
Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation is optional developer-local or explicitly selected full assurance, not a PR
prerequisite. Investigate viable survivors and add focused regressions for real
defects; moving a campaign off PRs does not waive a confirmed correctness or
security defect. Equivalent/invalid mutants retain reviewed narrow dispositions.

Do not add permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

The race-enabled tests include the admission-versus-close,
cancellation-versus-release, exactly-once duplicate release and caller-bounded
drain assertions. `benchmarks/comparison` and `integration/resilience` are
internal modules: CI runs their vet, tests, lint and gosec, but not the race
detector or the API comparison, as before.

CI also runs `scripts/check-docs.sh` (also `make docs`) and a short fuzz smoke
for both root fuzz targets. Documentation changes need relevant structure,
links and examples, not unrelated runtime work. Public API, concurrency and
composition changes retain their affected compatibility, race and direct
integration-consumer checks. For active exploration, select one fuzz target and
a small budget:

```bash
GOMAXPROCS=2 go test -run '^$' -fuzz '^FuzzPermitHistoriesConserveCapacity$' -fuzztime=2s -parallel=1 -timeout=2m .
```

glippy accepts the existing findings recorded in each module's `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
