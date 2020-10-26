# Creating Potions

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/items/potions.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/potion
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/potion-type.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/potion-effect-type.ts

---

## Potions

Potions have the power to alter the player's abilities.

There are currently 2 types of potions:
* Healing <= Increases the character's current health up to their maximum.
* Buff <= Adds a limited-time bonus to health, damage or armour or can make the player invisible to other characters for a limited time.

Health buffs will allow the player to take damage out of the given amount until it is depleted or the timer runs out.

Damage buffs will allow the player to have a temporary increase to the damage they can inflict when attacking another character.

Armour buffs will allow the player to have a temporary decrease to damage taken when attacked.

Invisibility potions will stop all characters from seeing the player for a limited time. If the player is being hunted when using this potion, their last known location will be the target for the hunting characters.

---

### Adding a "healing" potion

The `potions` JavaScript object can contain multiple potions and appears as below:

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

We will create potions to be used later, these can be referenced by the "key" name you give them, such as `smallHealthPotion`, preceded by `potions.`, such as `potions.smallHealthPotion`.

Each of your potions must satisfy the interface `IInventoryItem`.

The details for each property are below:

* Key name (`smallArmourBuff`) => The name you will use after `potions.` when adding this item to character loot for example, this name must not contain spaces.
* name (`"Small Armour Buff"`) => The readable version of the potion's name, which will appear in on screen during play.
* class (`ItemClass.potion`) => The type of item this is, in this case it is always potion.
* type (`PotionType.healing`) => The type of potion from the enumerable object `PotionType` available here: `src/app/game/item/enums/potion-type.ts`.
* armourSlot (`null`) => This would be used if we were creating armour, we are not here, so leave this as `null`.
* weaponSlot (`null`) => This would be used if we were creating a weapon, we are not here, so leave this as `null`.
* imageFilename (`"red-door-key.png"`) => The filename for the image file which will be used to show the item on screen. (See "How to add image files" below).
* properties (`{effectType: PotionEffectType.healing, effectAmount: 20}`) => `effectType` is from the enumerable object `PotionEffectType` available here: `src/app/game/item/enums/potion-effect-type.ts`. `effectAmount` is by how much you will heal up to the player's maximum.

---

### Adding a "buffing" potion

Creating a "buffing" potion is identical to the process for making healing potions, but the `type` value is `PotionType.buff` and the `properties` object has a new `effectDuration` property, as in the example below:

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

* effectDuration (`10`) determines how long the buff will remain active for. This must be a number.

---

### Adding an "invisibility" potion

Adding an invisibility potion is very similar to adding a buffing potion, i.e. the `type` is still `PotionType.buff` but we don't have an `effectAmount` property in the `properties` object and the `effectType` is set to `PotionEffectType.invisibility`.

An example of an invisibility potion is below:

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

---

### How to add image files

All item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory `src/assets/images/items/key-item` and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.
