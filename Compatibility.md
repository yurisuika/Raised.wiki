### How It Works

Raised has been rewritten to encompass a wide variety of mod support without needing to hack into any mods to get them to work!

On Fabric, this includes any mods which add their code in any moved element's method or immediately next to where it is called in the HUD's main render method. As well, mods that inject at the head or tail of the main render method are supported if extended mod support is enabled. Mods that support Raised on their end through Fabric's Object Share may no longer need to, so if you find a mod is doubling its offset, you can disabled Fabric Object Share support.

On Forge, HUD elements are already encapsulated and the vanilla methods do nothing, so Raised supports HUD elements rendered to corresponding vanilla ones using RenderGameOverlayEvent (1.16-1.18) and RenderGuiOverlayEvent (1.19+). As well, there is extended mod support for anything using the ALL element type in 1.16-1.18. In 1.17-1.18, mods that use OverlayRegistry in correspondence with the raised vanilla elements are supported. In 1.19+, the same goes for mods that use RegisterGuiOverlaysEvent.

***

### Known Mod Compatibility

Some mods work only on their Fabric or Forge versions or only on certain game versions because they are written differently. Older (or newer) versions of mods may work differently than the versions that were tested. Here is a list of all known compatibilities:

#### Working Fine
* **Appleskin**
* **Armor Chroma**
* **Arrows Info**
* **BackSlot**
* **Create** (Forge)
* **Detail Armor Bar**
* **Farmer's Delight**
* **Health Overlay**
* **LevelHearts**
* **microDurability**
* **ParaCool!**
* **Simple Armor Hud**
* **Tough As Nails**

#### Working On Some Versions
* **Botania** (Forge)
* **Colorful Hearts** (Fabric)(Forge 1.20.2+)
* **Inventorio** (Fabric 1.20+)(Forge 1.16/1.20+)
* **Inventory Profiles Next** (Fabric/Forge 1.16/1.18-1.19.2/1.20+)

#### Partially Working
* **Create** (Fabric)
* **Inventorio (Fabric 1.16-1.19)
* **Quark**

#### Not Working At All
* **Botania** (Fabric)
* **Colorful Hearts** (Forge 1.20.1-)
* **Item Borders**

#### Not Desired To Work
* **Better Statistics Screen**
* **FancyMenu**
* **Iris**
* **Pickup Notifications**

Some mods need some config options changed in order to work properly. You may change these options from the JSON config or via in-game commands. Please note that you may find some mods that conflict with these requirements:

#### Require Extended Mod Support On
* **Appleskin** (Forge 1.17-1.18)
* **Botania** (Forge)
* **Create** (Forge 1.17+)
* **Inventorio** (Fabric) (Forge 1.17-1.19)
* **Simple Armor Hud** (Fabric)
* **Tough As Nails** (Forge)

#### Require Extended Mod Support Off
* **Better Statistics Screen** (Fabric)
* **FancyMenu** (Fabric)
* **Iris** (Fabric)
* **Pickup Notifications** (Fabric)

#### Require Fabric Object Share Support On
* **microDurability** (Fabric)

#### Require Fabric Object Share Support Off
* **Arrows Info** (Fabric)
* **Farmer's Delight** (Fabric)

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