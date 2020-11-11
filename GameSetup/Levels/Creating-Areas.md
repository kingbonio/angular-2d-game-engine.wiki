# Creating An Area

## Areas

Areas make up the game's Map, each has a fixed size and can contain Objects and Characters, including the Player Character in them.

Each Area can be accessed via `AreaExit`s or when loading the game from start or from a save game.

Each Area is stored in persistent storage when accessed or opened (By opening an adjoining Door in another Area).

Each Area has its own floor tile images, `backgroundMusic` type first-entry message and `AreaElement`s, like Characters and Objects.

---

### Creating aN Area with no Objects or NPCs

We create an Area as a JavaScript object and it contains details on how the Area will generate when the Player Character enters it (Be it through an `AreaExit` or when they first load the game).

```
export default {
    room: 1,
    backgroundMusic: BackgroundMusic.gameMusic,
    floorImageFileName: "wood.png",
    areaVisited: false,
    areaLoadMessage: "This text will show when the player first enters the room, not on any successive entries",
    areaElements: [
        player,
    ] as IAreaElement[]
};
```
|Property name          |Property type              |Property example value                                             |Description                            |
|---                    |---                        |---                                                                |---                                    |
|`room`                 |`number`                   |`1`                                                                |This is the reference we use in the Creating Maps Wiki page and will be loaded if the player starts here or goes through an `AreaExit` that leads to this via the map.
|`backgroundMusic`      |`BackgroundMusic`          |`BackgroundMusic.gameMusic`                                        |This determines which music type to play when you the Player Character is in the Area (see the enum `BackgroundMusic` to see the options, available here: [BackgroundMusic](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/background-music.ts).
|`floorImageFileName`   |`string`                   |`"wood.png"`                                                       |This is the filename for the image you want to tile across the floor of the Area and will be in the folder: [Floor Style Images](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/floor-style).
|`areaVisited`          |`boolean`                  |`false`                                                            |This should normally be set to false, but determines if the `areaLoadMessage` is displayed on first entering the Area.
|`areaLoadMessage`      |`string`                   |`"This text will show when the player first enters the room..."`   |This is what is displayed in the Dialogue Area in the bottom of the game view when entering this Area for the first time. Does not show this message on successive entries to the Area.
|`areaElements`         |`Array of IAreaElement`    |[...]                                                              |This is an array of objects which will be placed in the Area when generated and will contain the `player` as listed here and other Grid Elements such as NPCs, Enemies, Internal Doors and interactive Objects. (Must satisfy the interface `IAreaElement` available here: [IAreaElement](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/interfaces/iarea-element.ts).