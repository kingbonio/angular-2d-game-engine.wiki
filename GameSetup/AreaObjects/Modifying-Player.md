# Modifying The Player Character

## The Player Character

The player character is an interactive character in the game's area, displayed in the same way as other characters and objects and can move in the same way as other characters.

The character can be controlled using the inputs given on screen (Selectable in settings) or using the keyboard of the device.

The player character can interact with objects in the area and attack other characters or defend against attacks.

The player character also has the ability to equip Key Items to the Active Item Slot, which can be used to unlock Area Exits, Internal Doors and Lootable Objects.

**The player character should always be included in every area config file as an import such as:**

```
    areaElements: [
        player,
        ...
```

The player character's further configuration, such as hitpoints, damage etc. can be set by following this guide: 

###

The player character can be modified by accessing the [player object here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/characters/player.ts).

Below is an example of how the player character can be configured:

```
export const player = {
    type: ElementClass.player,
    elementProperties: {
        imageFileName: "shadow-player.png",
    },
    startingPositionX: 4,
    startingPositionY: "a",
    startingDirection: Direction.N,
    direction: Direction.N,
};
```

### Property details

|Property name                              |Property type                  |Property example value                     |Description                            |
|---                                        |---                            |---                                        |---                                    |
|`type`                                     |`ElementClass`                 |`ElementClass.player`                      |The type of Grid Object, in this case it will always be `player`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the object.|
|`elementProperties.imageFileName`          |`string`                       |`"shadow-player.png"`                      |The filename used to display the player character on screen (file must be 80x80 pixels and `.png` format).|
|`startingPositionX`                        |`number`                       |`4`                                        |The "X" coordinate used to determine the starting location when first placed in to the game.|
|`startingPositionY`                        |`string`                       |`"a"`                                      |The "Y" coordinate used to determine the starting location when first placed in to the game.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.N`                              |The intial direction the player character will be facing when placed into the game.|
|`elementProperties.direction`              |`Direction`                    |`Direction.N`                              |The intial direction the player character will be facing when placed into the game. Must match `startingDirection`.|
