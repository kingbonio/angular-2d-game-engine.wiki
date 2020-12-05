# Creating Key Items

## Key Items

Key Items are normal items that can be placed in to the `Active Item` slot of you equipped items by clicking on them in your Inventory.

Key Items will be used to unlock Doors, Lootable Objects, Area Exits etc.

Some Key Items can be destroyed on a single use and removed automatically from your `Active Item` slot. This can be set when creating the object it will be used with.

---

### Adding a Key Item

The `keyItems` JavaScript object can contain multiple Key Items and appears as below:

```
export const keyItems = {
    redDoorKey: {
        name: "Red Door Key",
        itemReference: "65a25063-4303-47b6-bdbe-0ce239396e0d",
        class: ItemClass.keyItem,
        armourSlot: null,
        weaponSlot: null,
        gameEndTrigger: false,
        imageFileName: "red-door-key.png",
        properties: {
            keyItem: true,
        }
    } as IInventoryItem,
};
```

We will create Key Items to be used later, these can be referenced by the "key" name you give them, such as `redDoorKey`, preceded by `keyItems.`, such as `keyItems.redDoorKey`.

Each of your Key Items must satisfy the interface `IInventoryItem`.

The details for each property are below:

|Property name       |Property type         |Property example value |Description
|---                 |---                   |---                    |---
|Key name            |n/a                   |`redDoorKey`           |The name you will use after `keyItems.` when adding this Item to Character Loot for example, this name must not contain spaces.
|name                |`string`              |`"Chest Key"`          |The readable version of the Item's name, which will appear in on screen during play.
|itemReference       |`string`              |`random GUID`          |The unique ID of the Item which will be matched with the Grid Element this Item unlocks.
|class               |`ItemClass`           |`ItemClass.keyItem`    |The type of Item this is, in this case it is always keyItem.
|armourSlot          |`ArmourType`          |`null`                 |This would be used if we were creating Armour, we are not here, so leave this as `null`.
|weaponSlot          |`WeaponType`          |`null`                 |This would be used if we were creating a Weapon, we are not here, so leave this as `null`.
|gameEndTrigger      |`boolean`             |`false`                |When this Item is picked up by the Player Character, the game end state is triggered.
|imageFilename       |`string`              |`"red-door-key.png"`   |The filename for the image file which will be used to show the Item on screen. (See "How to add image files" below).
|properties          |`object`              |`{ keyItem: true }`    |We use this setting to ensure this Item is a Key Item only. This must be set this way for each Key Item.

**Note that these objects ({...}) must satisfy the `IInventoryItem` interface or the build will fail. This is available here: [IInventoryItem](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/item/interfaces/iinventory-item.ts)**

---

### How to add image files

All Item images must be 40 pixels tall and 40 pixels wide (40x40) and must be of format `.png`.

Copy or move your image file into the directory [Key Item Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/key-item) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.