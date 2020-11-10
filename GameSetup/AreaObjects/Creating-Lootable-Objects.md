# Creating Lootable Objects

## Lootable Objects

In the game there is the option to add Grid Objects that can be interacted with, can require a Key Item be active and can also hold loot for the player to take.

Typically we would expect objects such as this to be similar to wooden chests or other objects that hold items.

The lootable object cannot be removed from the area by the player and can be considered an obstruction because of this behaviour.

The player can interact with these lootable objects and if they don't have the correct Key Item they will receive a message stating that they need the correct item to unlock the object.

If the player has the correct Key Item active to unlock the object, when the player interacts with the object the sound effect `SoundEffects.openChest` will play and an inventory pop up will show the contents. Once the object is unlocked the player does not require the key to open it again.

### Adding a lootable object to an area

We add lootable objects in the same way we add other Grid Objects to the area, by building an object which will be added to the `areaElements` array the area file we're adding it to.

Below is an example of the object structure for a lootable object:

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
|`type`                                     |`ElementClass`                 |`ElementClass.lootObject`                  |The type of object, in this case it will always be `lootObject`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the object.|
|`elementProperties.objectType`             |`ObjectType`                   |`ObjectType.door`                          |The type of grid object this object will be, in this case it is `door`.|
|`elementProperties.name`                   |`string`                       |`"Old chest"`                              |The name which will be referenced in-game.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.N`                              |The intial direction the object will be facing when first placed into the area.|
|`elementProperties.isInteractive`          |`boolean`                      |`true`                                     |Determines if the player can interact with the object.|
|`elementProperties.isLocked`               |`boolean`                      |`true`                                     |This determines whether a key item is required to open the door, the player must have the Key Item reference that matches the `elementProperties.itemReferenceNeeded` property of this object to unlock the door.|
|`elementProperties.itemReferenceNeeded`    |`string`                       |`"b27f504c-4fb4-4855-a4e7-9facbf693c76"`   |The reference for the Key Item that is needed to be active for the player to unlock this object and open it.|
|`elementProperties.imageFileName`          |`string`                       |`"old-chest.png"`                          |The filename used to display the object on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.soundEffect`            |`string`                       |`"openChest"`                              |The reference used to determine which sound effect will be played, see [SoundEffects](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/sound-effects.ts).|
|`elementProperties.loot`                   |`array` of `IInventoryItems`   |`[...]`                                    |The array of items which will be available on a successful opening of the object by the player.|
|`startingPositionY`                        |`string`                       |`"a"`                                      |The "Y" coordinate used to determine the starting location.|
|`startingPositionX`                        |`number`                       |`1`                                        |The "X" coordinate used to determine the starting location.|

---

### How to add image files

All Lootable Object images must be 80 pixels tall and 80 pixels wide (80x80) and must be of format `.png`.

Copy or move your image file into the directory [Elements Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/elements) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.