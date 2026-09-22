### Commands

Raised's commands allow you to create and configure Groups and their Layers.

#### Config

* `/raised config reload`

  * Reloads the config.

* `/raised config reset`

  * Resets the config to its default values.

#### Group

* `/raised group add <name>`

  * Adds a group.

    * **name** : Name to assign to the group.

* `/raised group remove <group>`

  * Removes a group.

    * **group** : The chosen group.

* `/raised group rename <group> <name>`

  * Rename a group.

    * **group** : The chosen group.

    * **name** : Name to assign to the group.

* `/raised group options <group> offset x [<value>]`

  * Queries or sets the offset of the chosen group on the x-axis.

    * **group** : The chosen group.

    * **value** : An integer value of the offset of the group on the x-axis.

* `/raised group options <group> offset y [<value>]`

  * Queries or sets the offset of the chosen group on the y-axis.

    * **group** : The chosen group.

    * **value** : An integer value of the offset of the group on the y-axis.

* `/raised group options <group> layer`

  * Queries the layers in the chosen group.

    * **group** : The chosen group.

* `/raised group options <group> layer add <layer>`

  * Add a layer to the chosen group

    * **group** : The chosen group.

    * **layer** : Layer to be added to the group.

* `/raised group options <group> layer remove <layer>`

  * Remove a layer from the chosen group

    * **group** : The chosen group.

    * **layer** : Layer to be removed from the group.

* `/raised group options <group> layer options <layer> position [<value>]`

  * Queries or sets the position of the chosen layer in the chosen group.

    * **group** : The chosen group.

    * **layer** : The chosen layer in the chosen group.

    * **value** : An enum value of the position of the layer.

#### Settings (1.20.2+)

* `/raised settings hotbarSelectionFix [<value>]`

  * Queries or sets the hotbar selection indicator fix method.

    * **value** : `auto`, `replace`, `patch`, or `none`