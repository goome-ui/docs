---
title: Editor tooltips
---

# Editor tooltips <kbd>0.5.6</kbd>

Hover a goome function in your editor and it tells you what it does, what the arguments are and what comes back. Since 0.5.6 every binding ships its docs, so you dont have to keep the [API reference](api-core.md) open in a tab. Mostly it just works, the table says where it doesnt.

| Language | Where the docs live | What you do |
|:--|:--|:--|
| C | the comments in `goome.h` | nothing, any editor with clangd or IntelliSense shows them. The [VS Code extension](editor-vscode.md) adds its own hover |
| C# | `GoomeSharp.xml` in the NuGet package | nothing, Rider, Visual Studio and VS Code with C# Dev Kit read it from the package |
| Python | docstrings | nothing, Pylance in VS Code and PyCharm show them on hover and with `help(goome.ui)` |
| Java | a Javadoc jar and a sources jar on Maven Central | the IDE fetches them, if it doesnt, use Download Sources in IntelliJ or Eclipse, or attach `goome-0.5.6-sources.jar` yourself |
| Rust | rustdoc comments | nothing, rust-analyzer shows them, and they are on [docs.rs](https://docs.rs/goome) |
| Node | JSDoc in the typings (`index.d.ts`) | nothing, VS Code and WebStorm read it |
| Go | doc comments | nothing, gopls shows them, `go doc` too |
| Zig | `///` doc comments | nothing, zls shows them |
| Lua | `types/goome.lua`, LuaLS annotations | one line of config, below |

The Unity package uses the C# docs, Rider and Visual Studio show them for it too.

## Lua

Lua has no standard doc format, so the rock ships annotations for [lua-language-server](https://luals.github.io/). Point it at the `types` folder in a `.luarc.json` next to your project:

```json
{ "workspace.library": ["path/to/lua-goome/types"] }
```

If you installed the rock, `luarocks show goome` tells you where it landed and the folder is in there. The VS Code Lua extension (sumneko) and anything else that runs lua-language-server picks it up, and then `ui.` and `goome.` complete too.

## Java

Gradle and Maven projects get the Javadoc and sources next to the jar on their own most of the time. If hover shows only the signature, click Download Sources in the editor banner (IntelliJ IDEA) or attach the sources jar in the classpath entry (Eclipse). The sources jar is on Maven Central next to the jar.

## What stays on 0.5.5

c-goome itself, the Godot addon, the OBS plugin and the VS Code and JetBrains plugins are still 0.5.5, only the bindings moved, see [Versions](versions.md#056). C got hover from `goome.h` comments before this and it works the same.
