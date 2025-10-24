## Condition type
#### relignite:hovered_item
* Return `true` if the item is hovered over by the mouse cursor in the inventory.
* No additional fields for this type.

#### relignite:submerged
* Return `true` if the item is submerged in fluid.
* Additional Fields:
    * **fluid:** Optional. The fluid id to check for it's submerged in. Default: `minecraft:water` if not specified.

***

## Select type
#### minecraft:charge_type
* Changes: added new fields for further control.
* Additional Fields:
    * **ignore_default:** Optional. Custom field. Ignores default vanilla behavior. Default: false
        * Will not use value, `arrow`, when crossbow has an unknown item.
        * Adds `spectral` value for crossbows loaded with spectral arrows.
        * Adds `unknown` value for non-matching projectiles if `ignore_unknown` is false.

    * **ignore_unknown:** Optional. Custom field; depends on `ignore_default` being true. Will use projectile item id as value instead of "unknown". Default: false.
        * Will use "modid:item" value for any other projectile cases. Please note that this will cause unaccounted projectile cases to use the fallback model.
        * Use at own risk when all crossbow projectile types are accounted for. Unaccounted types will use the fallback model.
        * For example, you can make the `when` case be `modid:fire_arrow` to change the model when that specified arrow is loaded.