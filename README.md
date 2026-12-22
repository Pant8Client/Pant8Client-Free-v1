# Pant8 Client Free

The free edition of Pant8 Client for Minecraft **1.21.11** (Fabric).
No license key, no account, no injector. It is one mod file.

**[Download the mod (.jar)](https://github.com/Pant8Client/Pant8Client-Free-v1/raw/main/Pant8Free-2.2.0.jar)** · **[Download the source (.zip)](https://github.com/Pant8Client/Pant8Client-Free-v1/raw/main/Pant8Free-2.2.0-src.zip)** · **[Join the Discord](https://discord.gg/MAUAMH4sgP)**

## Install

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) 0.19 or newer for Minecraft 1.21.11.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) for 1.21.11 into your mods folder.
3. Put `Pant8Free-2.2.0.jar` into the same folder: `%APPDATA%\.minecraft\mods`
4. Start the Fabric profile and press **Right Shift** in game to open the menu.

Left click turns a module on or off, right click opens its settings, Ctrl+F searches.

## Modules

| Category | Modules |
|---|---|
| Donut SMP | Sell Spam, Silent Home Set |
| Base Finder | SusChunkFinder, Spawner Nametags, Portal ESP |
| ESP | Player ESP, Storage ESP, Mob ESP |
| Visuals | Themes, Custom Sky, Ambience, FullBright, Smooth Zoom, Custom FOV, FreeLook, ViewModel, Motion Blur, Custom Crosshair, Block Outline, Custom Glint, Armor Trim Hider, Jump Circles, Jump Effect, Low Health Vignette, NoFire, NoRender, TNT Timer, Elytra Speed HUD |
| Utility | Sprint, AutoWalk, AntiAFK, AutoRespawn, AutoReconnect, Waypoint, DeathCoords, CoordSnapper, Shulker Preview, FPS Cap, Key Sounds, InventoryMove, SmartEat, Advanced Tooltips, DropLock, Chat Macro |
| Client | HUD, Spotify HUD with lyrics, Friends, Middle Click Friend, Menu Settings, Profiles, Keybinds, HUD Editor |

There are no combat modules in the free edition.

## Good to know

- Do not install it next to the paid Pant8 Client. Fabric refuses to start with both.
- Settings are saved in `config\pant8free.json`.
- Finders, ESP and InventoryMove can break a server's rules, and that can cost you your account there.

## Build it yourself

You need JDK 21. Unpack the source zip and run this in its folder:

```
gradlew.bat build
```

The jar ends up in `build\libs`.

## Discord

Help, news and updates: **https://discord.gg/MAUAMH4sgP**

## License

Pant8 Client Free is released under the [MIT License](LICENSE).

Bundled third-party parts keep their own licenses: the Monocraft and Xuong fonts (SIL Open Font License 1.1), icons from Lawnicons (Apache License 2.0) and LWJGL NanoVG (BSD). The font and icon license texts are included in the source and in the jar.

Not affiliated with Mojang or Microsoft.
