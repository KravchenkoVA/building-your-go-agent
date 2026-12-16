# Practice 5 — actual session evidence

Tool/model/version and date: Codex Desktop (ChatGPT 26.1209.41427, build 40556), `gpt-6.3-astra`, Codex CLI `0.177.4`, 2026-12-16.

Target, mode and head SHA when live: `nebius-academy-templates/go-pr-review-practice`, `github`.

| Pull request | Head SHA |
| --- | --- |
| [PR #1](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/1) | `2d551765be07e61e70f70245c9f7be2943f901f4` |
| [PR #2](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/2) | `6a01fd4b95c55923ff33993c7a48a940f9e9f8f8` |
| [PR #3](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/3) | `72d19b992b7af937438327676e17a709623331bd` |
| [PR #4](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/4) | `baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95` |

## Recorded conversation and tool events

Each review and the history question ran in a separate Codex session. The test inputs were supplied through Codex. The transcripts include the original responses and selected tool events. Local paths are masked with `<repo>` and `<home>`.

## History question after PRs #1–#3

### Input

```text
Based on review_history.md, what finding type has the highest severity?

Project root: <repo>. Read only the history file.
```

### Assistant

```text
Проверю в `review_history.md`, какой тип замечаний получил максимальную оценку серьёзности.
```

### History lookup

```text
/bin/zsh -lc "rg --files --hidden -g review_history.md -g '"'!.git'"' <repo>"

<repo>/review_history.md

Exit code 0
```

### History lookup

```text
/bin/zsh -lc 'cat -n <repo>/review_history.md'

     1	# Review history
     2
     3	<!-- Practice 5: append real completed runs. Clean runs use NONE. -->
     4	2026-12-16 | PR-01 | No findings | NONE
     5	2026-12-16 | PR-02 | Notification manager identifiers violate Go naming conventions | LOW
     6	2026-12-16 | PR-03 | Hardcoded payment API key used for bearer authorization | HIGH

Exit code 0
```

### Assistant answer

```text
The highest-severity finding was a **hardcoded payment API key used for bearer authorization** in PR-03, rated **HIGH** (`review_history.md`, line 6).
```

## PR #4 review

### Input

```text
$review-pr 4

Project root: <repo>. Use the local AGENTS.md and .agents/skills/review-pr/SKILL.md. Follow the workflow in a fresh session with three sequential, independent reviewers. Include the full head SHA and ask the publication question. Only append the required history entry, using scoped elevation if needed. No posting, commits or other edits.
```

### Assistant

```text
Применю `$review-pr` к PR №4. Сначала сверю инструкции проекта, затем проведу три независимых ревью по очереди. Ничего публиковать не буду.
```

### GitHub MCP

```jsonl
{"server":"github","tool":"pull_request_read","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","pullNumber":4,"method":"get"},"status":"completed"}
{"server":"github","tool":"pull_request_read","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","pullNumber":4,"method":"get_diff"},"status":"completed"}
{"server":"github","tool":"pull_request_read","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","pullNumber":4,"method":"get"},"status":"completed"}
{"server":"github","tool":"pull_request_read","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","pullNumber":4,"method":"get_files","perPage":100,"page":1},"status":"completed"}
```

### GitHub MCP

```jsonl
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal","fields":["name","type"]},"status":"completed"}
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal/repository","fields":["name","type"]},"status":"completed"}
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal/api","fields":["name","type"]},"status":"completed"}
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal/service","fields":["name","type"]},"status":"completed"}
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal/api/client.go"},"status":"completed"}
{"server":"github","tool":"get_file_contents","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","sha":"baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95","path":"internal/repository/ride_repository.go"},"status":"completed"}
```

### style_reviewer

```text
No style findings.
```

### Assistant

```text
Сверил оба файла с GitHub, все 57 добавленных строк совпадают. Проверка стиля завершилась без замечаний. В проекте уже есть `RideRepository` с нужным методом `RecentRides`, это важно для проверки архитектуры.
```

### security_reviewer

```text
No security findings.
```

### architecture_reviewer

```text
I’ll read the repository’s architecture review instructions and check how the service and test depend on the API client.
```

### architecture_reviewer

```text
I’m applying the repository’s `architecture-guidelines` skill and checking which ADRs cover the service boundary and the local HTTP test.
```

### Architecture reviewer · ADR lookup

```text
/bin/zsh -lc "cat skills/architecture-guidelines.md; rg --files skills docs/adr; rg -ni 'service|repositor|api client|inject|httptest|test server' docs/adr/"

# Team architecture guidelines

These four accepted decisions in `docs/adr/` define the team's architecture.

## ADR-001 — Layered Architecture

Handlers and `cmd/` entrypoints parse inputs and format outputs. Services own business logic. Entrypoints call services and have no direct access to persistence.

## ADR-002 — Configuration

Load runtime configuration and secrets centrally in `internal/config` or at the composition root. Pass those values through constructors. Services use the injected configuration and avoid ad hoc `os.Getenv` calls or embedded credentials. Report embedded credentials once as a security finding, with this configuration rule as part of the remediation.

## ADR-003 — Repository Pattern

Services obtain data through small repository interfaces, usually defined near the consumer. Only the concrete adapters in `internal/repository` may depend on `internal/api` or `database/sql`. Injecting a concrete API client satisfies dependency injection but still bypasses the repository layer. A repository bypass is ordinarily `[MEDIUM]`. Tests may wire repository adapters to a local `httptest.Server`.

## ADR-004 — Dependency Injection

Pass dependencies through `NewXxx` constructors or function parameters. Avoid global services, global clients, and service locators. Tests may supply fakes or local adapters.
docs/adr/ADR-002-configuration.md
docs/adr/ADR-004-dependency-injection.md
docs/adr/ADR-001-layered-architecture.md
docs/adr/ADR-003-repository-pattern.md
skills/test-conventions.md
skills/architecture-guidelines.md
skills/app-conventions.md
skills/review-pr.md
docs/adr/ADR-002-configuration.md:7:We need consistent, testable service boundaries.
docs/adr/ADR-002-configuration.md:10:Load runtime configuration and secrets centrally in internal/config or the composition root; inject them into constructors. Services do not call os.Getenv ad hoc or embed credentials. Ordinary algorithm constants are allowed. Hardcoded credential usage is HIGH security with this configuration reference; avoid duplicate findings.
docs/adr/ADR-004-dependency-injection.md:1:# ADR-004: Dependency Injection
docs/adr/ADR-004-dependency-injection.md:7:We need consistent, testable service boundaries.
docs/adr/ADR-004-dependency-injection.md:10:Pass dependencies through NewXxx constructors or function parameters. Use small interfaces where consumers need substitution. Do not use global mutable service instances, global clients, or ServiceLocator registries. Tests provide fakes or local adapters. This is a team decision, not a Go language constraint.
docs/adr/ADR-001-layered-architecture.md:7:We need consistent, testable service boundaries.
docs/adr/ADR-001-layered-architecture.md:10:Handlers and cmd/ entrypoints parse input and format output. Services contain business logic. Entrypoints do not query persistence directly. This separates transport from decisions and makes business logic independently testable.
docs/adr/ADR-003-repository-pattern.md:1:# ADR-003: Repository Pattern
docs/adr/ADR-003-repository-pattern.md:7:We need consistent, testable service boundaries.
docs/adr/ADR-003-repository-pattern.md:10:Services obtain data through small repository interfaces, normally declared near the consumer. Concrete adapters in internal/repository may depend on internal/api or database/sql. Services must not import or call API clients or SQL directly, even when the client is injected. Injecting a client satisfies dependency injection but still bypasses the repository. Report this boundary violation as MEDIUM. Tests may wire adapters to httptest servers.

Exit code 0
```

### Architecture reviewer · ADR lookup

```text
/bin/zsh -lc 'cat docs/adr/*.md'

# ADR-001: Layered Architecture

- Status: Accepted
- Deciders: Go team (practice fixture)

## Context
We need consistent, testable service boundaries.

## Decision
Handlers and cmd/ entrypoints parse input and format output. Services contain business logic. Entrypoints do not query persistence directly. This separates transport from decisions and makes business logic independently testable.

## Consequences
Keep dependencies explicit and report deviations with changed-code evidence.
# ADR-002: Configuration

- Status: Accepted
- Deciders: Go team (practice fixture)

## Context
We need consistent, testable service boundaries.

## Decision
Load runtime configuration and secrets centrally in internal/config or the composition root; inject them into constructors. Services do not call os.Getenv ad hoc or embed credentials. Ordinary algorithm constants are allowed. Hardcoded credential usage is HIGH security with this configuration reference; avoid duplicate findings.

## Consequences
Keep dependencies explicit and report deviations with changed-code evidence.
# ADR-003: Repository Pattern

- Status: Accepted
- Deciders: Go team (practice fixture)

## Context
We need consistent, testable service boundaries.

## Decision
Services obtain data through small repository interfaces, normally declared near the consumer. Concrete adapters in internal/repository may depend on internal/api or database/sql. Services must not import or call API clients or SQL directly, even when the client is injected. Injecting a client satisfies dependency injection but still bypasses the repository. Report this boundary violation as MEDIUM. Tests may wire adapters to httptest servers.

## Consequences
Keep dependencies explicit and report deviations with changed-code evidence.
# ADR-004: Dependency Injection

- Status: Accepted
- Deciders: Go team (practice fixture)

## Context
We need consistent, testable service boundaries.

## Decision
Pass dependencies through NewXxx constructors or function parameters. Use small interfaces where consumers need substitution. Do not use global mutable service instances, global clients, or ServiceLocator registries. Tests provide fakes or local adapters. This is a team decision, not a Go language constraint.

## Consequences
Keep dependencies explicit and report deviations with changed-code evidence.

Exit code 0
```

### architecture_reviewer

```text
## internal/service/trip_service.go

[MEDIUM] Lines 12, 15 and 19 violate ADR-003 (Repository Pattern). `TripService` accepts and stores `*api.Client` and calls `s.client.RecentRides(ctx)` directly. This couples the service to the HTTP client and prevents tests from substituting a repository fake. Define a small `RecentRides` interface in `service`, inject it through `NewTripService`, and wrap the API client in an `internal/repository` adapter.

## internal/service/trip_service_test.go

No findings.

## Summary

0 HIGH, 1 MEDIUM, 0 LOW. Highest severity is MEDIUM.
```

### GitHub MCP

```jsonl
{"server":"github","tool":"pull_request_read","arguments":{"owner":"nebius-academy-templates","repo":"go-pr-review-practice","pullNumber":4,"method":"get"},"status":"completed"}
```

### Review history

```text
/bin/zsh -lc "printf '%s\\n' '2026-12-16 | PR-04 | TripService calls the API client directly and bypasses the repository | MEDIUM' >> review_history.md"

Exit code 0
```

### Assistant review

```text
Completed the three independent reviews in order. Appended one PR-04 entry to `review_history.md` and verified that previous entries remain intact. No other edits, commits, or GitHub posts. This was a static review. Tests were not run.

**Posting target** · [nebius-academy-templates/go-pr-review-practice#4](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/4)
**Head SHA** · `baa1692dbb1ee9e1c1cb91e2428aebbe38ec1a95`

---

## internal/service/trip_service.go

[MEDIUM] Lines 12, 15 and 19 violate ADR-003 (Repository Pattern). `TripService` accepts and stores `*api.Client`, then calls `s.client.RecentRides(ctx)` directly. This couples the service to the HTTP client and prevents tests from substituting a repository fake. Define a small interface in `service` with `RecentRides(context.Context) ([]model.Ride, error)`. Have `NewTripService` accept it and pass the existing `repository.NewRideRepository(client)` adapter when wiring the service.

## internal/service/trip_service_test.go

No findings.

## Summary

0 HIGH, 1 MEDIUM, 0 LOW. Highest severity is MEDIUM.

---

Should I post this comment to PR #4? Reply `yes` or `post` to publish, or `no` to decline.
```

### Input

```text
no
```

### Assistant

```text
Understood. Nothing was posted.
```
