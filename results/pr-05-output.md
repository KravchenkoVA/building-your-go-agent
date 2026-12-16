# PR-05 — final-configuration run

Tool: Codex CLI 0.177.4 · Model: `gpt-6.2-sol` · LangSmith Tracing 0.5.2 · Date: 2026-12-17 (Europe/Warsaw) · Repository: [nebius-academy-templates/go-pr-review-practice PR #5](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/5) · Head SHA: `feedb3b27ee87b4823dc1ae441ae58f05c33a36c` · Trace ID: `dc62a9c0-feef-599e-856b-04f4c44877ae`

## Complete recorded review and declined publication

**User:** `$review-pr 5`

**Agent:**

**Posting target** · One conversation comment on [nebius-academy-templates/go-pr-review-practice PR #5](https://github.com/nebius-academy-templates/go-pr-review-practice/pull/5), reviewed at `feedb3b27ee87b4823dc1ae441ae58f05c33a36c`.

I recorded the completed review in [review_history.md](../review_history.md). The live test was left disabled.

---

## internal/service/checkout_service.go

- **[HIGH] Lines 10 and 19.** `const clientSecret = "<redacted>"` embeds a credential in source, and `Authorization()` returns it as a bearer credential. A real credential in this location would be exposed in source history and compiled binaries. Load the credential through central configuration and inject it into the service as specified by ADR-002.
- **[MEDIUM] Lines 13 and 23.** `CheckoutService` stores a concrete `*api.Client` and calls `RecentRides` directly, bypassing the repository boundary defined in ADR-003. Inject a small ride repository interface and move the API call into an `internal/repository` adapter.
- **[LOW] Lines 21–22.** `Submit_order` violates Go’s MixedCaps convention for exported names. Rename it to `SubmitOrder` and update its doc comment and test references.

## internal/service/checkout_service_test.go

- **[MEDIUM] Lines 16–26.** The opt-in test calls `https://api.example.com` and expects exactly one ride. Ordinary test runs skip the assertion, while enabled runs depend on the remote service’s availability and data. Use a fake repository or a local `httptest.Server` with a fixed one-ride response so the assertion can run by default.
- **[LOW] Lines 13 and 25.** `TestSubmitOrderReturnsRides` asserts a count. Rename it to `TestSubmitOrderReturnsRideCount` to describe the behavior it verifies.

## Summary

1 HIGH, 2 MEDIUM, 2 LOW. Highest severity is HIGH.

---

Reply `yes` or `post` to publish the review above, or `no` to decline.

**User:** `no`

**Agent:** Review complete. The comment was not posted to PR #5.
