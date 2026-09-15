# ATR Interop

`prompt-protection/atr` makes the engine consume and emit [Agent Threat Rules](https://github.com/Agent-Threat-Rule/agent-threat-rules), the Sigma-style open standard for agent threats adopted by Microsoft, Cisco, MISP and SigmaHQ.

## Loading a pack

```ts
import { loadAtrRules, toAtrFindings } from 'prompt-protection/atr';
import { parseAtrYaml } from 'prompt-protection/atr/yaml';   // optional `yaml` peer

const { rules, report } = loadAtrRules(await parseAtrYaml(packYaml), {
  agentSource: 'llm_input',   // spec §5.1 event type
  scanTarget: 'mcp',          // keep rules with scan_target mcp or unset
  lane: 'enforce',            // stable maturity only; 'hunt' keeps every non-draft rule
});

const result = analyzePrompt(text, { customRules: rules });
const findings = toAtrFindings(result);
// { matches: [{ rule_id: 'ATR-2026-00001', severity, confidence, matched_conditions, references }], engine: { rules_version } }
```

Core never parses YAML. The `yaml` package is an optional peer loaded on demand; a hand-rolled subset parser would silently corrupt regex sources.

## What maps

| ATR operator | Compiled as |
|---|---|
| `regex` | JavaScript regex with flags `gi`; leading `(?i)` / `(?is)` / `(?im)` stripped, `s` rewrites `.` to `[\s\S]` |
| `contains` | escaped literal |
| `exact` | `^literal$`, anchored to the whole normalised input |
| `starts_with` | `^literal` |

Weight comes from severity (critical 10, high 8, medium 6, low 4, informational 2), precision from `tags.confidence`. One PatternRule per compiled condition, all sharing `atr:<id>`, so the scorer's diminishing-returns logic treats an ATR rule as one rule.

## What is skipped, and says so

Every skip lands in `report.skipped` with the rule id and a reason. Nothing is approximated.

| Reason | Meaning |
|---|---|
| `draft-or-deprecated` | the spec says skip these |
| `lane-excluded` | enforce lane and maturity is not stable |
| `scan-target-mismatch`, `agent-source-mismatch` | spec §5.2 and §5.1 filters |
| `and-conditions-unsupported` | `condition: all` with more than one condition |
| `named-conditions-unsupported` | named, behavioural or sequence formats |
| `field-not-applicable` | condition targets a field the call site does not carry |
| `unsupported-syntax`, `invalid-regex` | PCRE-only constructs, or anything `new RegExp` refuses |

## Differences from the reference engine

We scan normalised text: zero-width and bidi characters stripped, homoglyphs folded, base64 and percent encoding decoded, lowercased. ATR rules that target zero-width characters or rely on case cannot fire here because the obfuscation they detect is already gone. `^` and `$` mean whole-input, not line. The ATR conformance corpus is proposed, not ratified, so the claim is "spec behaviour verified by our own suite" (`tests/atr/conformance.test.ts`), never "ATR-certified".

## Mappings on native rules

`PatternRule.mappings` carries OWASP LLM Top 10 (2025) and MITRE ATLAS ids for 62 of the 106 input rules, with a CI floor on coverage that only ratchets up. OWASP Agentic (ASI) ids are added once verified against the published list. Unmapped rules emit empty references rather than invented ids.
