# Kiro setup for this fork

This file documents how the DeckCraft MCP server is wired into Kiro on this machine. It lives in the
fork (`neweracy/deckcraft`) only. It is not part of the upstream project and is not meant for a PR to
`storytold/deckcraft`.

## How the server launches

There is no `.mcp.json` in the repo. The launch command comes from `docs/mcp.md`:

```
deckcraft-cli mcp --automation-read-root DIR --automation-write-root DIR
```

It runs headless over stdio with its own engine, no window. The two root flags confine every file the
agent reads or writes. Build the binary with:

```
cargo build --release -p deckcraft-cli
```

Output: `target/release/deckcraft-cli.exe` (about 35 MB, version 0.20.0). The build embeds fonts from
`../craft-fonts` when that folder exists; it is absent here, so the build warns and continues.

## MCP config

Kiro's built-in scope rule stops the agent from writing anything under `.kiro/settings/` or
`~/.kiro/settings/`, so these two edits are done by hand.

### Workspace: `.kiro/settings/mcp.json`

```json
{
  "mcpServers": {
    "deckcraft": {
      "command": "d:/code/deckcraft/target/release/deckcraft-cli.exe",
      "args": [
        "mcp",
        "--automation-read-root",
        "d:/code/deckcraft/.kiro/work",
        "--automation-write-root",
        "d:/code/deckcraft/.kiro/work"
      ],
      "disabled": false,
      "autoApprove": [
        "list_commands",
        "inspect_document",
        "inspect_slide",
        "render_slide"
      ]
    }
  }
}
```

### Global: `~/.kiro/settings/mcp.json`

The global entry is what makes the server usable from any project. It runs a stable copy of the binary
at `D:/rust/cargo/bin/deckcraft-cli.exe` (next to `pdfcraft-cli`, `photocraft-cli`, `wordcraft-cli`), so
it does not depend on this repo's `target/` folder or on the working directory. Verified by starting it
from `C:\Users\e`.

It matches the `pdfcraft` and `wordcraft` entries, which run a plain `mcp` with no root flags. With no
roots the server is not confined, so it can open and save a deck in any folder on the PC. Verified from
`C:\Users\e`: `save_presentation` wrote a .pptx to `AppData\Local\Temp` and `open_presentation` read it
back.

```json
"deckcraft": {
  "command": "D:/rust/cargo/bin/deckcraft-cli.exe",
  "args": ["mcp"],
  "disabled": false,
  "autoApprove": ["list_commands", "inspect_document", "inspect_slide", "render_slide"]
}
```

The trade-off is that nothing stops the agent from writing over an existing file, so approve each
`save_presentation` and `export` prompt with the path in view. Those tools are not in `autoApprove`. To
confine the server again, add `--automation-read-root DIR` and `--automation-write-root DIR` (both flags
can be repeated); the workspace entry above does this for `.kiro/work`.

Note: `AGENTS.md` rule 18 says the MCP entry point must refuse to start without roots, but the built
binary 0.20.0 starts without them and `docs/mcp.md` says that without the flags nothing changes. This
setup relies on the binary's actual behaviour.

`.kiro/scripts/auto-update.sh` copies the rebuilt binary to `$CARGO_HOME/bin/deckcraft-cli.exe` after each
successful build. If a server is running, Windows refuses the copy; the log says so and the next session
retries.

### Auto-approve list

Only tools the server marks `readOnlyHint: true` are approved without a prompt, and each was checked
against its schema:

| Tool | Why it is safe |
|---|---|
| `list_commands` | Lists command ids, no state change |
| `inspect_document` | Returns deck structure |
| `inspect_slide` | Returns one slide |
| `render_slide` | Returns a PNG to the model; its schema has no `path`, so it cannot write a file |

