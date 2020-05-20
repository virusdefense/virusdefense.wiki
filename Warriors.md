# Warriors

Warriors are produced by the [ground attacks towers](https://github.com/virusdefense/virusdefense/wiki/Towers).
Warriors cannot move hovering in the battlefield, but must always be in the vicinity of the point of spawn.

## Warriors parameters

- **Type**:
  a string indicating the warrior's type.
- **Health**:
   a float indicating the health of the warrior.
- **Trial damage**: 
  a float indicating the amount of damage inflicted by the warrior.
- **Cadence**: 
  a float indicating the interval, in seconds, between attacks.
- **Range**:
  a float indicating the maximum distance from the point of spawn.

Example description of an warrior.

```json
{
  "type": "type_a",
  "health": 5.0,
  "trial_damage": 0.75,
  "cadence": 0.75,
  "range": 4.0
}
```

## Rules of engagement

The warrior must attack the nearest enemy not yet engaged in a duel.
In case there are no unengaged enemies in the warrior's range of action, the warrior can attack an enemy already engaged by another warrior.

Once an enemy has been engaged, the warrior can no longer change opponents unless the duel ends.
