Like many grid-related classes, the Distance class cannot be instantiated, but instead provides pre-existing static class instances that represent the three possible methods of calculating distance -- Manhattan, Chebyshev, and Euclidean.

# Distance Caclculations
There are generally 3 ways we can measure the distance between two points.  Each method defines space in a different way, affecting not only the distance between two specific points, but also in general the shape of a "radius" around any given point -- eg. which tiles are within _x_ units of a given position.

## Manhattan Distance
The Manhattan distance calculation measures grid distance in terms of only horizontal and vertical movement.  The most direct path between two points is the shortest one that moves only in horizontal or vertical steps.

In the image below, the red square represents an arbitrary starting location.  The blue squares indicate locations within 1 distance unit of the starting location, according to Manhattan distance.  Similarly, the grey squares indicate those locations within 2 units, and the black squares represent those within 3:

[[images/measuring_distance/manhattan_distance.PNG]]

The radius, in turn, ends up forming in the shape of a diamond.  Manhattan distance is generally a useful distance measurement in games that only allow 4-way movement, since the distance measurement by definition aligns with possible movement directions.

## Chebyshev Distance
The Chebyshev distance calculation, commonly known as the "maximum metric" in mathematics, measures distance between two points as the maximum difference over any of their axis values.  In a 2D grid, for instance, if we have two points (x1, y1), and (x2, y2), the Chebyshev distance between is the _max(y2 - y1, x2 - x1)_.

[[images/measuring_distance/chebyshev_distance_def.PNG]]

On the above grid, the difference in the x-value of the two red points is (TO FILL), and the difference in the y-values is (TO FILL).  The maximum of (TO FILL) and (TO FILL) is (TO FILL), and thus the Chebyshev distance is (TO FILL).

Practically, on a grid, Chebyshev distance represents distance measured as if the shortest path between two points can take steps in any of the 8 directions at equal cost.  In the image below, the red square represents an arbitrary starting location.  The blue squares indicate locations within 1 distance unit of the starting location, according to Chebyshev distance.  Similarly, the grey squares indicate those locations within 2 units, and the black squares represent those within 3:

[[images/measuring_distance/chebyshev_distance.PNG]]

The resulting shape of the radius formed is a square.  Thus, by definition, Chebyshev distance is generally a useful distance measurement in games that allow unrestricted 8-way movement, where moving diagonally costs no more than moving in a cardinal direction.

## Euclidean Distance
The Euclidean distance measurement is the most common definition of distance according a mathematical (Euclidean) coordinate plane.  Distance between two points is defined as the length of a line segment connecting them.  In 2D, given 2 points (x1, y1) and (x2, y2), Euclidean distance is _sqrt((x2-x1)^2 + (y2-y1)^2))_.

In the image below, the red square represents an arbitrary starting location.  The blue squares indicate locations within 1 distance unit of the starting location, according to Euclidean distance.  Similarly, the grey squares indicate those locations within 2 units, and the black squares represent those within 3:

Note that the diagonal neighbors of the starting location are considered to be approximately 1.42 units away from the starting location, while cardinal neighbors are 1 unit away.  Thus, the radius shape formed by Euclidean distance is a circle (or in the case of a integer-grid, a close approximation).  While Euclidean distance does not generally match a particular movement scheme on an integer-grid, it can be useful in any case where straight-line distance is desired.

# GoRogue Representions
To Be Continued