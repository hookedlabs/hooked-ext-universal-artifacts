# AGENTS.md for Universal Artifacts

This repository is the `universal-artifacts` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The lens is native code of hooked's desktop app, shown while the extension is on:
`desktop/src/universal_artifacts.rs`, `desktop/src/view/universal_artifacts.rs`, and the web view
`desktop/src/webview.rs`. A change of the list route below needs a matching pull request on
hookedlabs/hooked.

## Routes and the lens

- **`GET /api/universal-artifacts?id=<session>`** (`api.js` + `server/transcript.js`): the session's
  universal artifacts, oldest first — `{ artifacts: [{ slug, type, name, at, url }] }`. `url` is
  **hooked's own** `http://127.0.0.1:<hooked port>/api/universal-artifacts/view?slug=<slug>`,
  never a URL of the artifacts server: every route there needs `Authorization: Bearer`, which a
  native web view cannot send, and the `url` of `artifacts_create`'s result (`/app/artifacts/<slug>`)
  names a web app the server no longer has. The transcript is read incrementally (only the
  complete lines appended since the last call are parsed), like `artifacts/server/transcript.js`.
  An artifact whose type the transcript leaves `unknown` gets its name and type from the server's
  `GET /api/artifacts` (`lib/client.js`), kept in memory once known: the server cannot rename an
  artifact, and asking on every poll would spend the account's rate limit, shared with the content
  route. Without a token, or while the server cannot answer, the slug stays the name.
- **`GET /api/universal-artifacts/content?slug=<slug>`** (`api.js` + `lib/client.js`): the
  artifact's raw bytes from the server's `GET /api/artifacts/<slug>/raw`, with its content type
  (`charset=utf-8` added to text). Markdown is rendered to a minimal HTML page (`renderMarkdown` in
  `server/index.js`). 400 without slug; 404 for a slug the server does not generate (never sent),
  an unknown artifact or a refused token (the server does not tell them apart); 503 while no token
  is set; 502 when the server cannot be reached. With `&embed=1` (the editor's frame), an HTML or
  Markdown page comes from the server's JSON route instead, for the version it shows, and gets
  `editor/frame.js` before its `</body>`.
  An HTML page is asked with `?elementIds=1`, which puts a
  `data-artifact-element` id on each element that can be moved, and gets `editor/drag.js` too.
  A Markdown page is then rendered from the `blocks` of that answer (`lib/markdown-blocks.js`), each
  element carrying its block's id and type; from `renderMarkdown` when an older server gives none.
- **`GET /api/universal-artifacts/view?slug=<slug>`** (`api.js` + `server/editor.js`): the editor
  shell, the page `url` opens. The artifact fills it, in a frame on the content route with
  `embed=1`, and a bar floats over it (`editor/shell.js`): Edit, Undo, History, and Reload after a
  conflict. An SVG or an image has no Edit, but has its history.
  Its own CSP lets only its nonce'd script and style run, and frame hooked's pages only.
- **`POST /api/universal-artifacts/edit`** `{ slug, baseVersion, edits: [{ oldText, newText, occurrence? }] }`
  → `{ ok, version }`: changes the words of the artifact as it was at `baseVersion`. HTML and SVG
  go to the server's `PATCH`, which matches the visible text in the markup and escapes the new text.
  The server takes the words of Markdown only whole: `lib/markdown-edits.js` finds the text in the
  source, where the server's `blocks` say it is (paragraph lines read as joined by a space, link
  destinations never matched), and the new source goes to its `PUT`. `stale: true` is added when the
  typed words changed the blocks (a paragraph emptied, a `# ` typed): the shell reloads the page. 409 with the current `version` when the artifact
  changed since; 422 with `edit` and `matches` when a text is not found once; 400, 404, 503, 502 as
  above.
  With `move: { element, before | after }` in place of `edits`, moves a block of an HTML page: passed
  to the server's `PATCH` as it is. The server finds the elements in the source, checks the move and
  rewrites the page; 422 with the reason in `error` when the block cannot go there.
- **`POST /api/universal-artifacts/convert`** `{ slug, baseVersion, block, type }` → `{ ok, version }`:
  changes the type of a Markdown block, through the server's `PATCH` with `blocks`. `block` is the id
  the page carries, `type` one of the server's `blockTypes`. 409 as above; 422 when the block cannot
  take that type.
- **`POST /api/universal-artifacts/restore`** `{ slug, version, baseVersion }` → `{ ok, version }`:
  the server's `POST /api/artifacts/<slug>/restore`, for Undo and the History column. 409 as above.
