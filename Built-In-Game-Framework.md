# Table of Contents
<!--ts-->
* [Table of Contents](#table-of-contents)
* [Overview](#overview)
* [The GameObject Concept](#the-gameobject-concept)
* [The Map Concept](#the-map-concept)
* [A Starting Example](#a-starting-example)
    * [Collision Detection](#collision-detection)
    * [FOV and Tile Exploration](#fov-and-tile-exploration)
    * [Basic A* Pathfinding](#basic-a-pathfinding)
    * [Functions to Interact with Objects in the Map](#functions-to-interact-with-objects-in-the-map)
    * [GameObject Components](#gameobject-components)
* [Using Inheritance](#using-inheritance)
* [Implementing IGameObject](#implementing-igameobject)
<!--te-->

# Overview
There are two basic categories to GoRogue features -- core features, and game framework features.  The majority of the library, falls under the _core_ category.  This category is composed of the root `GoRogue` namespace and basically all sub-namespaces except `GoRogue.GameFramework`.  These _core_ features are designed to provide generic data structures and algorithm implementations that may assist you in creating your game.  These features, by design, work without asserting much of anything about what your game is or how it works, or what your code architecture looks like.  While some data structures, like `ISpatialMap` implementations, can be used to hold data related to a map or game, they purposefully avoid relying concrete data structures for maps, objects on maps, or even game data.  This ensures that these features can be used in the widest possible array of use cases, without the library needing to "specify" what your game architecture must be.

The second, much newer, category of features, is the game framework category.  These features are all contained within the `GoRogue.GameFramework` namespace.  Unlike the core features, their purpose is to combine GoRogue core features into a coherent, concrete structure that can be used as a framework for your game, and build upon those features to create functionality that may apply to many use cases.  This includes providing a `GameObject` class that can be used to represent your world objects, a `Map` class that can be used to store those `GameObjects`, and a way to easily add components to your `GameObjects`.

While this game framework set of features, by design, is not as situation-agnostic as the core features, it is still designed to be versatile, and can provide at least a beneficial starting setup, if not more, for many situations.  Furthermore, even in cases where the feature set need not apply, the code can still serve as an example of what some GoRogue data structures do, and how they can be set up to interact.

# The GameObject Concept
GameObjects are designed to provide the basic functionality for objects that reside in the world.  They expose properties, functions, and events relevant to pretty much any object that is going to reside in the world.  These include things like having a position, a layer (see [The Map Concept](#the-map-concept) below for details on layers), potentially moving and colliding, and having walkability/transparency values that affect collision and FOV.  GameObjects also implement the extremely flexible GoRogue component system, which allows you to easily add functionality to them in the form of components, if you choose to do so.

This concept is implemented via two GoRogue structures -- `GameObject`, a class that implements this functionality, and `IGameObject`, an interface that includes the entire public interface of `GameObject`.  See usage examples for how these can be used effectively.

# The Map Concept
The `Map` class, at its core, is simply a collection of `IGameObject` instances that reside in a world.  It provides functions for adding and removing `IGameObjects`, and functions/properties/events that help you find and interact with those `IGameObjects`.

More specifically, it is a collection of "layers" of `IGameObject` instances.  As stated above, each `IGameObject` resides on an integer "layer", which allows you to categories `IGameObjects` in ways like `Monster`, `Item`, `Terrain`, etc.  Each map has at least two layers -- a "terrain" layer, which consists of the integer layer 0, and one or more "entity" layers.  The terrain layer has some restrictions that are typically natural for terrain, namely that `IGameObjects` representing terrain cannot move, and must obviously reside on layer 0.  The number of entity (non-terrain) layers is customizable, and these layers do not have those restrictions.

While terrain layer and entity layer(s) can be treated separately, since both types of layers hold `IGameObject` instances, there are a number of functions provided by `Map` that consider the two equivalent.  For example, `GetObjects(Coord)` returns all objects at a given position, whether they be entities or terrain.

# A Starting Example
Let's see some code!  The simplest way to use the built-in `Map` system is to simply create `GameObject` instances, and add them to a map:

```CSharp
// Factory class for terrain.  Things to note here, are that both terrain GameObjects
// are placed on layer 0, and have their isStatic set to true (indicating that the object cannot move).
// If these things are incorrectly set, an exception will be raised when we try to add them to the map
// using SetTerrain later
static class TerrainFactory
{
    // Note also that both objects have the parentObject flag set to null.  This is because they have no parent,
    // as we are not inheriting from GameObject, nor are we using a GameObject as a backing field.  If either
    // of these things were true, the parameter would be "this" instead.
    public GameObject Wall(Coord position)
        => new GameObject(position, layer: 0, parentObject: null, isStatic: true, isWalkable: false, isTransparent: false)

    public GameObject Floor(Coord position)
        => new GameObject(position, layer: 0, parentObject: null, isStatic: true, isWalkable: true, isTransparent: true)
}

static class EntityFactory
{
    // Similar to above.  We need to make sure to set the isWalkable to false, as the player collides with other things!
    public GameObject Player(Coord position)
        => new GameObject(position, layer: 1, parentObject: null, isStatic: false, isWalkable: false, isTransparent: true);
}

class Program
{
    public static void Main(string[] args)
    {
        // We'll use GoRogue map generation to generate a simple rectangle map, with walls
        // around the edges and floor everywhere else, then translate to use our GameObjects.
        ArrayMap<bool> terrainMap = new ArrayMap<bool>(80, 50);
        QuickGenerators.GenerateRectangleMap(terrainMap);

        Map map = new Map(width: terrainMap.Width, height: terrainMap.Height,
                          numberOfEntityLayers: 1, distanceMeasurement: Distance.CHEBYSHEV);

        foreach (var pos in terrainMap.Positions())
            if (terrainMap[pos]) // Floor
                map.SetTerrain(TerrainFactory.Floor(pos));
            else // Wall
                map.SetTerrain(TerrainFactory.Wall(pos));

        // Create the player at position (1, 1) - just inside the outer walls
        var player = EntityFactory.Player((1, 1));
        map.AddEntity(player);
    }
}
```

And that's it, you now have a map!  For just those few lines of code, you have a map that holds your world's objects, provides some basic functions to allow you to access those objects, and provides quite a bit of other basic functionality.  

## Collision Detection
For starters, collision detection is fully implemented, based on the `isWalkable` values you set to the `GameObject` instances.  If you try to move the player to (0, 0), nothing happens, because that's a wall!

```CSharp
player.Position = (0, 0); // The player doesn't move at all here, because moving there would violate collision
player.Position = (2, 1); // This works fine, though -- the player is now at (2, 1)
player.Position += Direction.DOWN; // Since many moves are to an adjacent square, we can use directions too.
// This function returns true if the move was successful, so we know if collision blocked it or not
player.MoveIn(Direction.UP_LEFT); 
```

## FOV and Tile Exploration
Similarly, FOV is already implemented for you, based on the `isTransparent` values you set.  On top of that, exploration of tiles is tracked for you automatically as you update the FOV -- anything that comes into FOV is marked as explored.

```CSharp
map.CalculateFOV(position: player.Position, radius: 10, radiusShape: Radius.SQUARE);
bool aTrue = map.FOV.BooleanFOV[position.Player]; // Player is in FOV
bool aFalse = map.FOV.BooleanFOV[70, 40]; // But, this square is not

bool exploredTrue = map.Explored[5, 5]; // Positions in FOV were automatically marked explored
bool exploredFalse = map.Explored[40, 50]; // But, positions out of FOV were not
```

## Basic A* Pathfinding
You even have basic A* pathfinding set up for you, based on the walkability values you pass in.  Pathfinding, by default, treats anything with `isWalkable` set to `false` as an obstacle to avoid, and determines whether or not to allow diagonal movement (and the cost therein) from the `Distance` calculation you passed in when you made the map.  If want to define some of this differently, you can assign a new `AStar` instance to the `Map.AStar` property.

``` CSharp
var shortestPath = AStar.ShortestPath(player.Position, (5, 5));
Console.WriteLine(path.Steps.ExtendToString());
```

## Functions to Interact with Objects in the Map
In addition to all the above, `Map` provides a number of functions to interact with objects in the map, data about the map (walkability and transparency values for each location, for instance), and to do other common operations like remove objects.  You are encouraged to look through the `Map` API documentation (hosted [here](https://chris3606.github.io/GoRogue/index.html)) for these, as not even close to all of these functions are covered here, however to give you an idea of what they can do:

```CSharp
var allObjects = map.GetObjects(player.Position).ToList(); // Gets all objects, whether they be terrain or entities
var entities = map.Entities.GetItems(player.Position); // Returns only entities, not terrain.
var terrain = map.GetTerrain(player.Position);

// false if there is any non-walkable object (terrain or otherwise) at the position
bool walkabilityOfPlayerPos = map.WalkabilityView[player.Position];
```

In general, many of these functions, such as `GetObjects`, and similar functions, take optional layer masks that can restrict them to returning/working with only objects on a certain layer of the map.  Layer masks may be easily generated by using the `Map.LayerMasker` property.

## GameObject Components
TODO: Talk about game object components, and the `IGameObjectComponent` interface.

# Using Inheritance
TODO: Talk about how the factory functions can easily be replaced with classes that inherit from `GameObject`.  Ensure to show `parentObject` parameter, and demo a sample of the overloads of `GetObject` that take type `T` and try-cast, returning only successful ones.

# Implementing IGameObject
TODO: Talk about/show cases where you can't inherit from `GameObject`, and _need_ to inherit from something else, how you implement `IGameObject` via backing field of type `GameObject` and get all the same functionality.  Show the `parentObject` parameter again.  Make sure to mention that `GameObject` is designed to overcome traditional weirdities of backing fields like references that point to the backing field when you need/expect them to point to the object the field is in, and how this even applies to `IGameObjectComponent.Parent`.