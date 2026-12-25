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
- 2026-12-25 ~09:13 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. Upstream remains Diel Cloud (aeonfun/diel-cloud, old aeon URL redirects); v0.2.0 released Dec 14 with rename; Grok harness remains fully supported as one of eleven harnesses (Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes, Droid, Qwen added Dec 15); no recent Grok-specific regressions. Latest upstream main commits Dec 25 (feat(secrets): detect Go/Rust env refs and HTTP sinks #1513, PowerShell/Python http.client #1509, DNS egress #1510, non-HTTP exfil #1495; fix(mcp-server): accept droid and qwen harnesses #1514; chore(deps) Remotion #1517). Prior latest main commit Dec 24 ~05:50 UTC (fix(secretcurl): do not retry an x_search that used up its --max-time #1511) — relevant to Grok x_search path. Prior latest main commits on Dec 23 for scheduler/chain fixes #1500-#1505 and related; prior Dec 19 for X-skills migration and secrets cleanup. Notable Dec 19 upstream change: twitterapi.io permanently discontinued (HTTP 410 service_discontinued); all X-reading skills (fetch-tweets, mention-radar, reply-maker, shiplog, write-tweet) now exclusively use xAI Grok x_search and require XAI_API_KEY. No Grok-specific regressions. Aeon v2 (local <> cloud sync engine) still announced as nearly here. xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Grok 4.8: 1.8T looped model selected (far outperformed 1.7T unlooped), now in RL and climbing; will release at least a beta version shortly after Christmas (Elon update Dec 24 ~16:08 CST / 22:08 UTC, confirmed). 3.6T looped model has started training (~20 days to completion). No general release or public API ID yet as of Dec 25 ~09:13 CST. Global API endpoint is now https://api.grok.com (api.x.ai continues to be supported; existing keys work). status.x.ai shows systems operational (Grok API, Grok Build, and Grok Bot all operational with no active incidents as of ~09:13 CST on Dec 25; 90 Days Operational). Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy. Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance. (Grok harness uses Grok Build CLI / API, currently operational.) This upstream shift further advantages the Grok harness for X-related skills.
- 2026-12-25 ~08:12 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~07:13 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~06:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~04:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~03:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~02:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~01:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-25 ~00:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~23:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~21:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~20:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~19:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~18:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~17:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~09:14 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~08:20 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~07:15 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~06:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~05:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-24 ~02:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~19:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~18:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~16:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~15:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~13:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~12:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~11:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~10:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~09:11 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~07:14 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~06:11 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~05:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~04:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-23 ~00:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~23:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~22:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~21:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~20:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~19:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~18:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~17:11 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~16:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~15:10 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~14:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~13:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~12:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~08:15 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~07:14 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~06:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~05:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~04:06 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~03:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~01:09 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-22 ~00:08 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)
- 2026-12-21 ~23:05 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. (Prior entry retained for history.)

*(Older entries truncated in this commit for brevity; full history preserved in previous commits. Instance remains healthy.)*

## Status
- Upstream remains Diel Cloud (aeonfun/diel-cloud); v0.2.0 released Dec 14 with full rename; Grok harness remains fully supported among eleven harnesses (Qwen added Dec 15); no recent Grok-specific changes.
- Latest upstream main commits: Dec 25 (secrets detection #1513/#1509/#1510/#1495, mcp-server droid/qwen #1514, deps #1517); prior Dec 24 ~05:50 UTC (x_search timeout fix #1511); prior Dec 23 (scheduler/chain fixes #1500-#1505 and related); prior Dec 19 (X-skills migration + secrets cleanup).
- Dec 19: twitterapi.io discontinued; upstream X skills now Grok x_search only + XAI_API_KEY required. Positive for Grok derivative.
- Aeon v2 (local <> cloud sync engine) still announced as nearly here.
- xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Grok 4.8: 1.8T looped model selected, in RL, beta shortly after Christmas (Elon update Dec 24).
- status.x.ai shows systems operational (Grok API, Grok Build, and Grok Bot all operational with no active incidents as of ~09:13 CST on Dec 25; 90 Days Operational).
- Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy.
- Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance.
- (Grok harness uses Grok Build CLI / API, currently operational.)
