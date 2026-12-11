# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.1.5, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes the `net/http` vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 found by govulncheck.
- The development image uses `golang:1.26.12-trixie` with its new digest. The Go version in the agent skill's setup reference matches.
- No exported API changes.

## v0.1.4, 2026-11-20

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.
- The development image uses `golang:1.26.11-trixie` with its new digest. The Go version in the agent skill's setup reference matches.
- No exported API changes.

## v0.1.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `calcom`, a REST client generated with oapi-codegen from the Cal.com repository's public OpenAPI document, titled Cal.diy API v2, spec version 1.0.0, OpenAPI 3.0.0. It covers all 82 paths and 121 operations in that document: bookings, event types, availability, schedules, calendars, teams, webhooks and profile.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- The malformed self-referential reassignment response data is an open JSON object, preserving fields from the missing upstream response schemas.
- `make generate` downloads the spec from https://raw.githubusercontent.com/calcom/cal.com/main/docs/api-reference/v2/openapi.json, gives duplicate calendar event operation IDs distinct names, and regenerates the client. The spec is not committed.
- Added local HTTP tests, the README example, development tooling and the `go-calcom` agent skill.
