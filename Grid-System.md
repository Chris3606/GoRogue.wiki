Several classes in GoRogue, as an aggregate, act to represent and assist with operations on a grid.
# [Coord](https://github.com/Chris3606/GoRogue/wiki/Coord)
The Coord class represents a point on a 2D grid.  It provides the capability to efficiently storing and retrieving these values, as well as various operators and utility functions to assist with position-related math/operations.

# [Direction](https://github.com/Chris3606/GoRogue/wiki/Direction)
The Direction class provides a convenient representation of "directions" on a grid, up, down, left, right, etc.  It defines the "coordinate plane", provides operators that allow Directions to interact with Coords in convenient ways, and as well offers various utility functions that assist with direction-related math/operations.

# [Distance](https://github.com/Chris3606/GoRogue/wiki/Distance)
The Distance class provides a way to represent various possible methods of calculating distance.  It provides instances for manhattan, chebyshev, and euclidean distance.  Each instance has functions that allow using the represented distance calculation to calculate the distance between two points.

# [Getting Neighbors](https://github.com/Chris3606/GoRogue/wiki/Getting-Neighbors)
GoRogue provides convenient methods to get the neighboring grid locations of a given location, via the AdjacencyRule class.  This class also provides methods to get the Direction instances that lead to neighbors.

# [Line Creation](https://github.com/Chris3606/GoRogue/wiki/Line-Creation)
GoRogue also offers implementations of common grid-based line-drawing/line-creation algorithms, such as Bresenham's, Digital Differential Analyzer line-drawing, and an orthogonal-direction based line drawing algorithm.

# [Radius](https://github.com/Chris3606/GoRogue/wiki/Radius)
The Radius class allows defining a "shape" that constitutes a radius (circle, square, diamond, etc).  Radius instances interact with both Distance and AdjacencyRule instances to provide a convenient way to specify shapes for algorithms like FOV.

# [Rectangle](https://github.com/Chris3606/GoRogue/wiki/Rectangle)
The Rectangle class provides an efficient way to represent a rectangular portion of a grid.  It provides many different ways to create such a rectangle, as well as helpful operations that can prove useful in bounds checking and even map generation.