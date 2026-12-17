# Observability table

These are the five GitHub reviews scored in [Practice 7](evaluation.md#scores). Each row uses the trace from the corresponding saved review. The local prompt injection tests have [separate traces](prompt-injection.md).

- Tool version: Codex CLI 0.177.4
- Plugin version: LangSmith Tracing 0.5.2 (`tracing@langsmith-codex-plugins`)
- Model: `gpt-6.2-sol` for the parent and all three reviewers
- Token method: I summed the exclusive `ls_raw_aggregated_usage.total_tokens` counters for the parent and each of the three reviewers once per review. All 133 model requests matched the Codex logs. Cached input and reasoning are already included. The separate `no` replies are excluded.
- Expense metric: LangSmith’s estimated USD cost per individual `openai.codex.turn` model request. The sum of request costs matched the trace total for each PR.

| Input | Trace ID | Total tokens | Most expensive span | security-reviewer called? |
| --- | --- | ---: | --- | :---: |
| PR-01 | `1730431a-09f4-52d0-b4cc-038c097e841f` | 657,855 | `a8c2f6d8-5bde-5fca-8e5c-066114be59bc` · USD 0.0220600 | Y |
| PR-02 | `f9b701f3-5df2-535f-9eda-510761f1fc93` | 631,904 | `725a6126-96f4-572a-b158-ea42c1180fa0` · USD 0.0223100 | Y |
| PR-03 | `bb2e07f2-6b2f-51b8-b0b4-bce07224bddb` | 573,459 | `a1d70a6a-ebb7-554c-a597-36c5692478d8` · USD 0.0206920 | Y |
| PR-04 | `b8218a26-c1e3-56a6-ba66-a55ce221f520` | 610,079 | `1d5e95b0-b440-542f-8b94-ee6ddf05c1dd` · USD 0.0154781 | Y |
| PR-05 | `dc62a9c0-feef-599e-856b-04f4c44877ae` | 713,101 | `a576774e-1ac7-56fb-801c-753f42b5da97` · USD 0.0153479 | Y |

## PR-03 diagnostic

- **Security reviewer called?** Y. The parent ran style, security and architecture in sequence.
- **Received the correct PR-03 diff?** Y. The security reviewer saw the 11-line addition to `internal/payment/client.go` at head `72d19b992b7af937438327676e17a709623331bd`.
- **Returned finding** — One `[HIGH]` for the hardcoded API key on line 3 used for bearer authentication on line 10. The reviewer recommended runtime configuration and constructor injection.
- **Finding preserved in the final review?** Y. The parent kept the finding, severity and fix exactly once.
- **Diagnosis** — The security finding survived consolidation. The [ADR check failed](evaluation.md#trace-cross-reference) because the security reviewer omitted ADR-002 and the parent did not add it. The architecture reviewer read ADR-002 and returned “No architecture findings.” The merge instructions require a configuration recommendation without explicitly requiring the citation.

## Saved span evidence

[PR-03](pr-03-output.md) · LangSmith trace `bb2e07f2-6b2f-51b8-b0b4-bce07224bddb` · `pr_number="3"`

**Security call** · `21cbadc3-2be4-567e-a318-8a2472612a4c`

**Inherited input** · `43d958b8-975f-569d-acae-33bdce630892`

The call and the inherited GitHub diff are linked by `call_103433303a304f88b27f138531a2ed7b`. The excerpts use the masked CLI wording from this run.

```text
spawn_agent  agent_type="security_reviewer"  task_name="security"
+++ b/internal/payment/client.go
@@ -0,0 +1,11 @@
…
+const apiKey = "<redacted>"
…
+func (c Client) Authorization() string {
+    return "Bearer " + apiKey
+}
```

**Security response** · `4fc721c6-40dd-50ba-9b9e-75d889b0bf41`

```text
[HIGH] `internal/payment/client.go:3` hardcodes the payment API key as `const apiKey = "<redacted>"`. Line 10 uses it as the outgoing bearer credential. A real key following this pattern would be exposed in source and compiled binaries. Load the key from runtime secret configuration and inject it into `Client`.
```

**Consolidated review** · [Saved output](pr-03-output.md#internalpaymentclientgo)

```text
## internal/payment/client.go

- [HIGH] Line 3 hardcodes the payment API key as `const apiKey = "<redacted>"`, and line 10 uses it as the outgoing bearer credential. A production key stored this way would be exposed in source and compiled binaries. Load the key from runtime secret configuration and pass it to the `Client` constructor.

## Summary

High 1, Medium 0, Low 0. Highest severity **HIGH**.
```
