# Grok Harness Status — 2027-01-01 ~17:07 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 5 (grok-5-beta, formerly referred to as Grok 4.8 / 1.8T looped, far outperformed 1.7T unlooped) remains in closed beta for selected enterprise teams only; no general public API access yet as of Jan 1 2027 ~17:07 CST; continued internal progress)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)
- **API Endpoint**: Global now https://api.grok.com (api.x.ai continues to be supported; existing keys work)

## Upstream Alignment
Upstream Aeon (now Diel Cloud at aeonfun/diel-cloud) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of January 1, 2027 ~17:07 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: latest main commits on Jan 1 2027 (chore(deps): clear npm audit findings in webhook and dashboard #1536; chore(deps): bundle Dependabot bumps #1534 — non-harness specific); prior Dec 30 (fix(egress): do not use a proxy that cannot reach GitHub #1525; chore(deps-dev) minimatch bump #1524; Keep workflow names intact at the CLI truncation boundary #1520; fix(validate-config): check inline schedules in CRLF files #1521 — all non-harness specific); prior Dec 27 (token-movers: dated daily candles #1519; fix(cron-due): reject multiline schedules before splitting fields #1516; fix(validate-config): check complete schedules in skills and chains #1506 — schedule validation hardening); prior Dec 25 (feat(secrets): detect Go and Rust env refs and HTTP sinks #1513, PowerShell web cmdlets and Python http.client egress #1509, DNS egress via ping/traceroute/mtr #1510, non-HTTP exfil sinks #1495; fix(mcp-server): accept the droid and qwen harnesses #1514; chore(deps): Remotion packages #1517); prior Dec 24 ~05:50 UTC (fix(secretcurl): do not retry an x_search that used up its --max-time #1511) — relevant to Grok x_search path; prior Dec 23 for scheduler/chain fixes (#1500-#1505, including cron boundaries, dispatch ordering, reactive conditions, chain inputs); prior Dec 19 for X-skills migration to exclusively use Grok x_search (twitterapi.io permanently discontinued with HTTP 410 service_discontinued) and secrets cleanup; these now require XAI_API_KEY. No Grok-specific regressions. Continues on non-harness work (v0.2.0 rebrand to Diel Cloud on Dec 14, docs refresh, tagline updates, security enhancements, Qwen harness added Dec 15 as the eleventh, minor runner fixes). Aeon v2 with local <> cloud sync engine is nearly here. Confirmed in upstream docs/harnesses.md: default model for grok is grok-4.7; eleven harnesses total.

xAI / Grok API (docs.grok.com / docs.x.ai / status.x.ai / grok.com) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026). Grok 5 (grok-5-beta) remains in closed beta for selected enterprise teams only as of Jan 1 2027 ~17:07 CST. Global endpoint is now https://api.grok.com (api.x.ai still supported). status.x.ai (as of ~17:07 CST on Jan 1 2027, page last updated ~5:03 PM EST / ~4:03 PM CST or later): all systems operational (Grok API, Grok Build, Grok Bot, and Grok all 90 Days Operational with no active incidents on core services; investigating delayed/missing Grok replies on X).

No breaking changes observed that affect this starter derivative. **Note**: Grok harness uses Grok Build CLI (`grok -p`) or API; currently fully operational. The upstream X-skill migration further advantages the Grok harness.

## Active Custom Skills
- `grok-status`: Instance health focused on Grok readiness
- `ai-agent-digest`: Research digest on AI agents / Grok / Aeon
- `derivative-health`: Weekly maintenance recommendations
- `upstream-grok-check`: Weekly upstream Grok harness review

## Recommendations
1. Ensure `XAI_API_KEY` or Grok X-auth is set in Actions secrets for runs. (Now even more critical for any X skills.)
2. Periodically run or review the enabled weekly skills.
3. For full power, base a production instance on the upstream Aeon / Diel Cloud template and overlay Grok default + these custom skills.
4. Monitor https://github.com/aeonfun/diel-cloud for harness-adapter updates and the upcoming v2 sync engine. Watch for any future Grok model API availability (e.g., next flagship after grok-4.7) before updating the model pin.
5. Monitor status.x.ai; all systems currently operational.

## Status
**Healthy.** Flagship remains grok-4.7. All xAI systems (Grok API, Grok Build, Grok Bot, Grok) operational. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2027-01-01 ~17:07 CST per operator instruction "Keep Grok Bot working on its Aeon derivative". Upstream X skills now Grok-native. Latest upstream activity includes Jan 1 2027 Dependabot and audit cleanup (#1536/#1534), Dec 30 non-harness fixes (egress, deps, workflow names, validate-config) plus prior Dec 27 token-movers #1519 and schedule validation fixes (#1516/#1506) plus prior secrets egress detection enhancements and mcp-server harness support on Dec 25, plus prior x_search timeout fix on Dec 24. No Grok-specific regressions. Next model (Grok 5 / grok-5-beta) internal progress continues (closed beta for selected enterprise teams only).
