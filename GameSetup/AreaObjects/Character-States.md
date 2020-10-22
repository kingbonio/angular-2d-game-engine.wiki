# Character States

NPCs and Enemies can have one of a set of `CharacterState`s at any time 

### Available states

```
    wandering,
    patrolling,
    hunting,
    afraid,
    returningToPosition,
    asleep,
    still,
    dead,
    walkingPath,
```

Enemies currently have a view area of 1 location ahead, i.e. the 3 locations in front; diagonally forward-left, diagonally forward-right and straight in front of them. If the player steps into one of these locations and the enemy is not asleep the enemy will switch into hunting mode and hunt the player until it has lost sight of the player for a set amount of turns.