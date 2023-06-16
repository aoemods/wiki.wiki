# Generated maps - Code global variables and functions

Note: This list is not complete.

## Variables:
- `worldPlayerCount` (int) - Returns number of players
- `randomPositions` (bool) - Returns true or false based on the selected option from the game setup menu option under, Map Setup → Locations → Team Starting Locations. There are two options, "Random Locations", which is *true*, and "Teams Together" which is *false*.
- `worldTerrainWidth` (int) - Returns the current map width e.g. 416, 512, 640, 768, 896
- `worldTerrainHeight` (int) - Returns the current map height e.g. 416, 512, 640, 768, 896

## Functions:
- `worldGetRandom()` (float) - Returns random float between zero and one. NOTE: If you are getting random numbers, you must use worldGetRandom(), as that ties the map script to the seed for determinism across all players. (you will sync error without it).
