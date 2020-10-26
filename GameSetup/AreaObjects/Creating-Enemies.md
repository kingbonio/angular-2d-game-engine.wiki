# Creating Enemies

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/character-state.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/element-class.ts

## Enemies

Enemies are a character type in the game engine and are designed to attack the player if they spot them or detect a pickpocket attempt.

We place the characters into areas which will be loaded when the player first enters the area. If a player leaves the area with the enemy in, the enemy will maintain their position and state until the player returns to that area.

We have multiple different starting states of enemies which can be found in the enumerable object `CharacterState`.

Please refer to the Character States wiki page for details on how characters in these states behave. Visit the wiki here: `https://github.com/kingbonio/angular-rpg-game-engine/wiki/Character-States.md`.

We have individual enemies per area as they need to have specific properties which cannot easily be abstracted.

Enemies currently have a view area of 1 location ahead, i.e. the 3 locations in front; diagonally forward-left, diagonally forward-right and straight in front of them. If the player steps into one of these locations and the enemy is not asleep the enemy will switch into hunting mode and hunt the player until it has lost sight of the player for a set amount of turns.


### Creating an enemy in an area

Each enemy is an object in the area file they appear in, with coordinates and equipment, loot, and characteristics.

Below is an example of an enemy which will patrol an area and has average statistics and equipment. It also holds a green key, necessary to unlock a door which requires it.

```
        {
            type: ElementClass.enemy,
            elementProperties: {
                id: "cbdd6e52-dc3e-4059-b9b6-e231fdd775a1",
                maxHp: 30,
                baseDamage: 2,
                lowHealthThreshold: 18,
                attackPauseDuration: 1,
                name: "Gary The Dick",
                startingDirection: Direction.W,
                directionsForPatrol: [
                    Direction.W,
                    Direction.W,
                    Direction.W,
                    Direction.W,
                    Direction.N,
                    Direction.N,
                    Direction.E,
                    Direction.E,
                    Direction.E,
                    Direction.E,
                    Direction.S,
                    Direction.S,
                ],
                maxHuntingDuration: 3,
                startingState: CharacterState.patrolling,
                speechResponse: "I'm gonna kill you",
                sleepResponse: "Zzzzzzzzzzzzzzzz",
                armour: {
                    head: armour.leatherHelmet,
                    arms: null,
                    hands: null,
                    torso: null,
                    legs: null,
                    boots: armour.leatherBoots,
                },
                weapons: {
                    primary: weapons.basicKnife,
                } as IWeaponSlots,
                loot: [
                    keyItems.greenDoorKey
                ],
                imageFileName: "shadow-enemy.png",
                startingLocation: "d7",
            },
            startingPositionY: "d",
            startingPositionX: 7,
        },
```

### Property details

|Property name                              |Property type                  |Property example value                 |Description                            |
|---                                        |---                            |---                                    |---                                    |
|`type`                                     |`ElementClass`                 |`ElementClass.enemy`                   |The type of character, in this case it will always be `enemy`. This is from the enumerable object `ElementClass` available here: `src/app/game/shared/enums/element-class.ts`.|
|`elementProperties`                        |`object`                       |n/a                                    |Contains data about the enemy.|
|`elementProperties.id`                     |`string`                       |"cbdd6e52-dc3e-4059-b9b6-e231fdd775a1" |The unique reference for the enemy, this must be unique and si recommended to be a randomly generated GUID.|
|`elementProperties.maxHp`                  |`number`                       |`30`                                   |The starting hitpoints of the enemy.|
|`elementProperties.baseDamage`             |`number`                       |`2`                                    |The base amount of damage calculated if the enemy is not holding any weapons.|
|`elementProperties.lowHealthThreshold`     |`number`                       |`18`                                   |If an enemy is reduced to current HP below this threshold, they automatically go into `CharacterState.afraid` state.|
|`elementProperties.attackPauseDuration`    |`number`                       |`1`                                    |The number of turns in `Combat Mode` which the enemy will pause for before making their next move.|
|`elementProperties.name`                   |`string`                       |`"Gary The Dick"`                      |The name which will be referenced in-game, typically in the dialogue area.|
|`elementProperties.startingDirection`      |`Direction`                    |`Direction.W`                          |The intial direction the enemy will be facing when first placed into the area for the first time.|
|`elementProperties.directionsForPatrol`    |`array` of `Direction`s        |...                                    |The array of directions the enemy will travel when in `Free Mode`, these should loop back to the starting location.|
|`elementProperties.maxHuntingDuration`     |`number`                       |`3`                                    |The number of moves the enemy will make without seeing the player before giving up and returning to their starting location.|
|`elementProperties.startingState`          |`CharacterState`               |`CharacterState.patrolling`            |The CharacterState the enemy will start in when first being loaded in to the area for the first time|
|`elementProperties.speechResponse`         |`string`                       |`"I'm gonna kill you"`                 |The response when the player attempts to speak to the enemy while the enemy is not in `asleep` state.|
|`elementProperties.sleepResponse`          |`string`                       |`"Zzzzzzzzzzzzzzzz"`                   |The response when the player attempts to speak to the enemy while the enemy is `sleep` state.|
|`elementProperties.armour`                 |`IArmourSlots`                 |n/a                                    |The object containing the armour slots and their assigned armour pieces.|
|`elementProperties.armour.head`            |`IInventoryItem` or `null`     |`armour.leatherHelmet`                 |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.armour.arms`            |`IInventoryItem` or `null`     |`null`                                 |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.armour.hands`           |`IInventoryItem` or `null`     |`null`                                 |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.armour.torso`           |`IInventoryItem` or `null`     |`null`                                 |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.armour.legs`            |`IInventoryItem` or `null`     |`null`                                 |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.armour.boots`           |`IInventoryItem` or `null`     |`armour.leatherBoots`                  |The armour item which will be equipped by the enemy and used to calculate damage received on a successful attack.|
|`elementProperties.weapons`                |`IWeaponSlots`                 |n/a                                    |The object containing the weapon slots and their assigned weapons items.|
|`elementProperties.weapons.primary`        |`IInventoryItem` or `null`     |`weapons.basicKnife`                   |The weapon item equipped which will be used to calculate inflicted damage on the player.|
|`elementProperties.loot`                   |`array` of `IInventoryItems`   |`...`                                  |The array of items which will be available on a successful pickpocket or dropped when the enemy is killed.|
|`elementProperties.imageFileName`          |`string`                       |`"shadow-enemy.png"`                   |The filename used to display the enemy on screen (file must be 80x80 pixels and `.png` format).|
|`elementProperties.startingLocation`       |`string`                       |`"d7"`                                 |The location in the are where the enemy is first placed when the area is being loaded for the first time. This is also the location the enemy will return to when in the state `returningToPosition`.|
|`startingPositionY`                        |`string`                       |`"d"`                                  |The "Y" coordinate used to determine the starting location. Must match elementProperties.startingLocation's "Y" coordinate.|
|`startingPositionX`                        |`number`                       |`7`                                    |The "X" coordinate used to determine the starting location. Must match elementProperties.startingLocation's "X" coordinate.|
