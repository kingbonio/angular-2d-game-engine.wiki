# Creating NPCs

## NPCs

NPCs are a character type in the game engine and will attack the player if they are attacked or detect a pickpocket attempt.

The character can respond to speech with a sleeping response or a normal speech response when spoken to.

We place the characters into areas which will be loaded when the player first enters the area. If a player leaves the area with the NPC in, the NPC will maintain their position and state until the player returns to that area.

We have multiple different starting states of NPCs which can be found in the enumerable object `CharacterState`.

Please refer to the [Character States](https://github.com/kingbonio/angular-rpg-game-engine/wiki/Character-States.md) wiki page for details on how characters in these states behave.

We have individual NPC objects per area file as they need to have specific properties which cannot easily be abstracted.

NPCs currently have a view area of 1 location ahead, i.e. the 3 locations in front; diagonally forward-left, diagonally forward-right and straight in front of them. If the NPC is hunting the player it will hunt the player until it has either lost sight of the player for a set amount of turns, or becomes low on health enough for it to try to escape.


### Creating an NPC in an area

Each NPC is an object in the area file they appear in, with coordinates and equipment, loot, and characteristics.

Below is an example of an NPC which will patrol an area and has average statistics and equipment. It also holds a green key, necessary to unlock a door which requires it.

```
        {
            type: ElementClass.npc,
            elementProperties: {
                id: "424745e4-3bfc-452c-8ff6-78c04251a294",
                maxHp: 20,
                baseDamage: 2,
                lowHealthThreshold: 15,
                attackPauseDuration: 2,
                name: "David",
                startingDirection: Direction.E,
                directionsForPatrol: [
                ],
                maxHuntingDuration: 3,
                startingState: CharacterState.still,
                speechResponse: "Stop bothering me, you fool!",
                sleepResponse: "Zzzzzzzzzzzzzzzz",
                armour: {
                    head: null,
                    arms: null,
                    hands: null,
                    torso: null,
                    legs: null,
                    boots: null,
                },
                weapons: {
                    primary: weapons.basicKnife,
                } as IWeaponSlots,
                loot: [
                    keyItems.fancyKey,
                    potions.smallHealthPotion,
                ],
                imageFileName: "shadow-npc.png",
                startingLocation: "f2",
            },
            startingPositionX: 2,
            startingPositionY: "f",
        },
```

### Property details

|Property name                              |Property type                  |Property example value                     |Description                            |
|---                                        |---                            |---                                        |---                                    |
|`type`                                     |`ElementClass`                 |`ElementClass.npc`                         |The type of character, in this case it will always be `npc`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the NPC.|
|`elementProperties.id`                     |`string`                       |`"424745e4-3bfc-452c-8ff6-78c04251a294"`   |The unique reference for the NPC, this must be unique and is recommended to be a randomly generated GUID.|
|`elementProperties.maxHp`                  |`number`                       |`20`                                       |The starting hitpoints of the NPC.|
|`elementProperties.baseDamage`             |`number`                       |`2`                                        |The base amount of damage of the character's attack calculated if the NPC is not holding any weapons.|
|`elementProperties.lowHealthThreshold`     |`number`                       |`15`                                       |If an NPC is reduced to current HP below this threshold, they automatically go into `CharacterState.afraid` state.|
|`elementProperties.attackPauseDuration`    |`number`                       |`2`                                        |The number of turns in `Combat Mode` which the NPC will pause for before making their next move.|
|`elementProperties.name`                   |`string`                       |`"David"`                                  |The name which will be referenced in-game, typically in the dialogue area.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.E`                              |The intial direction the NPC will be facing when first placed into the area for the first time.|
|`elementProperties.directionsForPatrol`    |`array` of `Direction`s        |[...]                                      |The array of directions the NPC will travel when in `Free Mode`, these should loop back to the starting location.|
|`elementProperties.startingTargetLocation` |`string`                       |"c7"                                       |The location used for `startingState` "`CharacterState.walkingPath`" which the character will head towards when placed into the area for the first time.|
|`elementProperties.maxHuntingDuration`     |`number`                       |`3`                                        |The number of moves the NPC will make while they are hunting the player and can't see the player before giving up and returning to their starting location.|
|`elementProperties.startingState`          |`CharacterState`               |`CharacterState.still`                     |The CharacterState the NPC will start in when first being loaded in to the area for the first time|
|`elementProperties.speechResponse`         |`string`                       |`"Stop bothering me, you fool!"`           |The response when the player attempts to speak to the NPC while the NPC is not in `asleep` state.|
|`elementProperties.sleepResponse`          |`string`                       |`"Zzzzzzzzzzzzzzzz"`                       |The response when the player attempts to speak to the NPC while the NPC is `sleep` state.|
|`elementProperties.armour`                 |`IArmourSlots`                 |n/a                                        |The object containing the armour slots and their assigned armour pieces.|
|`elementProperties.armour.head`            |`IInventoryItem` or `null`     |`armour.leatherHelmet`                     |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.armour.arms`            |`IInventoryItem` or `null`     |`null`                                     |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.armour.hands`           |`IInventoryItem` or `null`     |`null`                                     |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.armour.torso`           |`IInventoryItem` or `null`     |`null`                                     |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.armour.legs`            |`IInventoryItem` or `null`     |`null`                                     |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.armour.boots`           |`IInventoryItem` or `null`     |`armour.leatherBoots`                      |The armour item which will be equipped by the NPC and used to calculate damage received on a successful attack.|
|`elementProperties.weapons`                |`IWeaponSlots`                 |n/a                                        |The object containing the weapon slots and their assigned weapons items.|
|`elementProperties.weapons.primary`        |`IInventoryItem` or `null`     |`weapons.basicKnife`                       |The weapon item equipped which will be used to calculate inflicted damage on the player.|
|`elementProperties.loot`                   |`array` of `IInventoryItems`   |`[...]`                                    |The array of items which will be available on a successful pickpocket or dropped when the NPC is killed.|
|`elementProperties.imageFileName`          |`string`                       |`"shadow-npc.png"`                         |The filename used to display the NPC on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.startingLocation`       |`string`                       |`"f2"`                                     |The location in the area where the NPC is first placed when the area is being loaded for the first time. This is also the location the NPC will return to when in the state `returningToPosition`.|
|`startingPositionY`                        |`string`                       |`"f"`                                      |The "Y" coordinate used to determine the starting location. Must match elementProperties.startingLocation's "Y" coordinate.|
|`startingPositionX`                        |`number`                       |`2`                                        |The "X" coordinate used to determine the starting location. Must match elementProperties.startingLocation's "X" coordinate.|

---

### How to add image files

All NPC images must be 80 pixels tall and 80 pixels wide (80x80) and must be of format `.png`.

Copy or move your image file into the directory [Elements Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/elements) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.