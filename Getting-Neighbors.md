The AdjacencyRule class provides a convenient method of getting neighboring directions and/or neighboring locations of a specific coordinate, given a rule for determining what is considered adjacent.

# Code Examples
Code examples in this section show only code in the Main function. The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
```

# Methods of Determining Adjacency
The AdjacencyRule class cannot be instantiated -- instead, it provides existing static instances for the possible methods of determining adjacency.  There are 3 such instances provided:
1. AdjacencyRule.CARDINALS - This rule is effectively standard 4-way connectivity -- a location is "adjacent" to another if it is within 1 cardinal step away:
TODO: Diagram
2. AdjacencyRule.DIAGONALS - This rule considers a location "adjacent" to another if it is within one _diagonal_ step away:
TODO: Diagram
3. AdjacencyRule.EIGHT_WAY - This rule is effectively standard 8-way connectivity -- a location is "adjacent" to another if it is within 1 step in any direction:
TODO: Diagram

# Getting Directions of Neighbors
AdjacencyRule instances provide a few different functions to retrieve the Directions that yield neighbors for a given location.

## DirectionsOfNeighbors
This functions retrieves the directions that lead to neighbors, with any cardinal directions being returned before any diagonal directions(order UP, DOWN, LEFT, RIGHT, UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT:

```C#
// Gets All 8 directions, cardinals first, then diagonals
foreach (Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighbors())
    System.Console.WriteLine(d);

// Gets 4 Cardinal directions, in order UP, DOWN, LEFT, RIGHT
foreach (Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighbors())
    System.Console.WriteLine(d);

foreach (Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighbors())
    System.Console.WriteLine(d);
```