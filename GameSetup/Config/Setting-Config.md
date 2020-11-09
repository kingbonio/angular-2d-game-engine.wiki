# Setting Config And Defaults

## Configuration

We have a few details in the game which can be altered, these changes will affect how the game plays or is displayed.

The config file holds these details and is visible [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/defaults/index.ts):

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
        oneHandedControls: true,
        dyslexiaFont: false,
    },
    dialogueConfig: {
        dialogueLines: 8,
    },
};
```

### Property details

|Property name                                  |Property type                  |Property example value                                                                                     |Description                            |
|---                                            |---                            |---                                                                                                        |---                                    |
|`gameTimer`                                    |`number`                       |`700`                                                                                                      |This is the pause time (in milliseconds) between non-player character actions in `Free Mode`.|
|`userInputPauseTime`                           |`number`                       |`50`                                                                                                       |The pause time in milliseconds between inputs from the keyboard or input buttons from the player, during this pause input will not be registered.|
|`initialPlayerStats`                           |`object`                       |n/a                                                                                                        |Contains details about the player character.|
|`initialPlayerStats.health`                    |`number`                       |`20`                                                                                                       |The starting health of the player character when first loaded in to the game.|
|`initialPlayerStats.maxHealth`                 |`number`                       |`50`                                                                                                       |The maximum the player character can heal up to (Not including health buffs).|
|`initialPlayerStats.direction`                 |`Direction`                    |`Direction.N`                                                                                              |The direction the player character will face when first placed in the game.|
|`animations`                                   |`object`                       |n/a                                                                                                        |Contains details about all animations.|
|`animations.movementDurationMilliseconds`      |`number`                       |`170`                                                                                                      |The time in milliseconds with which the character movement animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.attackDurationMilliseconds`        |`number`                       |`170`                                                                                                      |The time in milliseconds with which the attack slash animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.guardDurationMilliseconds`         |`number`                       |`170`                                                                                                      |The time in milliseconds with which the shield guarding animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`animations.receiveAttackDurationMilliseconds` |`number`                       |`170`                                                                                                      |The time in milliseconds with which the slash received from an attack animation will take to complete **(This MUST match the CSS animation property available [here](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/area.component.scss)**.|
|`playerMultipliers`                            |`object`                       |n/a                                                                                                        |Contains specifics on calculations for the player|
|`playerMultipliers.stealSuccessRequirement`    |`number`                       |`5`                                                                                                        |The minimum that needs to be rolled for a successful pickpocket attempt on a character by the player.|
|`battleMultipliers`                            |`object`                       |n/a                                                                                                        |Contains specifics for calculations during battle.|
|`battleMultipliers.guardMultiplier`            |`number`                       |`0.5`                                                                                                      |This will be used to calculate the amount of reduction done by guarding against an attack.|
|`playerBaseStats`                              |`object`                       |n/a                                                                                                        |Contains settings for the player character.|
|`playerBaseStats.baseDamage`                   |`number`                       |`5`                                                                                                        |The maximum damage (before calculation by dice roll and against other factors) done by the player character while unarmed.|
|`enemyProperties`                              |`object`                       |n/a                                                                                                        |Contains details about the `enemy` and `NPC` characters.|
|`enemyProperties.baseArmour`                   |`number`                       |`5`                                                                                                        |The amount of armour for calculating defense when the character is wearing no armour.|
|`enemyProperties.minimumAttackRoll`            |`number`                       |`3`                                                                                                        |The minimum dice roll required for an `enemy` or `NPC` to successfully attack, rolls below this will fail.|
|`enemyProperties.viewDistance`                 |`number`                       |`1`                                                                                                        |**DO NOT CHANGE THIS**. This settings determines the grid distance in front of an `enemy` or `NPC` which |
|`dialogue`                                     |`object`                       |n/a                                                                                                        |Contains responses to player actions in the dialogue area.|
|`dialogue.nullElementResponse`                 |`string`                       |`"There is no response"`                                                                                   |If the player character is facing an empty Grid Location and attempts to speak, this will be displayed in the Dialogue area.|
|`dialogue.keyItemNotActive`                    |`string`                       |`"You have not got the correct active item"`                                                               |When the player character does not have the correct Key Item active to unlock the Grid Object, this will be displayed in the Dialogue area.|
|`dialogue.keyItemDestroyed`                    |`string`                       |`"You have discarded the key item as it has no more use"`                                                  |When the player character uses a Key Item successfully and the item's `destroyedOnUse` property is set to true, this will be displayed in the Dialogue area.|
|`dialogue.computerName`                        |`string`                       |`"Game"`                                                                                                   |The name given to any text in the dialogue generated by the game and not a Character or Grid Object or Area loading messages.|
|`dialogue.computerCharacterType`               |`string`                       |`"computer"`                                                                                               |The reference for the game's messages in the dialogue area, used to colour the text, for example.|
|`dialogue.areaTipsName`                        |`string`                       |`"Area tips"`                                                                                              |The name given to any text displayed in the Dialogue area loaded from the Area files.|
|`dialogue.areaTipsType`                        |`string`                       |`"area-tips"`                                                                                              |The reference for the area's loading messages in the dialogue area, used to colour the text, for example.|
|`dialogue.areaExitLocked`                      |`string`                       |`"The door is locked"`                                                                                     |When the player character attempts to open an Area Exit without the correct Key Item active, this will be displayed in the Dialogue area.|
|`dialogue.alreadyAtFullHealth`                 |`string`                       |`"You are already at full health"`                                                                         |When the player character attempts to consume a health potion but is already at full health, this will be displayed in the Dialogue area.|
|`dialogue.areaExitKeyNotActive`                |`function`                     |`(keyColour) => { return `You need a ${keyColour} key to open this door`; }`                               |When the player character attempts to open an Area Exit which requires a coloured key but doesn't have the correct Key Item active, this will be displayed in the Dialogue area.|
|`dialogue.attackSuccess`                       |`function`                     |`(damage) => { return `Your attack hits with damage: ${damage}`; }`                                        |When the player character successfully attacks an NPC or Enemy, this will be displayed in the Dialogue area.|
|`dialogue.attackFailure`                       |`string`                       |`"Your attack fails"`                                                                                      |When the player character fails to attack an NP or Enemy, this will be displayed in the Dialogue area.|
|`dialogue.targetDead`                          |`string`                       |`"You have killed "`                                                                                       |When the palyer character kills an NPC or Enemy, this will be displayed in the Dialogue area.|
|`dialogue.enemyAttacks`                        |`function`                     |`(damage, name) => { return `You were attacked by ${name}, you take ${damage} damage`; }`                  |When an NPC or Enemy successfully attacks the player character, this will be displayed in the Dialogue area.|
|`dialogue.enemyFailsAttack`                    |`function`                     |`(name) => { return `${name} failed to attack you`; }`                                                     |When an NPC or Enemy fails to attack the player character, this will be displayed in the Dialogue area.|
|`dialogue.consumedHealthPotion`                |`function`                     |`(name, healing) => { return `You have consumed a ${name}, you have been healed by ${healing} points`; }`  |When the player successfully consumes a Health Potion, this will be displayed in the Dialogue area.|
|`dialogue.consumedBuffPotion`                  |`function`                     |`(name, duration) => { return `You have consumed a ${name}, this will last for ${duration} seconds`; }`    |When the player consumes a Buff Potion, this will be displayed in the Dialogue area.|
|`dialogue.inventoryFull`                       |`string`                       |`"Your inventory is full"`                                                                                 |When the player attempts to add an item to the player character's inventory but that inventory is already full, this will be displayed in the Dialogue area.|
|`dialogue.stealAttemptFail`                    |`string`                       |`"You failed to steal from the target and you have angered them"`                                          |When the player character fails to pickpocket an NPC or Enemy, this will be displayed in the Dialogue area.|
|`volumes`                                      |`object`                       |n/a                                                                                                      |This is the default volume that |
|`volumes.music`                                |`number`                       |`0.5`                                                                                                      |The default volume for Background/Boss Music in the game. This ranges from 0 and 1 and must be in increments of 0.1.|
|`volumes.soundEffect`                          |`number`                       |`0.5`                                                                                                      |The default volume for Sound Effects in the game. This ranges from 0 and 1 and must be in increments of 0.1.|
|`gameMenu`                                     |`number`                       |n/a                                                                                                        |Information about menus outside of the main game.|
|`gameMenu.loadingText`                         |`object`                       |`"Loading Area..."`                                                                                        |The text to display when the loading screen shows while loading a new Area.|
|`gameMenu.saveSlots`                           |`object`                       |`{ 1: null, 2: null, 3: null }`                                                                            |**DO NOT CHANGE THIS** This is where the game save slots are created. They will be filled with data once a game is saved to them.|
|`gameSettings`                                 |`object`                       |n/a                                                                                                        |Default settings for the Settings in the Game Menu.|
|`gameSettings.allowInGameMenu`                 |`boolean`                      |`true`                                                                                                     |Determines if the menu button (bottom-right in the UI) is available during the game. This cannot be changed in the Settings in the Game Menu.|
|`gameSettings.showControls`                    |`boolean`                      |`true`                                                                                                     |Determines if the touch-screen controls are shown to the player by default.|
|`gameSettings.showRoomShadow`                  |`boolean`                      |`false`                                                                                                    |**NOT CURRENTLY IN USE** Determines if the room has a shadow around the inside of the walls.|
|`gameSettings.oneHandedControls`               |`boolean`                      |`true`                                                                                                     |Determines if the player can use the additional keyboard controls to control player character direction independently of their movement.|
|`gameSettings.dyslexiaFont`                    |`boolean`                      |`false`                                                                                                    |Determines if the dyslexia-friendly font is used by default.|
|`dialogueConfig`                               |`object`                       |n/a                                                                                                      |Details regarding the Dialogue area.|
|`dialogueConfig.dialogueLines`                 |`number`                       |`8`                                                                                                        |Determines the maximum number of messages are visible in the Dialogue area at any time.|


**All settings presented after these in the config file should not be altered.**