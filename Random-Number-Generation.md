GoRogue offers numerous random number generation interfaces, including both wrappers around existing .NET random number generators, and custom distributions.

# Code Examples
Code examples in this section show only code in the Main function. The code provided assumes that the following "using" statements are at the top of the code file:

```C#
using GoRogue.Random;
```

# Basics of Random Number Generation
Generating random numbers in a default manner is fairly easy, since a default RNG is provided.
## The Default RNG
A public (and settable) property is provided as the GoRogue.Random.SingletonRandom.DefaultRNG property.  This provides a convenient RNG to use for generating random numbers (TO BE CONTINUED)