GoRogue offers a high-performance class for FOV that can support a variety of different shapes.

# Table of Contents
<!--ts-->
<!--te-->

# Code Examples
Code examples in this section show only code in the Main function.  The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue;
using GoRogue.MapGeneration.Generators;
using GoRogue.MapViews;
```

# FOV vs SenseMap
The FOV class is designed to implement a single-source, more or less roguelike-standard FOV algorithm in a simplistic way.  GoRogue does offer support for light/multiple FOV sources, however -- see the [Sense Mapping](https://github.com/Chris3606/GoRogue/wiki/Sense-Mapping) system for these use cases.

# Overview
The FOV class is relatively straightforward to use.  At construction, it takes an `IMapView<double>` (see [Map View documentation](https://github.com/Chris3606/GoRogue/wiki/Map-View-System) for details) that represents opacity of objects at each location.  The values should range from 0.0 to 1.0, inclusive.  A value of 1.0 represents a space that is complete opaque (it completely blocks line of sight), while any value smaller than that represents a location that is transparent (does _not_ block line of sight).  The `FOV` class implements `IMapView<double>`, and uses the indexers required to implement this interface to expose the result.  A resulting value of `0.0` indicates that the corresponding location is `not` visible, whereas any other value indicates that the corresponding location is visible.

For visible tiles, the actual value of the double linearly falls off at a rate defined by the range given to `Calculate` as locations get farther from the source. For example, assuming that all tiles are visible, and `Calculate` was called with a range of 10, a tile 5 away from the source would have a value of 0.5.

## Why `IMapView<double>`?
You may notice that the `IMapView<double>` that is passed in at construction is treated effectively like an `IMapView<bool>` by the algorithm (since values are either 1.0 or less than 1.0, as far as the algorithm is concerned).  So, why does `FOV` not simply take as its constructor parameter `IMapView<bool>`?  In short, among other reasons, it is to ensure that `FOV` map views are directly compatible with `SenseMap` (which does use the full range of double values from the input).  However, since this compatibility is unnecessary in many cases, and a custom `TranslationMap` can easily be written for cases where it is desired, in the future there will likely be at least a constructor overload that takes `IMapView<bool>`.  See [this issue](https://github.com/Chris3606/GoRogue/issues/66) for a more detailed discussion.

# Constructing an FOV Instance
To create an `FOV` instance, you must simply give it an `IMapView<double>` instance representing opacity at locations.

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
RectangleMapGenerator.Generate(map);

// IMapView that converts values of true in map to 0.0, and values of false in map to 1.0.  See
// MapView sytsem documentation for details
IMapView<double> fovMapView = new LambdaTranslationMap<bool, double>(map, val => val ? 0.0 : 1.0);

FOV fov = new FOV(fovMapView);
```

# Calculating FOV
Once an `FOV` instance has been created, you can call one of the various overloads of `Calculate` to complete the FOV calculation.  You pass as a parameter a source location, and optionally a radius shape (or `Distance` calculation used to create a shape -- see [Radius](https://github.com/Chris3606/GoRogue/wiki/Radius-Shapes) and [Distance](https://github.com/Chris3606/GoRogue/wiki/Measuring-Distance) documentation) and a radius distance.  If the shape is unspecified, circular is the default.  If the radius is unspecified, it is effectively infinite.  Note that technically falloff is still calculated on an infinite radius, just with the radius being `int.MaxValue`.  Unless your map size is over ~1 billion, it should not produce any problems, provided you assume any value not equal to 0.0 in the result is visible.  In addition, you may specify an angle and span, which will create "directional" FOV: that is, FOV that only calculates
line of sight in a directional cone.

``` C#
ArrayMap<bool> map = new ArrayMap<bool>(10, 10);
// Sets edges to false, and all other locations to true.  See Map Generation documentation for details
RectangleMapGenerator.Generate(map);
// Create an obstacle for FOV demonstration right next to the player
//map[4, 5] = false;

// IMapView that converts values of true in map to 0.0, and values of false in map to 1.0.  See
// MapView system documentation for details
IMapView<double> fovMapView = new LambdaTranslationMap<bool, double>(map, val => val ? 0.0 : 1.0);

FOV fov = new FOV(fovMapView);
Coord start = Coord.Get(5, 5);

// If we only specify a starting position, we get an infinite radius.  Note how the wall tiles are
// considered "lit", as expected.  A second wall tile behind the existing ones would be unlit
fov.Calculate(start);
// We can also specify the source as x/y value, rather than a Coord:
//fov.Calculate(start.X, start.Y);
System.Console.WriteLine("Infinite radius: ");
System.Console.WriteLine(fov.ToString()); // '+' means a value is in FOV, '-' means it is outside
System.Console.WriteLine("Actual double values, rounded to 2 decimals:");
System.Console.WriteLine(fov.ToString(2));

// We can also pass it a radius -- anything outside of the radius is guaranteed to be not visible.
// Also note that values fall off linearly between the source and maximum radius.  Radius shape is
// not specified, so defaults to circular
fov.Calculate(start, 3);
System.Console.WriteLine("Radius 3: ");
System.Console.WriteLine(fov.ToString());
System.Console.WriteLine("Actual double values, rounded to 2 decimals:");
System.Console.WriteLine(fov.ToString(2));

// In addition, we can pass a radius shape, as either a Radius instance or Distance calculation.
fov.Calculate(start, 3, Radius.SQUARE);
// fov.Calculate(start, 3, Distance.CHEBYSHEV);
System.Console.WriteLine("Radius 3 with square shape: ");
System.Console.WriteLine(fov.ToString());
System.Console.WriteLine("Actual double values, rounded to 2 decimals:");
System.Console.WriteLine(fov.ToString(2));

// TODO: Directional FOV
```

# Printing an FOV Instance

# Exposing FOV as Read-Only
