1. **Build** your extension (pick the config matching your Revit, e.g. `Debug R25`):
   ```
   dotnet build Acme.Sample.csproj -c "Debug R25"
   ```
2. **Copy** the output into your extensions folder:
   ```
   %LOCALAPPDATA%\AnalyseTool\extensions\2025\acme.sample\
       Acme.Sample.dll
       plugin.json
       index.html
       (icon, assets, ...)
   ```
3. **Load it:**
   - First time / new button: **restart Revit** (the static ribbon hook runs at startup).
   - Already-known extension, changed code/manifest: open the **AnalyseTool tab → Settings →
     Reload** (or the **Reload** ribbon button). No restart needed.

**Reload** does a true live reload: it re-reads the manifests, unloads the old collectible
`AssemblyLoadContext`, and loads the new DLL bytes. DLLs are **byte-loaded** (read into memory),
so the file on disk is never locked — you can overwrite the DLL while Revit is running, then
Reload.

The **Settings** page (AnalyseTool tab → Settings) lists every installed extension with its
version and whether it has C# commands / UI, plus a per-row **Open folder** button and a global
**Reload**. It also shows the host **Environment** (Revit / SDK / plugin version), the
**Extension paths** it scans, the **Commands** catalog (§5.2), and the **MCP server** controls.