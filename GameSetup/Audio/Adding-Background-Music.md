# Adding Background Music

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/audio/background-music.ts
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/audio/music

---

## Background Music

Background music is set to determine the music playing in the background of each room.

When you enter a room with a different type of music to the previous room, the new music will play, otherwise the music will continue.

Music files which are added will be looped until the music changes.

There are two types of background music in the engine currently, "game music" and "boss music". These can be used however you wish.

---

### Adding background music to your game

When creating a room (see Creating Rooms) you will have the option to set the music for this room, this will be a item from the enumerable object `BackgroundMusic`.

e.g.
```
    backgroundMusic: BackgroundMusic.gameMusic,
```

Each room must have one of the background music options set in this way.

---

### Adding your own background music

The background music files should be a very small file, preferably less than 2mb and should be in `.mp3` format.

Place your mp3 file in to the folder `/src/assets/audio/music`.

You will need to copy the filename of your new file and paste it into the section you wish to use it on in the `background-music.ts` file available here: `src/app/game-config/audio/background-music.ts`.

Your new filename will appear like so:

```
export const backgroundMusic = {
    gameMusic: "assets/audio/music/YourGameMusicFilenameHere.mp3",
    bossMusic: "assets/audio/music/YourBossMusicFilenameHere.mp3",
};
```


