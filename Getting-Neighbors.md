The AdjacencyRule class provides a convenient method of getting neighboring directions and/or neighboring locations of a specific coordinate, given a rule for determining what is considered adjacent.

# Code Examples
Code examples in this section show only code in the Main function. The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
```

# Methods of Determining Adjacency
The AdjacencyRule class cannot be instantiated -- instead, it provides existing static instances for the possible methods of determining adjacency.  There are 3 such instances provided:
1. AdjacencyRule.CARDINALS - This rule is effectively standard 4-way connectivity -- a location is "adjacent" to another if it is within 1 cardinal step away.  In the below image, the red grid location is the starting cell, and the blue grid locations are those that are considered adjacent by this rule:

[[images/getting_neighbors/Cardinals.PNG]]

2. AdjacencyRule.DIAGONALS - This rule considers a location "adjacent" to another if it is within one _diagonal_ step away:

[[images/getting_neighbors/Diagonals.PNG]]

3. AdjacencyRule.EIGHT_WAY - This rule is effectively standard 8-way connectivity -- a location is "adjacent" to another if it is within 1 step in any direction:

[[images/getting_neighbors/Eight_Way.PNG]]

# Getting Directions of Neighbors
AdjacencyRule instances provide a few different functions to retrieve the Directions that yield neighbors for a given location.

## DirectionsOfNeighbors
The DirectionsOfNeighbors function retrieves the directions that lead to neighbors, with any cardinal directions being returned before any diagonal directions (order UP, DOWN, LEFT, RIGHT, UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT):

```C#
// Gets All 8 directions, cardinals first, then diagonals, in order
// UP, DOWN, LEFT, RIGHT, UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT
foreach (Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighbors())
    System.Console.WriteLine(d);

// Gets 4 cardinal directions, in order UP, DOWN, LEFT, RIGHT
foreach (Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighbors())
    System.Console.WriteLine(d);

// Gets 4 diagonal directions, in order UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT
foreach (Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighbors())
    System.Console.WriteLine(d);
```

## DirectionsOfNeighborsClockwise
The DirectionsOfNeighborsClockwise function is similar to the DirectionsOfNeighbors function, but gets the directions in clockwise order.  It also allows specifying a direction to start with.  If the direction specified to start with is not a direction that yields a neighbor, the closest clockwise direction that does lead to a neighbor is the first returned:

```C#
// Yields all 8 directions, in clockwise order, starting with UP since no direction was specified
foreach(Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighborsClockwise())
    System.Console.WriteLine(d);

// Yields all 8 directions, in clockwise order, starting with LEFT
foreach(Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighborsClockwise(Direction.LEFT))
    System.Console.WriteLine(d);

// Yields the 4 cardinal directions, in clockwise order, starting with UP since no direction was specified
foreach(Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighborsClockwise())
    System.Console.WriteLine(d);

// Yields the 4 cardinal directions, in clockwise order.  The starting direction specified is
// DOWN_LEFT, but, that is not a cardinal direction -- thus the first clockwise direction will be
// used as the starting point.  Thus, the directions are returned starting at LEFT.
foreach(Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighborsClockwise(Direction.DOWN_LEFT))
    System.Console.WriteLine(d);

// Yields the 4 diagonal directions, in clockwise order, starting with UP_RIGHT since no direction was specified
foreach(Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighborsClockwise())
    System.Console.WriteLine(d);

// Yields the 4 diagonal directions, in clockwise order.  The starting direction specified is
// LEFT, but, that is not a diagonal direction -- thus the first clockwise direction will be
// used as the starting point.  Thus, the directions are returned starting at UP_LEFT.
foreach(Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighborsClockwise(Direction.LEFT))
    System.Console.WriteLine(d);
```

## DirectionsOfNeighborsCounterClockwise
The DirectionsOfNeighborsCounterClockwise is exactly like DirectionsOfNeighborsClockwise, but returns the directions in counter-clockwise order:

```C#
// Yields all 8 directions, in counter-clockwise order, starting with UP since no direction was specified
foreach(Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighborsCounterClockwise())
    System.Console.WriteLine(d);

// Yields all 8 directions, in counter-clockwise order, starting with LEFT
foreach(Direction d in AdjacencyRule.EIGHT_WAY.DirectionsOfNeighborsCounterClockwise(Direction.LEFT))
    System.Console.WriteLine(d);

// Yields the 4 cardinal directions, in counter-clockwise order, starting with UP since no direction was specified
foreach(Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighborsCounterClockwise())
    System.Console.WriteLine(d);

// Yields the 4 cardinal directions, in counter-clockwise order.  The starting direction specified is
// DOWN_LEFT, but, that is not a cardinal direction -- thus the first counter-clockwise direction will be
// used as the starting point.  Thus, the directions are returned starting at DOWN.
foreach(Direction d in AdjacencyRule.CARDINALS.DirectionsOfNeighborsCounterClockwise(Direction.DOWN_LEFT))
    System.Console.WriteLine(d);

