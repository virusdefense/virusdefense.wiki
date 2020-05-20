# Enemies

## Parameters

- **Type**:
  a string indicating the enemy's type.
- **Health**:
  a float indicating the initial health of the enemy.
- **Speed**:
  a float indicating the speed of the enemy.
- **Trial damage**:
  a float indicating the amount of damage inflicted by the enemy.
- **Cadence**:
  a float indicating the interval, in seconds, between attacks.
- **Health damage**:
  an integer that indicates how many lives the player loses if the enemy crosses the last line of defense.
- **Coins**:
  an integer describing the number of coins drop by the enemy.
  
Example description of an enemy.

```json
{
  "type": "enemy_a",
  "health": 10.0,
  "speed": 5.0,
  "trial_damage": 0.4,
  "cadence": 0.5,
  "health_damage": 1,
  "coins": 1
}
```

## Rules of engagement

The enemy must attack the nearest warrior not yet engaged in a duel.
In case there are no unengaged warriors, the enemy must continue the route.

Once an warrior has been engaged, the enemy can't continue on his route until the duel ends.