- **`GET /api/universal-artifacts/history?slug=<slug>`** → `{ ok, version, history }`: the server's
  `GET /api/artifacts/<slug>/history`, newest first, the current `version` included. Each entry is
  `{ version, at, by, restoredFrom?, change }`, where `change` is `{ before, after }` or null.
  Asked only while the column is open: when it opens, and after each save, restore or reload.
- **A session lens** (`contributes.lens` in `extension.json`, key `universal-artifacts`, kbd `7` in
  the desktop app): the desktop polls the endpoint while the session moves, shows the tab once the
  session has at least one, opens a new one by itself, and lays the selected artifact's page in the
  native web view (web app: opens it in the browser). A menu picks among several artifacts.

## Traps

- **Results come as JSON text.** Claude Code records the result of an MCP tool that returns
  structured content (the artifacts server does) as a JSON string, in `toolUseResult` and in the
  `tool_result` block; other MCP servers leave `[{ type: 'text', text }]`, pi a JSON text block of
  its `toolResult` message. `resultObject` (`lib/artifacts.js`) reads all three.
- **The content route serves agent-written pages from hooked's origin.** It sends
  `Content-Security-Policy: sandbox allow-scripts allow-popups allow-forms`: the page's scripts
  run, but in an opaque origin, so they cannot call hooked's API as the user. An artifact that
  needs `localStorage` or cookies does not get them.
- **The artifact's page cannot save on its own.** Sandboxed, its origin is opaque: hooked's API
  refuses it (no CORS, SvelteKit's CSRF check, the auth guard). It posts each change to the shell,
  hooked's own page, which calls the API. Never give the frame `allow-same-origin` instead: the
  agent's scripts would get hooked's API.
- **The frame runs the agent's scripts too.** They can post the same messages as
  `editor/frame.js`, so the shell accepts from its frame only edits of this artifact, which the agent
  can make anyway, and which block is selected. The type menu, Undo, Restore and Reload stay on the
  shell's own controls.
- **The History column quotes the artifact's words on hooked's own page**, outside the sandbox. They
  go in with `textContent` or `append`, never as HTML: an agent's markup would run with hooked's API.
- **The editor finds a text by its place in the page.** `editor/frame.js` sends a text node's
  whole text, and counts the same text before it to tell which one it is (`occurrence`), the way
  the server counts in the source. A script that writes the same text earlier in the page shifts
  that count; a text the page's script wrote is not in the source at all, and comes back 422.
  Only words change: an edit that adds or removes an element, or types where there was no text,
  is put back.
- **Only the artifacts server splits Markdown into blocks.** hooked renders the blocks it is given and
  sends back an id. A Markdown rule added here (a block read from the source, a list of types in the
  shell) would end up naming one block and converting another. Only inline markup is read here.
- **A block's id is only good for the page it was read from.** The shell reloads the page after each
  conversion, and after a text edit that changed the blocks; it drops a conversion picked before that.
- **`editor/drag.js` never moves anything itself.** It sends two ids, and the shell loads the page again
  once the move is saved: the ids hold for one version only, so after a move they would name other
  elements. The shell keeps the scroll position; what the page's scripts had changed (an open tab) is not.
  A text edit keeps the ids, so it needs no reload.
- **Only what is in the source can be dragged.** An element a script created has no id, and one a script
  copied shares its id with the original (`hasOwnId`): pressing either takes the block around it. In a
  page whose markup the browser rearranges, the server gives no id at all.
- **`editor/drag.js` listens on the window, `editor/frame.js` on the document**, both in the capture phase:
  that is how the click that ends a drag never opens a text. Its marks are boxes over the page, not
  classes on the elements, whose HTML `frame.js` keeps to put it back.
- **The drop line is a guess, the server decides.** `SLOTS` only keeps the line away from places refused
  every time (a row outside a table). Put no other rule there: it belongs to the server.
- **One account.** The lens shows the artifacts of the token's account: a session whose MCP client
  uses another account lists its artifacts, but their content answers 404.

## Testing

`test/artifacts.test.mjs`: detection from transcript rows (including the shape Claude Code
records), the incremental transcript scan, and both routes, the content one against a stand-in
artifacts server that checks the Bearer token. `test/editor.test.mjs`: the shell, the editable page
and the edit, restore and history routes, against a stand-in server with versions and the write routes.
`test/markdown-edits.test.mjs`: Markdown text mapped back to its source.
`test/markdown-blocks.test.mjs`: the page rendered from blocks, and its text mapped back. The browser scripts
(`editor/`) have no unit test: no DOM in the suite. Check them in a browser on a real server.
