



The config is divided in multiple sections (`general`, `type`). We will explain each of them in detail in the following.


## general

| name | description | default value |
|--|--|--|
| checkForUpdates | Enables checking for updates on server startup and whenever a player with the `zeroinventoryproblems.notification` permission joins | `true` |
| verbose | Enables more verbose logging | `false` |
| locale | Change the language messages | `en_US` |


## type

| name | description | default value |
|--|--|--|
| uniqueName | A unique name for identification | backpack |
| displayName | Item name | Backpack |
| inventoryRows | The row count from the backpack | [1-6] |
| customModelData | A custom model id for custom texturepacks | [0-2147483647] |
| texture | Skull texture value | |
| lore | A list of lore applied to the backpack | &aA {uniqueName} Backpack' |
| [recipe](https://github.com/Imprex-Development/zero-inventory-problems/wiki/Config/_edit#recipe) | Recipe for crafting the item | |
| [craftingPermission](https://github.com/Imprex-Development/zero-inventory-problems/wiki/Permissions#usage-of-config-key-craftingpermission) | Permission for crafting the item | zeroinventoryproblems.crafting.{uniqueName} |

## Recipe

| name | description | default value |
|--|--|--|
| discover | Automatically discover recipe | true |
| group | Group crafting recipes |null|
| patternOne | Pattern ids from ``patternMapping`` for the first line | -- |
| patternTwo | Pattern ids from ``patternMapping`` for the second line | -- |
| patternThree | Pattern ids from ``patternMapping`` for the third line | -- |
| [patternMapping](https://github.com/Imprex-Development/zero-inventory-problems/wiki/Config/_edit#pattern) | Pattern mapping | -- |

### pattern mapping example
```yml
recipe:
  ...
  patternOne: 'LSL'
  patternTwo: 'ECE'
  patternThree: 'ICI'
  patternMapping:
    L: LEATHER
    S: STICK
    E: LEAD
    C: CHEST
    I: IRON_INGOT
```

![Medal_01nsjKN2jw](https://github.com/Imprex-Development/zero-inventory-problems/assets/13753840/78f9e0d8-f956-493c-985c-74d55df80d2a)
