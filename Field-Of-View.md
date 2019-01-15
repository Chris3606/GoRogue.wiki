GoRogue offers a high-performance class for FOV that can support a variety of different shapes.

# Table of Contents
<!--ts-->
* [Table of Contents](#table-of-contents)
* [Code Examples](#code-examples)
* [FOV vs SenseMap](#fov-vs-sensemap)
* [Constructing an FOV Instance](#constructing-an-fov-instance)
* [Calculating FOV](#calculating-fov)
    * [Source Location](#source-location)
    * [Specifying a Radius](#specifying-a-radius)
    * [Specifying a Shape](#specifying-a-shape)
    * [Directional FOV](#directional-fov)
* [Reading FOV Output](#reading-fov-output)
    * [Simple Boolean Values](#simple-boolean-values)
    * [Results as Doubles](#results-as-doubles)
    * [Getting Locations in Current FOV](#getting-locations-in-current-fov)
    * [Getting Newly Visible Locations in FOV](#getting-newly-visible-locations-in-fov)
    * [Getting Coordinates Newly Hidden from FOV](#getting-coordinates-newly-hidden-from-fov)
* [Printing an FOV Instance](#printing-an-fov-instance)
    * [ToString](#tostring)
    * [IMapView.ExtendToString](#imapviewextendtostring)
* [Exposing FOV as Read-Only](#exposing-fov-as-read-only)
<!--te-->

# Code Examples
Code examples in this section show only code in the Main function.  The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
using GoRogue.MapGeneration;
using GoRogue.MapViews;
```

# FOV vs SenseMap
The FOV class is designed to implement a single-source, more or less roguelike-standard FOV algorithm in a simplistic way.  GoRogue does offer support for light/multiple sensory-based sources, however -- see the [Sense Mapping](https://github.com/Chris3606/GoRogue/wiki/Sense-Mapping) system for these use cases.

# Constructing an FOV Instance
To create an `FOV` instance, you must simply give it an `IMapView<bool>` instance (see [Map View documentation](https://github.com/Chris3606/GoRogue/wiki/Map-View-System) for details). The `IMapView` should produce a value of true for locations that are transparent (do _not_ block FOV), and false for locations that _do_ block FOV.  Alternatively, for convenience you may pass it an `IMapView<double>` like the views that [Sense Mapping](https://github.com/Chris3606/GoRogue/wiki/Sense-Mapping) takes as input.

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);

FOV fov = new FOV(map);

// IMapView that converts values of true in map to 0.0, and values of false in map to 1.0.  This is a
// mock-up for values that SenseMap would take as input, see SenseMap documentation for details.
IMapView<double> senseMapView = new LambdaTranslationMap<bool, double>(map, val => val ? 0.0 : 1.0);

FOV doubleFov = new FOV(senseMapView);
```

# Calculating FOV
Once an `FOV` instance has been created, you can call one of the various overloads of `Calculate` to complete the FOV calculation.

## Source Location
In its most basic form, you simply pass to `Calculate` a source location.  The radius of the calculated FOV is assumed to be infinite.  

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start);
// We can also specify the source as x/y value, rather than a Coord:
// fov.Calculate(start.X, start.Y);

// See documentation of Stringifying FOV for details.  In this output, '+' means a value is in FOV,
// and '-' means it is outside.  Notice how the walls on the visible edges are considered in FOV -- as
// per standard, walls in FOV are considered "lit"
System.Console.WriteLine(fov.ToString()); 
```

## Specifying a Radius
You may also pass to `Calculate` a radius for the resulting FOV.  Any location outside this radius is guaranteed to be outside the resulting FOV.  Since we do not specify a [Distance/Radius shape](#specifying-a-shape), it defaults to using a circle (Euclidean distance):

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);
// We can also specify the source as x/y value, rather than a Coord:
// fov.Calculate(start.X, start.Y, 3);

// See documentation of Stringifying FOV for details.  In this output, '+' means a value is in FOV,
// and '-' means it is outside.  Notice how the walls on the visible edges are considered in FOV -- as
// per standard, walls in FOV are considered "lit"
System.Console.WriteLine(fov.ToString()); 
```

## Specifying a Shape
Finally, we may also specify a [Radius](https://github.com/Chris3606/GoRogue/wiki/Radius-Shapes) instance to `Calculate` to specify the shape of the resulting FOV (provided it is unobstructed).  Since [Radius and Distance are implicitly convertable to each other](https://github.com/Chris3606/GoRogue/wiki/Radius-Shapes#implicit-conversions), we can also specify a [Distance](https://github.com/Chris3606/GoRogue/wiki/Measuring-Distance) instance that determines the radius shape:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3, Radius.SQUARE);
// Note that we can also specify an x and y value for the source.
// As per the Distance/Radius documentation linked above, CHEBYSHEV distance
// defines distance in such a way that the radius is a square
// fov.Calculate(start.X, start.Y, Distance.CHEBYSHEV);

// See documentation of Stringifying FOV for details.  In this output, '+' means a valueis in FOV,
// and '-' means it is outside.  Notice how the walls on the visible edges are considered in FOV -- as
// per standard, walls in FOV are considered "lit"
System.Console.WriteLine(fov.ToString()); 
```

## Directional FOV
The above examples calculate FOV as 360 degree shapes.  You may, in addition to the parameters above, pass an `angle` and `span` parameter to `Calculate`.  The `angle` parameter is an angle in degrees that specifies the "direction" the field of view faces.  0 degrees indicates that the FOV faces right (that is, its center is directly to the right of the source), so 90 faces down, and so forth.  The `span` parameter specifies the number of degrees (total) the arc of the field of view covers.  Exactly `span/2` degrees will be included in FOV on either side of the center point (defined by the `angle` given).  For example, a 60 degree `span` will cover 30 degrees on either side of the center:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

// FOV that points downward, and covers 30 degrees on either side of the center
fov.Calculate(start, 3, Radius.SQUARE, 90, 60);
// Note that we can also specify an x and y value for the source.
// As per the Distance/Radius documentation linked above, CHEBYSHEV distance
// defines distance in such a way that the radius is a square
// fov.Calculate(start.X, start.Y, Distance.CHEBYSHEV, 90, 60);

// See documentation of Stringifying FOV for details.  In this output, '+' means a valueis in FOV,
// and '-' means it is outside.  Notice how the walls on the visible edges are considered in FOV -- as
// per standard, walls in FOV are considered "lit"
System.Console.WriteLine(fov.ToString()); 
```

# Reading FOV Output
The FOV class exposes the results of the last calculation in a number of ways.

## Simple Boolean Values
The simplest way to access the current FOV is via the `FOV.BooleanFOV` property.  This property is an `IMapView<bool>` instance that, for a given location, returns `true` if that location is _in_ the current fov (visible), and `false` if that location is _outside_ fov (not visible):

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);

System.Console.WriteLine("(2, 5) in FOV: " + fov.BooleanFOV[2, 5]);
System.Console.WriteLine("Start position in FOV: " + fov.BooleanFOV[start]); // Source is always visible
```

## Results as Doubles
The `FOV` class itself also implements `IMapView<double>`, in order to expose the FOV values as doubles.  A value of 1.0 is the start location, and 0.0 is not visible.  The values in between fall off linearly with respect to the radius given:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);

System.Console.WriteLine("(2, 5) FOV value: " + fov[2, 5]); // (2, 5) is not visible
System.Console.WriteLine("Start position FOV value: " + fov[start]); // Source is always visible at 1.0

// Falls off at a rate of 1/(radius+1) (to ensure we include the starting point), which is 1/4 = 0.25
// per tile from source. This location is 1 tile away from the source so it has a value of 0.75
System.Console.WriteLine("Start position FOV value: " + fov[start.X + 1, start.Y]); 
```

## Getting Locations in Current FOV
The `FOV` class also has a property `CurrentFOV`, which is a `HashSet<Coord>` containing all locations that are in the FOV (as it was calculated the last time `Calculate` was called):

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);
// Create an obstacle for FOV demonstration right next to the source
map[4, 5] = false;

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);

// GoRogue-defined extension method to print IEnumerable<T> like a Python list
System.Console.WriteLine(fov.CurrentFOV.ExtendToString());
```

## Getting Newly Visible Locations in FOV
GoRogue FOV also provides an easy methods to iterate over values that are _visible_ in the currently calculated FOV that were _not visible_ in the previously calculated FOV.  The `FOV` class exposes the `NewlySeen` property for this:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

// Calculate FOV, then calculate it again from a spot 1 x-value to the right
fov.Calculate(start, 3, Radius.SQUARE);
fov.Calculate(start.X + 1, start.Y, 3, Radius.SQUARE);


// GoRogue-defined extension method to print IEnumerable<T> like a Python list
// Note how only the 7 (2 * radius + 1) newly visible coordinates print
System.Console.WriteLine(fov.NewlySeen.ExtendToString());
```

## Getting Coordinates Newly Hidden from FOV
Similar to `NewlySeen`, GoRogue also provides a convenient method to get any coordinates that are _hidden_ in the currently calculated FOV that were _visible_ in the previously calculated FOV.  The `FOV` class exposes the `NewlyUnseen` property for this:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

// Calculate FOV, then calculate it again from a spot 1 x-value to the right
fov.Calculate(start, 3, Radius.SQUARE);
fov.Calculate(start.X + 1, start.Y, 3, Radius.SQUARE);


// GoRogue-defined extension method to print IEnumerable<T> like a Python list
// Note how only the 7 (2 * radius + 1) newly hidden coordinates print
System.Console.WriteLine(fov.NewlyUnseen.ExtendToString());
```

# Printing an FOV Instance
GoRogue's `FOV` class provides a number of `ToString` overloads and other stringifying-functions to help print FOV to the screen (which may be useful for debugging).

## ToString
The no-parameter version of `FOV.ToString` simply prints the FOV in a grid to the screen, where '+' represents any location inside `FOV`, and '-' represents any location outside of FOV.  It can also optionally take characters to substitute for the '+' and '-' characters.  Finally, to print the double values, we may specify a single integer to `ToString` indicating the number of decimal places to print for each value:

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);

System.Console.WriteLine("FOV default ToString:");
System.Console.WriteLine(fov);

System.Console.WriteLine("FOV with custom chars:");
System.Console.WriteLine(fov.ToString(' ', '.'));

System.Console.WriteLine("FOV values to 2 decimal places:");
System.Console.WriteLine(fov.ToString(2));
```

## IMapView.ExtendToString
The `ToString` functions of `FOV` can cover many common cases, however because `FOV` implements `IMapView`, the `IMapView.ExtendToString` function overloads can be used to provide additional customization.  The following code example shows that the `ExtendToString` function can be used on either `FOV` or the `FOV.BooleanFOV` property.  `ExtendToString` offers a number of parameters that can provide extremely advanced customization, which are covered in the [IMapView ExtendToString documentation](https://github.com/Chris3606/GoRogue/wiki/Map-View-System#extendtostringtostring).

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
QuickGenerators.GenerateRectangleMap(map);

FOV fov = new FOV(map);
Coord start = Coord.Get(5, 5);

fov.Calculate(start, 3);

System.Console.WriteLine("FOV ExtendToString default params:");
System.Console.WriteLine(fov.ExtendToString(fieldSize: 4, elementStringifier: d => d.ToString("0.00")));
System.Console.WriteLine("FOV.BooleanFOV ExtendToString default params:");
System.Console.WriteLine(fov.BooleanFOV.ExtendToString(fieldSize: 5));
```

# Exposing FOV as Read-Only
In a complex map structure, it may be useful to expose a "read-only" view of an `FOV` instance -- that is, an instance that exposes only the `FOV` properties and methods that do not modify the `FOV`.  GoRogue's `FOV` implements `IReadOnlyFOV`, which exposes the `CurrentFOV`, `NewlySeen`, `NewlyUnseen`, and `BooleanFOV` properties, as well as all functionality from `IMapView<double>`:

``` C#
class Map
    {
        private FOV _fov;
        public IReadOnlyFOV FOV { get => _fov; }

        public Map(ArrayMap<bool> generatedTerrain)
        {
            _fov = new FOV(generatedTerrain);
        }

        public void CalculateFOV(Coord start, int radius)
        {
            _fov.Calculate(start, radius);

            // Here you might perform other functions that should happen each time FOV is calculated,
            // such as updating explored locations, etc.
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            ArrayMap<bool> terrainMap = new ArrayMap<bool>(10, 10);
            // Sets edges to false, and all other locations to true.  See Map Generation documentation for details
            QuickGenerators.GenerateRectangleMap(terrainMap);

            Map map = new Map(terrainMap);
            map.CalculateFOV(Coord.Get(5, 5), 3);

            System.Console.WriteLine("Current FOV:");
            System.Console.WriteLine(map.FOV);

            // Uncommenting this would produce a compile-time error, since Calculate modifies the FOV state
            // map.FOV.Calculate(Coord.Get(5, 5), 3);
        }
    }

```
