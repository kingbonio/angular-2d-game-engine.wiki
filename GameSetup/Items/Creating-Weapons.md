# Creating Weapons

## Weapons

Weapons are equipped to the Player Character and Characters and determine the initial Damage to their opponent.

The final Weapon Damage is calculated at the point of Attacking by a weighted dice roll and by how much Armour the opponent is wearing.

The Player Character and Characters are able to make Attacks without a Weapon attached, this will use their `baseDamage` property.

---

### Adding a Weapon Item

The `weapons` JavaScript object can contain multiple weapon items and appears as below:

```
export const weapons = {
    axe: {
        name: "Axe",
        class: ItemClass.weapon,
        armourSlot: null,
        weaponSlot: WeaponType.primary,
        imageFileName: "axe.png",
        properties: {
            damage: 5,
        },
    } as IInventoryItem,
};
```

We will create Weapon Items to be used later, these can be referenced by the "key" name you give them, such as `axe`, preceded by `weapons.`, such as `weapons.axe`.

Each of your Weapon Items must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name       |Property type         |Property example value |Description
|---                 |---                   |---                    |---
|Key name            |n/a                   |`axe`                  |The name you will use after `weapons.` when adding this item to Character Loot for example, this name must not contain spaces.
|name                |`string`              |`"Axe"`                |The readable version of the Item's name, which will appear in on screen during play.
|class               |`ItemClass`           |`ItemClass.weapon`     |The type of Item this is, in this case it is always be Weapon.
|armourSlot          |`ArmourType`          |`null`                 |This would be used if we were creating Armour, we are not here, so leave this as `null`.
|weaponSlot          |`WeaponType`          |`WeaponTypes.primary`  |The position the Iitem will take when equipped. **Currently you should only use `primary`**. Refer to `WeaponType` enumerable object here: [WeaponType](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/weapon-type.ts) for other weapon types.
|imageFilename       |`string`              |`"axe.png"`            |The filename for the image file which will be used to show the Item on screen. (See "How to add image files" below).
|properties          |`object`              |`{ damage: 12 }`       |This is where you set the strength of Attack for this individual Item, you will only alter the number in this property. (Number must be greater than 0).

**Note that these objects ({...}) must satisfy the `IInventoryItem` interface or the build will fail. This is available here: [IInventoryItem](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/interfaces/iinventory-item.ts)**

---

### How to add image files

All Item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Weapon Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/weapon) and the filename should match exactly the `imageFilename` property in the weapon object you're creating, as above.