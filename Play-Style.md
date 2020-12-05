# Play Style

## Core Concept

The engine was designed to be a single-player room-based action/adventure game engine, allowing designers to create Areas with varying content and implement puzzles and combat into these Areas.

The view is a bird's eye view and the Areas are made up of a grid system.

---

## Areas

Each Area is a fixed grid size and can be navigated by the Player Character horizontally or vertically.

Each Area can be connected to another Area via an Area Exit, the Door generated between each Area can be locked, open or closed.

When the Player Character leaves an Area, the state of that Area is saved and reloaded upon the Player Character re-entering that Area.

---

## Area States

Each Area is stored in the browser's local storage when the Player Character visits an Area and this is loaded back in to the Game when the Player Character re-enters that Area.

---

## Save Games

The Player can save or load a game from three save game "slots" which are stored in the browser's local storage.

The data which is saved includes states of all visited Areas and their contents, the Player Character's inventory, equipped Items, statistics and the Dialogue shown in the Dialogue Area.

Loading a game from a save slot sets all local storage of Areas to be what was stored in the save game.

---

## Characters

The Characters can move vertically and horizontally, but cannot pass through Objects/Characters in the Area.

In each Grid Location in the Area's grid an Object/Character can be placed.

Characters can be NPCs, mild-mannered until Attacked or Pickpocketed and they can be Enemies, which will hunt and Attack the Player Character on sight. Each of these Characters can be killed, dropping their Loot if they have any.

Characters can also be Pickpocketed from behind or from the side. A failure will result in the Character hunting and Attacking the Player Character. Success is determined by a dice roll and the minimum requirement is set in `playerMultipliers.stealSuccessRequirement` in the Game's default config.

---

## Objects

Objects can either be Internal Doors, Lootable Objects or Obstructions.

Obstructions are non-interactive Objects in the Area. Typically these are walls.

When the Player Character Interacts with an Internal Door and either has the correct Key Item, or the Door doesn't need one, the door will disappear from the Area.

Lootable Objects can either be locked or unlocked, but will provide an Inventory style Item screen to take Items from when interacted with. If they are locked, the Player Character will require the correct Key Item equipped. They can also respond with text in a dialog box which would hint to the Player which item is required to unlock the Object. Typically these are chests.

---

## Items

Items can be Pickpocketed from Characters and taken from Objects that offer it. Items can also be retrieved from Loot Bags, which are dropped when a Character dies and they have remaining Loot on them.

Items can be placed into the Inventory by clicking on them, as long as the Player Character has space in their Inventory.

Equipment (Weapons/Armour/Key Items) can be equipped by clicking on them in the Inventory, any Items which are currently in the Equipment slot will be put back into the Player Character's Inventory.

Potions will be consumed when they are clicked on in the Inventory, some offering timed effects and some offering instant effects.

---

## Combat

If a Character begins hunting the Player Character, the game will transition from "Free Mode", to "Combat Mode", which is turn-based.

The Player Character can either run away or stay and fight.

If the Player Character escapes the Character's view for more than the Character's set turns to hunt, then the Character will return to their `startingLocation` and go back to their `startingState`.

If the Player Character chooses to fight the Character, the Player Character can Defend against or Attack the Character.

If the Player Character is Defending when the Character successfully Attacks, the total Attack damage calculation to the Player Character will be reduced based on the modifier set in game config defaults (`battleMultipliers.guardMultiplier`)..

If the Character or Player Character's Attack damage calculated is 0 or less then the Attack will fail and will be considered a "miss".

If the Character reaches a set minimum HP, called `lowHealthThreshold`, they will switch State to `CharacterState.afraid`. In this State they will try to escape the Player Character and run in the opposite Direction to them.

When the Player Character kills a Character the Character will drop any remaining Loot into a Loot Bag, which can be Interacted with and also is passable. If the Loot Bag is emptied, it is removed from the Area. A passable pool of blood will remain on the floor where the Character died.

---

## Speech

Characters, Enemies and NPCs will have a set response (`speechResponse`) they will give when the Player Character attempts to Speak to them. Enemies will tend to Attack the Player Character if they can see them, however, NPCs will simply respond if they are not hunting the Player Character.

Characters will respond differently if they are asleep, responding with the text set in `sleepResponse`.

---

## Game End

To initiate the Game-completing pop-up the Player Character must pick up a Key Item which has the property `gameEndTrigger` set to `true`.

The message to display in the pop up can be set in the game config defaults file, under `gameEndMessage`.

If the Player Character dies (Goes below 1 HP) then a pop-up will appear with a message offering the Player to restart the Game. 

You can set the message the Player receives in the game config defaults file under `deadMessage`.
