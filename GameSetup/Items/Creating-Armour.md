# Creating Armour

## Armour

Armour is an equippable Item which will determine the amount of reduction the Player Character or Character receives when successfully being Attacked.

Armour can be placed on to a Character in-game or placed onto the Player Character's equipped Armour.

Each piece of Armour has a Defense value which is added to calculate the total modifier for each received Attack.

There are limited slots to add specific pieces Armour.

Each piece of Armour is assigned an `ArmourType` which determines which slot the Armour goes in to.

---

### Adding an armour item

The `armour` JavaScript object can contain multiple Armour Items and appears as below:

```
export const armour = {
    ironHelmet: {
        name: "Iron Helmet",
        class: ItemClass.armour,
        armourSlot: ArmourType.head,
        weaponSlot: null,
        imageFileName: "iron-helmet.png",
        properties: {
            defense: 12,
        },
    } as IInventoryItem,
};
```

We will create Armour Items to be used later, these can be referenced by the "key" name you give them, such as `ironHelmet`, preceded by `armour.`, such as `armour.ironHelmet`.

Each of your Armour Items must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name       |Property type         |Property example value |Description                            |
|---                 |---                   |---                    |---                                    |
|Key name            |n/a                   |`ironHelmet`           | The name you will use after `armour.` when adding this item to Character Loot for example, this name must not contain spaces.
|name                |`string`              |`"Iron Helmet"`        | The readable version of the Item's name, which will appear in on screen during play.
|class               |`ItemClass`           |`ItemClass.armour`     | The type of Item this is, in this case it is always Armour.
|armourSlot          |`ArmourType`          |`ArmourType.head`      | The position the Item will take when equipped. Refer to `ArmourType` enumerable object here: [ArmourType](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/armour-type.ts) for other armour types
|weaponSlot          |`WeaponType`          |`null`                 | This would be used if we were creating a Weapon, we are not here, so leave this as `null`.
|imageFilename       |`string`              |`"iron-helmet.png"`    | The filename for the image file which will be used to show the Item on screen. (See "How to add image files" below).
|properties          |`object`              |`{ defense: 12 }`      | This is where you set the strength of Defense for this individual Item, you will only alter the number in this property. (Number must be greater than 0).

**Note that these objects ({...}) must satisfy the `IInventoryItem` interface or the build will fail. This is available here: [IInventoryItem](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/interfaces/iinventory-item.ts)**

---

### How to add image files

All Item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Armour Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/armour) and the filename should match exactly the `imageFilename` property in the armour object you're creating, as above.