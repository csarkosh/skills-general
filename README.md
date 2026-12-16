# skills-general

Agent skills I share across my repositories, packaged as one plugin marketplace that both
**Claude Code** and **Codex** can install from.

## What's here

| Plugin | For | Skills |
| --- | --- | --- |
| `general` | Claude Code and Codex | `doc-preview`: open a markdown doc as a styled page in Chrome<br>`search-console`: report a static site's Google indexing, sitemap and search performance<br>`linkedin`: profile, messages, invitations, notifications and contact settings on LinkedIn, quietly, in your signed-in browser<br>`recruiter-replies`: answer recruiter messages from your own preferences, sending only what you approve<br>`call-recorder`: record a call on macOS as two tracks and transcribe it locally with speaker labels, or transcribe a voice memo<br>`mail`: read and send a domain's alias mail (Amazon SES), block or name aliases, sending only on your word<br>`menubar-stats`: set up a Mac's menu bar with CPU, GPU, RAM, temperature and free disk space, grouped left-most, with panels for every sensor and for where the disk's space goes<br>[session-manager](plugins/general/skills/session-manager/SKILL.md) surfaces user decisions, manages sessions on request, and returns linked status tables |
| `general-claude` | Claude Code only | `doc-artifact`: publish a markdown doc as a claude.ai Artifact |
| `nyc` (optional) | Claude Code and Codex | New York City skills, kept in [skills-nyc](https://github.com/csarkosh/skills-nyc): `comedy-cellar` and `tech-events`. Install it only if NYC is relevant to you |

Each skill is a folder with a `SKILL.md` in the open [Agent Skills](https://agentskills.io)
format. Both agents read the same folder, and each plugin carries one small manifest per agent.

Scripts carry their own dependencies, so a skill needs only Node — except these:

- `search-console`: Python 3.9 or newer plus `google-auth`
- `mail`: Python 3.11 or newer plus `boto3`, and AWS credentials for the system it reads
  (`python3 -m pip install --user google-auth`), and `gcloud` for its one-time setup script.
- `call-recorder`: macOS on Apple Silicon, ffmpeg, Python 3.9 or newer with `mlx-whisper` in a
  venv, and the BlackHole 2ch audio driver for recording calls.
- `menubar-stats`: macOS and the Xcode Command Line Tools (`xcode-select --install`); its setup
  script installs MacStats, the app that draws all five items, with MacStats' own installer
  (github.com/csarkosh/app-macstats), which builds it with `swiftc`.

## Use it in a repository

**Claude Code:** add this to the repository's `.claude/settings.json`. Claude Code offers the
marketplace when someone trusts the folder; install the plugins with
`claude plugin install general@csarkosh` if it does not.

```json
{
  "extraKnownMarketplaces": {
    "csarkosh": { "source": { "source": "github", "repo": "csarkosh/skills-general" } }
  },
  "enabledPlugins": {
    "general@csarkosh": true,
    "general-claude@csarkosh": true
  }
}
```

Add `"nyc@csarkosh": true` as well for the New York City skills.

**Codex:** add the marketplace once per machine, then install the plugin.

```bash
codex plugin marketplace add csarkosh/skills-general
codex plugin add general@csarkosh
codex plugin add nyc@csarkosh       # optional: the New York City skills
```

Skills trigger on their own when a request matches their description. To call one by name, use
`/general:doc-preview` in Claude Code or `$doc-preview` in Codex.

## Install Session Manager on its own

The [Session Manager folder](plugins/general/skills/session-manager) contains the skill, its ledger template, and its license. It can be used with either agent's built-in session tools.

```sh
git clone --filter=blob:none --sparse https://github.com/csarkosh/skills-general.git shared-agent-skills
git -C shared-agent-skills sparse-checkout set plugins/general/skills/session-manager
```

Copy `shared-agent-skills/plugins/general/skills/session-manager` into one of these directories and start a session with that agent.

| Agent | User skill directory | Invoke |
| --- | --- | --- |
| Codex | `~/.agents/skills/` | `$session-manager` |
| Claude Code | `~/.claude/skills/` | `/session-manager` |

Session status tables link directly to sessions when the app provides a link. Keep private ledgers and real session links in your own workspace.

## Test

```bash
npm test            # everything, including one real headless session in each agent
npm run test:offline  # no model calls: structure, the scripts, and installs from the marketplace
```

The tests install the plugins into throwaway config directories, so they never change your own
Claude Code or Codex setup. The live tests need both CLIs installed and logged in.

## Licences

MIT for this repository ([`LICENSE`](LICENSE)). Vendored files keep their own licences beside
them: Inter and JetBrains Mono under the SIL Open Font License 1.1, and `marked` under MIT.
