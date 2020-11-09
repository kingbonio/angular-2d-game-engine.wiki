# Creating Armour

## Armour

Armour is an equippable item which will determine the amount of reduction a player or character receives when successfully being attacked.

Armour can be placed on to a character in game or placed onto the player's equipped armour.

Each piece of armour has a defense value which is added to calculate the total modifier for each received attack.

There are limited slots to add specific pieces armour.

Each piece of armour is assigned an `ArmourType` which determines which slot the armour goes in to.

---

### Adding an armour item

The `armour` JavaScript object can contain multiple armour items and appears as below:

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

We will create armour items to be used later, these can be referenced by the "key" name you give them, such as `ironHelmet`, preceded by `armour.`, such as `armour.ironHelmet`.

Each of your armour items must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name       |Property type         |Property example value |Description                            |
|---                 |---                   |---                    |---                                    |
|Key name            |n/a                   |`ironHelmet`           | The name you will use after `armour.` when adding this item to character loot for example, this name must not contain spaces.
|name                |`string`              |`"Iron Helmet"`        | The readable version of the item's name, which will appear in on screen during play.
|class               |`ItemClass`           |`ItemClass.armour`     | The type of item this is, in this case it is always armour.
|armourSlot          |`ArmourType`          |`ArmourType.head`      | The position the item will take when equipped. Refer to `ArmourType` enumerable object here: [ArmourType](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/enums/armour-type.ts) for other armour types
|weaponSlot          |`WeaponType`          |`null`                 | This would be used if we were creating a weapon, we are not here, so leave this as `null`.
|imageFilename       |`string`              |`"iron-helmet.png"`    | The filename for the image file which will be used to show the item on screen. (See "How to add image files" below).
|properties          |`object`              |`{ defense: 12 }`      | This is where you set the strength of defense for this individual item, you will only alter the number in this property. (Number must be greater than 0).

---

### How to add image files

All item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Armour Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/armour) and the filename should match exactly the `imageFilename` property in the armour object you're creating, as above.