**Command-only extension**
- [ ] `plugin.json` with `id`, `entryAssembly`, **no** `ui`.
- [ ] One or more `IRevitTask` classes; model access only inside `RunInRevitAsync`.
- [ ] Output is just your DLL + `plugin.json` (SDK/Revit refs `Private=false`).
- [ ] Test: `await window.AT.invoke("<id>.<Command>")` from any extension page or the console.

**UI-only extension**
- [ ] `plugin.json` with `id`, `ui` (`entryHtml`, `tab`, `panel`, `button`), **no** `entryAssembly`.
- [ ] `index.html` calling `window.AT.invoke(...)`.
- [ ] If framework-built: `base: "./"` and ship `dist` next to `plugin.json`.

**Both** (like the sample): all of the above in one folder.