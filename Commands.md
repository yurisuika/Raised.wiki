### Commands

These are Raised's commands and what they control.

#### Config

* `/raised config reload`

  * Reloads the config.

* `/raised config reset`

  * Resets the config to its default values.

#### Layers

* `/raised layers <element> x [<value>]`

  * Queries or sets the translation of the chosen element on the x-axis.

      * **element** : The chosen element: `hotbar`, `chat`, `bossbar`, `sidebar`, `effects`, `players`, `toasts`, `other`

    * **value** : An integer value of the distance the element is moved on the x-axis.

* `/raised layers <element> y [<value>]`

  * Queries or sets the translation of the chosen element on the y-axis.

    * **element** : The chosen element: `hotbar`, `chat`, `bossbar`, `sidebar`, `effects`, `players`, `toasts`, `other`

    * **value** : An integer value of the distance the element is moved on the y-axis.

* `/raised layers <element> position [<value>]`

  * Queries or sets the position of the HUD.

    * **element** : The chosen element: `hotbar`, `chat`, `bossbar`, `sidebar`, `effects`, `players`, `toasts`, `other`

    * **value** : The position of the element: `top`, `top-left`, `top-right`, `left`, `right`, `bottom`, `bottom-left`, `bottom-right`

* `/raised layers <element> sync [<value>]`

  * Queries or sets the synced element for the chosen element.

    * **element** : The chosen element: `hotbar`, `chat`, `bossbar`, `sidebar`, `effects`, `players`, `toasts`, `other`

    * **value** : The synced element: `hotbar`, `chat`, `bossbar`, `sidebar`, `effects`, `players`, `toasts`, `other`, `none`

#### Resources (1.20.2+)

* `/raised resources texture [<value>]`

  * Queries or sets the hotbar selector texture fix method.

    * **value** : `auto`, `replace`, `patch`, or `none`