// Yields the 4 diagonal directions, in counter-clockwise order, starting with UP_LEFT since no direction was specified
foreach(Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighborsCounterClockwise())
    System.Console.WriteLine(d);

// Yields the 4 diagonal directions, in counter-clockwise order.  The starting direction specified is
// LEFT, but, that is not a diagonal direction -- thus the first counter-clockwise direction will be
// used as the starting point.  Thus, the directions are returned starting at DOWN_LEFT.
foreach(Direction d in AdjacencyRule.DIAGONALS.DirectionsOfNeighborsCounterClockwise(Direction.LEFT))
    System.Console.WriteLine(d);
```

# Getting Locations of Neighbors
AdjacencyRule also provides functions to get the neighboring locations themselves, instead of the directions that lead to them.  These functions are exactly like the ones detailed above that return directions of neighbors, except that they take an actual position as a parameter, and instead of returning a direction leading to a neighbor, it returns the coordinate of the actual neighbor itself.

## Neighbors
The Neighbors function is akin to the DirectionOfNeighbors function, but returns the actual Coords representing neighbors instead of directions leading to neighbors.  The Neighbors function takes either a Coord representing the location to return neighbors for, or integer x and y-values indicating that position:

```C#
Coord start = Coord.Get(5, 6);

// Gets All 8 neighbors, returning ones in cardinal directions first, then
// ones in diagonal directions -- in order UP, DOWN, LEFT, RIGHT, UP_LEFT,
// UP_RIGHT, DOWN_LEFT, DOWN_RIGHT
foreach (Direction d in AdjacencyRule.EIGHT_WAY.Neighbors(start))
    System.Console.WriteLine(d);

// The neighbors function also provides an overload that works
// by taking an x and y-value, rather than a coord
foreach (Direction d in AdjacencyRule.EIGHT_WAY.Neighbors(5, 6))
    System.Console.WriteLine(d);

// Gets 4 neighbors in cardinal directions, in order UP, DOWN, LEFT, RIGHT
foreach (Direction d in AdjacencyRule.CARDINALS.Neighbors(start))
    System.Console.WriteLine(d);

// Gets 4 neighbors in diagonal directions, in order UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT
foreach (Direction d in AdjacencyRule.DIAGONALS.Neighbors(start))
    System.Console.WriteLine(d);
```

## NeighborsClockwise
The NeighborsClockwise function is similar to the DirectionsOfNeighborsClockwise function, but again takes a location as a parameter and returns the actual locations representing neighbors, rather than the directions.  Again, the location can be either a Coord or integer x and y values:

```C#
Coord start = Coord.Get(5, 6);

// Yields all 8 neighbors, in clockwise order, starting with the neighbor in
// the UP direction, since no direction was specified
foreach(Direction d in AdjacencyRule.EIGHT_WAY.NeighborsClockwise(start))
    System.Console.WriteLine(d);

// Yields all 8 neighbors, in clockwise order, starting with the neighbor in
// the LEFT direction.
foreach(Direction d in AdjacencyRule.EIGHT_WAY.NeighborsClockwise(start, Direction.LEFT))
    System.Console.WriteLine(d);

// The location in either case can also be specified using an x and y value
foreach(Direction d in AdjacencyRule.EIGHT_WAY.NeighborsClockwise(5, 6, Direction.LEFT))
    System.Console.WriteLine(d);

// Yields the 4 neighbors in cardinal directions, in clockwise order, starting
// with the neighbor in the UP direction, since no direction was specified
foreach(Direction d in AdjacencyRule.CARDINALS.NeighborsClockwise(start))
    System.Console.WriteLine(d);

// Yields the 4 neighbors in cardinal directions, in clockwise order.
// The starting direction specified is DOWN_LEFT, but, that is not a
// cardinal direction -- thus the first clockwise direction will be
// used as the starting point.  Thus, the neighbors are returned starting
// with the one in the LEFT direction.
foreach(Direction d in AdjacencyRule.CARDINALS.NeighborsClockwise(start, Direction.DOWN_LEFT))
    System.Console.WriteLine(d);

// Yields the 4 neighbors in diagonal directions, in clockwise order,
// starting with the neighbor in the UP_RIGHT direction, since no direction
// was specified.
foreach(Direction d in AdjacencyRule.DIAGONALS.NeighborsClockwise(start))
    System.Console.WriteLine(d);

// Yields the 4 neighbors in diagonal directions, in clockwise order.  The
// starting direction specified is LEFT, but, that is not a diagonal direction --
// thus the first clockwise direction will be used as the starting point.  Thus,
// the neighbors are returned starting with the one in the UP_LEFT direction.
foreach(Direction d in AdjacencyRule.DIAGONALS.NeighborsClockwise(start, Direction.LEFT))
    System.Console.WriteLine(d);
```