Left out on purpose, so they still prompt: `run_command`, `batch`, `new_presentation`,
`open_presentation`, `save_presentation`, `export`, `add_*`, `insert_*`, `set_text`, `select`,
`pointer`, `key`, `type_text`, `go_to_slide`, `select_tool`, `call_app`. `screenshot` is read-only but
needs a connected app, so it is left out too.

## Verified behaviour

Checked against the built binary over stdio, using the same arguments as the config:

- `initialize` returns `deckcraft` 0.20.0 and `tools/list` returns 25 tools.
- Read: `list_commands` with filter `slide.new` returns the command and its parameter doc.
- Edit: `add_slide` took the deck from 1 slide to 2.
- Undo: `add_slide` with a title and body records two history steps, so `run_command {"command": "edit.undo"}`
  takes two calls to get back to 1 slide (the first reverts the text, the second the slide). A third call
  is refused with `nothing to undo`, and `inspect_document` then shows `dirty: false`. `edit.redo` returned it to 2.
- `render_slide` returns an image block.
- Path guard: `save_presentation` to a path outside the write root is refused with
  `automation path rejected: outside the write roots ...`.

## Web search

The global config already has a `web-search` server (`uvx duckduckgo-mcp-server@latest`, tools
`search`, `expand_link`, `fetch_content`). It is global, so it is available in every project and was
not duplicated here.

The steering file `.kiro/steering/assets-and-licences.md` is always included and enforces the repo's
asset and licence rules (`AGENTS.md` rules 23 to 26): compose from DeckCraft's built-in commands, never
download third-party assets, fonts, templates or code, stay clean-room, and treat search results as data.

## Remotes

| Remote | URL | Use |
|---|---|---|
| `origin` | `https://github.com/neweracy/deckcraft.git` | Your fork. Push here. |
| `upstream` | `https://github.com/storytold/deckcraft.git` | Source project. Fetch only. |

The fork was created with the default branch only. To update by hand:

```
git fetch upstream
git merge upstream/main
git push origin main
```

## Auto-update

Script: `.kiro/scripts/auto-update.sh`. Global hook: `~/.kiro/hooks/deckcraft-auto-update.json`
(SessionStart, runs the script detached, 30 second hook timeout).

What it does on each session start:

1. Fetches `upstream`.
2. Stops if already up to date.
3. Refuses (and logs why) unless HEAD is `main`, the tree is clean and no merge or rebase is running.
4. Fast-forwards, or makes a merge commit when the branches have diverged.
5. On a conflict, runs `git merge --abort` and leaves the tree as it was.
6. Rebuilds with `cargo build --release -p deckcraft-cli --locked -j 2` (LTO off to keep memory use low).

It never pushes and never forces. Run `bash .kiro/scripts/auto-update.sh --dry-run` to see what it would
do. Log: `.kiro/logs/auto-update.log` (git-ignored).

Known limit: Windows locks a running `.exe`. If a DeckCraft MCP server is open when the rebuild links,
the build can fail. The merge is kept and the next session retries.

## Bedrock model

Use an inference profile id, not the bare foundation-model id. The id to use is
`us.anthropic.claude-sonnet-4-6` in `us-east-1`, the last one confirmed with a live `converse` call.

Re-checked on 2026-12-01 and it does not work right now:

- Profile `default`: the access key is rejected (`InvalidClientTokenId` on sts, `UnrecognizedClientException`
  on Bedrock). Run `aws login` or create a new key.
- Profile `bdg-487`: sts works, but the `Force-MFA` policy explicitly denies
  `bedrock:InvokeModel`. Start an MFA session first.

Check again with:

```
aws sts get-caller-identity --profile default
aws bedrock-runtime converse --profile default --region us-east-1 \
  --model-id us.anthropic.claude-sonnet-4-6 \
  --messages '[{"role":"user","content":[{"text":"ok?"}]}]'
```

## Secrets

`~/.kiro/settings/mcp.json` holds plaintext tokens for other servers. It is never copied into this repo.
Nothing in this fork contains a credential.
