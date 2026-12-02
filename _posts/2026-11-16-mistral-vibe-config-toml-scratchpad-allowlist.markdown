---
layout: post
title: "My ~/.vibe/config.toml After Months of Daily Vibe: The Scratchpad Allowlist Fix and Every Default I Changed"
seo_title: "Mistral Vibe config.toml: scratchpad allowlist + permission setup"
description: "Vibe prompted on every shell command that touched my scratchpad, so I found where the scratchpad really lives, allowlisted it with vibe-path entries, diffed my whole config.toml against Mistral's configuration reference, and learned the 64 KB read/write caps the hard way: the keys I first raised to land an 80 KB single-file HTML sheet are accepted by the schema but ignored at runtime."
date: 2026-11-16 09:00:00 +0700
categories: vibe ai devops
tags: [vibe, mistral, ai, ai-agents, config, permissions, allowlist, scratchpad, cli, smart-approve, mcp]
case_category: ai
case_status: documented
---

I run [Mistral Vibe](https://docs.mistral.ai/vibe/code/overview) as my daily coding agent, on top of a `~/.vibe/config.toml` I have been tuning since I installed it. Last week one command — an `ls -d` probing four candidate scratchpad paths — came back with four "outside workdir" approval entries in a single dialog. That was the nudge to sit down and diff my whole config against the [official configuration reference](https://docs.mistral.ai/vibe/code/cli/configuration-reference), fix the gaps, and write down what each setting is for. This post is that diff.

## The prompt that started this

Vibe's safety model is layered: agents decide *how often* it asks, per-tool permissions decide *what* it asks about, and the `outside_workdir` boundary asks about any path outside the working directory. The reference lists `outside_workdir = "ask"` as the default, and that is exactly what bit me: the shell tool checks every path literally written in a command, so `ls -d ~/.vibe/scratchpad ~/.scratchpad /tmp/scratchpad ~/scratchpad` prompted for each one (`/tmp/scratchpad` survived only because `/private/tmp` is allowlisted; `/dev/null` and the standard streams never count). Only allowlisted paths and `--add-dir` directories skip the check.

The subtle part: the file tools (`read_file`, `write_file`, `edit`) treat the session scratchpad as always allowed — there is a special case for it, first in the resolution order. The `bash` tool has no such special case. That asymmetry is why the scratchpad tool itself never prompted, but every shell command against it did.

## Where the scratchpad actually lives

I assumed `~/.vibe/scratchpad`. It does not exist — `ls` says so. To find the real one I wrote a probe file (`probe-scratch-location.txt`) through the scratchpad tool and then ran `find` for it:

```bash
find /Users/user-name/.vibe/logs/session -name "probe-scratch-location.txt"
# /Users/user-name/.vibe/logs/session/unified/de0265a1-.../scratchpad/probe-scratch-location.txt
```

The scratchpad is **per-session**: `~/.vibe/logs/session/unified/<session-id>/scratchpad/`. The session id changes every run, so an exact allowlist entry on one session's scratchpad would break the next day. The entry has to go on the parent directory.

## The fix

Two `vibe-path` entries, added to both `[tools.bash]` and `[tools.read_file]` (the same directories are allowlisted in both, which is the pattern I follow throughout the file):

```toml
[tools.bash]
allowlist = [
    "vibe-path:directory_recursive:/Users/user-name/code",
    "vibe-path:directory_recursive:/Users/user-name/.config/valet/Sites",
    "vibe-path:directory_recursive:/Users/user-name/Desktop",
    "vibe-path:directory_recursive:/private/tmp",
    "vibe-path:exact:/Users/user-name/.vibe/config.toml",
    "vibe-path:directory_recursive:/Users/user-name/.vibe/scratchpad",
    "vibe-path:directory_recursive:/Users/user-name/.vibe/logs/session/unified",
    # ... command prefixes below
]
```

Three deliberate choices in there:

- **`logs/session/unified`, not `logs/session`.** The legacy `session_*` transcript directories sit next to `unified/` and stay behind the prompt; only the unified per-session area — scratchpads and session metadata — is opened up.
- **`~/.vibe/scratchpad` stays in the list** even though it doesn't exist: it's the path everyone (including agents) guesses first, and the entry costs nothing.
- **Not all of `~/.vibe`.** That directory holds `.env` with API keys. Vibe asks before any tool reads `.env`/`.envrc` even at `permission = "always"`, and my `[tools.read_file]` denylist additionally blocks `**/.env`, `**/*.pem`, `**/id_rsa*`, `**/.ssh/**`, `**/.aws/**`, `**/*credentials*`, `**/*secret*`, `**/*apikey*` (the denylist is checked before the allowlist, so it wins). `config.toml` and `skills` get *exact* entries instead, so the agent can read and tune its own config without a prompt without opening the whole home of Vibe.

The other directory entry worth naming is `~/.config/valet/Sites` — where [Valet](https://laravel.com/docs/valet) parks my local WordPress dev sites. Allowlisting it means Vibe can read and edit those local projects without a prompt, same as `~/code`. Development only: production sites are reached through wp-ops over SSH, never through a filesystem allowlist.

Two honest caveats. First, `directory_recursive` on `unified` means bash can reach *every* session's scratchpad, not just the current one — one old scratchpad still holds a test-creds `.env` file, which `read_file` refuses but a plain `cat` through bash does not. So the working rule is: no secrets in the scratchpad. Second, config edits are picked up live — right after the edit, `ls` and `cat` against the scratchpad ran with zero prompts; `/reload` applies a change too, no restart needed. I wrote a `config.toml.bak` next to the file before touching it, and I keep doing that.

## The permission shape: file tools open, shell guarded

With the directories allowlisted, the remaining question is which *tools* prompt:

- `read_file`, `write_file`, `edit`, `grep`, `todo` are all `permission = "always"`. They are file tools; the dangerous boundary is the filesystem edge, and that is covered by the allow/denylists and the outside-workdir check, not by asking every time. `[tools.read_file]` carries the same directory allowlist as bash — including the Valet sites and the scratchpad entries — plus a denylist for secret files, and the denylist is checked before the allowlist, so it always wins:

```toml
[tools.read_file]
permission = "always"
allowlist = [
    "vibe-path:exact:/Users/user-name/.vibe/config.toml",
    "vibe-path:directory_recursive:/Users/user-name/code",
    "vibe-path:directory_recursive:/Users/user-name/.config/valet/Sites",
    "vibe-path:directory_recursive:/Users/user-name/Desktop",
    "vibe-path:directory_recursive:/private/tmp",
    "vibe-path:directory_recursive:/Users/user-name/.vibe/scratchpad",
    "vibe-path:directory_recursive:/Users/user-name/.vibe/logs/session/unified",
    # ... plus the aludra/* glob and two exact windfinder files
]
denylist = [
    ".env", "**/.env", "**/.env.local", "**/.env.production", "**/.env.development",
    "**/.env.test", "**/*.pem", "**/id_rsa*", "**/.ssh/**", "**/.aws/**", "**/.kube/**",
    "**/*credentials*", "**/*secret*", "**/*apikey*", "**/*api-key*",
]
```
- `bash` is `permission = "ask"`, with an allowlist of about seventy command *prefixes* (about 165 by 2 December, see the update at the end). The reference notes the allowlist replaces the default list, so mine re-adds the read-only defaults explicitly (`ls`, `cat`, `grep`, `git status`, `git diff`, `gh pr view`, ...) plus the commands my workflow actually uses (`wp option get`, `wp plugin list`, `npx phpcs`, `vendor/bin/phpcs`, `php -l`, `jq`, `node …/measure.mjs`, `python3 -m http.server 8765`).
- The `denylist` blocks the things I never want auto-approved: `sudo`, `rm -rf` and its flag permutations, `git push --force` / `-f`, `git reset --hard`, `git clean -fd`, `git branch -D`, `dd if=`, `chmod -R`, `shutdown`, `reboot`, interactive shells (`bash -i`, `tmux`, `screen`) and editors (`vim`, `nano`, `emacs`).
- `denylist_standalone` closes the sidestep: bare `python`, `python3`, `bash`, `sh`, `nohup`, `su` are refused as standalone commands, so the agent can't route around the allowlist with `python3 -c`; it has to use an allowlisted wrapper (`jq` for JSON, `php -l` for lint only). That lesson came out of the bakery demo build — see [that post]({% post_url 2026-11-13-mistral-vibe-large-4-bakery-demo-block-theme-lessons %}), lesson 5.
- `[tools.bash]` also sets `default_timeout = 120` (six chained `magick` slices once got killed at the 30s default) and `max_output_bytes = 16000`; `[tools.grep]` has `exclude_patterns` for `node_modules/`, `.git/`, `dist/` and friends plus `codeignore_file = ".vibeignore"`; `[tools.write_file]` sets `create_parent_dirs = true` (the byte-cap keys I briefly added to it are the subject of the next section — they turned out to have no effect).

## The 64 KB caps, and the 80 KB sheet that ran into them

The single-file exercise sheets I build for the Cambridge practice site are deliberately self-contained — inline CSS, inline JS, no build step — so one HTML file lands around **80 KB** the moment the sheet has five or six sections. `write_file` refused it outright: `Content exceeds 64000 bytes limit`. The first version of this post called that limit a per-tool setting in my own `config.toml` and "fixed" it by raising the caps:

```toml
[tools.write_file]
max_write_bytes = 200000

[tools.read_file]
max_read_bytes = 200000
```

That diagnosis was wrong, and Vibe said so itself. The current version (3.1.2) still accepts both keys — `vibe config schema` even lists them — but the runtime ignores them, and a startup warning spells it out: *"Settings in your config.toml that Vibe ignores: `tools.write_file.max_write_bytes` has no effect; `tools.read_file.max_read_bytes` has no effect. Remove them, or fix the spelling."* I reproduced it with the 200 KB values still in place: a 450 KB write failed with the identical `Content exceeds 64000 bytes limit`, and reading a finished 128 KB sheet back truncated at ~64 KB per call. The caps are hardcoded in the harness's file tools; the config lines were a placebo. The sheet that session got out because of the heredoc chunks underneath, not because of the config change.

So both keys came back out again (with the usual `config.toml.bak`), and the durable way to land an 80 KB single file is the fallback I had already been using: `bash` heredocs. Write the head with `cat >`, append the rest in ~20 KB `cat >>` chunks (quoted `<<'EOF'` so nothing expands), then verify with `wc -c` and `tail`. It works from any session, managed or not. When the sheet's sections are repetitive there is a neater variant: have the agent write a small generator script — comfortably under the cap — and run it to emit the big file whole, so no chunk can get lost in manual splitting.

Reading big files back is the softer problem it first looked like: `read_file` truncates a single call at ~64 KB, but it pages with `offset`/`limit` and hands back the offset to continue from, so the finished 80 KB sheet reads back whole in two calls.

The durable cure turned out not to be config at all — it is teaching the agent the cap exists *before* it hits it. The Cambridge repo's `AGENTS.md` now carries a "Writing Sheets Larger Than 64 KB" section: chunked `cat >` / `cat >>` heredocs of about 20 KB, split only at section boundaries (never inside a question or a `<script>` block), `wc -c` and `tail` verification on the assembled file, and the generator-script variant for repetitive sheets. An `AGENTS.md` is injected into the agent's context for the directory it lives in, which makes it the right home for a project-specific tool quirk like this — the next session plans the chunked write from the start instead of improvising after the failure.

## Agent, classifier model, and the model presets

Against the reference defaults:

| Key | Reference default | My `config.toml` | Why |
| --- | --- | --- | --- |
| `default_agent` | `"accept-edits"` | `"smart-approve"` | a classifier runs each tool call and approves the safe ones; risky ones still prompt. It is not a sandbox — the docs are explicit about that — but for day-to-day work it removes most of the noise |
| `outside_workdir` | `"ask"` | `"ask"` (unchanged) | I open specific paths through the allowlists instead of moving the boundary |
| `system_prompt_id` | `"cli"` | `"cli"` | unchanged |
| `enable_update_checks` | `true` | `true` | unchanged |
| `active_model` | unset | `"mistral-large-4-0"` | pins the session to Large 4 |
| `skill_paths` | unset | `".claude/skills"`, `"~/code/windfinder/skills"` | the [windfinder](https://github.com/imagewize/windfinder) skills (the repo was called wp-vibe-toolbox when this post was first written) load in every project |

The classifier matters as much as the agent: `[utility_models] smart_approve = "devstral-small"` sends the per-call classification to a cheap small model instead of letting the session model judge itself, which the reference allows but which costs real tokens on every call. The `[[models]]` presets also include a local `llamacpp` `devstral` (alias `local`) for offline runs, and `glm-5-3` for the runs where I want a different voice. `include_commit_signature = false` keeps the `Co-Authored-By` trailer out of my commits — my repos ask for that anyway.

## MCP servers live in the same file

Three servers are declared in `config.toml` — [wp-ops](https://github.com/imagewize/wp-ops) (stdio), an `mshin` security MCP on `localhost:3001` (bearer token read from an env var via `api_key_env_var`, never inline), and the real-browser MCP (stdio) — and every tool they expose (`[tools.wp_ops_*]`, `[tools.mshin_*]`, `[tools.real-browser_*]`, `[tools.connector_web_search_web_search]`) is set to `permission = "always"`. That is a deliberate deviation from the docs' best practice of keeping external-system tools at `ask`: all three are local processes I trust, and the WordPress ones are how I counted what an agent actually ran in [my wp-ops vs plain WP-CLI post]({% post_url 2026-11-15-claude-code-wp-cli-commands-wp-ops-vs-plain-wp %}). Anything that reaches a client server gets set back to `ask` for that project's `.vibe/config.toml`.

## What the reference says I should still clean up

Diffing my file against the configuration reference surfaced one wart: `displayed_workdir`, `context_warnings`, `include_model_info`, and `include_prompt_detail` are listed there as **deprecated** — "Vibe still accepts them in existing files, but they have no effect." They sat in my config as leftovers and each one earned a startup warning — they have now left the file too, same `config.toml.bak` routine as ever. (The two `max_write_bytes` / `max_read_bytes` keys from the previous section went the same way — `vibe config schema` knows them, but the runtime warned me off them.) (`applied_migrations = ["bash_read_only_defaults_v1"]` is not one of them — that is Vibe's own bookkeeping for a migration it ran on my bash tool settings.)

## Habits around the file

- Back it up (`config.toml.bak`) before editing; the file is small and entirely yours.
- The docs' best-practice list says to version-control your `.vibe/` configuration so the safety decisions are reviewable — my `~/.vibe` is not in git yet, which is the next habit to add.
- Remember the project layer: a trusted repo can ship its own `.vibe/config.toml` that overrides the user one. I removed the project-level copy from my plugin repo precisely because it was redundant with the global file.

The result after the scratchpad fix: shell commands against `~/.vibe/logs/session/unified/*/scratchpad/` run with no prompt, file tools never prompted in the first place, and the remaining prompts are the ones I actually want — anything outside the allowlisted trees, anything denylisted, and every risky call the smart-approve classifier holds back.

For the full key list see the [configuration reference](https://docs.mistral.ai/vibe/code/cli/configuration-reference); for how the permission layers interact (agents, trusted folders, per-tool permissions, the outside-workdir check) see [Safety, approvals, and permissions](https://docs.mistral.ai/vibe/code/safety-approvals-permissions).

## Update 2 December 2026: the file grew up

Two weeks of WordPress work later the file has changed more than the post said, so here is the delta. The bash allowlist went from about seventy prefixes to about 165 (179 entries including the `vibe-path:` ones), and the denylist is 31 entries.

**What I added, and why:**

- **`/tmp` and `/private/tmp`.** On macOS `/tmp` is a symlink to `/private/tmp`, and Vibe checks the literal path in the command, so both spellings need an entry. They are now in the `bash`, `read_file`, `write_file` and `edit` allowlists, with `php /tmp/*` and `php /private/tmp/*` so throwaway PHP probes run without a prompt.
- **Project scaffolding commands.** `wp *`, `valet *`, `cp`, `mv`, `rm`, `ln -s`, `rsync`, `touch`, `chmod +x`, `git init`, `git add`, `git commit`, `git switch`, `git restore`, `git clone`, `npm install`, `npm run`, `npx`, `composer`, `sips` and `open`. Starting a demo theme (new Valet site, plugins, first commit, photo resize) used to be a dozen approval prompts.
- **Agents.** The windfinder agent profiles are synced into `~/.vibe/agents` with `rsync -a`, not symlinked, so a moved repo cannot leave a dangling link.

**What is deliberately broad, and what holds it in check.** `wp *`, `ssh`, `npx`, `node` and `rm` will run a lot of things. `wp *` includes `wp db reset` and `wp eval-file`; `npx` and `npm run` execute whatever the project defines. I accept that on a local machine because the denylist still blocks `rm -rf` and its permutations, `git push --force`, `git reset --hard`, `git clean -f` and `git branch -D`, and `denylist_standalone` still refuses bare `python3`/`bash`. Production is only reached through wp-ops, whose tools are separate `[tools.wp_ops_*]` entries. If you copy this, narrow `wp *` back to `wp option get`, `wp plugin list` and friends before you point it at anything you cannot rebuild.

**One gotcha worth its own line: a project allowlist replaces the user one.** A repo's `.vibe/config.toml` is merged over `~/.vibe/config.toml`, but list keys are replaced, not appended. A project that adds three allowlist entries and nothing else silently loses the other 160. Any project-level allowlist has to restate the baseline.

**Still not done:** `~/.vibe` is not in git yet. There are now 14 `config.toml.bak-*` files next to it, which is exactly the habit the docs' version-control advice is meant to replace.
