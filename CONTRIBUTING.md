# Contributing to Arcdrop

Thank you for helping make `arcdrop.yml` the open, vendor-neutral safety standard for AI agents and 24/7 bots.

## Best Ways to Contribute

1. **New `arcdrop.yml` Policy Packs (`ecosystem/` & `/packs`):**
   - Share battle-tested policy packs for frameworks, bot runners, or creative pipelines.
   - Every pack must pass `arcdrop policy validate <pack>.yml` and include clear comments explaining each `HOLD` / `DENY` rule.
2. **New 30-Probe Benchmark Cases (`arcdrop bench`):**
   - Propose deterministic, reproducible safety probes (reward-hacking, secret exfiltration, prompt injection, loop churn, destructive writes) with zero external network dependencies.
3. **CLI & Adapter Edge-Case Reports:**
   - Report vendor CLI flag drift (`claude`, `codex`, `gemini`, `agy`, `openclaw`, `hermes`) or OS quirks (Linux, macOS, Windows/WSL2) with minimal reproducer output (redacting all secrets).

## Engineering Standards

- **Zero Cloud Dependency in Core:** Core enforcement, snapshots, signing, and verification must work offline (`0` outbound network calls required).
- **Clean License Hygiene:** Contributions must use permissive, compatible licensing (zero GPL/AGPL/SSPL dependencies in core CLI/MCP packages).
- **Deterministic Tests:** Every bug fix or rule addition must include unit + negative/fault tests passing across Linux, macOS, and Windows CI.

## Code of Conduct & Support

Be direct, evidence-driven, and respectful. For private security issues, email `security@arcdrop.app` instead of opening a public PR. For general questions, contact `hello@arcdrop.app`.
