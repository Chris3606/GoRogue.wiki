GoRogue offers a comprehensive, simple to use system that allows game maps to be represented in many different ways to GoRogue algorithms.

<!--ts-->
<!--te-->

# Introduction
GoRogue offers many different algorithms that either help to generate or operate on maps -- path-finding, map generation, FOV, sense-mapping, and other algorithms all need to extract some sort of data from a map to function.  However, the data the algorithms need from the map (eg. how a given algorithm "views" a map) may differ in all of these cases.

For example, in the case of path-finding, these algorithms view a map as a boolean value per location, saying whether or not that location is passable -- this is the only map data it needs to function.  By contrast, however, the sense-mapping algorithm views the map as a double value per location, which gives its resistance as a percentage [0.0, 1.0].  While the data in these two examples may (or may not, depending on use case) be inter-related, each algorithm views the map as a different set of values.

Furthermore, since GoRogue is designed to be a highly portable library that doesn't require the use of any particular code architecture or arrangement of data, its algorithms must view the map in the appropriate way without any real knowledge of how the data is stored or acquired.  For example in the case of path-finding algorithms, its boolean data could be stored in a simple 2D array of boolean values.  It could also be a boolean value out of some MapObject class, or even not directly stored but rather the result of an operation such as raycasting.  One of the goals of GoRogue is to allow all these options (and any other that a user might create) to be valid, without necessitating code modifications, and without being difficult to use.  This is the purpose of the members of the GoRogue.MapViews namespace.

# IMapView<T>
The IMapView interface is the basis of a very simple solution to passing maps to GoRogue algorithms.  