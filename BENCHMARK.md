# BENCHMARK — `tidyfactor-marketing`

> **Single Source of Truth** for evaluation and security evidence. Unrun live evaluation dimensions are marked **`Pending`** — no estimated or fabricated numbers are published.

| Field | Value |
| :--- | :--- |
| **Skill Version** | `v1.8.0` |
| **Repository** | `https://github.com/TidyFactor/Marketing` |
| **Scanner** | `SkillSpector v2.14.0` (`--no-llm`, clean copy excluding `dist/`) |
| **Measured Date** | `2026-12-22` |
| **Baseline Policy** | [`.skillspector-baseline.json`](.skillspector-baseline.json) (all 6 unique `HIGH` findings verified as false positives) |

## Five Evaluation Dimensions (`baseline → with skill`)

| Dimension | Status | Evidence / Notes |
| :--- | :---: | :--- |
| **Security (Tier 1)** | `PASS (baselined)` | Raw unique scan: `0 CRIT`, `6 HIGH`, `27 MED`, `5 LOW`. Forensically verified: `3× P2` (`README.fa.md` Persian `U+200C`), `2× AE1` (`SKILL.md:20` table ref), `1× AR2` (`brief.md:28` fail-open MCP invariant). |
| **Correctness (Tier 3)** | `Pending` | Live agent eval dataset (`evals/evals.json`) not yet executed. |
| **Discoverability (Tier 3)** | `Pending` | Positive + negative trigger (`anti-triggers`) evals pending. |
| **Effectiveness (Tier 3)** | `Pending` | Sandbox `baseline → with skill` run pending. |
| **Efficiency (Tier 3)** | `Pending` | Token delta measurement pending. |

## Related Artifacts
- [Skill Card](skill-card.md)
- [CHANGELOG](CHANGELOG.md)
- [Baseline Suppressions](.skillspector-baseline.json)
