# Battlefield

## Battlefield description

The battlefield is described by a two-dimensional matrix of variable size.
Each cell can take **one and only one** of the following values:

- `S`
  indicates a cell from which enemies spawn.
  These cells are also walkable.
- `P`
  indicates a cell walkable by enemies.
- `T`
  indicates a cell where you can build a defensive tower.
  These cells are not walkable even if there are no towers.
- `D`
  indicates a cell that one overtaken by an enemy inflicts damage on the player.
  These cells are also walkable.
- `-`
  indicates a non-playable cell.

Within the same level there can be multiple `S` and `D` cells.

Since the defensive towers occupy a 2x2 surface the `T` cells must be arranged in 2x2 blocks.

Example of a battlefield in text format.

```
- - P S P - - - - - - - - - - - - - - -                    
- - P P P T T - - - - - - - - - - - - -                    
- - P P P T T - - - - - - - - - - - - -                    
- T T P P P - T T - - - - - - - - - - -                    
- T T P P P P T T - - - - - - T T - - -                    
- - - - - P P P P - - T T - - T T - P P                    
- T T - - T T P P - - T T - - - P P P D                    
- T T - - T T P P P P P P P P P P P P P                    
P P P P P P P P P P P P P P P P P P T T                    
S P P P P P P P P P P P P P P P T T T T                    
P P P P P P P T T - - T T - - - T T - -                    
- T T - T T - T T - - T T - - - - - - -                    
- T T - T T - - - - - - - - - - - - - -
```
