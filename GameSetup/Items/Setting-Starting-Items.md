# Setting Starting Items

### Files referenced:
https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/initial-items/initial-inventory-items.ts

## Initial Items

When a new game is started from the beginning the player can be given a set of items (Up to the maximum capacity of their inventory).

### Adding initial items to the inventory

To add items to the inventory at the start of a new game we set the items into a JavaScript array called `initialInventoryItems`. The array can be found here: `src/app/game-config/initial-items/initial-inventory-items.ts`.

The array looks as below:

```
export const initialInventoryItems: IInventoryItem[] = [
    armour.leatherChestPiece,
    potions.smallHealthPotion,
];
```

Here you can add any type of item, `Key Item`s, `Potion`s, `Armour` or `Weapon`s. The naming convention for each of these items can be found in their respective sections of this wiki.