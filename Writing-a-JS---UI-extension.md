The host opens your page in its own WebView2 window and injects a `window.AT` bridge. **Any
framework works** (React, Vue, Svelte, vanilla) — the host just loads HTML and gives you `AT`.

### 5.1 The bridge

```js
// Call any command (built-in or from any C# extension). Returns a Promise.
const result = await window.AT.invoke("acme.sample.Hello", /* optional payload */ {});
```

`invoke` is correlated by request id, so concurrent calls are fine. The promise **resolves** with
the command's return value and **rejects** with the error message if the command threw. Minimal
page:

```html
<button id="run">Call Hello</button>
<pre id="out"></pre>
<script>
  document.getElementById("run").addEventListener("click", async () => {
    try {
      const r = await window.AT.invoke("acme.sample.Hello");
      out.textContent = JSON.stringify(r, null, 2);
    } catch (e) {
      out.textContent = "Error: " + (e?.message ?? e);
    }
  });
</script>
```

### 5.2 Discovering what you can call

You don't have to guess command names or payloads. The host exposes a catalog command:

```js
const { commands } = await window.AT.invoke("GetCommands");
// each: { name, source, description, readOnly, destructive, exposedToMcp, inputSchema }
console.table(commands.map((c) => ({ name: c.name, source: c.source })));
```

- `name` — what you pass to `AT.invoke(name, payload)`.
- `source` — `"core"` for built-ins, otherwise the extension `id` that added the command.
- `inputSchema` — the JSON schema of the payload, so you know which arguments to send.

Every **registered** command is callable from JS — `HiddenFromMcp` only hides a command from the
AI's tool list, not from `AT.invoke`. So `GetCommands` lists everything you can call, including
other extensions' commands.

For a readable, searchable view, open **AnalyseTool tab → Settings → Commands**: a live table of
every command with its source, description, payload shape and flags (read-only / destructive /
MCP). That's the quickest way to browse what's available while you build.

### 5.3 Building a framework app (Vite)

Ship the built `dist` contents next to `plugin.json`. The one gotcha: the page loads from a
virtual host (`https://<host>/index.html`), so **assets must be relative**. In `vite.config`:

```js
export default {
  base: "./",              // relative asset paths — REQUIRED
  // ...
}
```

Then set `ui.entryHtml` to your built `index.html` (or a sub-path if you nest the dist).

### 5.4 Live dev with HMR

Set `ui.devUrl` in the manifest to your dev server and the window loads it instead of the built
files — full hot reload, `window.AT` injected the same way:

```json
"ui": { "devUrl": "http://127.0.0.1:5173" }
```

Dev loop: set `devUrl` → **Reload** → click the button → edit → HMR. **Remove `devUrl` before
release.**

> If you see `Unsafe attempt to load URL ... from frame with URL chrome-error://chromewebdata`,
> the dev server is unreachable. Pin it to IPv4 to avoid a localhost IPv6 mismatch:
> `server: { host: "127.0.0.1", port: 5173, strictPort: true }` and use
> `devUrl: "http://127.0.0.1:5173"`.