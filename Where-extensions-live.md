Extensions are organised **per Revit version** — the folder right under `extensions\` is the Revit
version year (`2025`, `2026`, …). The plugin only loads the folder matching the running Revit, so the
same machine can host builds for several versions side by side. The version folder replaces the old
`targetRevit` manifest field.

```
%LOCALAPPDATA%\AnalyseTool\extensions\2025\<your-id>\
    plugin.json        (required)
    <YourExt>.dll      (optional — C# commands)
    index.html         (optional — UI page)
    icon.png           (optional — ribbon button icon)
    ...any assets...
```

`<your-id>` is your `id` from `plugin.json`. Each extension is isolated: its C# DLL is loaded
into its own collectible `AssemblyLoadContext`, so two extensions can't collide and a single
**Reload** can swap one out.
