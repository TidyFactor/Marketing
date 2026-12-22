# Skill Card — `tidyfactor-marketing`

## Description
`tidyfactor-marketing` is a direct-response marketing, pillar-cluster SEO, GEO, and MENA growth strategy engine with Contextual Decision Layer (CDL) workflows for AI coding agents.

This skill is **ready for commercial and non-commercial use**.

## Owner
**TidyFactor Engineering** — Maintained under [TidyFactor](https://github.com/TidyFactor) (`hello@tidyfactor.com`).

## License/Terms of Use
[Apache-2.0](LICENSE)

## Use Case
- **Primary users**: Founders, growth marketers, copywriters, and AI coding agents.
- **Intended tasks**: Marketing strategy, content calendars, SEO pillar-clusters, email flows, paid ad copy, promotional pricing math, and copy quality audits.
- **Out of scope / anti-triggers**: Autonomous ad spend mutations or live external API posting without explicit user approval.

## Deployment Geography for Use
Global with MENA/Arabic specialization (8-language documentation).

### Requirements / Dependencies
- **Requires API Key or External Credential**: `No` (local Markdown/Python tooling).
- **Credential Type(s)**: `None`
- **Runtime / External Tools**: `Python 3.12+` (for `scripts/audit_copy.py`), `Node.js 18+`.
- **Network Access**: `None`

Do not include secrets in prompts, logs, or output; use least-privilege credentials and rotate keys as appropriate.

## Known Risks and Mitigations
- **Risk**: Generated marketing copy could make unsubstantiated claims or use banned clichés.
  **Mitigation**: Deterministic `scripts/audit_copy.py` check and explicit anti-slop quality bar require factual verification before publication.
- **Risk**: `tools/build-skill.js` writes packaged archives to `dist/` and syncs agent directories.
  **Mitigation**: Guarded by `fs.lstatSync(...).isSymbolicLink()` (PR #18); `package.json["bin"]` normalized without `"./"` prefixes.

## References
- **Repository**: `https://github.com/TidyFactor/Marketing`
- **Release Tag**: `v1.8.0`
- **Security & Benchmark**: [BENCHMARK.md](BENCHMARK.md) (`SkillSpector v2.14.0 --no-llm`)
- **Baseline**: [`.skillspector-baseline.json`](.skillspector-baseline.json)
- **Detached Signature (OMS)**: `Pending` (trust anchor not yet provisioned; fail-open mode)

## Skill Output
- **Output type(s)**: Markdown briefs, SEO maps, copy assets, and JSON audit outputs.
- **Output format**: Markdown, YAML (`brand.yaml`), JSON.
- **Output parameters**: Confirmed strategy cached locally under `.tidyfactor/`.
- **Side effects & limits**: Read-only during audits; writes marketing collateral only inside the active workspace.

## Skill Version
`v1.8.0` (synchronized with `package.json`, `.tidyfactor`, `brand.yaml`, and `CHANGELOG.md`).

## Ethical Considerations
All claims, statistics, testimonials, and pricing comparisons must be accurate, verifiable, and compliant with regional advertising standards; human review is expected prior to publishing campaigns.
