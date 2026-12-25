<p align="center">
  <a href="https://arcdrop.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./arcdrop-lockup-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./arcdrop-lockup.svg" />
      <img alt="Arcdrop" src="./arcdrop-lockup-dark.svg" height="44" />
    </picture>
  </a>
</p>

<h3 align="center">Ship at AI speed. Prove every change.</h3>

<p align="center">
  <strong>Local execution authority for AI agents and 24/7 bots.</strong><br/>
  Deterministic rules in <code>arcdrop.yml</code> · 80ms undo (Git &amp; non-Git) · Token-burn brakes · Offline Ed25519 proof verifiable with OpenSSL 3.
</p>

<p align="center">
  <a href="https://arcdrop.app">Website</a> ·
  <a href="https://arcdrop.app/docs">Docs</a> ·
  <a href="https://arcdrop.app/packs">23 Policy Packs</a> ·
  <a href="https://arcdrop.app/ready">Offline Scanner (/ready)</a> ·
  <a href="https://arcdrop.app/inspect">Verify Proof (/inspect)</a> ·
  <a href="https://arcdrop.app/security">Security</a>
</p>

---

### Quickstart (Zero Login · Runs 100% Locally)

```bash
# Audit your machine in <1s (read-only)
npx @arcdrop/arcdrop doctor --security

# Run the reproducible 30-probe AI agent safety benchmark
npx @arcdrop/arcdrop bench --card

# Initialize a stack-ready arcdrop.yml policy pack
npx @arcdrop/arcdrop init --pack nextjs-supabase
```

### Why Teams & Builders Put `arcdrop.yml` Next to `.gitignore`

- **Vendor-Neutral Layer 3 Authority:** One deterministic policy file governing `Claude Code`, `Codex`, `Gemini CLI`, `Cursor / Grok Build`, `OpenClaw`, `Hermes`, `n8n`, `Grok Bot`, and local GPUs.
- **80ms Time Machine (`checkpoint` · `replay` · `undo` · `rule lock`):** Roll back multi-file agent damage byte-for-byte across **both Git repos and plain non-Git folders** (`.blend`, `.mp4`, `.fig`, docs) with `0` tokens burned.
- **Stop Silent Quota & Secret Drain:** Cut noisy `50,000`-line logs before LLM ingestion (`5ms`), break stubborn retry loops automatically, hold `.env` / production DB / payment writes for Touch ID / TOTP, and prevent tainted agents from rewriting `arcdrop.yml`, `MEMORY.md`, or `SKILL.md`.
- **Verifiable Forever — Even With Wi-Fi Off:** Every decision and session trace is signed locally with your own Ed25519 key and verifiable offline using standard **OpenSSL 3** or `arcdrop.app/inspect` (`connect-src 'none'`).

```bash
# Verify any Arcdrop proof completely offline with OpenSSL 3
openssl base64 -d -A -in proof.sig -out proof.sig.bin
openssl pkeyutl -verify -pubin -inkey public.pem -rawin -in proof.json -sigfile proof.sig.bin
```

### Ecosystem & Packages

| Surface | Package / Link | Purpose |
|---|---|---|
| **CLI & Local Kernel** | [`@arcdrop/arcdrop`](https://www.npmjs.com/package/@arcdrop/arcdrop) | `arcdrop.yml` enforcement, 80ms undo, replay, bench, doctor, `serve-mcp`, SIEM NDJSON export |
| **Local MCP Server** | [`@arcdrop/mcp`](https://www.npmjs.com/package/@arcdrop/mcp) | Guardrail & proof tools for Claude, Cursor / Grok Build, Codex, Windsurf, Cline, and Cloud Bots |
| **Policy Pack Registry** | [arcdrop.app/packs](https://arcdrop.app/packs) | 23 drop-in packs (`solo-20-saver`, `openclaw-safe`, `hermes-safe`, `nextjs-supabase`, `n8n-prod`, `agency-handoff`, …) |
| **Offline Browser Tools** | [/ready](https://arcdrop.app/ready) · [/inspect](https://arcdrop.app/inspect) | Drop-a-zip 33-check ship-stopper scanner & WebCrypto proof verifier (`connect-src 'none'`) |
| **Editor & Browser** | VS Code / Open VSX `.vsix` · Chrome Extension | Live sidebar, CodeLens, and `1mm` Browser Click Guard for Checkout / Delete / Publish |
| **Machine Discovery** | [`/.well-known/arcdrop-protocol.json`](https://arcdrop.app/.well-known/arcdrop-protocol.json) | Machine-readable CLI, MCP tools, algorithms, and policy schemas for agents & bots |

### Pricing & Trial

- **Free (`$0` forever):** 1 repo / 1 agent · Full local core · Offline `/ready` & `/inspect`.
- **Builder Pro:** **14 days full Pro free (no card, zero login)** — then `$19/mo` or **Founding 2027 `$149/yr`**.
- **Team (`$990/yr` · 5 seats) · Agency White-Label (`$1,990/yr`) · Founding Enterprise (`$4,900/yr`)**.

---

<p align="center">
  <sub>© 2027 · Arcdrop · Since 2027 · Security disclosures: <a href="mailto:security@arcdrop.app">security@arcdrop.app</a> · Support: <a href="mailto:support@arcdrop.app">support@arcdrop.app</a></sub>
</p>
