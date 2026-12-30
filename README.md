# Cloudflare Security Audit Skill — Multi-Agent Codebase Auditor | Setup Guide

Companion giveaway page for **@kiru.tech** (Katalyst Productions) Reel 022 (*"Cloudflare's skill that sends AI agents to find security holes in your app"*).

- **Live Guide:** `https://skillahollic.github.io/cloudflare-security-audit/`
- **Official Cloudflare Repo:** https://github.com/cloudflare/security-audit-skill (MIT License)

## Quick Install

```bash
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

## Exact Prompt to Run

Launch your coding agent **outside** the target repository directory (so the target repo's own instructions don't interfere), point it at the target repo path, and type:

```text
security audit this codebase
```

## How the Multi-Agent Workflow Works

1. **Map & Recon (`advise.cjs`):** Maps entry points, data flows, sinks, and trust boundaries across your app.
2. **Coverage-Led Hunt:** Separate agents hunt for prompt injection, auth/authorization bugs, cross-tenant data leaks, and injection flaws using externalized coverage ledgers.
3. **Adversarial Verifier:** Every candidate finding goes to an independent agent whose only job is to try to prove it wrong — separating **confirmed findings** from items that still need manual checking.

## Honest Safety & Limitation Notes (Verified 2026-12-30)

- **Run inside an OS-enforced sandbox:** Execute target code/tests only inside a disposable container or VM (Docker / Podman) with no external network access (except your model API), empty/sanitized env vars, and never mount your home directory.
- **Run multiple passes:** A single pass typically finds only a portion of bugs — run follow-up passes (using the generated ledger/baseline) because each run often surfaces new findings.
- **Not a standalone security guarantee:** MIT open source and the starting point for Cloudflare's own vulnerability-hunting workflow, but it will **not** make your app safe on its own. Combine it with manual review, dependency updates, and real penetration testing.
- **Model token cost:** The skill itself is $0 (MIT), but multi-agent audits consume real frontier-model tokens (Cloudflare notes roughly $15–$100 per service depending on repo size).
