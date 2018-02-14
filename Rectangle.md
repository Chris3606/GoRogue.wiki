The Rectangle class provides a convenient way to represent a bounded rectangular section of a grid (for example, the bounds of a map), as well as perform operations on those areas.

# Code Examples
Code examples in this section show only code in the Main function. The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
```

# Creating a Rectangle
There are numerous constructors provided to create a rectangle that define them in different ways.

Here, we create a rectangle using 4 integers -- a starting x coordinate, a starting y coordinate, a width, and a height.  This rectangle has a starting position of (0, 0), a width of 50, and a height of 25.  Thus, it encompasses everything from (0, 0) to (49, 24), inclusive:

```C#
Rectangle myRect = new Rectangle(0, 0, 50, 25);
```

We can also create a rectangle using 2 Coords - in this case, the first is one corner, and the second is interpreted as the opposing corner.  The below rectangle is identical to the one above, but we create it by specifying the "minimum" and "maximum" corners ((0, 0) and (49, 24)):
```C#
Rectangle myRect2 = new Rectangle(Coord.Get(0, 0), Coord.Get(49, 24))
```

Finally, we can create a rectangle by defining a Coord and two ints -- in this case, the Coord is the center point,
and the two integers are the horizontal and vertical radius -- that is, the number of tiles away from the center to include in the rectangle, in the horizontal and vertical directions.  The below rectangle is centered on (10, 5), and has a horizontal "radius" of 10, and vertical "radius" of 5.  This rectangle encompasses everything from (0, 0) to (20, 10):
```C#
Rectangle myRect3 = new Rectangle(Coord.Get(10, 5), 10, 5); 
```

(To be continued)