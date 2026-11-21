---
title: Rider
---

# Rider

## The goome plugin

[jetbrains-goome](https://github.com/goome-ui/jetbrains-goome) is made for Rider, CLion, IntelliJ IDEA and PyCharm, 2024.3 or newer. CI runs its 56 tests inside the IntelliJ Platform test fixture (2024.3.6) on Linux, Windows and macOS, and the Plugin Verifier checks it still loads against IC 2024.3, IU 2026.3, Rider 2024.3 and 2026.3, PyCharm 2026.3 and CLion 2026.3. CI never starts Rider, CLion or PyCharm with it, so for those three only the binary compatibility is checked, not the tool window or the live templates. Its on the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36174-goome) as **goome** (`io.github.goomeui.goome`): Settings > Plugins > Marketplace, search goome, Install.

Or install it from disk: grab `jetbrains-goome-x.y.z.zip` from the [releases](https://github.com/goome-ui/jetbrains-goome/releases/latest), dont unzip it, then Settings > Plugins > gear > Install Plugin from Disk and restart.

**The tool window** <kbd>0.5</kbd>. The goome icon on the left stripe, right by Project. It has:

- quick actions: New Project, Update goome, Open UI builder, Search docs, Open docs
- every `.goome.json` and `.goome-theme.json` in the project, click one to open it with the preview
- the templates for each language, click one and New Project opens with it picked
- a snippet cheat sheet that drops the snippet into the file youre in

The rest:

- Live templates - type `goome` and pick one. In Rider theyre C# and C++ and ship as a ReSharper settings layer, so they show up in the goome category by themselves
- goome: New Project - in Tools > goome or on the welcome screen, runs [goome new](templates.md)
- Preview - a `.goome.json` opens with the text on the left and a live preview on the right, with buttons that copy the C, C#, Python or Java
- goome: Update goome <kbd>0.5.7</kbd> - in Tools > goome, see [below](#the-update-goome-button)
- goome: Search Docs - in Tools > goome, a searchable list of every goome function. In Rider the C quick docs stay with ReSharper, use this instead
- Schemas - check `.goome.json` and `.goome-theme.json` while you type

### The Update goome button

The 0.5.7 plugin has goome: Update goome <kbd>0.5.7</kbd>, in Tools > goome and under quick actions in the tool window. It runs `goome upgrade --check --json` in your project and shows something like `goome 0.5.5 -> 0.5.7 (csharp)` with an **Update** button. After the update it asks if it should run the follow up command (`dotnet restore` and so on) in the goome build window, it never runs it by itself. If your goome-cli is too old it offers to run `goome update` first. More in [Update goome in a project](templates.md#update-goome-in-a-project-057).

The preview needs JCEF, which every JetBrains IDE has unless you turned it off. Settings are in Settings > Tools > goome.

The plugin only needs the base platform, so it should load in RustRover, GoLand and WebStorm too, just without templates for those languages. Nobody tried that yet.

## C# in Rider

Rider can open CMake projects but for C just use [CLion](editor-clion.md).

## Open csharp-goome

1. Build the native lib once: `./build.sh` in the csharp-goome folder (Git Bash with mingw gcc on Windows, or `./build.sh win` from Linux).
2. File > Open, `csharp-goome.sln`.
3. Hello, Grab and UiDemo run configs are already there.

## Your own project

1. File > New Solution, Console, .NET 8 or newer.
2. Add goome:
   - right click the project, Manage NuGet Packages, search GoomeSharp on nuget.org and install it
   - or from a csharp-goome clone, right click the solution, Add > Existing Project, `src/GoomeSharp/GoomeSharp.csproj`, then reference it from your app
3. Paste the overlay from [Getting started in C#](start-csharp.md) into `Program.cs` and run.

Add `GOOME_BACKEND=test` and `GOOME_TEST_SHOTS=shots/` to the run config's environment to get every frame as a .ppm in `shots/` without touching your screen ([Testing without a screen](testing.md)).

## Debugging

Rider only debugs the managed side. For the C side build the native lib with `CC="gcc -g" ./build.sh` and attach gdb or lldb next to Rider.

## If something breaks

`DllNotFoundException` is almost always the native lib never getting built. It gets copied from `runtimes/<rid>/native/` on build, so run `build.sh` then rebuild. `GOOME_NATIVE` points it at another folder.

On a Mac its Rider that macOS asks about for grabs and hotkeys ([details](platforms.md#macos-permissions)).
