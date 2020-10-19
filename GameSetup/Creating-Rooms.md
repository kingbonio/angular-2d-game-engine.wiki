# Creating A Room

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/areas/1.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/background-music.ts
https://github.com/kingbonio/angular-rpg-game-engine/tree/master/src/assets/images/floor-style/
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/interfaces/iarea-element.ts

---

### Creating a room with no objects or NPCs

We create a room (area) as a JavaScript object and it contains details on how the room will generate when the player enters it (Be it through an `AreaExit` or when they first load the game).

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

* `room` <- This is the reference we use in the Creating Maps Wiki page, should always be a number and will be loaded if the player starts here or goes through an `AreaExit` that leads to this via the map.
* `backgroundMusic` <- This determines which music type to play when you the player is in the room (see the enum `BackgroundMusic` to see the options, available here: https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/background-music.ts).
* `floorImageFileName` <- This is the filename for the image you want to tile across the floor of the room and will be in the folder: https://github.com/kingbonio/angular-rpg-game-engine/tree/master/src/assets/images/floor-style.
* `areaVisited` <- This should normally be set to false, but determines if the `areaLoadMessage` is displayed on first entering the room.
* `areaLoadMessage` <- This is what is displayed in the dialogue area in the bottom of the game view when entering this area for the first time. Does not show this message on successive entries to the room.
* `areaElements` <- This is an array of objects which will be placed in the area when generated and will contain the `player` as listed here and other objects such as NPCs, enemies, internal doors and interactive objects. Visit "Adding Objects To Rooms" to learn how to fill in this array. (Must satisfy the interface `IAreaElement` available here: https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game/area/interfaces/iarea-element.ts