### 4.1 Project setup

**The easy way — NuGet.** Install the SDK package; it brings the contract, the `Debug/Release R25`
and `R26` build configurations, the right `net8.0-windows` TFM, and the Revit API (compile-only,
per your chosen config) automatically:

```
dotnet add package AnalyseTool.Sdk
```

A minimal extension `.csproj` is then just:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <RootNamespace>Acme.Sample</RootNamespace>
    <AssemblyName>Acme.Sample</AssemblyName>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="AnalyseTool.Sdk" Version="1.4.*-*" />
  </ItemGroup>
</Project>
```

Build with a year config (`dotnet build -c "Release R25"` or `"Release R26"`), then deploy your
DLL + `plugin.json`. (Don't worry about copying the SDK/Revit/Newtonsoft DLLs — the host owns them
and the extension's load context shares the host's copies, so type identity stays intact even if a
copy ends up beside your DLL.)

**The in-repo way (alternative).** If you build inside this repository, copy
`samples/Acme.Sample/Acme.Sample.csproj`, which references the SDK by project and imports the shared
build props directly:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <Import Project="..\..\AnalyseTool.Sdk\build\AnalyseTool.Extension.props" />

  <PropertyGroup>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>true</ImplicitUsings>
    <RootNamespace>Acme.Sample</RootNamespace>
    <AssemblyName>Acme.Sample</AssemblyName>
  </PropertyGroup>

  <ItemGroup>
    <!-- Private=false: compile against the SDK, but DON'T copy it to output.
         The host owns AnalyseTool.Sdk.dll; your ALC shares it (type identity). -->
    <ProjectReference Include="..\..\AnalyseTool.Sdk\AnalyseTool.Sdk.csproj">
      <Private>false</Private>
    </ProjectReference>
  </ItemGroup>

  <ItemGroup>
    <None Include="plugin.json"><CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory></None>
    <None Include="index.html"><CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory></None>
  </ItemGroup>

</Project>
```

The shared props (`AnalyseTool.Sdk/build/AnalyseTool.Extension.props`) give you:

- The four configurations: **Debug R25 / Debug R26 / Release R25 / Release R26**.
- `TargetFramework = net8.0-windows`, `PlatformTarget = x64`.
- The Revit API packages referenced **compile-only** (`PrivateAssets=all` + `ExcludeAssets=runtime`).

