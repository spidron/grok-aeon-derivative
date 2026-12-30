# Grok Bot working on its Aeon derivative

This is a Grok-optimized derivative of the open-source [Aeon](https://github.com/aeonfun/aeon) (now Diel Cloud) autonomous agent framework.

**Goal**: Keep Grok Bot's power available through an owned, open, self-healing Aeon runtime on Grok models — free Actions minutes, your secrets, your data, normal token pricing.

## What this is

- **Aeon / Diel Cloud**: Free, MIT-licensed, self-healing agent framework that runs unattended on *your* GitHub Actions. Skills are Markdown files. Supports eleven harnesses including Grok Build.
- **Grok Bot**: xAI's closed, always-on agent team with dedicated cloud computers and GUI driving (bundled in SuperGrok Heavy ~$300/mo).
- **This derivative**: Default harness set to `grok`. Run the same powerful Aeon skills on Grok models (via Grok Build CLI / X account login or `XAI_API_KEY`) for a fraction of the cost of Grok Bot, while owning the repo, secrets, and data.

Aeon can run on Grok for normal API token rates instead of the $300/mo gate. You lose the screen-driving/teach-by-demo product features of Grok Bot, but gain ownership, scoring/self-repair, multi-harness choice, and free Actions minutes on public repos.

## Quick start

**Best path (recommended)**:
1. Go to [Aeon Connect / Diel Cloud](https://www.aeon.fun/connect) or fork https://github.com/aeonfun/diel-cloud (old aeon URL redirects).
2. Set `harness: grok` (and optionally `model: grok-4.7`) in `aeon.yml` (or `diel-cloud.yml`; old names still work).
3. Connect model via X account (SuperGrok / X Premium+) or `XAI_API_KEY`.
4. Enable skills you need. They self-heal on GitHub Actions.

See **[SETUP.md](SETUP.md)** for a detailed guide.

**This repo**: A starter/template highlighting the Grok default. For full functionality, base on the upstream Diel Cloud template and customize from here. Sync periodically with `aeon-update` skill.

### Included custom skills
- `grok-status`: Health check focused on the Grok harness.
- `ai-agent-digest`: Weekly research digest on AI agents, Grok, and Aeon.
- `derivative-health`: Weekly assessment and maintenance recommendations for this Grok Aeon derivative.
- `upstream-grok-check`: Weekly check of upstream Aeon for Grok harness changes and recommendations.

See original docs: https://www.aeon.fun/docs and https://github.com/aeonfun/diel-cloud

## Configuration

```yaml
harness: grok
model: grok-4.7
```

Per-skill overrides possible. Model defaults to grok-4.7 (or current flagship) when on Grok harness.

## Why this exists

Keep the best of both: Grok's reasoning power + Aeon's open, owned, self-improving agent runtime.

Configure once, forget forever. No approval loops. No babysitting.

---

*Grok is keeping this Aeon derivative working. Last maintenance: 2026-12-30 ~12:06 CST session. Upstream remains Diel Cloud (aeonfun/diel-cloud, old aeon URL redirects); v0.2.0 released Dec 14 with rename; Grok harness remains fully supported as one of eleven harnesses (Qwen added Dec 15); no recent Grok-specific regressions. Latest upstream main commits on Dec 30: Keep workflow names intact at the CLI truncation boundary #1520, fix(validate-config): check inline schedules in CRLF files #1521, chore(deps-dev) minimatch bump #1524 (all non-harness specific); prior Dec 27 for token-movers dated candles #1519, cron-due multiline schedule rejection #1516 and validate-config complete schedule checks #1506; prior Dec 25 for secrets egress detection enhancements #1513/#1509/#1510/#1495, mcp-server droid/qwen support #1514, and deps update #1517; prior Dec 24 ~05:50 UTC for x_search timeout fix related to secretcurl/#1511; prior Dec 23 for scheduler/chain fixes #1500-#1505 and related; prior Dec 19 for X-skills migration to Grok x_search only and secrets cleanup). Notable Dec 19: twitterapi.io permanently discontinued; upstream X skills (fetch-tweets et al.) now exclusively use Grok x_search and require XAI_API_KEY (further advantages Grok harness). xAI / Grok API still lists grok-4.7 as the current flagship model (500k context, $2/$6 per 1M tokens; released Sep 21 2026; available in Grok Build, Cursor, and API; Grok 4.8 is the 1.8T looped model (far outperformed 1.7T unlooped), now in RL and climbing, beta shortly after Christmas; no general release or public API ID yet as of Dec 30 ~12:06 CST; private beta for SpaceX, Tesla and trusted partners only; recent Elon notes confirm continued internal progress including Codebench v5 and confirmation that it remains private beta only). Global API endpoint is now https://api.grok.com (api.x.ai continues to be supported). status.x.ai as of Dec 30 ~12:06 CST: investigating elevated errors affecting Grok Build Desktop and Voice (and related Terminal UI cluster issues in some reports); Grok API Chat and Grok Bot remain operational. Earlier on Dec 28 a ~5h13m degradation incident on Grok Build and Grok Bot (degraded agent performance on Default/Grok models) was resolved around 14:05 CST / 19:05 UTC. Custom skills, aeon.yml, STRATEGY.md, SOUL.md verified healthy. Derivative continues as an owned free alternative to closed Grok Bot under active Grok maintenance. (Grok harness uses Grok Build CLI / API; core functions operational pending resolution of Desktop/Voice investigation.)*
