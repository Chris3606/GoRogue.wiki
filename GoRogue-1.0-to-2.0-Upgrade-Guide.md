This wiki page is intended to be a useful resource for those familiar with the last GoRogue 1.8.2, looking to upgrad to 2.0

# Breaking Changes
The following are changes to the way things function that may break existing code.  Completely new features, unless they pertain to the discussion, are not covered in this section.

## Coord is a Value Type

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