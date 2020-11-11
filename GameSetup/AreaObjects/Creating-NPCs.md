# Creating NPCs

## NPCs

NPCs are a Character type in the game engine and will attack the Player Character if they are attacked or detect a Pickpocket attempt.

The Character can respond to Speech with a sleeping response or a normal speech response when Spoken to.

We place the Characters into Areas which will be loaded when the Player Character first enters the Area. If the Player Character leaves the Area with the NPC in, the NPC will maintain their position and State until the Player Character returns to that Area.

We have multiple different starting States of NPCs which can be found in the enumerable object `CharacterState`.

Please refer to the [Character States](https://github.com/kingbonio/angular-rpg-game-engine/wiki/Character-States.md) wiki page for details on how Characters in these States behave.

We have individual NPC objects per Area file as they need to have specific properties which cannot easily be abstracted.

NPCs currently have a view area of 1 Grid Location ahead, i.e. the 3 Grid Locations in front; diagonally forward-left, diagonally forward-right and straight in front of them. If the NPC is hunting the Player Character it will hunt the Player Character until it has either lost sight of the Player Character for a set amount of turns, or becomes low on health enough for it to try to escape.


### Creating an NPC in an area

Each NPC is a Grid ELement in the Area file they appear in, with coordinates and equipment, loot, and characteristics.

Below is an example of an NPC which will stand still in a Grid Location and has average statistics and equipment. It also holds Items in its loot.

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
|`type`                                     |`ElementClass`                 |`ElementClass.npc`                         |The type of Character, in this case it will always be `npc`. See [ElementClass](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts)|
|`elementProperties`                        |`object`                       |n/a                                        |Contains data about the NPC.|
|`elementProperties.id`                     |`string`                       |`"424745e4-3bfc-452c-8ff6-78c04251a294"`   |The unique reference for the NPC, this must be unique and is recommended to be a randomly generated GUID.|
|`elementProperties.maxHp`                  |`number`                       |`20`                                       |The starting hitpoints of the NPC.|
|`elementProperties.baseDamage`             |`number`                       |`2`                                        |The base amount of damage of the Character's Attack calculated if the NPC is not holding any Weapons.|
|`elementProperties.lowHealthThreshold`     |`number`                       |`15`                                       |If an NPC's current HP is reduced to below this threshold, they automatically go into `CharacterState.afraid` State.|
|`elementProperties.attackPauseDuration`    |`number`                       |`2`                                        |The number of Turns in `Combat Mode` which the NPC will pause for before making their next move.|
|`elementProperties.name`                   |`string`                       |`"David"`                                  |The name which will be referenced in-game, typically in the Dialogue Area.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.E`                              |The intial Direction the NPC will be facing when first placed into the Area for the first time.|
|`elementProperties.directionsForPatrol`    |`array` of `Direction`s        |[...]                                      |The array of Directions the NPC will travel when in `Free Mode`, these should loop back to the starting Grid Location.|
|`elementProperties.startingTargetLocation` |`string`                       |"c7"                                       |The Grid Location used for `startingState` "`CharacterState.walkingPath`" which the Character will head towards when placed into the Area for the first time.|
|`elementProperties.maxHuntingDuration`     |`number`                       |`3`                                        |The number of moves the NPC will make while they are hunting the Player Character but can't see the Player Character before giving up and returning to their starting Grid Location.|
|`elementProperties.startingState`          |`CharacterState`               |`CharacterState.still`                     |The CharacterState the NPC will start in when first being loaded in to the Area for the first time|
|`elementProperties.speechResponse`         |`string`                       |`"Stop bothering me, you fool!"`           |The response when the Player Character attempts to Speak to the NPC while the NPC is not in `asleep` State.|
|`elementProperties.sleepResponse`          |`string`                       |`"Zzzzzzzzzzzzzzzz"`                       |The response when the Player Character attempts to Speak to the NPC while the NPC is `sleep` State.|
|`elementProperties.armour`                 |`IArmourSlots`                 |n/a                                        |The object containing the Armour Slots and their assigned Armour pieces.|
|`elementProperties.armour.head`            |`IInventoryItem` or `null`     |`armour.leatherHelmet`                     |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.armour.arms`            |`IInventoryItem` or `null`     |`null`                                     |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.armour.hands`           |`IInventoryItem` or `null`     |`null`                                     |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.armour.torso`           |`IInventoryItem` or `null`     |`null`                                     |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.armour.legs`            |`IInventoryItem` or `null`     |`null`                                     |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.armour.boots`           |`IInventoryItem` or `null`     |`armour.leatherBoots`                      |The Armour Item which will be equipped by the NPC and used to calculate damage received on a successful Attack.|
|`elementProperties.weapons`                |`IWeaponSlots`                 |n/a                                        |The object containing the Weapon Slots and their assigned Weapons Items.|
|`elementProperties.weapons.primary`        |`IInventoryItem` or `null`     |`weapons.basicKnife`                       |The Weapon Item equipped which will be used to calculate inflicted damage on the Player Character.|
|`elementProperties.loot`                   |`array` of `IInventoryItems`   |`[...]`                                    |The array of Items which will be available on a successful Pickpocket or dropped when the NPC is killed.|
|`elementProperties.imageFileName`          |`string`                       |`"shadow-npc.png"`                         |The filename used to display the NPC on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.startingLocation`       |`string`                       |`"f2"`                                     |The Grid Location in the Area where the NPC is first placed when the Area is being loaded for the first time. This is also the Gird Location the NPC will return to when in the State `returningToPosition`.|
|`startingPositionY`                        |`string`                       |`"f"`                                      |The "Y" coordinate used to determine the starting Grid Location. Must match elementProperties.startingLocation's "Y" coordinate.|
|`startingPositionX`                        |`number`                       |`2`                                        |The "X" coordinate used to determine the starting Grid Location. Must match elementProperties.startingLocation's "X" coordinate.|

---

### How to add image files

All NPC images must be 80 pixels tall and 80 pixels wide (80x80) and must be of format `.png`.

Copy or move your image file into the directory [Elements Image Files](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/elements) and the filename should match exactly the `imageFilename` property in the key item object you're creating, as above.