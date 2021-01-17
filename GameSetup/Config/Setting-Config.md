# Setting Config And Defaults

## Configuration

We have a few details in the Game which can be altered, these changes will affect how the Game plays or is displayed.

The config file holds these details and is viewable [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/defaults/index.ts):

Some of the config options should not be changed and below is a list of those which can be changed:

```
export default {
    gameTimer: 700,
    userInputPauseTime: 50,
    initialPlayerStats: {
        health: 20,
        maxHealth: 50,
        direction: Direction.N
    },
    animations: {
        movementDurationMilliseconds: 170,
        attackDurationMilliseconds: 170,
        guardDurationMilliseconds: 170,
        receiveAttackDurationMilliseconds: 170,
    },
    playerMultipliers: {
        stealSuccessRequirement: 5,
    },
    battleMultipliers: {
        guardMultiplier: 0.5,
    },
    playerBaseStats: {
        baseDamage: 5,
    },
    enemyProperties: {
        baseArmour: 5,
        minimumAttackRoll: 3,
        viewDistance: 1,
    },
    dialogue: {
        nullElementResponse: "There is no response",
        keyItemNotActive: "You have not got the correct active item",
        keyItemDestroyed: "You have discarded the key item as it has no more use",
        computerName: "Game",
        computerCharacterType: "computer",
        areaTipsName: "Area tips",
        areaTipsType: "area-tips",
        areaExitLocked: "The door is locked",
        alreadyAtFullHealth: "You are already at full health",
        areaExitKeyNotActive: (keyColour) => {
            return `You need a ${keyColour} key to open this door`;
        },
        attackSuccess: (damage) => {
            return `Your attack hits with damage: ${damage}`;
        },
        attackFailure: "Your attack fails",
        targetDead: "You have killed ",
        enemyAttacks: (damage, name) => {
            return `You were attacked by ${name}, you take ${damage} damage`;
        },
        enemyFailsAttack: (name) => {
            return `${name} failed to attack you`;
        },
        consumedHealthPotion: (name, healing) => {
            return `You have consumed a ${name}, you have been healed by ${healing} points`;
        },
        consumedBuffPotion: (name, duration) => {
            return `You have consumed a ${name}, this will last for ${duration} seconds`;
        },
        takenItem: (itemName) => {
            return `You have picked up a ${itemName}`;
        },
        inventoryFull: "Your inventory is full",
        stealAttemptFail: "You failed to steal from the target and you have angered them",
    },
    volumes: {
        music: 0.5,
        soundEffect: 0.5,
    },
    gameMenu: {
        loadingText: "Loading Area...",
        saveSlots: {
            1: null,
            2: null,
            3: null,
        }
    },
    gameSettings: {
        allowInGameMenu: true,
        showControls: true,
        showRoomShadow: false,
        dyslexiaFont: false,
    },
    dialogueConfig: {
        dialogueLines: 8,
    },
    gameEndMessage: "Congratulations, you completed the demo!",
    deadMessage: "You died",
};
```

### Property details

