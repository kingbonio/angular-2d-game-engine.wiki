# Play Style

## Core concept

The engine was designed to be a single-player room-based action/adventure game engine, allowing designers to create rooms with varying content and implement puzzles and combat into these areas.

The view is a bird's eye view and the rooms are made up of a grid system.

---

## Areas

Each area is a fixed grid size and can be navigated by the player horizontally or vertically.

Each area can be connected to another area via an area exit, the door generated between each area can be locked, open or closed.

When the player leaves an area, the state of that area is saved and reloaded upon the player re-entering that area.

---

## Area States

Each area is stored in the browser's local storage when the player visits an area and this is loaded back in to the game when the player re-enters that area.

---

## Save Games

The player can save or load a game from three save game "slots" which are stored in the browser's local storage.

The data which is saved includes states of all visited areas and their contents, the player's inventory, equipped items, statistics and the dialogue shown in the dialogue area.

Loading a game from a save slot sets all local storage of areas to be what was stored in the save game.

---

## Characters

The characters can move vertically and horizontally, but cannot pass through objects/characters in the area.

In each location in the room's grid an object/character can be placed.

Characters can be NPCs, mild-mannered until attacked or pickpocketed and they can be Enemies, which will hunt and attack the player on sight. Each of these characters can be killed, dropping their loot if they have any.

Characters can also be pickpocketed from behind or from the side. A failure will result in the character hunting and attacking the player. Success is determined by a dice roll and the minimum requirement is set in `playerMultipliers.stealSuccessRequirement` in the game's default config.

---

## Objects

Objects can either be internal doors, lootable objects or obstructions.

Obstructions are non-interactive objects in the area. Typically these are walls

Internal doors will disappear if they are interacted with and don't require a key, or when interacted with and the player has the correct Key Item equipped to unlock it, typically a key.

Lootable objects can either be locked or unlocked, but will provide an inventory style item screen to take items from when interacted with. If they are locked, the player will require the correct Key Item equipped. They can also respond with text in a dialog box which would hint to the player which item is required to unlock the object. Typically these are chests.

---

## Items

Items can be pickpocketed from characters and taken from objects that offer it. Items can also be retrieved from lootbags, which are dropped when a character dies and they have remaining loot on them.

Items can be placed into your inventory by clicking on them, as long as the player has space in their inventory.

Equipment (weapons/armour/key items) can be equipped by clicking on them in the inventory, any items which are currently in the equipment slot will be put back into the player's inventory.

Potions will be consumed when they are clicked on in the inventory, some offering timed effects and some offering instant effects.

---

## Combat

If a character begins hunting the player, the game will transition from "free mode", to "combat mode", which is turn-based.

The player can either run away or stay and fight.

If the player escapes the character's view for more than the character's set turns to hunt, then the character will return to their `startingLocation` and go back to their `startingState`.

If the player chooses to fight the character, the player can defend against or attack the character.

If the player is defending when the character successfully attacks, the total attack damage calculation to the player will be reduced based on the modifier set in game config defaults (`battleMultipliers.guardMultiplier`)..

If the character or player's attack damage calculated is 0 or less then the attack will fail and will be considered a "miss".

If the character reaches a set minimum HP, called `lowHealthThreshold`, they will switch state to `CharacterState.afraid`. In this state they will try to escape the player and run in the opposite direction to them.

When the player kills a character the character will drop any remaining loot into a loot bag, which can be interacted with and also is passable. If the loot bag is emptied, it is removed from the area. A passable pool of blood will remain on the floor where the character died.

## Speech

Characters, enemies and NPCs will have a set response (`speechResponse`) they will give when the player attempts to speak to them. Enemies will tend to attack the player if they can see them, however, NPCs will simply respond if they are not hunting the player.

Characters will respond differently if they are asleep, responding with the text set in `sleepResponse`.
