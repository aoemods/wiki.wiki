In this quick tutorial, we'll cover how to create and use your own terrain types in your generated maps.

## What are Terrain Types?

What are terrain types? [From the AoE4 Mod Workshop](https://support.ageofempires.com/hc/en-us/articles/4865310033684-Generated-Map-Basics):
> Terrain Table is a virtual Lua table that holds all the necessary info to generate the map, including terrain and player locations. You can use this table to place special terrain types that deposit resources in specific squares. A set of resources placed on a terrain type is called a local distribution.

Not only are terrain types helpful for resource utilization, but it also provides greater control over elevation and geological features such as hills, shallow valleys, plains, swamps, and plateaus.

An easy way to make use of terrain types and view the Lua `terrainLayoutResult` table is by visiting: https://aoe4.app/

## Getting Started

1. With your mod project open in the Essence Editor, top menu navigate to Attributes > Open Attributes if the attribute editor is not already open.
2. In the same top menu, navigate to Attributes > map_gen > map_gen_terrain_type
3. 

### Full Example 
```
--Custom Terrain Types
--To locate your archive id. Once you build your mod:

--1. Using the Essence editor Asset Explorer, open _default.burnproj located in your mod directory.
--2. Left sidebar click "Packager Parameters"
--3. In the right pane right-click and select "Properties"
--4. A window modal will open, and you will see a "Nice Name" field. This is your value for the archiveNiceName variable.

archiveNiceName = "your_archive_id_goes_here"

--define your list of custom terrains here with quotes
customTerrains = {
    "my_first_terrain_type",
    "my_second_terrain_type"
}

--this creates variable names of our defined custom terrains so we don't need to use quotes further down in our script.
for i in pairs(customTerrains) do
    _G[customTerrains[i]] = archiveNiceName..':'..customTerrains[i]
end
```