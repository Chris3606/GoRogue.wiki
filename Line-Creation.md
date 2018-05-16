GoRogue offers a few different line generation algorithms designed to help create "closest-fit" lines between two points on a grid.  These include the (popular) Bresenham's line algorithm, a DDA (Digital Differential Analyzer) line generation algorithm, and an orthogonal line generation algorithm.

These algorithms are included in the `Lines` static class.  This static class contains static `Get` functions, which take two points and an enum value denoting which algorithm to use, and produce an `IEnumerable<Coord>` of all points, in order, considered on a line between those two points, according to the specified algorithm.

# Code Examples
The code examples in this sections use the simple console display library RLNET to help visualize the lines created. The process of creating a project with RLNET installed is fairly straightforward, and is detailed on the [RLNET Project Setup](https://github.com/Chris3606/GoRogue/wiki/RLNET-Project-Setup) page of GoRogue's wiki.

In addition, the code examples on this wiki page assume you have the following "using" statements at the top of your code file:

```C#
using GoRogue;
using RLNET;
using System.Linq;
```

# Bresenham's Line Algorithm
This algorithm is by many accounts the most popular in roguelike development.  It produces accurate lines quickly in most circumstances.  We can simply call the aforementioned `Get` function, specifying `Lines.Algorithm.BRESENHAM` as the algorithm, to retrieve a line as determined by this algorithm.

# Digital Differential Analyzer (DDA)
This algorithm is very similar to Bresenham's line algorithm in the result it yields

```C#
        // Initialize "root console" -- the main window of the game.
        public static RLRootConsole RootConsole = new RLRootConsole("terminal8x8.png", 15, 15, 8, 8, 1f, "GoRogue Demo");
        
        private static readonly int windowSize = 15;
        private static Coord start = Coord.Get(1, 2);
        private static Coord end = Coord.Get(9, 13);

        private static List<Coord> line;

        static void Main(string[] args)
        {
            line = lines.Get(start, end, Lines.Algorithm.BRESENHAM);
            // The root console's Update event is triggered once per frame,
            // followed by the root console's Render event.  Here, we add the
            // functions we would like to run upon each of those events happening.
            RootConsole.Update += rootConsole_Update;
            RootConsole.Render += rootConsole_Render;

            // Start the main window.
            RootConsole.Run();
        }

        static void rootConsole_Update(object sender, UpdateEventArgs e)
        {
            //Update Logic Here
        }

        static void rootConsole_Render(object sender, UpdateEventArgs e)
        {
            RootConsole.Clear();

            // Render line generated in Main, by first filling the screen
            // with "." symbols, then filling the line in.
            for (int x = 0; x < windowSize; x++)
                for (int y = 0; y < windowSize; y++)
                    RootConsole.Print(x, y, ".", RLColor.White);

            foreach (var point in line)
                RootConsole.Print(point.X, point.Y, "x", RLColor.Yellow);

            RootConsole.Draw();
        }
```