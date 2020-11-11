# Creating Lootable Objects

## Lootable Objects

In the game there is the option to add Grid Elements that can be interacted with, can require a Key Item be active and can also hold loot for the Player Character to take.

Typically we would expect Grid Elements such as this to be similar to wooden chests or other Grid Elements that hold items.

The Lootable Object cannot be removed from the Area by the Player Character and can be considered an obstruction because of this behaviour.

The Player Character can Interact with these Lootable Objects and if the Player Character doesn't have the correct Key Item they will receive a message stating that they need the correct Item to unlock the Object.

If the Player Character has the correct Key Item active to unlock the Object, when the Player Character interacts with the Object the Sound Effect `SoundEffects.openChest` will play and an inventory pop up will show the contents. Once the Object is unlocked the Player Character does not require the Key Item to open it again.

### Adding a Lootable Object to an area

We add Lootable Objects in the same way we add other Grid Elements to the Area, by building an object which will be added to the `areaElements` array the Area file we're adding it to.

Below is an example of the object structure for a Lootable Object:

```
        {
            type: ElementClass.object,
            elementProperties: {
                name: "Old chest",
                objectType: ObjectType.lootObject,
                startingDirection: Direction.N,
                isInteractive: true,
                isLocked: true,
                itemReferenceNeeded: "b27f504c-4fb4-4855-a4e7-9facbf693c76",
                imageFileName: "old-chest.png",
                soundEffect: "openChest",
                loot: [
                    weapons.axe,
                    potions.smallHealthPotion,
                ]
            },
            startingPositionX: 1,
            startingPositionY: "a",
        },
```

### Property details

|Property name                              |Property type                  |Property example value                     |Description                            |
|---                                        |---                            |---                                        |---                                    |
|`type`                                     |`ElementClass`                 |`ElementClass.lootObject`                  |The type of Grid Element, in this case it will always be `lootObject`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the Object.|
|`elementProperties.objectType`             |`ObjectType`                   |`ObjectType.door`                          |The type of Object this Grid Element will be, in this case it is `door`.|
|`elementProperties.name`                   |`string`                       |`"Old chest"`                              |The name which will be referenced in-game.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.N`                              |The initial Direction the Object will be facing when first placed into the Area.|
|`elementProperties.isInteractive`          |`boolean`                      |`true`                                     |Determines if the Player Character can Interact with the Object.|
|`elementProperties.isLocked`               |`boolean`                      |`true`                                     |This determines whether a Key Item is required to open the Object, the Player Character must have the Key Item reference that matches the `elementProperties.itemReferenceNeeded` property of this Object to unlock the Object.|
|`elementProperties.itemReferenceNeeded`    |`string`                       |`"b27f504c-4fb4-4855-a4e7-9facbf693c76"`   |The reference for the Key Item that is needed to be active for the Player Character to unlock this Object and open it.|
|`elementProperties.imageFileName`          |`string`                       |`"old-chest.png"`                          |The filename used to display the Object on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.soundEffect`            |`string`                       |`"openChest"`                              |The reference used to determine which Sound Effect will be played, see [SoundEffects](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/sound-effects.ts).|
|`elementProperties.loot`                   |`array` of `IInventoryItems`   |`[...]`                                    |The array of Items which will be available on a successful opening of the Object by the Player Character.|
|`startingPositionY`                        |`string`                       |`"a"`                                      |The "Y" coordinate used to determine the starting Grid Location.|
|`startingPositionX`                        |`number`                       |`1`                                        |The "X" coordinate used to determine the starting Grid Location.|

---

### How to add image files

All Lootable Object images must be 80 pixels tall and 80 pixels wide (80x80) and must be of format `.png`.

Copy or move your image file into the directory [Elements Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/elements) and the filename should match exactly the `imageFilename` property in the Key Item object you're creating, as above.