`plugin.json` is **required** and sits at the root of your extension folder. Full shape:

```json
{
  "id": "acme.sample",
  "version": "1.0.0",
  "entryAssembly": "Acme.Sample.dll",
  "ui": {
    "entryHtml": "index.html",
    "devUrl": "http://127.0.0.1:5173",
    "tab": "AnalyseTool",
    "panel": "Samples",
    "button": {
      "name": "Acme Sample",
      "tooltip": "Open the Acme Sample extension page",
      "icon": "icon.png"
    }
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `id` | ✔ | Unique, lowercase, dotted (`acme.sample`). Becomes the command prefix and the folder name. |
| `version` | ✔ | SemVer string. Shown in Settings and appended to the window title (`Name - 1.0.0`). |
| `entryAssembly` | — | DLL file name. **Omit for a UI-only extension.** SDK compatibility is derived automatically from the DLL's `AnalyseTool.Sdk` reference — no `sdkVersion` field needed. The current host SDK version is shown in Settings → Environment. The target Revit version is the `extensions\<year>\` folder the extension sits in — no `targetRevit` field needed. |
| `ui` | — | **Omit for a command-only extension.** |
| `ui.entryHtml` | — | Page to open, relative to the folder. Default `index.html`. Sub-paths like `"app/index.html"` work. |
| `ui.devUrl` | — | Dev server URL (Vite/HMR). When set, the window loads this instead of the built files. **Remove for release.** |
| `ui.tab` | — | Ribbon tab to place the button on. Default `"AnalyseTool"`. |
| `ui.panel` | — | Ribbon panel within that tab. Default `"Extensions"`. |
| `ui.button.name` | — | Button label — also used as the extension's display name (Settings list, window title). |
| `ui.button.tooltip` | — | Button tooltip. |
| `ui.button.icon` | — | Icon path relative to the folder (must sit beside `plugin.json`). If missing, a default icon (colored square with the extension's initial) is drawn automatically. |

`ui.tab` / `ui.panel` are honored **live** — change them, hit Reload, and the button moves.
Empty custom tabs/panels are torn down automatically (the built-in "AnalyseTool" tab is never
touched).