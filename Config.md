### Config Options

Raised's config mainly consists of the groups that you configure. Each of these has options for the offsets of the group and the layers that the group contains. Each layer has its own position point to configure.

#### Offset (X)

The integer amount of offset that the groups' layers are translated on the x-axis. Default for a new group is `0`.

#### Offset (Y)

The integer amount of offset that the group's layers are translated on the y-axis. Default for a new group is `0`.

#### Position

The position point of the layer that determines the direction it moves for the group's offsets. Choices are `NONE`, `LEFT`, `RIGHT`, `TOP`, `BOTTOM`, `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, and `BOTTOM_RIGHT`. Default depends on what is registered for the layer.

#### HOTBAR SELECTION FIX (1.20.2+)

The method for how the hotbar selection indicator is fixed. Choices are `AUTO`, `REPLACE`, `PATCH`, `NONE`. Default is `AUTO`.

***

### Default Config

Here is an example of the default config. It contains a default group called `Default` that moves the vanilla `hotbar` and `action_bar` layers up 2px.

```json
{
  "groups": {
    "Default": {
      "offset": {
        "x": 0,
        "y": 2
      },
      "layers": {
        "minecraft:action_bar": {
          "position": "BOTTOM"
        },
        "minecraft:hotbar": {
          "position": "BOTTOM"
        }
      }
    }
  },
  "settings": {
    "hotbarSelectionFix": "AUTO"
  }
}
```