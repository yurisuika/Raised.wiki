### The Core Of How Raised Works

Raised's API allows mods to register a `Layer` to give the user individual control over of their HUD's movement across the screen.

With vastly different vanilla overlays between versions of (Neo)Forge (and being completely non-existent on Fabric), Raised curates these into a few vanilla layers for a consistent experience across all supported versions. You may find that these may also control mod overlays as well, depending on your modloader API and version.

### Fabric Automatic Compatibility

Fabric has one global render event for the entire HUD and lacks any sort of overlay registry. The way mods tend to handle rendering their HUD overlays is through injecting their render code into various places within the vanilla HUD.

Much the same, Raised has to inject translation calls into the vanilla HUD, and in doing so make choices of what to encapsulate.

So, mods that inject their render code at points that fall in between where Raised does will be translated along with those vanilla layers as long as they use the same matrix stack. Those that fall outside of those points cannot be moved by Raised unless support is added by the mod or via a third-party compatibility mod.

An additional `minecraft:unknown` layer catches some edge cases that are injected at the head and tail of the main render method. This is a poor point to inject render code into as far as compatibility with Raised goes, as there is no clear indication of where on the screen the layer should be associated. Multiple mods that inject into these points may find themselves at odds when it comes to what the user should set the position point to.

### (Neo)Forge Automatic Compatibility

On (Neo)Forge, Raised works in several ways. Most vanilla layers are translated through the respective (Neo)Forge GUI render event (RenderGameOverlayEvent/RenderGuiOverlayEvent/RenderGuiLayerEvent). As such, any mods that render their overlays on these events will also get translated with them. Raised adds listeners that push and translate on highest priority on the `Pre` event and pops on the lowest priorty on the `Post` event (or the `Pre` event if it is cancelled).

Mods that register their overlays to (Neo)Forge's registry (OverlayRegistry/RegisterGuiOverlaysEvent/RegisterGuiLayersEvent) are automatically registered to Raised's layer registry. These are then translated on the GUI layer event, except, as being registered layers, they have their own entries for the user to control.

Please note that Forge has gutted its overlay events and registry since 1.20.5. In more recent versions, Forge extends the new vanilla `LayeredDraw`, so you may register your own `ForgeLayeredDraw`. Raised captures these registrations.

***

### Adding Compatibility Manually

Through Raised's API, a mod may get the sign-mapped x-axis and y-axis offsets for any layer using `getX(...)` and `getY(...)`. These return the calculated offsets for the layer. Whatever groups the user has configured with the layer are combined into creating one master offset that you get here.

While you may simply use a vanilla layer to control your own overlay's movement, it is recommended to register your layer via `register(name)`. This allows a user to individually control your overlay's movement. You may either simply register the layer's `Identifier` or also register a default `Position` for the layer (as of Raised 6.x). This is the default value that the layer has set when it is added to a group.

You may optionally add a texture to identify your layer in the config screen. This is found under `raised:textures/gui/layer/<namespace>/<path>.png`. The namespace and path correspond to the layer's `Identifier`.

***

### Mod Support Examples

The best way to add support is to create a compatibility class to that you call when registering a layer and translating your overlay with. Conditionally call the methods using your mod loader's way of checking for a certain mod.

Depending on your mod loader, register your layer in your initialization.
```java
if (FabricLoader.isModLoaded("raised")) {
   Compatibility.register();
}

if (ModList.get().isLoaded("raised")) {
   Compatibility.register();
}
```

In your compatibility class, you can register your layer with either a string or `Identifier`. Be sure to include your mod's namespace.

```java
public void register() {
   RaisedApi.register("my_mod:my_layer");
   RaisedApi.register(Identifier.fromNamespaceAndPath("my_mod", "my_other_layer"));
}
```

The simplest way to integrate Raised into your rendering is to wrap your render method in a push, translate, and a pop. Call the compatibility class' methods from the aforementioned conditional.

```java
public void render(GuiGraphics guiGraphics) {
    guiGraphics.pose().pushMatrix();
    if (FabricLoader.isModLoaded("raised")) {
        Compatibility.translate(guiGraphics);
    }
    ...
    guiGraphics.pose().popMatrix();
}
```

In your compatibility class, use `getX(...)` and `getY(...)` with either your layer Identifier or its string.

```java
public void translate(GuiGraphics guiGraphics) {
    int x = RaisedApi.getX("my_mod:my_layer");
    int y = RaisedApi.getY("my_mod:my_layer");

    guiGraphics.pose().translate(x, y);
}
```

It may be advisable to also wrap things in some null checks, although (I hope that) this format should last a good long time.