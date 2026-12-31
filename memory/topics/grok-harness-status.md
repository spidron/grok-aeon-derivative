# Grok Harness Status — 2026-12-31 ~10:09 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 4.8 / next model (1.8T looped, far outperformed 1.7T unlooped, now referenced by some as Grok 5) remains in private beta for SpaceX, Tesla and trusted partners only; no general release or public API ID yet as of Dec 31 ~10:09 CST; recent Elon notes confirm continued internal progress and private beta status)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)
- **API Endpoint**: Global now https://api.grok.com (api.x.ai continues to be supported; existing keys work)

## Upstream Alignment
Upstream Aeon (now Diel Cloud at aeonfun/diel-cloud) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of December 31, 2026 ~10:09 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: latest main commits on Dec 30 (fix(egress): do not use a proxy that cannot reach GitHub #1525; chore(deps-dev) minimatch bump #1524; Keep workflow names intact at the CLI truncation boundary #1520; fix(validate-config): check inline schedules in CRLF files #1521 — all non-harness specific); prior Dec 27 (token-movers: dated daily candles #1519; fix(cron-due): reject multiline schedules before splitting fields #1516; fix(validate-config): check complete schedules in skills and chains #1506 — schedule validation hardening); prior Dec 25 (feat(secrets): detect Go and Rust env refs and HTTP sinks #1513, PowerShell web cmdlets and Python http.client egress #1509, DNS egress via ping/traceroute/mtr #1510, non-HTTP exfil sinks #1495; fix(mcp-server): accept the droid and qwen harnesses #1514; chore(deps): Remotion packages #1517); prior Dec 24 ~05:50 UTC (fix(secretcurl): do not retry an x_search that used up its --max-time #1511) — relevant to Grok x_search path; prior Dec 23 for scheduler/chain fixes (#1500-#1505, including cron boundaries, dispatch ordering, reactive conditions, chain inputs); prior Dec 19 for X-skills migration to exclusively use Grok x_search (twitterapi.io permanently discontinued with HTTP 410 service_discontinued) and secrets cleanup; these now require XAI_API_KEY. No Grok-specific regressions. Continues on non-harness work (v0.2.0 rebrand to Diel Cloud on Dec 14, docs refresh, tagline updates, security enhancements, Qwen harness added Dec 15 as the eleventh, minor runner fixes). Aeon v2 with local <> cloud sync engine is nearly here. Confirmed in upstream docs/harnesses.md: default model for grok is grok-4.7; eleven harnesses total.

xAI / Grok API (docs.grok.com / docs.x.ai / status.x.ai / grok.com) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026). Grok 4.8 / next model remains in private beta only as of Dec 31 ~10:09 CST. Global endpoint is now https://api.grok.com (api.x.ai still supported). status.x.ai (as of ~10:09 CST on Dec 31): Grok API operational, Grok Bot operational; Grok Build degraded (90 Days) and Grok degraded (90 Days) due to ongoing investigation into sign-in failing for paid users across X, grok.com, and Grok Build CLI (Terminal UI); no full outages. Prior elevated errors for Voice and Grok Build Desktop on Dec 30 resolved; earlier degradation incident on Dec 28 resolved.

No breaking changes observed that affect this starter derivative. **Note**: Grok harness uses Grok Build CLI (`grok -p`) or API; API paths operational; Build CLI may be impacted by sign-in issues. The upstream X-skill migration further advantages the Grok harness.

## Active Custom Skills
- `grok-status`: Instance health focused on Grok readiness
- `ai-agent-digest`: Research digest on AI agents / Grok / Aeon
- `derivative-health`: Weekly maintenance recommendations
- `upstream-grok-check`: Weekly upstream Grok harness review

## Recommendations
1. Ensure `XAI_API_KEY` or Grok X-auth is set in Actions secrets for runs. (Now even more critical for any X skills; prefer API key if Build CLI sign-in is impacted.)
2. Periodically run or review the enabled weekly skills.
3. For full power, base a production instance on the upstream Aeon / Diel Cloud template and overlay Grok default + these custom skills.
4. Monitor https://github.com/aeonfun/diel-cloud for harness-adapter updates and the upcoming v2 sync engine. Watch for any future Grok model API availability (e.g., next flagship after grok-4.7) before updating the model pin.
5. Monitor status.x.ai; Grok API operational with Build sign-in investigation ongoing. Prefer pure API paths where possible if future Build incidents occur.

## Status
**Healthy.** Flagship remains grok-4.7. Grok API and Grok Bot operational; Grok Build degraded due to sign-in investigation. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2026-12-31 ~10:09 CST per operator instruction "Keep Grok Bot working on its Aeon derivative". Upstream X skills now Grok-native. Latest upstream activity includes Dec 30 non-harness fixes (egress, deps, workflow names, validate-config) plus prior Dec 27 token-movers #1519 and schedule validation fixes (#1516/#1506) plus prior secrets egress detection enhancements and mcp-server harness support on Dec 25, plus prior x_search timeout fix on Dec 24. No Grok-specific regressions. Next model (Grok 4.8 / Grok 5) internal progress continues (private beta only).
