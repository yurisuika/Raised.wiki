### How It Works

Raised has been rewritten to encompass a wide variety of mod support without needing to hack into any mods to get them to work!

On Fabric, this includes any mods which add their code in any moved element's method or immediately next to where it is called in the HUD's main render method. As well, mods that inject at the head or tail of the main render method are supported if extended mod support is enabled. Mods that support Raised on their end through Fabric's Object Share may no longer need to, so if you find a mod is doubling its offset, you can disabled Fabric Object Share support.

On Forge, HUD elements are already encapsulated and the vanilla methods do nothing, so Raised supports HUD elements rendered to corresponding vanilla ones using RenderGameOverlayEvent (1.16-1.18) and RenderGuiOverlayEvent (1.19+). As well, there is extended mod support for anything using the ALL element type in 1.16-1.18. In 1.17-1.18, mods that use OverlayRegistry in correspondence with the raised vanilla elements are supported. In 1.19+, the same goes for mods that use RegisterGuiOverlaysEvent.

***

### Known Mod Compatibility

#### Working Fine
* **Appleskin**
* **Armor Chroma**
* **BackSlot**
* **Detail Armor Bar**
* **Health Overlay**
* **LevelHearts**
* **Simple Armor Hud**
* **Tough As Nails**

#### Working On Some Versions
* **Botania** works on all Forge versions. It does not work on Fabric.
* **Colorful Hearts** works on all Fabric versions. On Forge it does not work.
* **Create** works on some versions. It also renders HUD multiple times on some versions (probably unearthed bug).
* **Inventorio** works on all Fabric versions and on Forge versions 1.16.5 and 1.20+. Forge versions in-between all have various issues such as repeated rendering. For some reason it is tied to the chat on Forge.
* **Inventory Profiles Next** works on all versions except 1.17 and 1.19.3.

#### Require Extended Mod Support False

* **Better Statistics Screen** on Fabric, not tested Forge.
* **FancyMenu** on Fabric, not tested Forge.
* **Iris** on Fabric, not tested Forge.

#### Require Fabric Object Share Support False
* **Arrows Info**
* **Farmer's Delight**

#### Require Fabric Object Share Support On
* **microDurability**

***

### Toggling Mod Support

Extended mod support and Fabric Object Share support may be toggled via the config or by command. Please see either section regarding those.

***

### Adding Compatibility

If your mod is not being raised despite all of that, you can get the values for the HUD and Chat offset on Fabric with Object Share!

You can do something [like this](https://github.com/yurisuika/Raised/pull/9) to get the values:

```java
int y = this.client.getWindow().getScaledHeight() - 23;
if (FabricLoader.getInstance().getObjectShare().get("raised:hud") instanceof Integer distance) {
	y -= distance;
}
```

Use `raised:hud` for the bulk of the HUD and `raised:chat` specifically for the chat! Of course, positive values indicate raised elements and negative lowered ones. Vanilla elements not affected by Raised are the boss bar, the scoreboard, titles, and other elements not directly related to the positioning of the hotbar.