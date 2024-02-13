## Summary

This day is primarily a parsing problem, separating each game into a round of sets of cubes. The basic data structure can be represented as

```
Game:
    id: int
    rounds: list[Cubes]

Cubes:
    red: int
    green: int
    blue: int
```

Each `Game` has an ID and a list of cube tuples representing the number of cubes in a round.

### Part 1

A helper method in the `Cubes` data structure can be implemented to make comparisons between a bag of `Cubes(12, 13, 14)`. Specifically, the `Cubes.compare_ge(self, other)` method compares each color and returns whether or not the number of cubes in `self` is greater than their corresponding number of cubes in `other`. This can be used in the context of the bag, since a game is only possible if the bag is greater than or equal to all rounds. Finally, collating the IDs of all valid games is a sum operation.

### Part 2

Another helper method `Cubes.max(self, other)` returns the element-wise maximum of each color cube. In other words, it returns the minimum bag that would satisfy both rounds. If we start with a bag of `Cubes(0, 0, 0)` and iteratively update it with the `max` operation, the resulting bag will be the minimum bag for the game. Then, we can find the power through multiplication and collate with a sum operation.
