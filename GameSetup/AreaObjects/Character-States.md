# Character States

NPCs and Enemies can have one of a set of `CharacterState`s at any time.

A Character has a starting State which is their default State and will be what they return to when they finish their `returningToPosition`-state movements.

A State change can be triggered by actions from the player or triggered by a timer/counter.

To trigger a character to enter a combat State (such as `CharacterState.hunting`), an NPC must detect an attack/pickpocket, but an enemy can also be triggered upon "spotting" the Player Character (described in [Creating Enemies](https://github.com/kingbonio/angular-rpg-game-engine/wiki/Creating-Enemies)).

The list of Character States can be found in the [Character States enum](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/shared/enums/character-state.ts)

### Available States

Currently there are 9 States which a Character can be set to, as shown below:

```
    wandering,
    patrolling,
    hunting,
    afraid,
    returningToPosition,
    asleep,
    still,
    dead,
    walkingPath,
```

|State name                                 |Combat state (turn-based)?     |Required `elementProperties`   |Description                        |
|---                                        |---                            |---                            |---                                |
|`CharacterState.wandering`                 |No                             |                               |Randomly picks a direction and walks into the next location, if blocked in, will stay still.|
|`CharacterState.patrolling`                |No                             |`directionsForPatrol`          |Walks steps following the Directions given in `directionsForPatrol` in the character's `elementProperties` (Directions are required for this State).         |
|`CharacterState.hunting`                   |Yes                            |                               |Will head towards the location of the player via the A* pathfinding algorithm or to the player's last known location (if invisible). Will attack the player if the player is next to them. Will continue chasing Player Character until the `elementProperties.maxHuntingDuration` expires. Then will automatically switch to `CharacterState.returningToPosition`.|
|`CharacterState.afraid`                    |No                             |                               |Character will run in the opposite direction to the player. This State is triggered by the character's hitpoints subceeding their `elementProperties.lowHealthThreshold`.|
|`CharacterState.returningToPosition`       |No                             |                               |The character walks in a path towards their `elementProperties.startingLocation`, then they face their `elementProperties.startingDirection`.|
|`CharacterState.asleep`                    |No                             |                               |Character stands still and responds with their `elementProperties.sleepResponse` when spoken to.|
|`CharacterState.still`                     |No                             |                               |Character stands still and responds with their `elementProperties.speechResponse` when spoken to. Enemies can still spot the player.|
|`CharacterState.dead`                      |No                             |                               |Character will not respond and stays in the same position. (Not currently used).|
|`CharacterState.walkingPath`               |No                             |`startingTargetLocation`       |Character will head towards their `elementProperties.startingTargetLocation` and switch to `CharacterState.still` on arrival.|