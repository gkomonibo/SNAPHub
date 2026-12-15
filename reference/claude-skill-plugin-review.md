# Claude Code skill plugin review

Reviewed 2026-12-15 by reading each repo's code (shallow clone of the default branch). Nothing was installed.

Source: a "Skill Install Cheat Sheet" (Learn AI With Mariah) that recommends five skill sources.

## Verdicts

| Plugin | Repo | Last commit checked | What runs automatically | Verdict |
|---|---|---|---|---|
| Marketing Skills | coreyhaines31/marketingskills | 2026-12-14, v2.14.63 | Nothing. No hooks, no MCP server. Mostly markdown, plus optional helper scripts (site teardown, AI crawler check, conversion tracking snippets). | Install. Lowest risk. Run `product-marketing` first. |
| Superpowers | obra/superpowers (via claude-plugins-official) | 2026-12-11, v7.1.0 | One SessionStart hook that only reads its own SKILL.md into context. Brainstorm server binds to 127.0.0.1 by default. | Safe. Use for larger agent builds in Claude Code; adds planning overhead. |
| Caveman | JuliusBrussee/caveman | 2026-12-08, v5.1.0 | Four hooks: SessionStart, SubagentStart, UserPromptSubmit (every prompt), SessionEnd. Node scripts track a mode flag and stats in `~/.claude` and `~/.config/caveman`. No network calls found in the hooks. | Optional, likely skip. Large repo (~1,950 files) and a hook on every prompt for a style change. |
| Last 30 Days | mvanhorn/last30days-skill | 2026-12-14, v4.10.0 | Stop hook after every reply (archives finished briefs). Supports ~20 API keys. Contains browser-cookie readers for X and Reddit (Chrome, Safari, agentcookie sidecar). | Use with care. Decline browser-cookie consent during setup. Keys are saved to `~/.config/last30days/.env` (0600). |
| Awesome Claude Skills | ComposioHQ/awesome-claude-skills | not reviewed | A list, not an installable plugin. | Vet each picked skill individually before copying it in. |

## Last 30 Days: cookie consent details

Cookie reads are gated by explicit opt-in env vars. Leave these unset or off:

- `FROM_BROWSER=off`
- `BROWSER_CONSENT=false`
- `REDDIT_BROWSER_CONSENT` unset
- `AGENTCOOKIE=off`

The cookie-free sources still work. Compare its output against any existing trend-research skill and keep the better one.

## Install plan

1. Marketing Skills now.
2. Last 30 Days, declining browser cookies.
3. Superpowers when starting a larger client build in Claude Code.
4. Skip Caveman unless shorter replies become a priority.

Run `/plugin` commands in Claude Code on your own machine. Cloud sessions are ephemeral, so installs there do not persist.

## Re-review triggers

Look at this again when:

- About to run any `/plugin install` from this list.
- A plugin's major version changes (new hooks or MCP servers can appear).
- Last 30 Days setup asks for browser or cookie access, or for a new API key.
- Considering another third-party skill or plugin: use the same checks (hooks, MCP servers, network calls, credential handling).
- Roughly every 3 months (next: 2027-03) if any of these are installed.

## How the checks were done

For each repo: read `.claude-plugin/plugin.json` and any `hooks.json`, then read every hook script, grep for network calls, process spawning, file writes outside the plugin folder, and credential or cookie handling.
