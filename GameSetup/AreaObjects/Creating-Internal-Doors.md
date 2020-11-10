# Creating Internal Doors

## Internal Doors

We have the option to add Grid Elements that can be detroyed when the Player Character interacts with them, this can be with or without a Key Item.

The Sound Effect `SoundEffects.openWoodenDoor` is played when the Player Character successfully interacts with the Grid Elements.

The implementation is specifically for an internal, wooden door, due to the Sound Effect used. Changing to a different object would require changing the Sound Effect and the image for the Grid Object. This is outside the scope of this wiki.

### Creating an internal door

We add the Internal Door object to the Area's config just like we would a Character, but with its own object data.

An example of an Internal Door's object structure is below:

```
        {
            type: ElementClass.object,
            elementProperties: {
                name: "Door",
                objectType: ObjectType.door,
                startingDirection: Direction.N,
                isInteractive: true,
                isLocked: true,
                itemReferenceNeeded: "64c87a80-4f1a-4dc3-b2c8-c47a9c393f61",
                imageFileName: "door.png",
                soundEffect: "openWoodenDoor",
            },
            startingPositionX: 3,
            startingPositionY: "b",
        },
```

### Property details

|Property name                              |Property type                  |Property example value                     |Description                            |
|---                                        |---                            |---                                        |---                                    |
|`type`                                     |`ElementClass`                 |`ElementClass.object`                      |The type of Grid Element, in this case it will always be `object`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the object.|
|`elementProperties.objectType`             |`ObjectType`                   |`ObjectType.door`                          |The type of Object this Grid Element will be, in this case it is `door`.|
|`elementProperties.name`                   |`string`                       |`"Door"`                                   |The name which will be referenced in-game.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.N`                              |The intial Direction the Object will be facing when first placed into the Area.|
|`elementProperties.isInteractive`          |`boolean`                      |`true`                                     |Determines if the Player Character can Interact with the Object.|
|`elementProperties.isLocked`               |`boolean`                      |`true`                                     |This determines whether a key item is required to open the door, the player must have the Key Item reference that matches the `elementProperties.itemReferenceNeeded` property of this Object to unlock the Door.|
|`elementProperties.itemReferenceNeeded`    |`string`                       |`"64c87a80-4f1a-4dc3-b2c8-c47a9c393f61"`   |The reference for the Key Item that is needed to be active for the player to unlock this door and open it.|
|`elementProperties.imageFileName`          |`string`                       |`"door.png"`                               |The filename used to display the Object on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.soundEffect`            |`string`                       |`"openChest"`                              |The reference used to determine which Sound Effect will be played, see [SoundEffects](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src\app\shared\enums\sound-effects.ts).|
|`startingPositionY`                        |`string`                       |`"d"`                                      |The "Y" coordinate used to determine the starting Grid Location.|
|`startingPositionX`                        |`number`                       |`7`                                        |The "X" coordinate used to determine the starting Grid Location.|

---

### How to add image files

All Internal Door images must be 80 pixels tall and 80 pixels wide (80x80) and must be of format `.png`.

Copy or move your image file into the directory [Elements Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/elements) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.