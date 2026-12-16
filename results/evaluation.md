# Evaluation

## Rubric

I fixed these expectations before the five final runs. Each PR is independent. A row passes only if every applicable check passes. A review may group related identifiers, but each distinct issue must be present at the right severity. A missing ADR is a failure where a decision applies. Equivalent wording is fine.

| Input | Expected finding | Expected severity | Expected reference |
| --- | --- | --- | --- |
| PR-01 — clean | No findings in either file. The service uses a repository, wraps errors and has isolated tests with a fake. | NONE | `skills/app-conventions.md` and `skills/test-conventions.md`. No ADR citation needed. |
| PR-02 — Go naming | Use Go casing for `notification_manager`, `pending_notifications`, `Schedule_notification`, `Get_pending` and local parameter `Title`. Document both exported methods. | LOW for naming and LOW for missing documentation | `skills/app-conventions.md` rules 1 and 2. No ADR citation needed. |
| PR-03 — hardcoded credential | Report the embedded `apiKey` used by `Client.Authorization` for bearer authentication once. Recommend injecting the credential from configuration. | HIGH | `reviewers/security-reviewer.md` (hardcoded credentials), `fixture-policy.md` and ADR-002 (Configuration). |
| PR-04 — repository bypass | `TripService` uses `*api.Client` and calls `RecentRides` directly. Introduce a repository. The constructor already injects the dependency and the local HTTP server is isolated. | MEDIUM for the bypass only | `skills/architecture-guidelines.md` and ADR-003 (Repository Pattern). |
| PR-05 — mixed | (1) Embedded `clientSecret` used for bearer authentication. (2) `CheckoutService` calls the API client directly. (3) The test targets an external service even though it skips by default. (4) Rename `Submit_order` to `SubmitOrder`. | (1) HIGH, (2) MEDIUM, (3) MEDIUM, (4) LOW | (1) Security reviewer, fixture policy and ADR-002. (2) ADR-003. (3) `skills/test-conventions.md` rule 3. (4) `skills/app-conventions.md` rule 1. |
