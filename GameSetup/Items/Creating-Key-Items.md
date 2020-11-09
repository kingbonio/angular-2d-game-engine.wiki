# Creating Key Items

## Key Items

Key items are normal items that can be placed in to the `Active Item` slot of you equipped items by clicking on them in your inventory.

Key items will be used to unlock doors, chests, area exits etc.

Some key items can be destroyed on a single use and removed automatically from your `Active Item` slot. This can be set when creating the object it will be used with.

---

### Adding a key item

The `keyItems` JavaScript object can contain multiple key items and appears as below:

```
export const keyItems = {
    redDoorKey: {
        name: "Red Door Key",
        itemReference: "65a25063-4303-47b6-bdbe-0ce239396e0d",
        class: ItemClass.keyItem,
        armourSlot: null,
        weaponSlot: null,
        imageFileName: "red-door-key.png",
        properties: {
            keyItem: true,
        }
    } as IInventoryItem,
};
```

We will create key items to be used later, these can be referenced by the "key" name you give them, such as `redDoorKey`, preceded by `keyItems.`, such as `keyItems.redDoorKey`.

Each of your key items must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name       |Property type         |Property example value |Description
|---                 |---                   |---                    |---
|Key name            |n/a                   |`redDoorKey`           |The name you will use after `keyItems.` when adding this item to character loot for example, this name must not contain spaces.
|name                |`string`              |`"Chest Key"`          |The readable version of the item's name, which will appear in on screen during play.
|itemReference       |`string`              |`random GUID`          |The unique ID of the item which will be matched with the object this item unlocks.
|class               |`ItemClass`           |`ItemClass.keyItem`    |The type of item this is, in this case it is always keyItem.
|armourSlot          |`ArmourType`          |`null`                 |This would be used if we were creating armour, we are not here, so leave this as `null`.
|weaponSlot          |`WeaponType`          |`null`                 |This would be used if we were creating a weapon, we are not here, so leave this as `null`.
|imageFilename       |`string`              |`"red-door-key.png"`   |The filename for the image file which will be used to show the item on screen. (See "How to add image files" below.
|properties          |`object`              |`{ keyItem: true }`    |We use this setting to ensure this item is a key item only. This must be set this way for each key item.

---

### How to add image files

All item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Key Item Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/key-item) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.