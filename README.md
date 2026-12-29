# Universal Artifacts for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and
`https://github.com/hookedlabs/hooked-ext-universal-artifacts`. The lens itself is drawn by
hooked's desktop app, which shows it while this extension is on.


Shows, in a session lens, the artifacts the session created, updated, opened or read on a
universal artifacts server ([hooked.artifacts](https://github.com/comeChaslerie/hooked.artifacts))
through its `artifacts_create`, `artifacts_update`, `artifacts_open` and `artifacts_get` MCP tools.

## What it does

- Detects `artifacts_create`, `artifacts_update`, `artifacts_open` and `artifacts_get` tool calls in
  session transcripts (Claude Code and pi), MCP-prefixed or not (`mcp__artifacts__artifacts_create`).
  `artifacts_list` names no artifact in particular: it lists none.
- Takes the artifact's slug from the tool result (else the input), its name and type from the
  create's input or the get's result. An artifact the transcript cannot name (only opened, or
  updated without its create) takes them from the server's `GET /api/artifacts`, asked once.
- Fetches the artifact from the artifacts server with the account's token, and serves it from
  hooked so that the lens's web view needs no token:
  - HTML, SVG, images: as they are, in a sandbox
  - Markdown: rendered to a minimal HTML page (stdlib only)
- Lets a person change the words of an HTML or Markdown artifact from the lens, without the agent
  and without its source: **Edit**, click a text, type, Enter saves (Esc cancels). **Undo** restores
  the version before the last save. Each save becomes a version on the artifacts server, and the
  agent cannot overwrite it before reading it. Needs an artifacts server with the edit routes
  (`PUT`/`PATCH /api/artifacts/<slug>`, `POST …/restore`).
- Lets a person change the type of a Markdown block, too: in **Edit**, click a text and the bar shows
  a menu with its type (paragraph, heading 1 to 6, quote, bullet, numbered or task list, code). Picking
  another one saves a new version, which Undo and History handle like any other. Needs an artifacts
  server that gives the `blocks` of a Markdown artifact; with an older one there is no menu.
- Lets a person move the blocks of an HTML artifact, in **Edit** too: drag a block (a card, a title,
  a table row, a list item), a blue line shows where it will land, drop it. The block taken is the one
  outlined under the pointer; ↑ while dragging takes the block around it (a card grabbed by its
  title), ↓ goes back, Esc cancels. The move is saved as a version, so Undo and History apply. Needs an
  artifacts server with moves (`?elementIds=1`); with an older one the bar says the blocks cannot
  be moved, and the rest works.
- Lists every version in a column beside the artifact: **History** shows who wrote each one (you or
  the agent), when, and the words it changed. **Restore** puts any of them back as a new version, so
  the one it replaces stays in the list and Undo can return to it. Needs an artifacts server with
  `GET /api/artifacts/<slug>/history`; with an older one the column says so, and the rest works.

## Requirements

- An artifacts server reachable from the machine hooked runs on (`artifacts serve --port 4789`)
- An account on it (`artifacts user add <name>` prints its token once)
- The agents' MCP client pointed at the same server and account, e.g. for Claude Code:
  `claude mcp add --scope user --transport http artifacts http://127.0.0.1:4789/mcp --header "Authorization: Bearer <token>"`

## Settings

Settings → Extensions → Universal Artifacts:

| Setting | Default | Description |
|---------|---------|-------------|
| `universalArtifacts.url` | `http://127.0.0.1:4789` | Base URL of the artifacts server (`endpoint` in its `server.json`) |
| `universalArtifacts.token` | empty | Token of the account whose artifacts the sessions create (`art_…`) |

The token sits in hooked's `settings.json` in clear, and the settings API hands it to its
clients, as any setting. `artifacts user token <name>` replaces it, after which the MCP client
needs the new one too.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
