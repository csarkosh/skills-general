# skills-general — working context

Agent skills shared across Cyrus Sarkosh's repositories, published as one plugin marketplace
that both **Claude Code** and **Codex** install from. A repository that wants these skills
declares the marketplace in its own agent config instead of keeping a copy. The repo is
public, so everything in it is public too.

## Layout

| Path | What |
|---|---|
| `.claude-plugin/marketplace.json` | The Claude Code catalog: marketplace `csarkosh`, listing `general`, `general-claude` and the optional `nyc`. |
| `.agents/plugins/marketplace.json` | The Codex catalog: the same marketplace name, listing `general` and `nyc`. |
| `plugins/general/` | **Skills for both agents.** One `skills/` folder with a manifest per agent: `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. |
| `plugins/general-claude/` | **Claude Code-only skills**, for skills that need Claude Code's own tools (the Artifact tool, subagents, `AskUserQuestion`). Claude manifest only. |
| `plugins/*/skills/<name>/` | One skill: `SKILL.md`, plus `scripts/`, `assets/` and `references/` as needed. |
| `test/` | `node --test` suites; `test/fixtures/sample-repo/` is the repository the live tests work in. |
| `.agents/skills/` | Skills for working **on this repo**: `add-skill` and `test-plugins`. `.claude/skills` is a symlink to it so Claude Code discovers them. |
| `AGENTS.md` | This file. `CLAUDE.md` points here. |
| `README.md` | Human-facing overview, including how another repository imports the plugins. |
| `LICENSE` | MIT. Vendored files keep their own licences beside them. |

## Skills in the plugins

| Plugin | Skill | What it does |
|---|---|---|
| `general` | `doc-preview` | Renders a markdown doc to a self-contained page in csarko.sh's theme and opens it in Chrome. |
| `general` | `search-console` | Reports Google Search Console status for a static site: indexing, sitemap fetch, search performance. Needs `google-auth`. |
| `general` | `linkedin` | Does LinkedIn work quietly in the user's signed-in browser: profile audit and edits, messages, invitations, notifications, and settings that cut unwanted contact and emails. Shared safety rules in `SKILL.md`, one reference file per task. Needs browser tools. |
| `general` | `recruiter-replies` | Finds recruiter messages on LinkedIn and in Gmail, drafts replies from the user's private preferences file, and sends only the replies the user approves. Needs browser and Gmail tools. |
| `general` | `call-recorder` | Records a call on macOS as two tracks (far side via BlackHole, mic) and transcribes it locally with mlx-whisper into speaker-labelled turns; also transcribes a single voice memo. Needs Python, `mlx-whisper`, ffmpeg and BlackHole on Apple Silicon. |
| `general` | `menubar-stats` | Sets up a Mac's menu bar with CPU, GPU, RAM, Temp and Disk free space left-most in that order (MacStats, github.com/csarkosh/app-macstats, which the skill installs with the app's own installer: Temp's panel groups the Mac's sensors and weights each group toward its hottest, Disk's shows where the space goes without opening private folders), keeps other apps' icons out of the group, and checks the order without Screen Recording permission. Needs the Xcode Command Line Tools. |
| `general` | `mail` | Reads and sends a domain's alias mail from the command line: every address is received by Amazon SES and forwarded by a Lambda; the skill lists and reads the stored messages, sends or replies as any alias through SES, blocks or names aliases, and re-runs a failed forward. Sending only on the user's word, per message. Needs Python 3.11+ and `boto3`. |
| `general` | `session-manager` | Surfaces user decisions, handles requested session lifecycle actions, and returns an on-demand table with session links. The skill folder can be installed independently. |
| `general-claude` | `doc-artifact` | Publishes a markdown doc as a claude.ai Artifact in a Nord house style. |

`nyc` is listed in both catalogs but lives in
[`csarkosh/skills-nyc`](https://github.com/csarkosh/skills-nyc): New York City skills, which not
everyone wants, so they are a separate, optional install. Its entries are `git-subdir` sources
that track that repo's `main`, so a change there needs no change here. Its skills, versions and
tests belong to that repo.

## Workflows

- **Add or change a skill:** read `.agents/skills/add-skill/SKILL.md` first. It covers which
  plugin a skill belongs in, how to keep it agent-neutral, and the version bump.
- **Test:** `npm test` runs everything, including one real headless session per agent (it
  spends model tokens). `npm run test:offline` skips those. See
  `.agents/skills/test-plugins/SKILL.md` for logins and failures.

## Rules

- **A skill in `general` works in both agents.** It names no Claude Code-only tool or
  variable, and it refers to its own files by paths relative to its skill folder, never
  `${CLAUDE_PLUGIN_ROOT}` (Codex has no equivalent inside a skill). `test/structure.test.mjs`
  checks the known offenders.
- **Scripts carry their own dependencies.** An installed plugin has no `node_modules`, so a
  script vendors what it imports (as `doc-preview` vendors `marked`) and needs only Node.
  A skill that needs an outside runtime (Python for `search-console` and `call-recorder`) says
  so in its `SKILL.md` and `README.md`, and fails with the install command when it is missing.
- **Bump the version on every change to a plugin**, in every manifest that plugin has. Both
  agents cache installs by version, so a change without a bump may never reach a repository
  that already installed the plugin. The tests require the two manifests to match.
- **No Git LFS.** Plugin installs copy the files as they are, so a binary must be a real file
  in git. Keep binaries small (the two fonts are 80 KB together).
- **Commit and push straight to `main`.** No feature branches and no pull requests for this
  repo, whatever an agent's default is. Run the offline tests before pushing.
- **This repo is public.** Everything committed here, commit messages included, is visible to
  anyone. Keep skills free of anything private to the repositories they came from.

## Consumers

These repositories import the plugins. When a skill's name, plugin or behaviour changes, check
them:

- `csarkosh/game-dayhike`
- `csarkosh/csarko.sh`
