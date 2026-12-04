# Grok Harness Status — 2026-12-04 ~10:10 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 4.8 remains in beta variants / soft trials for some Bot users; no general release)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)

## Upstream Alignment
Upstream Aeon (aeonfun/aeon) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of December 4, 2026 ~10:10 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: new commits today focused on skill-scan security enhancements (PRs #1421 base64-to-shell, #1422 netcat/socat reverse shells, #1423 interpreter reverse shells, #1424 SARIF output + advisory Security-tab workflow); previous latest was Dec 3 docs sync by aaronjmars for PRs #1409/#1419/#1420 (commit fd41f44); focus on reliability, deps, skill-scan security enhancements, UI polish, docs, CI, and harness expansion (ten total, including Droid via #1384 on Nov 26), with no Grok-specific breaking changes. Aeon v2 with local <> cloud sync engine is nearly here. v0.1.1 security release shipped Dec 1. Grok Build unified 2.x available.

xAI API (docs.x.ai / status.x.ai) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026; knowledge cutoff May 2026). Grok 4.8 remains several model variants in beta with soft trials for some Bot users; no general API availability. status.x.ai shows systems operational (Grok API and Grok Build operational; minor Grok Bot issues today: Google connectors degraded ~1h+, degraded image generation ~14m; no active incidents affecting API as of ~10:10 CST / ~11:10 EST Dec 4; 90 days operational).

No breaking changes observed that affect this starter derivative.

## Active Custom Skills
- `grok-status`: Instance health focused on Grok readiness
- `ai-agent-digest`: Research digest on AI agents / Grok / Aeon
- `derivative-health`: Weekly maintenance recommendations
- `upstream-grok-check`: Weekly upstream Grok harness review

## Recommendations
1. Ensure `XAI_API_KEY` or Grok X-auth is set in Actions secrets for runs.
2. Periodically run or review the enabled weekly skills.
3. For full power, base a production instance on the upstream Aeon template and overlay Grok default + these custom skills.
4. Monitor https://github.com/aeonfun/aeon for harness-adapter updates and the upcoming v2 sync engine. Watch for any future Grok model API availability (e.g., grok-4.8) before updating the model pin.

## Status
**Healthy.** All systems operational on grok-4.7 (no active incidents affecting API). Flagship remains grok-4.7. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2026-12-04 ~10:10 CST per operator instruction "Keep Grok Bot working on its Aeon derivative".
