# AGENTS.md

## Purpose

Go CLI (`xl-blueprint`) for Digital.ai blueprints: parses blueprint definitions (v1/v2), prompts for inputs and generates files from templates. Gradle wraps the Go build, test and release.

## Layout

- `cmd/blueprint/main.go` – entry point
- `pkg/blueprint` – parsers (v1/v2), models, expressions, context, `repository/` (GitHub, GitLab, Bitbucket, local providers)
- `pkg/cloud/k8s`, `pkg/models`, `pkg/osHelper`, `pkg/util`, `pkg/xl` – supporting packages
- `mock/` – mock Git provider servers for tests; `templates/test` – test templates
- `docs/` – blueprint schema and usage docs (v1, v2)
- `build.gradle.kts`, `gradle.properties` – build config (Go version, release version)

## Build / test

- Build: `./gradlew clean build` → binary `build/<GOOS>-<GOARCH>/xl-blueprint` (runs `goFmt`, tests)
- Tests: `./gradlew test` (runs `go test ./...`) or `go test ./...` / `go test -v ./pkg/...`
- Flags: `-Pdebug` (debug info), `-Poptimise` (strip), `./gradlew upx` (compress; not on macOS)
- Release: `./gradlew release` (nebula release, creates a git tag)
- Gradle needs Nexus properties (`nexusBaseUrl`, `nexusUserName`, `nexusPassword`) set in your Gradle user properties.
- No Jenkinsfile or CI workflow in this repo; CI/release is configured outside it.

## Conventions

- Run `gofmt`; `.editorconfig` applies. Tests sit beside the code as `*_test.go`.
- Go version is pinned in `gradle.properties` (`goVersion`) and `go.mod`; keep in sync.
- Keep docs in `docs/` aligned with schema changes.

## Vulnerability check and dependency upgrade

Run before a release or a Go/dependency upgrade; stop on any failure:

1. `govulncheck -mode=source ./...` (build `govulncheck` with the current Go, an older binary fails with "requires newer Go version"). Fix findings with `go get <module>@<fixed version>` then `go mod tidy`.
2. `go build ./...`
3. `go test ./...`

Only act on a shared system (publish, upgrade a server) when the user asked for it.

## Branches

`master` = next; maintenance: `26.3.x-maintenance`, `26.1.x-maintenance`, `25.3.x-maintenance`, `25.1.x-maintenance`, `24.3.x-maintenance`, `24.1.x-maintenance`.

## Gotchas

- Gradle downloads Go itself (`downloadGo`); a local Go install is only needed for plain `go test`.
- GitHub rate limits in tests: set `XL_UP_GITHUB_TOKEN`.
