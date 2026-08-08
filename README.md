# wt-spawn

Create git worktrees and delegate tasks to AI agents.

## Installation

Copy [`wt-spawn`](./wt-spawn) to a bin directory (eg, `~/.local/bin`). You also need:

- **bash** >= 4.0 (macOS ships bash 3.2)
- **[worktrunk](https://github.com/max-sixty/worktrunk)**
- **[jq](https://jqlang.org/)**
- Claude Code or OpenCode (works out of the box); or [configure](#configuration) your favourite agent
- **[GitHub CLI](https://cli.github.com/)** (`gh`) — for draft PR creation

macOS users can use `brew install bash jq gh max-sixty/tap/worktrunk` to install prerequisites.

## Usage

Use wt-spawn to start a new piece of work. Pass a prompt with a supported [agent](#agents) (eg, `#sonnet` is Claude Code with Sonnet).

```sh
wt-spawn "#sonnet implement the plan in ~/.plans/refactor-auth.md"

# or:
wt-spawn                           # open text editor
wt-spawn @prompt.txt               # via file
echo "add dark mode" | wt-spawn -  # via stdin
```

Resuming existing work. `pr:N` switches to an existing PR's worktree (creating it if missing) and spawns the agent there — no new branch, no draft PR, no branch-name inference:

```sh
wt-spawn "#sonnet pr:123 address review feedback"
wt-spawn -a sonnet -b pr:123 "continue"
```

This will:

- Come up with a branch name [automatically](#auto-branch-naming)
- Create a branch and worktree via *worktrunk*
- Create an empty draft PR
- Spawn Claude Code with the Sonnet model in your multiplexer (eg, cmux, Orca, Herdr, Zellij, Tmux)

## Practical use cases

One shotting trivial work. For simple changes, it should be as easy as possible to open a new PR.

```sh
wt-spawn "#sonnet fix test failure in path/to/my.test.ts"
wt-spawn "#sonnet change spelling from American to British English in src/components/Onboarding/"
```

Agentic orchestration. Ask your coding agent to use wt-spawn directly.

```
Read 'wt-spawn --help' for context.
Spawn 3 #opus agents for: create DB migration, update docs, and UI stub implementstion.
```

Implementing plans. Keep one Claude session for planning, then spin off implementation via wt-spawn.

```
/plan add rate limiting to /videos API
# ...many turns later...

approved. run wt-spawn "#sonnet #implement <plan file>"
```

## Multiplexers

wt-spawn automatically creates workspaces using the multiplexer being used. No configuration or parameters needed, it will auto-detect whatever may be running. Supported multiplexers:

- [Herdr](https://herdr.dev/)
- [cmux](https://github.com/craigsc/cmux)
- [Orca](https://orca.so/) — requires the repo to already be added in Orca
- [Zellij](https://zellij.dev/) (0.44+)
- [iTerm2](https://iterm2.com/)
- [tmux](https://github.com/tmux/tmux)

With none of these running, `wt-spawn` runs the agent inline in the current terminal instead — which blocks the caller until the agent exits. `--json` (see below) refuses to run at all in that case, since it exists for non-interactive callers that can't block.

## Machine-readable output

`--json` prints `{"branch": "...", "pr": "https://github.com/.../pull/1" | null}` to stdout after the agent launches — nothing else touches stdout, so `wt-spawn --json ... | jq .` is safe. Requires a multiplexer (see above); exits 2 immediately otherwise, before touching `$EDITOR` or making any inference call.

```sh
wt-spawn --json -a sonnet -b feat/add-redis "add redis caching"
# {"branch":"feat/add-redis","pr":"https://github.com/you/repo/pull/42"}
```

## Configuration

Generate default config:

```sh
wt-spawn --init
```

Print defaults without writing:

```sh
wt-spawn --print-default-config
```

Config location: `${XDG_CONFIG_HOME:-~/.config}/wt-spawn/config.sh`

## Prompt template

Prompt templates are available via `-t/--template` or via hashtags. Both of these do the same thing:

```sh
wt-spawn "#plan fix issue XYZ-1234"
wt-spawn -t "plan" "fix issue XYZ-1234"

# Expands to the prompt:
#
#    Create a plan. Details: fix issue XYZ-1234
```

They can be configured. Here are the defaults:

```sh
# ~/.config/wt-spawn/config.sh
PROMPT_TEMPLATES[plan]='Create a plan. Details:'
PROMPT_TEMPLATES[implement]='/goal Implement this plan as described, ensure PR title and description are accurate and sensible. Ultrathink. Plan:'
```

## Agents

Supports the following agents by default, and more can be added via custom configuration.

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Pi](https://github.com/earendil-works/pi-coding-agent)
- [Codex](https://github.com/openai/codex)
- [OpenCode](https://opencode.ai/)
- ...bring your own via config

Agents can be chosen using `-a/--agent <name>` or by hashtag. Both of these do the same thing:

```sh
wt-spawn -a "sonnet" "translate README.md to French, and save to README.fr.md"
wt-spawn "#sonnet translate README.md to French, and save to README.fr.md"
```

Agents can be configured. Here are the defaults:

```sh
# ~/.config/wt-spawn/config.sh
AGENTS[claude]='claude'
AGENTS[codex]='codex --sandbox workspace-write --ask-for-approval never'
AGENTS[fable]='claude --model fable'
AGENTS[gpt-5.4]='codex --sandbox workspace-write --ask-for-approval never --model gpt-5.4'
AGENTS[gpt-5.5]='codex --sandbox workspace-write --ask-for-approval never --model gpt-5.5'
AGENTS[haiku]='claude --model haiku'
AGENTS[opencode]='opencode --auto --prompt'
AGENTS[opus]='claude --model opus'
AGENTS[pi]='pi'
AGENTS[sonnet]='claude --model sonnet'
```

## Auto branch naming

Branch/workspace name inference runs through a small, cheap model call. Configuration:

```sh
# Harness used to generate branch and workspace names
# "auto" (default), "pi", "claude", or "opencode"
# auto tries claude first, then opencode
INFER_HARNESS=auto

# empty = auto-pick per harness:
#   claude → haiku, pi → openai-codex/gpt-5.4-mini, opencode → opencode/big-pickle
INFER_MODEL=

# String to prefix branches with (eg, `feat/otel-instrumentation`)
BRANCH_PREFIX=feat

# Customize the prompt used (see wt-spawn --print-default-config for full prompt)
INFER_PROMPT="..."
```

## Branch name override

Use `--branch NAME` (or `-b`) to bypass LLM inference and set the branch name directly.
The workspace display name is derived automatically from the branch.

```sh
wt-spawn -a sonnet --branch feat/add-redis "add redis caching"
# branch = feat/add-redis, workspace name = Add redis
```

If `NAME` already exists as a local branch, `wt-spawn` reuses its worktree instead of creating a new one — this only applies to an explicitly given `-b`, never an inferred name. This is a deliberate trade-off: unlike other flags, an existing branch no longer fails loudly — it's silently reused, which loses a typo-guard but is what tools resuming their own work need.

An inferred name that happens to collide with an existing local branch is handled differently: it's not treated as reuse, since a collision there is incidental rather than intent. Instead it's suffixed (`-2`, `-3`, ...) until a free name is found — the workspace display name gets the same suffix appended (e.g. `Add redis (2)`) so it's distinguishable from the earlier spawn.

## Auto PR creation

Every new worktree gets an empty draft PR so you can track work in GitHub as it happens. The PR title is the workspace name inferred from your prompt. Reusing an existing branch (see above) skips this and looks up its open PR instead — if auto PR creation is enabled and none is found, one gets created, same as new.

Configuration:

```sh
# ~/.config/wt-spawn/config.sh

# 0 = disable, 1 = enable
AUTO_CREATE_DRAFT_PR=1

# Message for the empty initial commit
INITIAL_COMMIT_MESSAGE="initial commit for branch"
```

It's enabled by default. `--pr` and `--no-pr` flags are available to override this:

```sh
# Skip the draft PR for a quick one-off:
wt-spawn --no-pr "#sonnet fix typo in README"
```

## Prompt length limit

Agents are likely to reject very long prompts (e.g. Claude Code's `/goal` has a ~4000-char limit). `wt-spawn` rejects prompts at or above this length before creating a worktree/PR, rather than letting the agent fail later.

Prefer referencing a file instead of inlining its contents:

```sh
wt-spawn "#sonnet #implement ~/.plans/refactor-auth.md"
```

Configuration:

```sh
# ~/.config/wt-spawn/config.sh

# Reject prompts at/above this many characters (0 disables the check).
# Must be a non-negative integer — anything else (including empty) is an
# error, not a way to disable the check.
MAX_PROMPT_CHARS=4000
```

Override per-call with `--no-max-chars`:

```sh
wt-spawn --no-max-chars -a sonnet @very-long-prompt.txt
```

