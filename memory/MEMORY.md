## Goals
- Keep the Grok harness reliable and in sync with upstream Aeon (now Diel Cloud).
- Enable useful skills that leverage Grok's strengths.
- Maintain this as a living, owned alternative to closed Grok Bot.

## Active Topics
- Grok harness configuration (default: grok / grok-4.7)
- Self-healing loop (skill-health, skill-repair, aeon-update / diel-cloud-update)
- Custom skills: grok-status, ai-agent-digest, derivative-health, upstream-grok-check
- Upstream rebrand to Diel Cloud (v0.2.0); eleven harnesses (Qwen added)

## Recent Updates
- 2027-01-02 ~03:07 CST: Operator instruction "Keep Grok Bot working on its Aeon derivative" executed. Status confirmed healthy. Upstream remains Diel Cloud (aeonfun/diel-cloud, old aeon URL redirects); v0.2.0 released Dec 14 with rename; Grok harness remains fully supported as one of eleven harnesses (Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes, Droid, Qwen added Dec 15); no recent Grok-specific regressions. Latest upstream main commits: Jan 1 2027 chore(deps): clear npm audit findings in webhook and dashboard #1536, chore(deps): bundle Dependabot bumps #1534 (non-harness specific). No new commits since Jan 1. Notable Dec 19: twitterapi.io permanently discontinued; all X-reading skills now exclusively use xAI Grok x_search and require XAI_API_KEY. No Grok-specific regressions. Aeon v2 (local <> cloud sync engine) still announced as nearly here. xAI / Grok API (docs.grok.com) lists Grok 5 Beta as the new frontier/flagship model for coding, agentic tasks, and knowledge work (576k context, beta pricing $1/$3 per 1M tokens), but API access is limited to selected enterprise teams during the beta; Grok 4.7 remains the recommended model for general use (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API). Global API endpoint is now https://api.grok.com (api.x.ai continues to be supported; existing keys work). status.x.ai (as of ~03:07 CST on Jan 2 2027, page last updated ~4:04 AM EST / ~3:04 AM CST): all systems operational (Grok API, Grok Build, Grok Bot, and Grok all 90 Days Operational with no active incidents on core services; investigating delayed/missing Grok replies on X). Custom skills, aeon.yml, STRATEGY.md, SOUL.md, and configs verified healthy. Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance.
- 2027-01-02 ~02:09 CST: Previous maintenance session confirmed healthy status.
