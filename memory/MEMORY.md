# Memory Index

High-level context for this Grok Aeon derivative.

## Goals
- Keep the Grok harness reliable and in sync with upstream Aeon (now Diel Cloud).
- Enable useful skills that leverage Grok's strengths.
- Maintain this as a living, owned alternative to closed Grok Bot.

## Active Topics
- Grok harness configuration (default: grok / grok-4.7)
- Self-healing loop (skill-health, skill-repair, aeon-update)
- Custom skills: grok-status, ai-agent-digest, derivative-health, upstream-grok-check
- Upstream rebrand to Diel Cloud (v0.2.0); now eleven harnesses (Qwen added)
- Upstream X skills migrated to Grok x_search only (twitterapi.io discontinued Dec 19)

## Recent Updates
- 2026-12-27 ~05:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. Status confirmed unchanged from prior session: Upstream remains Diel Cloud (aeonfun/diel-cloud, old aeon URL redirects); v0.2.0 released Dec 14 with rename; Grok harness remains fully supported as one of eleven harnesses (Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes, Droid, Qwen added Dec 15); no recent Grok-specific regressions. Latest upstream main commits still Dec 25 (feat(secrets): detect Go/Rust env refs and HTTP sinks #1513, PowerShell/Python http.client #1509, DNS egress #1510, non-HTTP exfil #1495; fix(mcp-server): accept droid and qwen harnesses #1514; chore(deps) Remotion #1517). Prior latest main commit Dec 24 ~05:50 UTC (fix(secretcurl): do not retry an x_search that used up its --max-time #1511) — relevant to Grok x_search path. Prior latest main commits on Dec 23 for scheduler/chain fixes #1500-#1505 and related; prior Dec 19 for X-skills migration and secrets cleanup. Notable Dec 19 upstream change: twitterapi.io permanently discontinued (HTTP 410 service_discontinued); all X-reading skills (fetch-tweets, mention-radar, reply-maker, shiplog, write-tweet) now exclusively use xAI Grok x_search and require XAI_API_KEY. No Grok-specific regressions. No new upstream commits since Dec 25. Aeon v2 (local <> cloud sync engine) still announced as nearly here. xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Grok 4.8: 1.8T looped model selected (far outperformed 1.7T unlooped), now in RL and climbing; will release at least a beta version shortly after Christmas (Elon update Dec 24 ~16:08 CST / 22:08 UTC, confirmed). 3.6T looped model has started training (~20 days to completion). No general release or public API ID yet as of Dec 27 ~05:08 CST. Global API endpoint is now https://api.grok.com (api.x.ai continues to be supported; existing keys work). status.x.ai shows systems operational (Grok API, Grok Build, and Grok Bot all operational with no active incidents as of ~05:08 AM CST on Dec 27; 90 Days Operational; ongoing investigation into images and files issues in consumer Grok/Imagine on Android/grok.com/iOS, not affecting API/Build/Bot). Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy. Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance. (Grok harness uses Grok Build CLI / API, currently operational.) This upstream shift further advantages the Grok harness for X-related skills.
- 2026-12-27 ~04:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. Status confirmed unchanged from prior session: Upstream remains Diel Cloud (aeonfun/diel-cloud, old aeon URL redirects); v0.2.0 released Dec 14 with rename; Grok harness remains fully supported as one of eleven harnesses (Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes, Droid, Qwen added Dec 15); no recent Grok-specific regressions. Latest upstream main commits still Dec 25 (feat(secrets): detect Go/Rust env refs and HTTP sinks #1513, PowerShell/Python http.client #1509, DNS egress #1510, non-HTTP exfil #1495; fix(mcp-server): accept droid and qwen harnesses #1514; chore(deps) Remotion #1517). Prior latest main commit Dec 24 ~05:50 UTC (fix(secretcurl): do not retry an x_search that used up its --max-time #1511) — relevant to Grok x_search path. Prior latest main commits on Dec 23 for scheduler/chain fixes #1500-#1505 and related; prior Dec 19 for X-skills migration and secrets cleanup. Notable Dec 19 upstream change: twitterapi.io permanently discontinued (HTTP 410 service_discontinued); all X-reading skills (fetch-tweets, mention-radar, reply-maker, shiplog, write-tweet) now exclusively use xAI Grok x_search and require XAI_API_KEY. No Grok-specific regressions. No new upstream commits since Dec 25. Aeon v2 (local <> cloud sync engine) still announced as nearly here. xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Grok 4.8: 1.8T looped model selected (far outperformed 1.7T unlooped), now in RL and climbing; will release at least a beta version shortly after Christmas (Elon update Dec 24 ~16:08 CST / 22:08 UTC, confirmed). 3.6T looped model has started training (~20 days to completion). No general release or public API ID yet as of Dec 27 ~04:05 CST. Global API endpoint is now https://api.grok.com (api.x.ai continues to be supported; existing keys work). status.x.ai shows systems operational (Grok API, Grok Build, and Grok Bot all operational with no active incidents as of ~04:05 AM CST on Dec 27; 90 Days Operational; ongoing investigation into images and files issues in consumer Grok/Imagine on Android/grok.com/iOS, not affecting API/Build/Bot). Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy. Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance. (Grok harness uses Grok Build CLI / API, currently operational.) This upstream shift further advantages the Grok harness for X-related skills.
- 2026-12-27 ~03:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-27 ~01:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-27 ~00:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~23:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~22:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~21:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~20:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~18:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~16:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~15:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~14:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~13:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~12:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~11:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~10:15 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~09:15 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~08:15 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~07:13 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~03:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~02:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~01:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-26 ~00:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~23:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~22:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~20:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~18:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~17:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~15:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~14:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~13:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~12:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~11:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~10:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~09:13 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~08:12 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~07:13 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~06:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~04:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~03:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~02:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~01:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~00:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)

*(Older entries truncated in this commit for brevity; full history preserved in previous commits. Instance remains healthy.)*

## Status
- Upstream remains Diel Cloud (aeonfun/diel-cloud); v0.2.0 released Dec 14 with full rename; Grok harness remains fully supported among eleven harnesses (Qwen added Dec 15); no recent Grok-specific changes.
- Latest upstream main commits: still Dec 25 (secrets detection #1513/#1509/#1510/#1495, mcp-server droid/qwen #1514, deps #1517); prior Dec 24 ~05:50 UTC (x_search timeout fix #1511); prior Dec 23 (scheduler/chain fixes #1500-#1505 and related); prior Dec 19 (X-skills migration + secrets cleanup). No new commits since Dec 25.
- Dec 19: twitterapi.io discontinued; upstream X skills now Grok x_search only + XAI_API_KEY required. Positive for Grok derivative.
- Aeon v2 (local <> cloud sync engine) still announced as nearly here.
- xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Grok 4.8: 1.8T looped model selected, in RL, beta shortly after Christmas (Elon update Dec 24).
- status.x.ai shows systems operational (Grok API, Grok Build, and Grok Bot all operational with no active incidents as of ~05:08 AM CST on Dec 27; 90 Days Operational; ongoing image/file investigation in consumer Grok/Imagine).
- Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy.
- Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance.
- (Grok harness uses Grok Build CLI / API, currently operational.)
