# Collin Shumway

I build iPhone maps for places where cell service drops out. At the workbench, I read boot logs and follow the clues back to the board.

## Motoqua · Take the map with you

I built Motoqua so you can save a topo map before heading out, mark a waypoint, and record where you went. It’s live on iPhone and iPad.

The app was preparing saved-map styles before it needed them. I moved that work out of startup and cut the median time to the first map callback from **1.30 s to 0.65 s** in a warm-cache iPhone Simulator test.

[See how I measured it](https://github.com/collin172-ops/motoqua-engineering) · [Get Motoqua](https://apps.apple.com/us/app/motoqua/id6840501106)

## Q1000K · Where did half the RAM go?

Linux could only see 512 MiB on my Q1000K. I traced the limit to the memory configuration. After correcting it, Linux recognized **1 GiB** on my unit, and a 640 MiB working set completed four memory-pattern tests with zero errors.

[Read the investigation, patch, and boot logs](https://github.com/collin172-ops/q1000k-hardware-research)

[Apple developer profile](https://apps.apple.com/us/developer/collin-shumway/id6840501108)
