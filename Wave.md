# Wave

The waves of a leve are described by a text file.
Each spawn point has its own spawn file.

The waves are composable so each wave can contains other waves.

## Leaf wave

A leaf wave contains an unspecified number of pairs *enemy type*, *number of enemy*.
A leaf wave starts with an integer which represents the starting time e ends with an integer which represents the ending time.


Below is reported an example of leaf wave.

```
2
  A 5
  B 3
10
```

This wave starts at time 2 and ends at time 10.
This wave contains five enemies of tipe ***A*** and three enemies of type ***B***.

Enemies are constantly generated within the time interval, so each 1.6 *((10-2)/5)* seconds spawn a type *A* enemy and every 2.6 *((10-2)/3)* seconds a enemy of type *B*.

White spaces are useful only for man, the parser ignores them.

## Compose wave

A compose wave is made up by other waves, both simple and composed.

A compose wave begins with a starting time, but this information is ignored by the parser since what matters is the starting time of the leaf wave.
A compose wave ends with a '-' character.

The example below describes tow waves.
The first one is a compose wave made up by a leaf wave and an other compose wave; the second one is a leaf wave.

```
2
  2
    A 2
    B 2
  5
  10
    10
      A 2
    12
    14
      A 3
    15
  -
-
30
  A 2
  B 2
  C 20
40
```

The parser interprets the file as a compose wave.
