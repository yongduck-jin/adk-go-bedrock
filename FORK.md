# Kounta fork

This is Kounta's fork of [`craigh33/adk-go-bedrock`](https://github.com/craigh33/adk-go-bedrock)
(Apache License 2.0), based on upstream **v0.10.15**. Module path:
`github.com/kounta/adk-go-bedrock`.

## Changes from upstream

- **Forced tool choice** (`internal/mappers/tools.go`): map genai
  `ToolConfig.FunctionCallingConfig` onto Bedrock `ToolChoice` — `Mode: ANY` with a single
  allowed name → `ToolChoiceMemberTool` (forces that specific tool); multiple names →
  `ToolChoiceMemberAny`; `Mode: AUTO` → `ToolChoiceMemberAuto`. Upstream sent tool specs but
  dropped the choice, so callers could not *force* a tool. Forcing a tool whose input schema
  is the target schema yields constrained, schema-valid structured output for complex schemas
  that Bedrock's JSON-schema output mode rejects as "too complex".
- **`ResponseJsonSchema` output** (`internal/mappers/request.go`): map genai
  `ResponseJsonSchema` onto Bedrock `OutputConfig` structured output.
- **Dependency bumps** required by the above (`google.golang.org/genai` v1.60.0, aws-sdk-go-v2).
- Removed upstream `examples/` (demo apps not needed by consumers).

Upstream license retained in [`LICENSE`](LICENSE).
