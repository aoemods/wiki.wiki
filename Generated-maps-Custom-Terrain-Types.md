While there is a wide array of available terrain types, this brief tutorial will guide you through the process of creating and using custom terrain types in your generated maps. Occasionally, your map may require a highly specific terrain type that is not included in the existing list.

## What are Terrain Types?

What are terrain types? [From the AoE4 Mod Workshop](https://support.ageofempires.com/hc/en-us/articles/4865310033684-Generated-Map-Basics):
> Terrain Table is a virtual Lua table that holds all the necessary info to generate the map, including terrain and player locations. You can use this table to place special terrain types that deposit resources in specific squares. A set of resources placed on a terrain type is called a local distribution.

Not only are terrain types helpful for resource utilization, but it also provides greater control over elevation and geological features such as hills, shallow valleys, plains, swamps, and plateaus.

An easy way to make use of terrain types and view the Lua `terrainLayoutResult` table is by using the AoE4 Generated Map Debugger tool: https://aoe4.app/

## Getting Started

### Creating the terrain file:
1. Open your mod project in the Essence Editor, and if the attribute editor is not already open, navigate to **Attributes > Open Attributes** in the top menu.
2. In the same top menu, navigate to **Attributes > map_gen > map_gen_terrain_type**.
3. In the left pane under Tree View, explore the list of directories containing various existing terrain types. Your map directory, typically at the bottom, is where you will house your created terrains. Right-click on your project folder and choose **"New map_gen\map_gen_terrain_type"**.
4. Give your terrain a name, usually prefixed with `tt_` for easy recognition. Click **"OK"**.

**Note:** You also have the option to duplicate an existing terrain, rename it, and adjust parameters as needed by selecting the file and choosing **"Clone"**.

### Setting Terrain Parameter Values:

After selecting your newly created terrain type, you'll find a similar configuration in the right pane. While we won't cover all parameters in this tutorial, let's highlight the key ones you're likely to modify:

* **debug_colour:** This represents the color of the terrain as it appears in the debugger.

* **local_distributions:** This refers to a local distribution associated with this terrain. A practical example is a player's starting resources. You can create custom local distributions and link them to your terrain types. [For more details on distribution basics, refer to this guide](https://support.ageofempires.com/hc/en-us/articles/4865310033684-Generated-Map-Basics).

* **min_cliff_height:** This parameter generates cliffs if neighboring terrains are lower by a specified amount. For smooth hills, you typically want to maintain the maximum value: 3.402823E+38.

* **terrain_height_params:** These are parameters that finely tune the terrain's elevation and appearance.

## Using Your Custom Terrain Type

By directly calling our newly created terrain type in our map's script, the map system doesn't know where to find them and will most likely not work. We first have to tell script where to find our newly created terrains.

### Locating your mods Archive ID





## Full Example 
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