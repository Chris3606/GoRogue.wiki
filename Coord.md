The Coord class, along with [Direction](https://github.com/Chris3606/GoRogue/wiki/Direction), provides a convenient system for dealing with grid positions.

## Table of Contents
- [Code Examples](#code-examples)
- [Creating a Coord](#creating-a-coord)
    - [Why the Get Function?](#why-the-get-function)
- [Operations on Coords](#operations-on-coords)
- [Hashing Support](#hashing-support)
- [Getting Neighboring Locations](#getting-neighboring-locations)
    - [Order of Returned Values](#order-of-returned-values)
    - [Neighbors Functions](#neighbors-functions)
    - [AllNeighbors Functions](#allneighbors-functions)
    - [CardinalNeighbors Functions](#cardinalneighbors-functions)
- [Translating Coords to 1D-Array Indices](#translating-coords-to-1d-array-indices)
- [Utility](#utility)
    - [Calculating Midpoint](#calculating-midpoint)
    - [Comparing Euclidean Distances Quickly](#comparing-euclidean-distances-quickly)


# Code Examples
Code examples in this section show only code in the Main function.  The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
using System.Collections.Generic;
```

# Creating a Coord
Coord instances cannot be created using a constructor and instances cannot be modified -- instead, call the Get function:

```C#
// Gets coord representing position with x-value 2, and y-value 5
Coord c1 = Coord.Get(2, 5)
// They also provide overloaded ToString operators - prints (2, 5)
System.Console.WriteLine(c1);
```

Or, if you already have a Coord instance, you can use its Translate function to retrieve a new Coord with the given dx and dy difference:

```C#
Coord c1 = Coord.Get(2, 5);
c1 = c1.Translate(1, 2);

System.Console.WriteLine(c1); // Prints (3, 7)
```

## Why the Get Function?
Why force the use of read-only coordinates and a Get function, compared to a constructor?  Simply put, because in garbage-collected languages such as C#, memory allocation is expensive.  In an algorithm where Coords are instantiated often, this can produce substantially slower code just due to allocation/deallocation overhead.  While making Coord a C# struct would solve this problem, structs are non-nullable (value-types) and thus can produce odd interactions that can complicate code.

Instead, to solve the problem of expensive memory allocations, the Coord class has a pre-allocated pool of Coord instances representing each position from (-3, -3) to (255, 255) (coordinates most commonly used in 2D games).  If the coordinate requested is within this range, the Get function returns the pre-allocated instance (avoiding memory allocation).  Otherwise, it returns a new instance.  Thus, retrieving Coords in the specified range is much faster than it could otherwise be.

# Operations on Coords
While a given Coord instance can't be modified, there are numerous operations provided that return new Coord instances.

They can be added to or subtracted from each other as if a Coord was a 2D Vector:

```C#
Coord c1 = Coord.Get(2, 5);
Coord c2 = Coord.Get(4, 1);

System.Console.WriteLine(c1 + c2); // Prints (6, 6)
System.Console.WriteLine(c2 - c1); // Prints (2, -4)
```

Or, Coords can have constants added to/subtracted from them:
```C#
Coord c1 = Coord.Get(2, 5);
c1 = c1 + 2; // Adds 2 to both the x and y values of c1
System.Console.WriteLine(c1); // Prints (4, 7)
c1 = c1 - 2; // Subtracts 2 from both the x and y values of c1
System.Console.WriteLine(c1); // Prints (2, 5)
```

Coords can also be scaled by constants:
```C#
Coord c1 = Coord.Get(2, 5);

c1 = c1 * 2; // Multiplies x and y value of c1 by 2
System.Console.WriteLine(c1); // Prints (4, 10)

// Divides x and y value of c1 by 3.  The resulting values are not integers, so results are rounded
// to the nearest integer
c1 = c1 / 3;
System.Console.WriteLine(c1); // Prints (1, 3)

// Coords can also be scaled by non-integer constants -- like before, results are rounded to the nearest integer.
c1 = c1 * 2.5;
System.Console.WriteLine(c1); // Prints (3, 8)
c1 = c1 / 2.5;
System.Console.WriteLine(c1); // Prints (1, 3)
```

Coords can also be compared by-value, and are considered equal if and only if the X and Y values are equal:

```C#
Coord c1 = Coord.Get(-5, -6);
Coord c2 = Coord.Get(-5, -6);
Coord c3 = Coord.Get(1, 2);

System.Console.WriteLine(c1 == c2); // Prints True
System.Console.WriteLine(c1 == c3); // Prints False

System.Console.WriteLine(c1.Equals(c2)); // Equivalent to c1 == c2; prints True
```
# Hashing Support
Coord also provides an efficient hashing function via the GetHashCode function.  The hashing function it uses produces an exceptionally low collision rate when we only consider Coords between (-3, -3) and (255, 255), and still a reasonably low collision rate outside that range.  This allows Coords to function very efficiently as keys in dictionaries and other hash-based data structures:
```C#
Coord c1 = Coord.Get(1, 2);
// Coords can be used efficiently as keys for Dictionary and similar hashing-based data structures
// out of the box
Dictionary<Coord, int> myDictionaryOfCoords = new Dictionary<Coord, int>();
myDictionaryOfCoords[c1] = 1;
System.Console.WriteLine(myDictionaryOfCoords[c1]); // Prints 1
```

# Getting Neighboring Locations
The Coord class offers numerous functions to get the neighboring locations (adjacent cells) of a given Coord.  What cells are considered adjacent depend on the Distance (or Radius) instance we pass to the function:

[TODO: INSERT DIAGRAM OF NEIGHBORS]

## Order of Returned Values
The order in which the functions return values are defined in terms of Directions.  For example, if a function is specified as returning neighbors in order UP, DOWN, LEFT, RIGHT, this indicates that the first Coord returned is the location for the neighbor in the Direction.UP direction, the second is the location for the neighbor in the Direction.DOWN direction, and so forth.  Thus, note that the exact order of returned coordinates of a given location is dependent upon the setting of the Direction.YIncreasesUpwards flag (since it changes whether Direction.UP and Direction.DOWN have a positive or negative y-component).  See [Direction](https://github.com/Chris3606/GoRogue/wiki/Direction) documentation for details on the Direction.YIncreasesUpwards flag and its effects.

## Neighbors Functions
The Neighbors function returns all neighboring locations.  They are effectively a combination of the [AllNeighbors Functions](#allneighbors-functions) and [CardinalNeighbors Functions](#cardinalneighbors-functions) discussed below, where the Distance or Radius instance passed in acts as a selector to determine which function is used:

```C#
Coord start = Coord.Get(5, 10);

// Outputs the 4 cardinal neighbors (since Manhattan-based connectivity is 4-way);
foreach (Coord neighbor in Coord.Neighbors(start, Distance.MANHATTAN))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine(); // Blank line for formatting

// We can also specify a radius shape used to determine connectivity.  DIAMOND/OCTAHEDRON
// radius shapes imply Manhattan-based connectivity, thus this code also prints the same 4
// cardinal neighbors as the above example.
System.Console.WriteLine("Same, but specifying a radius to determine connectivity:");
foreach (Coord neighbor in Coord.Neighbors(5, 10, Radius.DIAMOND))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();

// Outputs all 8 neighbors (since Chebyshev-based connectivity is 8-way)
System.Console.WriteLine("All other distance types and radius shapes return 8 directions:")
foreach (Coord neighbor in Coord.Neighbors(5, 10, Distance.CHEBYSHEV))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();
```

In the case that only 4 neighbors are being returned, the order of the returned neighbors by direction is UP, DOWN, LEFT, RIGHT.  In the case that 8 neighbors are being returned, the order is UP, DOWN, LEFT, RIGHT, UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT.

The NeighborsClockwise function takes the same parameters and performs a similar function, but returns the neighbors in clockwise order, starting with the neighbor in the direction specified (or the UP direction if null is specified):

```C#
Coord start = Coord.Get(5, 10);

// Outputs the 4 cardinal neighbors (since Manhattan-based connectivity is 4-way),
// starting with the neighbor in the UP direction:
foreach (Coord neighbor in Coord.NeighborsClockwise(start, Distance.MANHATTAN))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();

// Outputs all 8 neighbors (since Chebyshev-based connectivity is 8-way),
// starting with the neighbor in the DOWN direction
foreach (Coord neighbor in Coord.NeighborsClockwise(start, Distance.CHEBYSHEV, Direction.DOWN))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();

// Outputs only the 4 cardinal neighbors.  The starting direction specified is a diagonal,
// so the actual starting direction is the next clockwise cardinal direction (RIGHT).
foreach (Coord neighbor in Coord.NeighborsClockwise(start, Distance.MANHATTAN, UP_RIGHT))
    System.Console.Write(neighbor + ",");
```

The NeighborsCounterClockwise function is the same as the NeighborsClockwise function, but returns the directions in counter-clockwise order:

```C#
Coord start = Coord.Get(5, 10);

// Similar to NeighborsClockwise, outputs only the 4 cardinal neighbors.
// The starting direction specified is a diagonal, so the actual starting
// direction is the next counter-clockwise cardinal direction (UP).
foreach (Coord neighbor in Coord.NeighborsCounterClockwise(start, Distance.MANHATTAN, UP_RIGHT))
    System.Console.Write(neighbor + ",");
```

## AllNeighbors Functions
The AllNeighbors, AllNeighborsClockwise, and AllNeighborsCounterClockwise functions are the same as the Neighbors, NeighborsClockwise, and NeighborsCounterClockwise functions, except that they do not take a distance calculation to determine adjacency.  Instead, they simply return all 8 neighbors:

```C#
Coord start = Coord.Get(5, 10);

// Returns all 8 neighbors, in direction-based order UP, DOWN, LEFT, RIGHT,
// UP_LEFT, UP_RIGHT, DOWN_LEFT, DOWN_RIGHT
foreach (Coord neighbor in Coord.AllNeighbors(start))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();

// Returns all 8 neighbors, in clockwise order, starting with the neighbor
// in the LEFT direction
foreach (Coord neighbor in Coord.AllNeighborsClockwise(start, LEFT))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();

// Returns all 8 neighbors, in counter-clockwise order, starting with the neighbor
// in the LEFT direction
foreach (Coord neighbor in Coord.AllNeighborsCounterClockwise(start, LEFT))
    System.Console.Write(neighbor + ",");
System.Console.WriteLine();
```

## CardinalNeighbors Functions
TODO: document these functions

# Translating Coords to 1D-Array Indices
When a 1D array or index representing 2D space is necessary (which is performed because it often results in better performance), Coord provides a convenient set of functions to translate Coords to 1D indices and back.  The ToIndex function takes the width of the array, and produces the 1-dimensional array index representing that location.  For convenience, a static function is also provided to allow retrieval of such an index without a Coord index:

```C#
int width2D = 5;
int height2D = 4;

Coord c1 = Coord.Get(1, 2);
// This array represents a 2D with (width, height) of (width2D, height2D)
bool[] myArray = new bool[width2D * height2D];

// Index in the 1D array above representing the location c1
int indexForCoord = c1.ToIndex(width2D);
// Another way to get the same index, just without using a Coord instance
int indexForCoord2 = Coord.ToIndex(1, 2, width2D);
System.Console.WriteLine(indexForCoord == indexForCoord2); // Prints true

myArray[indexForCoord] = true;
System.Console.WriteLine(myArray[indexForCoord]); // Prints true
```

Various functions are also provided to extract the Coord, or x and y values individually, from an index:

```C#
readonly int WIDTH = 5;
readonly int HEIGHT = 4;

// Get 1D index for (1, 2), assuming 2D width of WIDTH
int indexForPosition = Coord.ToIndex(1, 2, WIDTH);

// Get Coord for index, assuming it was created using width WIDTH
Coord c1 = Coord.ToCoord(indexForPosition, WIDTH);
System.Console.WriteLine(c1); // Prints (1, 2)

// Get only the x-value of Coord represented by the index
int xValue = Coord.ToXValue(indexForPosition, WIDTH);
// Get only the y-value of Coord represented by the index
int yValue = Coord.ToYValue(indexForPosition, WIDTH);
System.Console.WriteLine(yValue); // Prints 2
```

# Utility
The Coord also offers a number of utility functions to assist with common distance-related functions.

## Calculating Midpoint
The Midpoint function implements the midpoint calculation, rounding the x and y values of the resulting point to the nearest integer:

```C#
Coord c1 = Coord.Get(1, 2);
Coord c2 = Coord.Get(4, 5);

Coord midpoint = Coord.Midpoint(c1, c2);
System.Console.WriteLine(midpoint); // Prints (3, 4)
```

## Comparing Euclidean Distances Quickly
The EuclideanDistanceMagnitude function is useful when comparing Euclidean distances.  Given two positions, instead of producing standard Euclidean distance, i.e. `sqrt((x2 - x1)^2 + (y2 - y1)^2)`, it instead produces simply `(x2 - x1)^2 + (y2 - y1)^2`.  This is exactly the Euclidean distance formula, but without the square root.  The square root is relatively time-expensive to compute, and does not change magnitude differential.  Thus, when one is simply comparing two distances (i.e. is the distance between points P1 and P2 greater than the distance between P3 and P4?), the square root is unnecessary, and as such using this function will produce the same result but in less time:

```C#
Coord c1 = Coord.Get(1, 2);
Coord c2 = Coord.Get(6, 2);

// Distance between c3 and c4 is greater than the distance between c1 and c2
Coord c3 = Coord.Get(5, 7);
Coord c4 = Coord.Get(15, 7)

// See Distance documentation for details on usage -- simply produces the actual
// Euclidean distance between the specified points
int euclideanDist1 = Distance.Euclidean.DistanceBetween(c1, c2);
int euclideanDist2 = Distance.Euclidean.DistanceBetween(c3, c4);

// Calculate result from EuclideanDistanceMagnitude
int euclideanDistMag1 = Coord.EuclideanDistanceMagnitude(c1, c2);
int euclideanDistMag2 = Coord.EuclideanDistanceMagnitude(c3, c4);

// The values calculated are different...
System.Console.WriteLine("Distance: " + euclideanDist1 + ", " + euclideanDist2);
System.Console.WriteLine("DistanceMagnitude: " + euclideanDistMag1 + ", " + euclideanDistMag2);

bool distGreater = euclideanDist2 > euclideanDist1;
bool distMagGreater = euclideanDistMag2 > euclideanDistMag1;

// However, the relative magnitude is the same -- euclideanDistMag2 is still greater
// than euclideanDistMag1, since euclideanDist2 > euclideanDist1.
System.Console.WriteLine("Dist c2 > Dist c1: " + distGreater);
System.Console.WriteLine("Dist Mag c2 > Dist Mag c1: " + distMagGreater);
```