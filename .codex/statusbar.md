# Statusbar for Codex

This document explains how the ECC statusbar works and how to replicate its output in a Codex CLI session.

## What the Statusbar Shows

```
affoon:~/projects/myapp main* ctx:73% sonnet-4.6 14:30 todos:3
```

| Field | Description |
|-------|-------------|
| `user:path` | Current user and working directory (home collapsed to `~`) |
| `branch*` | Git branch with `*` when there are uncommitted changes |
| `ctx:%` | Context window remaining percentage |
| `model` | Active model display name |
| `time` | Current local time (HH:MM) |
| `todos:N` | Number of active todos tracked in the transcript |

## Claude Code Setup (Primary)

The statusbar is a native Claude Code feature. Paste this into `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "input=$(cat); user=$(whoami); cwd=$(echo \"$input\" | jq -r '.workspace.current_dir' | sed \"s|$HOME|~|g\"); model=$(echo \"$input\" | jq -r '.model.display_name'); time=$(date +%H:%M); remaining=$(echo \"$input\" | jq -r '.context_window.remaining_percentage // empty'); transcript=$(echo \"$input\" | jq -r '.transcript_path'); todo_count=$([ -f \"$transcript\" ] && grep -c '\"type\":\"todo\"' \"$transcript\" 2>/dev/null || echo 0); cd \"$(echo \"$input\" | jq -r '.workspace.current_dir')\" 2>/dev/null; branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null || echo ''); status=''; [ -n \"$branch\" ] && { [ -n \"$(git status --porcelain 2>/dev/null)\" ] && status='*'; }; B='\\033[38;2;30;102;245m'; G='\\033[38;2;64;160;43m'; Y='\\033[38;2;223;142;29m'; M='\\033[38;2;136;57;239m'; C='\\033[38;2;23;146;153m'; R='\\033[0m'; T='\\033[38;2;76;79;105m'; printf \"${C}${user}${R}:${B}${cwd}${R}\"; [ -n \"$branch\" ] && printf \" ${G}${branch}${Y}${status}${R}\"; [ -n \"$remaining\" ] && printf \" ${M}ctx:${remaining}%%${R}\"; printf \" ${T}${model}${R} ${Y}${time}${R}\"; [ \"$todo_count\" -gt 0 ] && printf \" ${C}todos:${todo_count}${R}\"; echo",
    "description": "Custom status line showing: user:path branch* ctx:% model time todos:N"
  }
}
```

The full example lives in `examples/statusline.json` in this repo.

## Codex Equivalent

Codex CLI does not have a native `statusLine` hook, but you can approximate the same information through three complementary mechanisms.

### 1. Shell alias — run once before starting Codex

Add this to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to print a statusbar line before each Codex session:

```bash
ecc-status() {
  local user=$(whoami)
  local cwd=$(pwd | sed "s|$HOME|~|g")
  local branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
  local dirty=""
  [ -n "$branch" ] && [ -n "$(git status --porcelain 2>/dev/null)" ] && dirty="*"
  local time=$(date +%H:%M)

  # Colors (256-color)
  local C='\033[38;2;23;146;153m'
  local B='\033[38;2;30;102;245m'
  local G='\033[38;2;64;160;43m'
  local Y='\033[38;2;223;142;29m'
  local R='\033[0m'

  printf "${C}${user}${R}:${B}${cwd}${R}"
  [ -n "$branch" ] && printf " ${G}${branch}${Y}${dirty}${R}"
  printf " ${Y}${time}${R}\n"
}

# Wrap codex to always print status first
codex() {
  ecc-status
  command codex "$@"
}
```

### 2. Persistent instruction — tell Codex to report status

Add the following to `persistent_instructions` in `.codex/config.toml`:

```toml
persistent_instructions = """
Follow project AGENTS.md guidelines. Use available MCP servers when they can help.

At the start of each response, print a one-line status header in this format:
  <user>:<cwd> <branch><*if dirty> <time>
Example: affoon:~/projects/myapp main* 14:30
Omit the git fields when not inside a git repository.
"""
```

### 3. Notify hook — terminal notification on task completion

The `notify` key in `.codex/config.toml` fires when Codex finishes a task. You can include dynamic status in the message by wrapping `codex` in a script that sets the notification payload. See the existing `notify` block in `.codex/config.toml` as a starting point.

## Key Differences

| Capability | Claude Code | Codex CLI |
|-----------|-------------|-----------|
| Native statusbar | Yes — `statusLine` in `settings.json` | No — instruction-based workaround |
| Context window % | Provided by the runtime | Not exposed to instruction |
| Todo count | Read from transcript JSON | Not available |
| Git branch / dirty | Shell command in statusLine script | Shell alias or instruction |
| Color support | Full 24-bit via escape codes in the script | Depends on terminal and model output |

## References

- Full working example: `examples/statusline.json`
- Shortform guide section: `the-shortform-guide.md` — "Custom Status Line"
- Codex config reference: `.codex/config.toml`
