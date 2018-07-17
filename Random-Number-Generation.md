GoRogue offers numerous random number generation interfaces, including both wrappers around existing .NET random number generators, and custom distributions.

# Table of Contents
<!--ts-->
   * [Code Examples](#code-examples)
   * [Basics of Random Number Generation](#basics-of-random-number-generation)
      * [The Default RNG](#the-default-rng)

<!-- Added by: chris, at: 2018-07-16T22:48-05:00 -->

<!--te-->

# Code Examples
Code examples in this section show only code in the Main function. The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue.Random;
```

# Basics of Random Number Generation
Generating random numbers in a default manner is fairly easy, since a default RNG is provided.
## The Default RNG
A public (and settable) property is provided that allows the RNG that is considered to be.  It also has a default value, (details BELOW) This provides a convenient, succinct way to generate random numbers:
```C#
// Gets a random integer between 1 and 6, inclusive
int random1 = SingletonRandom.DefaultRNG.Next(1, 6);
// When only a max is specified, the minimum is implicitly 0.
// Thus, here we get a random number between 0 and 6, inclusive.
int random2 = SingletonRandom.DefaultRNG.Next(6);
```