> **Why "compile-only" / `Private=false` everywhere matters:** the host already loads the SDK,
> the Revit API, and Newtonsoft.Json. If your output folder *also* contained copies of those
> DLLs, your `AssemblyLoadContext` would load a *second* copy and `your is IRevitTask` would be
> **false** (different type identity → your command silently won't register). Keep your output to
> just **your** DLL + `plugin.json` + assets. Verify: a clean build of the sample produces only
> `Acme.Sample.dll`, `plugin.json`, `index.html` (+ pdb/xml/deps).

### 4.2 The command contract

Implement `AnalyseTool.Sdk.IRevitTask`:

```csharp
namespace AnalyseTool.Sdk
{
    public interface IRevitTask
    {
        Task<object?> ExecuteAsync(IRevitContext context, CancellationToken cancellationToken);
    }
}
```

`IRevitContext` is intentionally tiny — this is the **entire** surface you get:

```csharp
public interface IRevitContext
{
    // The JSON payload the caller passed to AT.invoke(command, payload).
    RevitPayload Payload { get; }

    // The ONLY place you may touch the Revit model. Runs on the Revit thread,
    // inside a valid API context (transactions allowed). Returns the result.
    Task<T> RunInRevitAsync<T>(Func<UIApplication, T> work);
    Task   RunInRevitAsync(Action<UIApplication> work);
}
```

`RevitPayload` deserializes the incoming JSON:

```csharp
var args = ctx.Payload.As<MyArgs>();   // strongly-typed
string raw = ctx.Payload.RawJson;      // or the raw JSON
```

### 4.3 The one rule: model access only inside `RunInRevitAsync`

`IRevitContext` deliberately does **not** expose `Document` / `UIApplication` directly. The Revit
API may only be touched on the Revit thread inside a valid API context — `RunInRevitAsync`
marshals onto it for you. This is enforced by the type so you can't accidentally start a
transaction off-thread.

```csharp
using AnalyseTool.Sdk;

namespace Acme.Sample
{
    [RevitCommand("Hello")]                 // wire name (see 4.4)
    public sealed class HelloRevit : IRevitTask
    {
        public Task<object?> ExecuteAsync(IRevitContext ctx, CancellationToken ct)
        {
            return ctx.RunInRevitAsync<object?>(app =>
            {
                var uiDoc = app.ActiveUIDocument;
                int selectedCount = uiDoc.Selection.GetElementIds().Count;
                string activeView = uiDoc.Document.ActiveView.Name;

                return new { message = "Hello from Acme.Sample!", selectedCount, activeView };
            });
        }
    }
}
```

**Reads and writes both go inside `RunInRevitAsync`.** For a write, open a transaction *inside* it:

```csharp
await ctx.RunInRevitAsync(app =>
{
    var doc = app.ActiveUIDocument.Document;
    using var t = new Transaction(doc, "Acme: do thing");
    t.Start();
    // ... mutate ...
    t.Commit();
});
```

**Long-running I/O (HTTP, AI, file reads) stays OUTSIDE `RunInRevitAsync`** — its body runs
synchronously on the Revit thread and will freeze the UI. Do the slow work first, then marshal
just the model touch:

```csharp
public async Task<object?> ExecuteAsync(IRevitContext ctx, CancellationToken ct)
{
    var data = await httpClient.GetStringAsync(url, ct);          // off the Revit thread
    return await ctx.RunInRevitAsync(app => ApplyToModel(app, data)); // on it, briefly
}
```

The return value is serialized to JSON and resolves the caller's `AT.invoke(...)` promise. Throw
to reject it — the transport reports the exception message back to JS.

### 4.4 Command names

The wire name is what JS calls and what the dispatcher registers. By default it's the **class
name** — whether you have no attribute at all, or `[RevitCommand]` with only metadata
(`[RevitCommand(Description = "...", ReadOnly = true)]`). Pass a name only to *override* it,
`[RevitCommand("OtherName")]`, e.g. to rename the class without breaking callers. The dispatcher
namespaces every extension command with your `id`:

```
plugin.json id  +  command name   ──▶   wire name
   "acme.sample"      "Hello"      ──▶   "acme.sample.Hello"
```

So the sample is called as `AT.invoke("acme.sample.Hello")`.

---

### 4.5 Command metadata (powers MCP)

`[RevitCommand]` carries everything MCP needs to make your command usable by an AI. You still read
the payload yourself with `ctx.Payload.As<T>()`; you just *declare the input type* so the host can
publish a JSON schema for it.

```csharp
using System.ComponentModel; // for [Description]

[RevitCommand("SetWallComment",
    Description = "Sets the Comments parameter on the given walls. Modifies the model.",
    Destructive = true,                          // -> MCP destructiveHint
    InputType = typeof(SetWallComment.Args))]    // -> generates the tool's input schema
public sealed class SetWallComment : IRevitTask
{
    public Task<object?> ExecuteAsync(IRevitContext ctx, CancellationToken ct)
    {
        Args? args = ctx.Payload.As<Args>();     // deserialize as usual
        return ctx.RunInRevitAsync<object?>(app => { /* ...use args.ElementIds / args.Comment... */ return null; });
    }

    internal sealed record Args                  // must be at least `internal` (see note)
    {
        [Description("Element ids of the walls to update.")]   // -> per-field schema description
        public List<long> ElementIds { get; set; } = new();

        [Description("Text to write into the Comments parameter.")]
        public string Comment { get; set; } = "";
    }
}
```

| `[RevitCommand]` field | Effect |
| --- | --- |
| `Description` | MCP tool description + appears to JS callers. Be specific: what it does, when, what it returns. |
| `ReadOnly = true` | Marks the tool `readOnlyHint` — clients treat it as safe. Use for `Get*`/query commands. |
| `Destructive = true` | Marks the tool `destructiveHint` — clients may warn/confirm. Use for writes/deletes. |
| `InputType = typeof(T)` | The host generates the tool's JSON **input schema** from `T`, so an AI knows which arguments to send. Omit for no-argument commands. |
| `HiddenFromMcp = true` | Keeps the command callable from JS but **hides it from the AI's tool list**. Use for plugin-management or UI-only commands. Default: exposed. |

Notes:
- The type passed to `InputType` must be at least `internal` (so `typeof(...)` in the attribute can
  reference it) — a `private` nested type won't compile there. No-argument commands omit `InputType`.
- **Use a LEAN input type** — only the fields the caller actually sends. Don't reuse rich
  domain/output models (ones with Revit-type properties or deep nesting): the generated schema
  balloons (and gets truncated by a size cap). Define a small purpose-built record per command.
- Put a `[System.ComponentModel.Description("…")]` on each input field — it flows into the JSON
  schema as the field's description, so the AI gets per-argument guidance (curated quality, still
  auto-generated).
