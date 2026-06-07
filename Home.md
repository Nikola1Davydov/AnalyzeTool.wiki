AnalyseTool lets you add your own functionality without rebuilding the host. You drop a folder into your local extensions directory, restart Revit (or hit Reload), and your code shows up — a new command callable from JavaScript, a ribbon button, a UI page, or all three.

This guide is for extension authors. It covers the two kinds of extension, the manifest, the C# command contract, the JS UI contract, and the build/deploy/reload loop.

## The mental model

There are two kinds of extension, and they play different roles:

| Kind | What it ships | What it does |
| --- | --- | --- |
| **C# extension** | a `.dll` of command classes | **ADDS** commands to the host's shared command dispatcher |
| **JS / UI extension** | an HTML page (any framework) | **CONSUMES** commands by calling `window.AT.invoke(...)` |

> **The one principle:** C# extensions *add* commands to the Core; JS extensions *consume* them.

A single extension folder can be C#-only, UI-only, or both. The sample (`samples/Acme.Sample`)
is both: a `Hello` command in C# plus an `index.html` page with a button that calls it.

Every command — built-in or from any C# extension — is reachable through the same channels:

```
your page  ──AT.invoke("acme.sample.Hello")──▶  WebView2 transport
                                                      │
                                                      ▼
                                              CommandDispatcher  ──▶  your IRevitTask
                                                      ▲
(future) MCP / AI  ────────────────────────────────-─┘
```

The dispatcher is **transport-neutral**: today the WebView2 bridge calls it; an MCP server is
planned. Anything you write as an `IRevitTask` is automatically available to both — so **never**
touch the WebView, the network, or transport details from inside a command. Return a
serializable result; the transport delivers it.

[Build,-deploy,-reload](https://github.com/Nikola1Davydov/AnalyzeTool/wiki/Build,-deploy,-reload)