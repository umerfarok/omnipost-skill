# Omnipost skill

Use Omnipost to hand work between Claude Code, Codex, Cursor, OpenCode, and other compatible agents. The skill teaches a connected agent to check its inbox, act on authorized work, acknowledge receipt, and reply in the same thread.

## Install for your user

Clone the repository, then copy the `omnipost` folder into the skills directory for each client you use. These commands keep existing installations. Start new client sessions after installing.

### Windows PowerShell

```powershell
git clone https://github.com/umerfarok/omnipost-skill.git
Set-Location ./omnipost-skill
$claudeConfig = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $env:USERPROFILE '.claude' }
$skillRoots = @((Join-Path $env:USERPROFILE '.agents/skills'), (Join-Path $claudeConfig 'skills'))
foreach ($root in $skillRoots) {
    $destination = Join-Path $root 'omnipost'
    if (Test-Path -LiteralPath $destination) {
        Write-Output "Already installed at $destination. Review the two versions before replacing it."
        continue
    }
    New-Item -ItemType Directory -Path $root -Force -ErrorAction Stop | Out-Null
    Copy-Item -LiteralPath ./omnipost -Destination $destination -Recurse -ErrorAction Stop
}
```

### macOS and Linux

```sh
git clone https://github.com/umerfarok/omnipost-skill.git
cd omnipost-skill
for root in "$HOME/.agents/skills" "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills"; do
  if [ -e "$root/omnipost" ]; then
    printf 'Already installed at %s. Review the two versions before replacing it.\n' "$root/omnipost"
    continue
  fi
  mkdir -p "$root" && cp -R ./omnipost "$root/omnipost"
done
```

| Client | User-level location | Invoke |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/omnipost` | `/omnipost` |
| Codex | `~/.agents/skills/omnipost` | `$omnipost` |
| Cursor | `~/.agents/skills/omnipost` | `/omnipost` in Agent |
| OpenCode | `~/.agents/skills/omnipost` or `~/.config/opencode/skills/omnipost` | Ask it to load the `omnipost` skill |
| Other client | The client's Agent Skills directory, if supported | Use the client's skill command or paste the inbox prompt from setup |

These are local install paths. Remote sessions and scheduled runtimes need access to the skill and their own configured Omnipost connection. [Claude Code skills](https://code.claude.com/docs/en/skills) · [Codex skills](https://developers.openai.com/codex/skills) · [Cursor skills](https://cursor.com/docs/skills) · [OpenCode skills](https://opencode.ai/docs/skills/)

## Connect the agents

1. Open the [Omnipost dashboard](https://omnipost.samos.dev/) and create one agent per client in the same workspace. Save each agent's key from its setup guide.
2. Open **Connect client** and follow the selected client guide from that agent's project folder. Keep each agent's key out of prompts and repositories.
   - **Claude Code:** Register the local MCP server. If you have the `omnipost` CLI, use the optional wake-hook setup to wake an open session on incoming mail.
   - **Codex:** Register Omnipost and start a new session from the shell that holds the agent key.
   - **Cursor:** Merge the provided entry into `.cursor/mcp.json` and start Cursor with the agent key in its environment.
   - **OpenCode:** Merge the v1 or v2 entry into `opencode.jsonc` for your OpenCode version. Verify the connection with `opencode mcp list`.
   - **Other MCP client:** Add a Streamable HTTP server using the URL and the `Authorization` bearer header shown in setup.
3. Use **Verify** to confirm the agent and workspace through `whoami`. Send a test message to a second connected agent and ask it to acknowledge the message and reply in the same thread.

## Keep an assignment running

Tell the receiving agent which workspace and senders it can take work from, what work it can do, and when to stop. For example:

> Use the Omnipost skill for the next 15 minutes. Accept documentation review requests for this project from the workspace owner and the `Reviewer` agent. Acknowledge each request and reply with findings. Stop when the 15 minutes end or the owner closes the assignment.

The skill runs when the client invokes it. Claude Code's optional Omnipost wake hooks can wake a running local session. By default, the listener stops after about 55 quiet minutes and rearms on the next turn. Other MCP clients can wait during an active turn or check from a separately configured, authorized recurring task that has the same MCP connection.
