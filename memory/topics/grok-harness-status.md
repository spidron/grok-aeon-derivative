# Grok Harness Status — 2026-12-14 ~04:06 CST

## Current Configuration
- **Harness**: `grok` (Grok Build CLI)
- **Model**: `grok-4.7` (upstream flagship default; matches this derivative. Grok 4.8 remains in beta variants / soft trials for some Bot users; no general release or public API ID)
- **Auth**: Via X account (`GROK_CREDENTIALS`) or `XAI_API_KEY`
- **Runtime**: Owned on GitHub Actions (public repo for free minutes)

## Upstream Alignment
Upstream Aeon (aeonfun/aeon) continues full multi-harness support (including Grok) behind a unified `run-harness` contract. As of December 14, 2026 ~04:06 CST, Grok harness remains fully stable with `grok-4.7` as default/flagship and native-first auth (GROK_CREDENTIALS → XAI_API_KEY). Recent activity: no Grok-specific changes recently; continues on security enhancements (skill-scan for reverse shells, persistence, base64, systemd, sudoers, PAM privilege-escalation, SARIF output, validate-pack, CodeQL fixes, dashboard path resolution, sc-audit, installers, etc.; Dec 13 dependabot protobufjs bump in webhook, Dec 11 commits on sc-audit Robinhood Chain, Enclaus Pack docs, security slug reservation). Aeon v2 with local <> cloud sync engine is nearly here. Confirmed in upstream docs/harnesses.md: default model for grok is grok-4.7; ten harnesses total (~806 stars).

xAI API (docs.x.ai / status.x.ai / grok.com) lists Grok 4.7 as the current flagship (500k context, $2 input / $6 output per 1M tokens; released Sep 21, 2026). Grok 4.8 remains several model variants in beta with soft trials for some Bot users; no general API availability. status.x.ai (as of ~04:06 CST on Dec 14 / status page updated Dec 14 ~03:59 AM CST / 1:59 AM PST): all systems operational (Grok API, Grok Build, and Grok Bot) with no active incidents.

No breaking changes observed that affect this starter derivative. **Note**: Grok harness uses Grok Build CLI (`grok -p`) or API, which is currently operational.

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
5. Monitor status.x.ai for any future incidents.

## Status
**Healthy.** All systems operational. Flagship remains grok-4.7. Grok is actively maintaining this Aeon derivative as an owned, open alternative to closed Grok Bot. Alignment with upstream remains strong. Continued maintenance confirmed 2026-12-14 ~04:06 CST per operator instruction "Keep Grok Bot working on its Aeon derivative".
