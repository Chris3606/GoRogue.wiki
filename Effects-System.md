The Effects system exists to provide a class structure suitable for representing any "effect" in-game.  These could include dealing damage, healing a target, area-based effects, or even permanent modifiers.  The system provides the capability for effects to have duration in arbitrary units, from instantaneous (immediate), to infinite (activates whenever a certain event happens, forever).

# Effects
At its core, the Effect class is an abstract class that should be subclassed in order to define what a given effect does.  It defines an abstract onTrigger method that, when called, should take all actions for a particular effect.  The (non abstract) public Trigger function should be called to trigger the effect, as it calls the onTrigger function, as well as manages various internal components of the Effect.

## Parameters of Effects
Different effects may need vastly different types and numbers of parameters passed to the trigger function in order to work properly.  For this reason, Effect is a template class.  The template parameter represents the type of the (single) argument that will be passed to the Trigger function.  In order to enable some advanced functionality with [EffectTriggers](#effecttrigger-and-duration-effects), all template types for Effect must inherit from the class EffectArgs.  Taking this template parameter makes it possible to pass multiple parameters to the Trigger function -- simply create a class/struct that wraps all the values you need to pass into one class, and use that as the template parameter when subclassing.  This will be demonstrated in a later code example.

## Constructing Effects
Each effect takes a string parameter representing its name (for display purposes), and an integer variable representing its duration.  Duration (including infinite and instant duration effects), are covered in more depth [TODO: BELOW].

## Creating a Subclass
For the sake of a concise code example, we will create a small code example which takes a Monster class with an HP field, and creates an effect to apply basic damage.

```C#
using GoRogue;
using GoRogue.DiceNotation;

class Monster
{
    public int HP;

    public Monster(int startingHP)
    {
        HP = startingHP;
    }
}

// Our Damage effect will need two parameters to function -- who is taking
// the damage, eg. the target, and a damage bonus to apply to the roll.
// Thus, we wrap these in one class so an instance may be passed to Trigger.
class DamageArgs : EffectArgs
{
    public Monster Target { get; private set; }
    public int DamageBonus {get; private set; }

    public DamageArgs(Monster target, int damageBonus)
    {
        Target = target;
        DamageBonus = damageBonus
    }
}

// We inherit from Effect<T>, where T is the type of the
// argument we want to pass to the Trigger function.
class Damage : Effect<DamageArgs>
{
    // Since our damage effect can be instantaneous or 
    // span a duration (details on durations later),
    // we take a duration and pass it along to the base
    // class constructor.
    public Damage(int duration)
        : base("Damage", duration)
    { }

    // Our damage is 1d6, plus the damage bonus.
    protected override void onTrigger(DamageArgs args)
    {
        // Rolls 1d6 -- see Dice Rolling documentation for details
        int damageRoll = Dice.Roll("1d6");
        int totalDamage = damageRoll + args.DamageBonus;
        args.Target.HP -= totalDamage;
    }
}

class Program
{
    static void Main(string[] args)
    {
        Monster myMonster = new Monster(10);
        // Effect that triggers instantaneously -- details later
        Damage myDamage = new Damage(Damage.INSTANT);
        myDamage.Trigger(new DamageArgs(myMonster, 2));

        System.Console.WriteLine("myMonster took damage, how has " + myMonster.HP + " HP.");
    }
}
```

# EffectTrigger and Duration Effects
The code example above may appear to be excessively large for such a simple task.  The advantage of using effects lies in their interaction with EffectTrigger.  EffectTrigger is effectively a highly augmented list of Effect instances that all take the same parameter to their Trigger function.  

(To be Continued)