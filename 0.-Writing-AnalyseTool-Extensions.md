AnalyseTool lets you add your own functionality **without rebuilding the host**. You drop a
folder into your local extensions directory, restart Revit (or hit **Reload**), and your code
shows up — a new command callable from JavaScript, a ribbon button, a UI page, or all three.

This guide is for **extension authors**. It covers the two kinds of extension, the manifest, the
C# command contract, the JS UI contract, and the build/deploy/reload loop.