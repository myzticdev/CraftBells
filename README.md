# CraftBells

![CraftBells icon](src/pack.png)

Craft **one bell** from **four gold ingots and two sticks** in a crafting table. CraftBells is a vanilla Minecraft Java datapack by [myzticdev](https://mc.myztic.dev/).

| Left | Center | Right |
| :---: | :---: | :---: |
| Stick | Gold ingot | Stick |
| Gold ingot | Empty | Gold ingot |
| Empty | Gold ingot | Empty |

Place the ingredients manually. The recipe uses the default Survival crafting rules.

![Crafting a bell in Minecraft Java 26.4](docs/CraftBells-crafting-table.png)

## Downloads

Download from [GitHub Releases](https://github.com/myzticdev/CraftBells/releases) or get development builds from the [Build and validate workflow](https://github.com/myzticdev/CraftBells/actions/workflows/ci.yml).

| Minecraft Java | Datapack ZIP |
| --- | --- |
| 26.4 snapshots 1–10 | `CraftBells-26.4-snapshot-1-10.zip` (preview) |
| 1.20.2–26.4 | `CraftBells-1.20.2-26.4.zip` |
| 1.20–1.20.1 | `CraftBells-1.20-1.20.1.zip` |
| 1.19.4 | `CraftBells-1.19.4.zip` |
| 1.19–1.19.3 | `CraftBells-1.19-1.19.3.zip` |
| 1.18.2 | `CraftBells-1.18.2.zip` |
| 1.18–1.18.1 | `CraftBells-1.18-1.18.1.zip` |
| 1.17–1.17.1 | `CraftBells-1.17-1.17.1.zip` |
| 1.16.2–1.16.5 | `CraftBells-1.16.2-1.16.5.zip` |
| 1.15–1.16.1 | `CraftBells-1.15-1.16.1.zip` |
| 1.14–1.14.4 | `CraftBells-1.14-1.14.4.zip` |

## Install

1. Choose the ZIP that matches your Minecraft Java version. If you downloaded the All-Versions bundle, extract it and choose one inner ZIP.
2. Put that ZIP in the world's `datapacks/` folder. For multiplayer, install it on the server.
3. Reopen the world or run `/reload`. Use `/datapack list enabled` to confirm CraftBells loaded.

## Build

Use Python 3.11 or later.

```sh
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/build.py
```

The build writes 11 installable ZIPs, an All-Versions bundle, and SHA-256 checksums to `dist/`.
