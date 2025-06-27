### Commands

These are Raised's commands. All modify the configuration, which may be more easily modified via the config screen.

#### Config

* `/raised config reload`

  * Reloads the config.

* `/raised config reset`

  * Resets the config to its default values.

#### Layers

* `/raised layer <layer> displacement x [<value>]`

  * Queries or sets the translation of the chosen element on the x-axis.

    * **layer** : The chosen layer.

    * **value** : An integer value of the displacement of the layer on the x-axis.

* `/raised layer <layer> displacement y [<value>]`

  * Queries or sets the translation of the chosen element on the y-axis.

    * **layer** : The chosen layer.

    * **value** : An integer value of the displacement of the layer on the y-axis.

* `/raised layer <layer> direction x [<value>]`

  * Queries or sets the translation of the chosen element on the x-axis.

    * **layer** : The chosen layer.

    * **value** : An integer value of the direction of the layer on the x-axis.

* `/raised layer <layer> direction y [<value>]`

  * Queries or sets the translation of the chosen element on the y-axis.

    * **layer** : The chosen layer.

    * **value** : An integer value of the direction of the layer on the y-axis.

* `/raised layer <layer> sync [<value>]`

  * Queries or sets the synced layer for the chosen layer.

    * **layer** : The chosen layer.

    * **value** : The synced layer.

#### Resources (1.20.2+)

* `/raised resource texture [<value>]`

  * Queries or sets the hotbar selector texture fix method.

    * **value** : `auto`, `replace`, `patch`, or `none`