|Property name                                  |Property type                  |Property example value                                                                                     |Description                            |
|---                                            |---                            |---                                                                                                        |---                                    |
|`gameTimer`                                    |`number`                       |`700`                                                                                                      |This is the pause time (in milliseconds) between non-player Character actions in `Free Mode`.|
|`userInputPauseTime`                           |`number`                       |`50`                                                                                                       |The pause time in milliseconds between inputs from the keyboard or input buttons from the Player, during this pause input will not be registered.|
|`initialPlayerStats`                           |`object`                       |n/a                                                                                                        |Contains details about the Player Character.|
|`initialPlayerStats.health`                    |`number`                       |`20`                                                                                                       |The starting HP of the Player Character when first loaded in to the Game.|
|`initialPlayerStats.maxHealth`                 |`number`                       |`50`                                                                                                       |The maximum the Player Character can heal up to (Not including Health Buffs).|
|`initialPlayerStats.direction`                 |`Direction`                    |`Direction.N`                                                                                              |The Direction the Player Character will face when first placed in the Game.|
|`animations`                                   |`object`                       |n/a                                                                                                        |Contains details about all animations.|
|`animations.movementDurationMilliseconds`      |`number`                       |`170`                                                                                                      |The time in milliseconds with which the Character movement animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.attackDurationMilliseconds`        |`number`                       |`170`                                                                                                      |The time in milliseconds with which the Attack slash animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.guardDurationMilliseconds`         |`number`                       |`170`                                                                                                      |The time in milliseconds with which the shield-guarding animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.receiveAttackDurationMilliseconds` |`number`                       |`170`                                                                                                      |The time in milliseconds with which the slash received from an attack animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`playerMultipliers`                            |`object`                       |n/a                                                                                                        |Contains specifics on calculations for the Player|
|`playerMultipliers.stealSuccessRequirement`    |`number`                       |`5`                                                                                                        |The minimum that needs to be rolled for a successful Pickpocket attempt on a Character by the Player.|
|`battleMultipliers`                            |`object`                       |n/a                                                                                                        |Contains specifics for calculations during battle.|
|`battleMultipliers.guardMultiplier`            |`number`                       |`0.5`                                                                                                      |This will be used to calculate the amount of reduction done by Guarding against an Attack.|
|`playerBaseStats`                              |`object`                       |n/a                                                                                                        |Contains settings for the Player Character.|
|`playerBaseStats.baseDamage`                   |`number`                       |`5`                                                                                                        |The maximum damage (before calculation by dice roll and against other factors) done by the Player Character while unarmed.|
|`enemyProperties`                              |`object`                       |n/a                                                                                                        |Contains details about the Enemy` and NPC Characters.|
|`enemyProperties.baseArmour`                   |`number`                       |`5`                                                                                                        |The amount of Armour for calculating defense when the Character is wearing no Armour.|
|`enemyProperties.minimumAttackRoll`            |`number`                       |`3`                                                                                                        |The minimum dice roll required for an Enemy or NPC to successfully Attack, rolls below this will fail.|
|`enemyProperties.viewDistance`                 |`number`                       |`1`                                                                                                        |**DO NOT CHANGE THIS**. This settings determines the Grid distance in front of an Enemy or NPC with which they can detect the Player CHaracter.|
|`dialogue`                                     |`object`                       |n/a                                                                                                        |Contains responses to Player actions in the Dialogue Area.|
|`dialogue.nullElementResponse`                 |`string`                       |`"There is no response"`                                                                                   |If the Player Character is facing an empty Grid Location and attempts to Speak, this will be displayed in the Dialogue Area.|
|`dialogue.keyItemNotActive`                    |`string`                       |`"You have not got the correct active item"`                                                               |When the Player Character does not have the correct Key Item active to unlock the Grid Element, this will be displayed in the Dialogue Area.|
|`dialogue.keyItemDestroyed`                    |`string`                       |`"You have discarded the key item as it has no more use"`                                                  |When the Player Character uses a Key Item successfully and the item's `destroyedOnUse` property is set to true, this will be displayed in the Dialogue Area.|
|`dialogue.computerName`                        |`string`                       |`"Game"`                                                                                                   |The name given to any text in the dialogue generated by the Game and not a Character, Grid Element or Area loading messages.|
|`dialogue.computerCharacterType`               |`string`                       |`"computer"`                                                                                               |The reference for the Game's messages in the Dialogue Area, used to colour the text, for example.|
|`dialogue.areaTipsName`                        |`string`                       |`"Area tips"`                                                                                              |The name given to any text displayed in the Dialogue Area loaded from the Area files.|
|`dialogue.areaTipsType`                        |`string`                       |`"area-tips"`                                                                                              |The reference for the Area's loading messages in the Dialogue Area, used to colour the text, for example.|
|`dialogue.areaExitLocked`                      |`string`                       |`"The door is locked"`                                                                                     |When the Player Character attempts to open an Area Exit without the correct Key Item active, this will be displayed in the Dialogue Area.|
|`dialogue.alreadyAtFullHealth`                 |`string`                       |`"You are already at full health"`                                                                         |When the Player Character attempts to consume a Health Potion but is already at full health, this will be displayed in the Dialogue Area.|
|`dialogue.areaExitKeyNotActive`                |`function`                     |`(keyColour) => { return `You need a ${keyColour} key to open this door`; }`                               |When the Player Character attempts to open an Area Exit which requires a coloured Key but doesn't have the correct Key Item active, this will be displayed in the Dialogue Area.|
|`dialogue.attackSuccess`                       |`function`                     |`(damage) => { return `Your attack hits with damage: ${damage}`; }`                                        |When the Player Character successfully attacks an NPC or Enemy, this will be displayed in the Dialogue Area.|
|`dialogue.attackFailure`                       |`string`                       |`"Your attack fails"`                                                                                      |When the Player Character fails to Attack an NPC or Enemy, this will be displayed in the Dialogue Area.|
|`dialogue.targetDead`                          |`string`                       |`"You have killed "`                                                                                       |When the Player Character kills an NPC or Enemy, this will be displayed in the Dialogue Area.|
|`dialogue.enemyAttacks`                        |`function`                     |`(damage, name) => { return `You were attacked by ${name}, you take ${damage} damage`; }`                  |When an NPC or Enemy successfully Attacks the Player Character, this will be displayed in the Dialogue Area.|
|`dialogue.enemyFailsAttack`                    |`function`                     |`(name) => { return `${name} failed to attack you`; }`                                                     |When an NPC or Enemy fails to Attack the Player Character, this will be displayed in the Dialogue Area.|
|`dialogue.consumedHealthPotion`                |`function`                     |`(name, healing) => { return `You have consumed a ${name}, you have been healed by ${healing} points`; }`  |When the Player Character successfully consumes a Health Potion, this will be displayed in the Dialogue Area.|
|`dialogue.consumedBuffPotion`                  |`function`                     |`(name, duration) => { return `You have consumed a ${name}, this will last for ${duration} seconds`; }`    |When the Player Character consumes a Buff Potion, this will be displayed in the Dialogue Area.|
|`dialogue.takenItem`                           |`function`                     |`(itemName) => { return `You have picked up a ${itemName}`; }`                                             |When the Player transfers an Item from a Loot source to the Inventory.|
|`dialogue.inventoryFull`                       |`string`                       |`"Your inventory is full"`                                                                                 |When the Player Character attempts to add an Item to the Player Character's Inventory but that Inventory is already full, this will be displayed in the Dialogue Area.|
|`dialogue.stealAttemptFail`                    |`string`                       |`"You failed to steal from the target and you have angered them"`                                          |When the Player Character fails to Pickpocket an NPC or Enemy, this will be displayed in the Dialogue Area.|
|`volumes`                                      |`object`                       |n/a                                                                                                        |Settings for the audio volumes.|
|`volumes.music`                                |`number`                       |`0.5`                                                                                                      |The default volume for Background/Boss Music in the game. This ranges from 0 and 1 and must be in increments of 0.1.|
|`volumes.soundEffect`                          |`number`                       |`0.5`                                                                                                      |The default volume for Sound Effects in the Game. This ranges from 0 and 1 and must be in increments of 0.1.|
|`gameMenu`                                     |`number`                       |n/a                                                                                                        |Information about menus outside of the main Game.|
|`gameMenu.loadingText`                         |`object`                       |`"Loading Area..."`                                                                                        |The text to display when the loading screen shows while loading a new Area.|
|`gameMenu.saveSlots`                           |`object`                       |`{ 1: null, 2: null, 3: null }`                                                                            |**DO NOT CHANGE THIS** This is where the game save slots are created. They will be filled with data once a game is saved to them.|
|`gameSettings`                                 |`object`                       |n/a                                                                                                        |Default settings for the Settings in the Game Menu.|
|`gameSettings.allowInGameMenu`                 |`boolean`                      |`true`                                                                                                     |Determines if the menu button (bottom-right in the UI) is available during the Game. This cannot be changed in the Settings in the Game Menu.|
|`gameSettings.showControls`                    |`boolean`                      |`true`                                                                                                     |Determines if the touch-screen controls are shown to the Player by default.|
|`gameSettings.showRoomShadow`                  |`boolean`                      |`false`                                                                                                    |**NOT CURRENTLY IN USE** Determines if the Area has a shadow around the inside of the walls.|
|`gameSettings.dyslexiaFont`                    |`boolean`                      |`false`                                                                                                    |Determines if the dyslexia-friendly font is used by default.|
|`dialogueConfig`                               |`object`                       |n/a                                                                                                        |Details regarding the Dialogue Area.|
|`dialogueConfig.dialogueLines`                 |`number`                       |`8`                                                                                                        |Determines the maximum number of Messages are visible in the Dialogue Area at any time.|
|`gameEndMessage`                               |`string`                       |`"Congratulations, you completed the demo!"`                                                               |The message displayed in the final pop-up when the Player Character completes the game.|
|`deadMessage`                                  |`string`                       |`"You died"`                                                                                               |The message displayed in the pop-up when the Player Character goes below 1 HP and the game ends.|


**All settings presented after these in the config file should not be altered.**