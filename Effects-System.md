The Effects system exists to provide a class structure suitable for representing any "effect" in-game.  These could include dealing damage, healing a target, area-based effects, or even permanent modifiers.  The system provides the capability for effects to have duration in arbitrary units, from instantaneous (immediate), to infinite (activates whenever a certain event happens, forever).

# Effects
At its core, the Effect class is an abstract class that should be subclassed in order to define what a given effect does.  It defines an abstract Trigger method that, when called, should take all actions for a particular effect.

## Parameters of Effects
Different effects may need vastly different types and numbers of parameters passed to the trigger function in order to work properly.  For this reason, Effect is a template class.  The template parameter represents the type of the (single) argument that will be passed to the Trigger function.  Since the template parameter may be any class, even a custom class, it is possible to pass multiple parameters to the Trigger function -- simply create a class/struct that wraps all the values you need to pass into one class, and use that as the template parameter.  This will be demonstrated in a later code example.

(To be Continued)