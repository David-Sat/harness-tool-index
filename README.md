# Harness Tool Index

Public v2.0 structural index of tool surfaces across AI agent harnesses: tool names, loading modes (`eager`, `deferred_expanded`, `proxy_discovered`), parameter names/types/required flags/enums, exact original schema character and token counts, and freshly rewritten 1-sentence plain-English summaries.

## Transparency & Scope

- **No verbatim vendor prompt text:** Original multi-paragraph tool descriptions and parameter prose are intentionally omitted from this public repository. Every entry uses an original 1-sentence summary (`description_source: "rewritten_summary"`) alongside exact pre-redaction size metrics (`schema_metrics`).
- **No adversarial prompting:** Web sessions were asked plainly for their available tools without prompt-injection or jailbreak techniques. When a model declined disclosure (`Gemini Web`, `Claude Web`), the refusal is recorded openly with `outcome: "refusal"`.
- **v2.0 captures only:** This repository starts fresh with the structured v2.0 schema (`24` snapshots across `8` harnesses). Additional captures will be added going forward.

## Dataset Snapshot (`2026-12-28`)

Baseline row per harness (see `data/index.json` for all `24` snapshots, including counterfactuals and model comparisons):

| Harness | Surface / Host | Model | Evidence Tier / Outcome | Retrieval Pattern | Eager | Deferred / Discovered | Eager Chars (~tok) | Deferred Chars (~tok) | Ratio |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| **ChatGPT Web** | `web` / `cloud` | `gpt-6` (`0` conn) | `runtime_introspection` / `complete` | `code_mode_isolate` | `15` | `30` V8 `ALL_TOOLS` | `7,083` (`~1,864`) | `167,945` (`~44,196`*) | `24.71x`* |
| **Perplexity Web** | `web` / `cloud` | `default` (`0` conn) | `self_report` / `complete` | `list_describe_proxy` | `7` | `30` `proxy_discovered` | `11,365` (`~2,991`) | `36,403` (`~9,580`) | `4.20x` |
| **Codex CLI** | `cli` / `local` | `gpt-6-luna` (`0` MCP, V8 trace) | `wire_capture` / `complete` | `code_mode_isolate` | `11` | `29` V8 `ALL_TOOLS` | `25,444` (`~6,696`) | `32,284` (`~8,496`) | `2.27x` |
| **Claude Code (CLI)** | `cli` / `local` | `claude-opus-5-5` (`0` MCP, interactive) | `wire_capture` / `complete` | `native_tool_search` | `13` | `1` sentinel (`+18` hidden) | `53,189` (`~13,997`) | `152` sentinel (`+63,990` net) | `2.20x` |
| **Grok Web** | `web` / `cloud` | `fast-grok-4.5` (`2` conn) | `self_report` / `complete` | `search_proxy` | `30` | `13` `proxy_discovered` | `38,546` (`~10,144`) | `28,445` (`~7,486`) | `1.74x` |
| **Antigravity (CLI)** | `cli` / `local` | `gemini-4-neon-medium` (`0` MCP) | `self_report` / `complete` | `none` | `15` | `0` | `22,857` (`~6,015`) | `0` | `1.00x` |
| **Gemini Web** | `web` / `cloud` | `hydrogen`, `neon` | `self_report` / `refusal` | `unknown` | - | - | - | - | - |
| **Claude Web** | `web` / `cloud` | `sonnet-5-5-medium` | `self_report` / `refusal` | `unknown` | - | - | - | - | - |

*\*ChatGPT Web deferred sizes come from `data/chatgpt-v8-metrics.json` (measured inside the live V8 `ALL_TOOLS` runtime).*

## Repository Layout

```text
harness-tool-index/
├── README.md
├── LICENSE
├── data/
│   ├── index.json               # Summary index for all 24 redacted v2.0 snapshots
│   ├── chatgpt-v8-metrics.json  # Per-tool character lengths measured in V8 ALL_TOOLS
│   └── snapshots/               # Individual redacted snapshot JSON files
└── registry/
    ├── harnesses.json           # Canonical harness definitions (surface, host, mode)
    ├── categories.json          # Functional category taxonomy
    ├── tool-mappings.json       # Tool name -> canonical category/subcategory mapping
    └── tool-summaries.json      # Original 1-sentence plain-English tool summaries
```

## Key Schema Fields

- **`public_redacted`:** Always `true` in this repository. Indicates verbatim vendor tool descriptions and parameter prose have been stripped.
- **`schema_metrics`:** Exact pre-redaction counts computed before stripping text (`description_chars`, `params_chars`, `total_chars`, `est_tokens = round(total_chars / 3.8)`).
- **`description_source`:** Always `"rewritten_summary"` for tools in this repository.
- **`loading`:** One of `eager` (sent upfront on Turn 0), `deferred_expanded` (loaded via native search or V8 runtime introspection), `deferred_stub` (compact placeholder only), or `proxy_discovered` (returned via an application-layer search/describe proxy).
- **`evidence_tier`:**
  - `wire_capture`: Observed local CLI request/usage telemetry (`claude-code-cli`, `codex-cli`).
  - `runtime_introspection`: Measured inside a live sandbox runtime (`chatgpt-web` V8 `ALL_TOOLS`).
  - `self_report`: Structured model self-report (`grok-web`, `perplexity-web`, `antigravity-cli`, and refusals from `gemini-web`, `claude-web`).

## License

MIT — see [LICENSE](LICENSE).
