# Setting Starting Items

## Initial Items

When a new game is started from the beginning the Player Character can be given a set of Items (Up to the maximum capacity of their Inventory).

### Adding initial Items to the Inventory

To add Items to the Inventory at the start of a new game we set the Items into a JavaScript array called `initialInventoryItems`. The array can be found here: [Initial Inventory Items](https://github.com/kingbonio/angular-rpg-game-engine/blob/master/src/app/game-config/initial-items/initial-inventory-items.ts).

The array looks as below:

```
export const initialInventoryItems: IInventoryItem[] = [
    armour.leatherChestPiece,
    potions.smallHealthPotion,
];
```

Here you can add any type of Item, `Key Item`s, `Potion`s, `Armour` or `Weapon`s. The naming convention for each of these items can be found in their respective sections of this wiki.