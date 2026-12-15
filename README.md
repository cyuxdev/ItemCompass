<img align="right" width="96" height="96" src="assets/logo.png" alt="Item Compass logo">

# Item Compass

A client-side Fabric mod for Minecraft 1.21.11 that guides your cursor to the items you care about in inventory screens.

Open any inventory or container and Item Compass points a small arrow from your cursor toward the nearest matching item and draws a pulsing ring around it. You can find a totem, a healing potion or an ender pearl at a glance instead of scanning every slot.

<p align="center">
  <img src="assets/preview-1.png" width="48%" alt="Arrow and ring pointing to a totem in the player inventory">
  <img src="assets/preview-2.png" width="48%" alt="The Item Compass settings menu">
</p>

## Features

- **Cursor arrow:** a compact chevron orbits your cursor and turns smoothly toward the nearest matching item. It is colored by item, with no text labels.
- **Highlight ring:** a ring with a subtle pulse and rotation sits around the target slot, so the item icon and stack count stay readable.
- **Built-in items:** totems of undying, splash potions of healing (Instant Health), ender pearls, and golden apples (including enchanted).
- **Custom items:** add any item by name or from your main hand, and choose its color with RGB sliders or presets.
- **Two modes:** point to the nearest match for every enabled item, or to the single nearest match overall.
- **In-game menu:** press `I` to toggle the mod, the arrow, the ring, the mode and each item. The same menu is available from Mod Menu.
- **Smart filtering:** armor and offhand slots are ignored, so it never points at gear you already have equipped.

## Client-side only

Item Compass only draws overlays on your own screen. It does not send packets, click slots or move items for you. Some servers still ban mods that help with inventory management, so check the rules before using it on one.

## Requirements

- Minecraft 1.21.11
- [Fabric Loader](https://fabricmc.net/use/installer/) 0.18.1 or newer
- [Fabric API](https://modrinth.com/mod/fabric-api)
- Java 21
- Optional: [Mod Menu](https://modrinth.com/mod/modmenu) 17.0.0 (which needs Text Placeholder API) for the settings button in the mod list

## Installation

1. Install Fabric Loader for 1.21.11.
2. Download `itemcompass-2.0.0.jar` from the releases page.
3. Put the jar and Fabric API in your `mods` folder.
4. Launch the game.

## Usage

| Action | How |
|---|---|
| Open the settings menu | Press `I` (rebind it in Controls) |
| Add an item | Menu, then **Add item**, then type a name or tap **Held** |
| Change a color | Menu, then **Edit** next to the item |
| Remove a custom item | Menu, then **X** next to the item |

Typing in a search or rename box does not trigger the `I` shortcut. Use Mod Menu or rebind the key if it gets in the way.

## Configuration

Settings are saved to `config/itemcompass.json` whenever you change them in the menu. You can also edit the file by hand while the game is closed.

```json
{
  "enabled": true,
  "chevron": true,
  "ring": true,
  "singleNearest": false,
  "rules": [
    { "type": "totem", "enabled": true, "color": 16766720 },
    { "type": "minecraft:shield", "enabled": true, "color": 4259648 }
  ]
}
```

Built-in rules use the types `totem`, `healing`, `pearl` and `gapple`. Custom rules use an item id such as `minecraft:shield`. Colors are stored as plain integers (RGB).

## Building from source

Requires Java 21.

```bash
git clone <your-repo-url>
cd itemcompass
./gradlew build
```

The jar is written to `build/libs/`. If the repository has no Gradle wrapper, use a local Gradle 9.2 or newer with `gradle build` instead.

Building on Android with Termux is covered by the setup script in this repository.

## Compatibility

Built and tested against Minecraft 1.21.11 only. Other versions need their own build because the rendering and input APIs changed between releases.
