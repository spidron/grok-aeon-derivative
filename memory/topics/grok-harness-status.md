# Grok Harness Status — 2026-12-23 ~13:05 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 4.8 announced by Musk on Dec 17/18 to ship next week (week of Dec 21) as 1.7T major improvement over 4.7 but not yet a leading model; no general release or public API ID yet as of Dec 23 ~13:05 CST)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)
- **API Endpoint**: Global now https://api.grok.com (api.x.ai continues to be supported; existing keys work)

## Upstream Alignment
Upstream Aeon (now Diel Cloud at aeonfun/diel-cloud) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of December 23, 2026 ~13:05 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: Dec 23 commits for scheduler fixes (#1500/#1501/#1502), state fold (#1502), and deps; prior Dec 19 commits migrated all X-reading skills to exclusively use Grok x_search (twitterapi.io permanently discontinued with HTTP 410 service_discontinued); these now require XAI_API_KEY. No Grok-specific regressions. Continues on non-harness work (v0.2.0 rebrand to Diel Cloud on Dec 14, docs refresh, tagline updates, security enhancements, Qwen harness added Dec 15 as the eleventh, minor runner fixes). Aeon v2 with local <> cloud sync engine is nearly here. Confirmed in upstream docs/harnesses.md: default model for grok is grok-4.7; eleven harnesses total.

xAI / Grok API (docs.grok.com / docs.x.ai / status.x.ai / grok.com) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026). Grok 4.8 announced to ship next week (week of Dec 21, 1.7T, major improvement over 4.7, not yet leading); no general API availability as of Dec 23 ~13:05 CST. Global endpoint is now https://api.grok.com (api.x.ai still supported). status.x.ai (as of ~13:05 CST on Dec 23): systems operational (Grok API, Grok Build, Grok Bot all operational with no active incidents reported; 90 Days Operational; prior Dec 21 degraded performance on Grok 4.7 Coding resolved after ~1h44m).

No breaking changes observed that affect this starter derivative. **Note**: Grok harness uses Grok Build CLI (`grok -p`) or API, currently operational. The upstream X-skill migration further advantages the Grok harness.

## Active Custom Skills
- `grok-status`: Instance health focused on Grok readiness
- `ai-agent-digest`: Research digest on AI agents / Grok / Aeon
- `derivative-health`: Weekly maintenance recommendations
- `upstream-grok-check`: Weekly upstream Grok harness review

## Recommendations
1. Ensure `XAI_API_KEY` or Grok X-auth is set in Actions secrets for runs. (Now even more critical for any X skills.)
2. Periodically run or review the enabled weekly skills.
3. For full power, base a production instance on the upstream Aeon / Diel Cloud template and overlay Grok default + these custom skills.
4. Monitor https://github.com/aeonfun/diel-cloud for harness-adapter updates and the upcoming v2 sync engine. Watch for any future Grok model API availability (e.g., grok-4.8) before updating the model pin.
5. Monitor status.x.ai; systems currently operational. Consider migrating clients to api.grok.com if preferred (keys remain compatible).

## Status
**Healthy.** Flagship remains grok-4.7. Systems operational with no active incidents. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2026-12-23 ~13:05 CST per operator instruction "Keep Grok Bot working on its Aeon derivative". Upstream X skills now Grok-native. New upstream scheduler fixes landed today with no Grok impact.
