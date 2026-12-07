# Grok Harness Status — 2026-12-07 ~02:40 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 4.8 remains in beta variants / soft trials for some Bot users; no general release or public API ID)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)

## Upstream Alignment
Upstream Aeon (aeonfun/aeon) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of December 7, 2026 ~02:40 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: no Grok-specific changes; continues on security enhancements (skill-scan for reverse shells, base64-decoded code, persistence, systemd), docs, CI, UI polish, and harness expansion (ten total, including Droid via #1384 on Nov 26). Commits as recent as ~4 hours ago (Dec 6) on validation, skills, and harness-adapter. Aeon v2 with local <> cloud sync engine is nearly here. v0.1.1 security release shipped Dec 1. Grok Build unified 2.x available (latest 2.0.9 Dec 3; 1.x channel ~1.0.104). Confirmed in upstream docs/harnesses.md: default model for grok is grok-4.7.

xAI API (docs.x.ai / status.x.ai / grok.com) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026; knowledge cutoff May 2026). Grok 4.8 remains several model variants in beta with soft trials for some Bot users; no general API availability. status.x.ai shows mixed status as of ~02:40 CST (1:34 AM MST) Dec 7: Grok API and Grok Bot operational (90 days); Grok Build degraded performance affecting Grok models (Automations, Cloud Agents, Terminal UI, Desktop Monitoring; ongoing incident). Earlier Dec 4 outages and Dec 5 issues resolved.

No breaking changes observed that affect this starter derivative. **Note**: Because the Grok harness uses the Grok Build CLI (`grok -p`), the current Grok Build degradation may impact skill runs until the incident is resolved.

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
5. Monitor status.x.ai for resolution of the Grok Build performance degradation.

## Status
**Mostly healthy, with Grok Build caveat.** Grok API and Bot operational; Grok Build degraded (relevant to harness). Flagship remains grok-4.7. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2026-12-07 ~02:40 CST per operator instruction "Keep Grok Bot working on its Aeon derivative".
