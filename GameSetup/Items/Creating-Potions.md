# Creating Potions

## Potions

Potions have the power to alter the Player Character's abilities.

There are currently 2 types of Potions:
* Healing <= Increases the Character's current Health up to their maximum.
* Buff <= Adds a limited-time bonus to Health, Damage or Armour or can make the Player Character invisible to other Characters for a limited time.

Health Buffs will allow the Player Character to take damage out of the given amount until it is depleted or the timer runs out.

Damage Buffs will allow the Player Character to have a temporary increase to the damage they can inflict when Attacking another Character.

Armour Buffs will allow the Player Character to have a temporary decrease to damage taken when Attacked.

Invisibility potions will stop all Characters from seeing the Player Character for a limited time. If the Player Character is being hunted when this Potion is used, their last known Grid Location will be the target for the hunting Characters.

---

### Adding a "Healing" potion

The `potions` JavaScript object can contain multiple Potions and appears as below:

```
export const potions = {
    smallHealthPotion: {
        name: "Small Health Potion",
        class: ItemClass.potion,
        type: PotionType.healing,
        armourSlot: null,
        weaponSlot: null,
        imageFileName: "health-potion.png",
        properties: {
            effectType: PotionEffectType.healing,
            effectAmount: 20,
        }
    } as IInventoryItem,
};
```

We will create Potions to be used later, these can be referenced by the "key" name you give them, such as `smallHealthPotion`, preceded by `potions.`, such as `potions.smallHealthPotion`.

Each of your Potions must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name              |Property type          |Property example value         |Description
|---                        |---                    |---                            |---
|Key name                   |n/a                    |`smallArmourBuff`              |The name you will use after `potions.` when adding this item to Character Loot for example, this name must not contain spaces and only be made of letters.
|name                       |`string`               |`"Small Armour Buff"`          |The readable version of the Potion's name, which will appear in on screen during play.
|class                      |`ItemClass`            |`ItemClass.potion`             |The type of Item this is, in this case it is always Potion.
|type                       |`PotionType.`          |`PotionType.healing`           |The type of Potion from the enumerable object `PotionType` available here: [PotionType](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/potion-type.ts).
|armourSlot                 |`ArmourTypes`          |`null`                         |This would be used if we were creating Armour, we are not here, so leave this as `null`.
|weaponSlot                 |`WeaponTypes`          |`null`                         |This would be used if we were creating a Weapon, we are not here, so leave this as `null`.
|imageFilename              |`string`               |`"health-potion.png"`          |The image filename to be used when displaying this item.
|properties                 |`object`               |`object`                       |Details regarding the potion's effects and effectiveness.
|properties.effectType      |`PotionEffectType`     |`PotionEffectType.healing`     |This will determine what type of Potion this is, from the enum `PotionEffectType`.
|properties.effectAmount    |`number`               |`20`                           |The amount that the Player Character's affected statistic will be changed by.
|properties.effectDuration  |`number`               |n/a                            |The time that a "Buff" type Potion will last for (Do not use this property for Healing Potions).

---

### Adding a "Buffing" Potion

Creating a "Buffing" Potion is identical to the process for making Healing Potions, but the `type` value is `PotionType.buff` and the `properties` object has a new `effectDuration` property, as in the example below:

```
    largeArmourBuff: {
        name: "Large Armour Buff",
        class: ItemClass.potion,
        type: PotionType.buff,
        armourSlot: null,
        weaponSlot: null,
        imageFileName: "armour-buff-potion.png",
        properties: {
            effectAmount: 40,
            effectType: PotionEffectType.armourOvercharge,
            effectDuration: 10,
        }
    } as IInventoryItem,
```

|Property name              |Property type          |Property example value         |Description
|---                        |---                    |---                            |---
|effectDuration             |`number`               |`10`                           |Determines how long the Buff will remain active for. This must be a number.

---

### Adding an "InvIsibility" Potion

Adding an Invisibility Potion is very similar to adding a Buffing Potion, i.e. the `type` is still `PotionType.buff` but we don't have an `effectAmount` property in the `properties` object and the `effectType` is set to `PotionEffectType.invisibility`.

An example of an Invisibility Potion is below:

```
    invisiblityPotion: {
        name: "Invisibility Potion",
        class: ItemClass.potion,
        type: PotionType.buff,
        armourSlot: null,
        weaponSlot: null,
        imageFileName: "invisibility-potion.png",
        properties: {
            effectType: PotionEffectType.invisibility,
            effectDuration: 10,
        }
    } as IInventoryItem,
```

**Note that these objects ({...}) must satisfy the `IInventoryItem` interface or the build will fail. This is available here: [IInventoryItem](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/interfaces/iinventory-item.ts)**

---

### How to add image files

All Item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Potion Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/potion) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.
