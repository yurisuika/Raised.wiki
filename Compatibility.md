**Known Mod Compatibility**

As Raised moves around the HUD elements, other mods may or may not move their HUD elements with it! Some have support explicitly added by Raised, some support Raised (or naturally work with it), and others sadly conflict with Raised as they are. Check out this list to find out!

**Internal** support means mods are supported by mixins within Raised that force their components to move with the vanilla HUD. As of version 2.0.0, these are done via modular add-ons.

**External** support means mods support Raised on their end! So far, these are all done with Fabric's Object Share!

**Compatible** mods work without any modification on Raised's end or use Forge hooks.

**Incompatible** mods place their HUD elements via mixins. These cannot be modified by Raised.

| Mod                                                                                                       | Fabric       | Forge        |
| --------------------------------------------------------------------------------------------------------- |:------------:|:------------:|
| [Appleskin](https://www.curseforge.com/minecraft/mc-mods/appleskin)                                       | Internal     | Compatible   |
| [Arrows Info](https://www.curseforge.com/minecraft/mc-mods/arrows-info)                                   | External     | N/A          |
| [AutoHud](https://www.curseforge.com/minecraft/mc-mods/auto-hud)                                          | Compatible   | N/A          |
| [BackSlot](https://www.curseforge.com/minecraft/mc-mods/backslot)                                         | Incompatible | N/A          |
| [BerdinskiyBear's Armor HUD](https://www.curseforge.com/minecraft/mc-mods/berdinskiybears-armor-hud)      | Compatible   | N/A          |
| [Botania](https://www.curseforge.com/minecraft/mc-mods/botania)                                           | Internal     | Internal     |
| [Colorful Hearts](https://curseforge.com/minecraft/mc-mods/colorful-hearts)                               | Compatible   | Compatible   |
| [Create](https://www.curseforge.com/minecraft/mc-mods/create)                                             | Internal     | Internal     |
| [Detail Armor Bar](https://www.curseforge.com/minecraft/mc-mods/detail-armor-bar)                         | Internal     | Internal     |
| [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight-fabric)                   | External     | Compatible   |
| [Health Overlay](https://www.curseforge.com/minecraft/mc-mods/health-overlay-fabric)                      | Internal     | Internal     |
| [Inventorio](https://www.curseforge.com/minecraft/mc-mods/inventorio)                                     | Internal     | Internal     |
| [Inventory Profiles Next](https://www.curseforge.com/minecraft/mc-mods/inventoryprofilesnext)             | Internal     | Internal     |
| [LevelHearts](https://www.curseforge.com/minecraft/mc-mods/levelhearts)                                   | N/A          | Internal     |
| [microDurability](https://www.curseforge.com/minecraft/mc-mods/microdurability)                           | External     | N/A          |
| [Quark](https://www.curseforge.com/minecraft/mc-mods/quark)                                               | N/A          | Internal     |

***

**Adding Compatibility**

To get the values for the HUD and Chat offset on Fabric, you can use ObjectShare!

You can do something [like this](https://github.com/yurisuika/Raised/pull/9) to get the values:

```java
int y = this.scaledHeight - 23;
if (FabricLoader.getInstance().getObjectShare().get("raised:hud") instanceof Integer distance) {
	y -= distance;
}
```

Use `raised:hud` for the bulk of the HUD and `raised:chat` specifically for the chat! Of course, positive values indicate raised elements and negative lowered ones. Vanilla elements not affected by Raised are the boss bar, the scoreboard, titles, and other elements not directly related to the positioning of the hotbar.
***
