<p align="center"><img src="icon.png" width="128" height="128" alt="Agent Relay icon"></p>

<h1 align="center">Agent Relay</h1>
<p align="center"><b>by Mythra</b><br>Your agent skills and instructions, on every machine.</p>

---

Agent Relay keeps your AI coding agents set up the same way on every computer you use.

- **One skills library, everywhere.** Add, edit or delete a skill on one machine and it shows up on all the others. Claude Code and Codex pick skills up automatically. Agent Relay links each skill into the folders the agents already read (`~/.claude/skills`, `~/.codex/skills`), so there's nothing to configure.
- **Every machine's global instructions in one place.** See and edit `CLAUDE.md` and `AGENTS.md` for each of your computers from any of them. An edit made for a machine that's asleep is applied when it comes back online.
- **Nothing is ever lost.** Every change is kept in history. See what changed, on which machine, and undo it in one click.

## Sync your way

| Option | Good for |
|---|---|
| **GitHub or any git remote** | A private GitHub/GitLab repo, or your own server over SSH. Works even when your machines are never online at the same time. |
| **Devices on your network** | Direct device-to-device sync over your home or office network. Pair with a 6-digit code. |
| **Tailscale** | Direct sync between your machines from anywhere, using their Tailscale addresses. |

You can use more than one at once.

## Download

Get the latest version from [Releases](../../releases/latest).

- **macOS** (Apple Silicon and Intel): `Agent.Relay_<version>_universal.dmg`. Signed and notarized by Apple.
- **Windows** (64-bit): `Agent.Relay_<version>_x64-setup.exe`. The installer isn't code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**.

Requires `git` on the computer (it's preinstalled on macOS with the Command Line Tools; on Windows, install [Git for Windows](https://git-scm.com/download/win)).

## Feedback

Found a bug or have an idea? [Open an issue](../../issues).
