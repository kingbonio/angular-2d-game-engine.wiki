# Adding Images

## Images

We store images in the [assets/images](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images) directory and these can be edited or added to, depending on the type.

---

### Animations

**You cannot add new images to this directory, only existing images may be altered.**

In the `assets/images/animation` directory you will find image files which are used to display animations for Character actions, for example.

The animations are details below:

|File name              |Description
|---                    |---        
|`guard.svg`            |When the Player Character defends, an animation with this image will display above the Player Character.
|`receive-attack.svg`   |When a Character, including the Player Character, successfully attacks another Character this image will display above the receiving Character.
|`slash.svg`            |When a Character performs an attack this image will be animated above that Character.

The images in here must be of dimensions `80x80` and be of format `.svg`.

---

### Area Exits

**You cannot add new images to this directory, only existing images may be altered.**

In the `assets/images/area-exits` directory you will find image files which are used to display the double doors that connect Areas.

The door images are designed to have some area of transparency, which is used to show the colour Key that is needed to unlock the door.

The images in here must be of dimensions `40x10`, must contain some transparency and be of format `.png`.

---

### Character States

**You cannot add new images to this directory, only existing images may be altered.**

These match against the details found in [Character States](https://github.com/kingbonio/angular-rpg-game-engine/wiki/Character-States) and represent the Character State of the Character.

The images will display in the bottom-right of the Character's image on screen.

|File name              |Character State
|---                    |---        
|`afraid.svg`           |`CharacterState.afraid`
|`asleep.svg`           |`CharacterState.asleep`
|`hunting.svg`          |`CharacterState.hunting`
|`patrolling.svg`       |`CharacterState.patrolling`
|`returning.svg`        |`CharacterState.returningToPosition`
|`still.svg`            |`CharacterState.still`
|`walking.svg`          |`CharacterState.walkingPath`
|`wandering.svg`        |`CharacterState.wandering`

---

### Elements

**You can add or remove any images you wish in this directory, any Grid Elements you create will need their relevant image file name in their `imageFileName` property**

In the `assets/images/elements` directory is stored images for each Grid Element, such as Characters, Obstructions and Internal Doors, which can all have their own image, the images for these go into this directory.

The images in here must be of dimensions `80x80` and be of format `.png`.

---

### Floor Style

**You can add or remove any images you wish in this directory, any Areas you create will need their relevant image file name in their `floorImageFileName` property**

In the `assets/images/floor-style` directory is stored images used to tile along the floor of each Area. Each Area can have their own Floor Style.

The images in here must be of dimensions `80x80` and be of format `.png`.

---

### Ground Effects

**You cannot add new images to this directory, only existing images may be altered.**

In the `assets/images/ground-effects` directory is stored images which will be used for displaying images on the floor which can be walked over by any Character.

The `blood.png` file is displayed on a Grid Location where an Enemy or NPC has been killed.

The `loot-bag.png` file is displayed on a Grid Location where an Enemy or NPC has been killed and has dropped any remaining loot. Once the loot is emptied from this bag, the image will be removed.

The images in here must be of dimensions `80x80` and be of format `.png`.

---

### Icons

**You cannot add new images to this directory, only existing images may be altered.**

In the `assets/images/icons` directory is stored images which are used for the touch-screen controls.

The images for buttons must be of dimensions `53x53` and be of format `.svg`.

The image `arrow.svg` must be of dimensions `48x48` and be of format `.svg`.

---

### Save Icon

**You cannot add new images to this directory, only existing images may be altered.**

In the `assets/images/save-icon` directory is stored the image displayed when showing Saved Games in the Menu.

The `save.png` image must be of dimensions `80x80` and be of format `.png`.

---

### Items

**You can add or remove any images you wish in this directory, any Items you create will need their relevant image file name in their `imageFileName` property**

In the `assets/images/items` directory you will find directories for each type of item. Each `ItemClass` has its own directory here, for example, `ItemClass.weapon` type items are stored in [assets/images/items/weapon](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/assets/images/items/weapon).

The images in here must be of dimensions `40x40` and be of format `.png`.


