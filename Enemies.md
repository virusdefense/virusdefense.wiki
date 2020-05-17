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
  An integer that indicates how many lives the player loses if the enemy crosses the last line of defense.
  
Example description of an enemy.

```json
{
  "type": "enemy_a",
  "health": 10.0,
  "speed": 5.0,
  "trial_damage": 0.4,
  "cadence": 0.5,
  "health_damage": 1
}
```
