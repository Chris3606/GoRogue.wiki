# Overview
The Coord and Direction classes pair to provide a convenient system for dealing with grid positions.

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

## Why the Get function?
Why force the use of read-only coordinates and a Get function, compared to a constructor?  Simply put, because in garbage-collected languages such as C#, memory allocation is expensive.  In an algorithm where Coords are instantiated often, this can produce substantially slower code just because of memory allocations.  While making Coord a C# struct would solve this problem, structs are non-nullable (value-types) and thus can produce odd interactions that can complicate code.

Instead, to solve the problem of expensive memory allocations, the Coord class has a pre-allocated pool of Coord instances representing each position from (-3, -3) to (255, 255) (coordinates most commonly used in 2D games).  If the coordinate requested is within this range, the Get function returns the pre-allocated instance (avoiding memory allocation).  Otherwise, it returns a new instance.  Thus, retrieving Coords in the specified range is much faster than it could otherwise be.

# Operations on Coords
While a given Coord instance can't be modified, there are numerous operations provided that return new Coord instances.

They can be added to or subtracted from each other as if a Coord was a 2D Vector:

```C#
Coord c1 = Coord.Get(2, 5);
Coord c2 = Coord.Get(4, 1);

System.Console.WriteLine(c1 + c2); // Prints (6, 6)
System.Console.WriteLine(c2 - c1); // Prints (2, 4)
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

# Translating Coords to 1D-Array Indices
When a 1D array or index representing 2D space is necessary (which is performed because it often results in better performance), Coord provides a convenient set of functions to translate Coords to 1D indices and back.  The ToIndex function takes the width of the array, and produces the 1-dimensional array index representing that location:

```C#
int width2D = 5;
int height2D = 4;

Coord c1 = Coord.Get(1, 2);
// This array represents a 2D with (width, height) of (width2D, height2D)
bool[] myArray = new bool[width2D * height2D];

// Index in the 1D array above representing the location c1
int indexForCoord = c1.ToIndex(width2D);
myArray[indexForCoord] = true;
System.Console.WriteLine(myArray[indexForCoord]); // Prints true
```

// TODO: Discuss overloads and converting back

# Utility
TODO: Discuss Midpoint, EuclidianDistanceMagnitude, BearingOfLine, (Cardinal)PositionsOnLine...