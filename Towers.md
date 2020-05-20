# Towers

## Towers type

The game provides two main types of defensive towers:

- Ground attack:
  these towers allow you to create *soldiers* for field combat.
- Air attack:
  these towers allow you to hit enemies from above.
  - Light: targets a single enemy.
  - Heavy: targets a portion of the battlefield and inflicts damage on everyone, and **only**, the enemies in that portion of the field.

### Ground attack parameters

- **Price**:
  an integer that indicates the cost of building the tower.
- **Warriors type**:
  indicates the type of warrior produced by the tower.
- **Warriors number**:
  an integer indicating maximum number of warriors that can be managed simultaneously by the tower.
- **Training time**:
  an float indicating, in seconds, the time needed to form a new warrior.

Example description of an ground attack tower.

```json
{
  "price": 100,
  "warriors_type": "type_a",
  "warriors_number": 3,
  "training_time": 3.5
}
```

### Air attack parameters

- **Price**: 
  an integer that indicates the cost of building the tower.
- **Range**: 
  unit of measurement of the range to be defined.
- **Cadence**:
  a float indicating the interval between attacks.
- **Damage**:
  a float indicating the amount of damage inflicted to the enemy.
- **Shooters number**:
  an integer specifying the number of shooters in the tower.
- **Stroke range** [only heavy]:
  unit of measurement of the stroke range to be defined.

Example description of an air attack tower.

```json
{
  "price": 130,
  "range": TODO,
  "cadence": 0.7,
  "damage": 1.2,
  "shooters_number": 2
}
```

