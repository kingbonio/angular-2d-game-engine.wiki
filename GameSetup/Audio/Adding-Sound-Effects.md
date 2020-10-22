# Adding Sound Effects

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/audio/sound-effects.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/audio/sounds
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/audio/sounds

---

## Sound Effects

Sound effects are played when the player or a character interacts with something in the game or in their inventory.

---

### How sound effects work

There are a finite set of sound effects that will play when the player interacts with the game:

* Walk => When the player moves successfully to another location (Typicaly footsteps)
* Slash => When the player or another character successfully attacks another character or the player (Typically blade through meat sound)
* Defend Slash => When the player or character successfully defends against an attack (Typically a clank of the blade on a shield)
* Slash Miss => When the player or character fails an attack attempt (Typically a blade whooshing through the air)
* Open Stone Door => When the player opens a door out of a room (Typically grinding of stone on stone)
* Open Wooden Door => When the player opens an internal door (Typically wood creaking)
* Open Chest => When the player opens an unlocked chest (Typically wood creaking)
* Rustle Bag => When the player opens a loot bag or successfully pickpockets another character (Typically fabric moving on fabric)
* Move Item => When an item is moved from one place to another (Typically fabric moving on fabric)

The references for these actions are in the enumerable object `SoundEffects`, available here: `src/app/shared/enums/sound-effects.ts`

---

### Adding your own sound effects

The sound effect files should be very small files, preferably less than 20kb and should be in `.mp3` format.

Place your mp3 files in to the folder `/src/assets/audio/sounds`.

You will need to copy the filename of your new files and paste them into their relative section in the `sound-effects.ts` file available here: `src/app/game-config/audio/sound-effects.ts`.

Your new filenames will appear like so:

```
export const soundEffects = {
    walk: "assets/audio/sounds/398781__anthousai__footsteps-wood-stairs-02-170t.mp3",
    slash: "assets/audio/sounds/35213__abyssmal__slashkut.mp3",
    defendSlash: "assets/audio/sounds/334169__loudernoises__sword-clash.mp3",
    slashMiss: "assets/audio/sounds/209085__lukesharples__sword-swipe1.mp3",
    openStoneDoor: "assets/audio/sounds/31769__slanesh__porte-pierre-2.mp3",
    openWoodenDoor: "assets/audio/sounds/431117__inspectorj__door-front-opening-a.mp3",
    openChest: "assets/audio/sounds/422975__dkiller2204__sfxwoodenobjectopen.mp3",
    rustleBag: "assets/audio/sounds/429080__leonelmail__shirt-clothing-movement.mp3",
    moveItem: "assets/audio/sounds/429080__leonelmail__shirt-clothing-movement-2.mp3",
};
```
