### Known Mod Compatibility

As Raised moves around the HUD elements, other mods may or may not move their HUD elements with it! Some have support explicitly added by Raised, some support Raised (or naturally work with it), and others sadly conflict with Raised as they are. Check out this list to find out!

> **Internal** support means mods are supported by mixins within Raised that force their components to move with the vanilla HUD. As of version 2.0.0, these are done via modular add-ons.
>
> **External** support means mods support Raised on their end! So far, these are all done with Fabric's Object Share!
>
> **Compatible** mods work without any modification on Raised's end or use Forge hooks to work natively.
>
> **Incompatible** mods place their HUD elements via mixins. These cannot be modified by Raised.

#### Fabric

| Mod                                                                                                       | 1.16.5       | 1.17.1       | 1.18.2       | 1.19.2       | 1.19.3       | 1.19.4       | 1.20.1       | 1.20.2       |
| --------------------------------------------------------------------------------------------------------- |:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| [Appleskin](https://www.curseforge.com/minecraft/mc-mods/appleskin)                                       | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | -            |
| [Armor Chroma](https://www.curseforge.com/minecraft/mc-mods/armor-chroma-for-fabric)                      | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | -            |
| [Arrows Info](https://www.curseforge.com/minecraft/mc-mods/arrows-info)                                   | External     | External     | External     | External     | External     | External     | External     | -            |
| [AutoHud](https://www.curseforge.com/minecraft/mc-mods/auto-hud)                                          | -            | -            | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | -            |
| [BackSlot](https://www.curseforge.com/minecraft/mc-mods/backslot)                                         | Incompatible | Incompatible | Incompatible | Incompatible | Incompatible | Incompatible | Incompatible | -            |
| [BerdinskiyBear's Armor HUD](https://www.curseforge.com/minecraft/mc-mods/berdinskiybears-armor-hud)      | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | -            | -            |
| [Botania](https://www.curseforge.com/minecraft/mc-mods/botania-fabric)                                    | -            | Internal     | Internal     | Internal     | -            | -            | -            | -            |
| [Colorful Hearts](https://curseforge.com/minecraft/mc-mods/colorful-hearts)                               | -            | -            | -            | -            | Compatible   | Compatible   | Compatible   | -            |
| [Create](https://www.curseforge.com/minecraft/mc-mods/create-fabric)                                      | -            | -            | Internal     | Internal     | -            | -            | -            | -            |
| [Detail Armor Bar](https://www.curseforge.com/minecraft/mc-mods/detail-armor-bar)                         | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | -            |
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight-fabric)                   | External     | External     | External     | External     | External     | External     | External     | -            |
| [Health Overlay](https://www.curseforge.com/minecraft/mc-mods/health-overlay-fabric)                      | Internal     | Internal     | Internal     | Internal     | Internal     | -            | -            | -            |
| [Inventorio](https://www.curseforge.com/minecraft/mc-mods/inventorio)                                     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | -            |
| [Inventory Profiles Next](https://www.curseforge.com/minecraft/mc-mods/inventoryprofilesnext)             | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | -            |
| [microDurability](https://www.curseforge.com/minecraft/mc-mods/microdurability)                           | External     | External     | External     | External     | External     | -            | -            | -            |


#### Forge

| Mod                                                                                                       | 1.16.5       | 1.17.1       | 1.18.2       | 1.19.2       | 1.19.3       | 1.19.4       | 1.20.1       |
| --------------------------------------------------------------------------------------------------------- |:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| [Appleskin](https://www.curseforge.com/minecraft/mc-mods/appleskin)                                       | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   |
| [Botania](https://www.curseforge.com/minecraft/mc-mods/botania)                                           | Internal     | -            | Internal     | Internal     | -            | -            | -            |
| [Colorful Hearts](https://curseforge.com/minecraft/mc-mods/colorful-hearts)                               | -            | -            | -            | -            | Compatible   | Compatible   | Compatible   |
| [Create](https://www.curseforge.com/minecraft/mc-mods/create)                                             | Internal     | -            | Internal     | Internal     | -            | -            | Internal     |
| [Detail Armor Bar](https://www.curseforge.com/minecraft/mc-mods/detail-armor-bar-forge)                   | Internal     | Internal     | Internal     | Internal     | -            | -            | -            |
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight)                          | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   | Compatible   |
| [Health Overlay](https://www.curseforge.com/minecraft/mc-mods/health-overlay)                             | Internal     | Internal     | Internal     | Internal     | Internal     | -            | -            |
| [Inventorio](https://www.curseforge.com/minecraft/mc-mods/inventorio-forge)                               | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     |
| [Inventory Profiles Next](https://www.curseforge.com/minecraft/mc-mods/inventoryprofilesnext)             | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     | Internal     |
| [LevelHearts](https://www.curseforge.com/minecraft/mc-mods/levelhearts)                                   | Internal     | Internal     | Internal     | Internal     | -            | Internal     | Internal     |
| [Quark](https://www.curseforge.com/minecraft/mc-mods/quark)                                               | Internal     | -            | Internal     | Internal     | -            | -            | -            | 

This chart is updated each time Raised is updated or when something is called to attention to do so!

***

### Adding Compatibility

To get the values for the HUD and Chat offset on Fabric, you can use ObjectShare!

You can do something [like this](https://github.com/yurisuika/Raised/pull/9) to get the values:

```java
int y = this.client.getWindow().getScaledHeight() - 23;
if (FabricLoader.getInstance().getObjectShare().get("raised:hud") instanceof Integer distance) {
	y -= distance;
}
```

Use `raised:hud` for the bulk of the HUD and `raised:chat` specifically for the chat! Of course, positive values indicate raised elements and negative lowered ones. Vanilla elements not affected by Raised are the boss bar, the scoreboard, titles, and other elements not directly related to the positioning of the hotbar.

If on Forge, simply use `ForgeGui` to align your content! Raised adjusts `rightHeight` and `leftHeight` already, so you can simply use them for your offset!

```java
int y = this.client.getWindow().getScaledHeight() - gui.rightHeight;
```