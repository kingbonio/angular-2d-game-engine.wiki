# Adding Sound Effects

## Sound Effects

Sound Effects are played when the Player Character or a Character Interacts with something in the Game or in their inventory.

---

### How sound effects work

There are a finite set of Sound Sffects that will play when the Player Character or Character Interacts with the Game:

|Sound Effect description  |Sound Effect name              |Example                            |Description                                                                                 
|---                       |---                            |---                                |---                                                                                         
|Walk                      |walk                           |Footsteps                          | When the Player Character moves successfully to another Grid Location.
|Slash                     |slash                          |Blade through meat sound           | When the Player Character or another Character successfully Attacks another Character or the Player Character.
|Defend Slash              |defendSlash                    |A clank of the blade on a shield   | When the Player Character or Character successfully Defends against an Attack.
|Slash Miss                |slashMiss                      |A blade whooshing through the air  | When the Player Character or Character fails an Attack attempt.
|Open Stone Door           |openStoneDoor                  |Grinding of stone on stone         | When the Player Character opens a Door blocking an Area Exit.
|Open Wooden Door          |openWoodenDoor                 |Wood creaking                      | When the Player Character opens an Internal Door.
|Open Chest                |openChest                      |Wood creaking                      | When the Player Character opens an unlocked Lootable Object.
|Rustle Bag                |rustleBag                      |Fabric moving on fabric            | When the Player Character opens a Loot Bag or successfully Pickpockets another Character.
|Move Item                 |moveItem                       |Wabric moving on fabric            | When an Item is moved from one place to another.

The references for these actions are in the enumerable object `SoundEffects`, available here: [SoundEffects](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/shared/enums/sound-effects.ts)

---

### Adding your own sound effects

The Sound Effect files should be very small files, preferably less than 20kb and should be in `.mp3` format.

Place your mp3 files in to the folder [audio/sounds](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/audio/sounds).

You will need to copy the filename of your new files and paste them into their relative section in the `sound-effects.ts` file available here: [Sound Effects References](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/audio/sound-effects.ts).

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
