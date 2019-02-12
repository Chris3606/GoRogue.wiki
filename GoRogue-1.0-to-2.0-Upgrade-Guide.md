This wiki page is intended to be a useful resource for those familiar with the last GoRogue 1.8.2, looking to upgrad to 2.0

# Breaking Changes
The following are changes to the way things function that may break existing code.  Completely new features, unless they pertain to the discussion, are not covered in this section.

## Coord is a Value Type
`Coord` has been changed from a reference type (C# class) to a value type (C# struct).  That produces the following breaking changes:
1. The `Coord.Get` function no longer exists, you just use `new`, eg. `Coord c = new Coord(1, 2)`.  There are some syntactic shortcuts for this covered in the New Features section.
2. `Coord` is no longer nullable, so if you need to assign a "None" value, you'll need to use `Coord?`, or use the new `Coord.NONE` static field, which is set to (x, y) values `(int.MinValue, int.MinValue)`.  This also means a `Coord` with those coordinates is technically indistinguishable from `NONE` to GoRogue functions.  Basically, replace `Coord c = null` with `Coord c = Coord.NONE`, or `Coord? c = null` if you absolutely need nullable types.
3. Generally minor: If you are exposing `Coord` instances as properties (not fields), the change to value type means there is some unintended copying going on when you access that property.  Consider making the property of type `ref Coord` or `ref readonly Coord` if that copy absolutely matters.  If you're not sure about that C# feature set, generally speaking just leave it -- it's so small it really doesn't matter most of the time, though it _can_ have performance implications in that 1% of cases.

## GameObject/Map Changes
- No Templates
- IGameObject

## FOV Accepts Only Boolean Inputs

## SenseMap Resistance Map is now Values of Arbitrary Scale

## Rectangle Creation/Modification Functions Refactored

## BasicRoomsGenerator Returns Rectangles Representing Interior of Rooms

## IMapView Now Requires Implementation of 1D Indexer

# New Features
The following are completely new features in GoRogue 2.0.0.  They may change the preferred way of doing things, but in and of themselves will not break existing code using GoRogue 1.8.2.

## Coord Syntactic Sugar

## Rectangle Syntactic Sugar

## Primitive-Type Implicit Conversion to/from other Common Libraries


## SenseSource now has Configurable Starting Intensity

## ArrayMap Implicit Conversion to 1D Array

## Addition of ArrayMap2D

## Addition of UnboundedViewport