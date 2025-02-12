It can be confusing for players browsing the mod library when they are told to download a mod, along with a separate tuning pack or map, to fully experience your mod.

Suppose you want to package a Game Mode, Tuning Pack, and Map together and list them as a single mod in the official mod browser. That is possible!

You can package them interchangeably, depending on how your mod modifies the game: a Map + Tuning Pack, a Game Mode + Tuning Pack, or all three!

## Creating a Bundle from Your Working Mod

This example will walk you through bundling a Game Mode with a Tuning Pack. Note: The steps differ slightly if you are bundling something other than a Game Mode and adding a Tuning Pack. The differences depend on the type of mod you have open and the option you select in the "Run Asset Wizard." You can follow these same steps if you have a Crafted Map open and want to add a Tuning Pack for example.

1. With your Game Mode mod open.
1. Top window bar, select New > Run Asset Wizard.
1. Select Attribute Mod and click Next.
1. It will ask you to name it. This will create the mod name entry in the [your_mod]_en.csv file. You can modify this later.
1. Notice in the Asset Explorer window there is a new attrib folder with an xml file. This would be the contents of your tuning pack.

<img width="647" alt="Run Asset Wizard" src="https://github.com/user-attachments/assets/87738e01-1929-4b57-9f72-f08aa638794b" />

<img width="320" alt="Asset Explorer - Within the attrib directory is your tuning pack contents" src="https://github.com/user-attachments/assets/70e7ba05-f867-4fac-9ad4-8c0156e2e2b7" />

## Auto-Selecting the Tuning Pack with the Game Mode

You may be worried that the player won't select the correct Tuning Pack to work with your intended Game Mode. There is no need to specify this in your mod's description. We can have it done automatically.

1. Open your attrib/[your tuning pack mod].xml file using Notepad or another IDE program. You will see something that looks like this:
`<mod guid="352df66ef3c544e982c55273d7a41db6" locdb_path="..\locdb\game_mode_example.locdb" override_instances="True">`
`</mod>`
1. Copy the value from the guid attribute. Yours will be different from this example.
1. Open your Game Mode RDO file located at scar/winconditions/[your game mode].rdo in the Asset Explorer.
1. Locate Win Condition > Setup > TuningModGUID field and paste the copied GUID value.
1. Save and Build Mod (F7), then test to see if the Tuning Pack switches when you select the Game Mode.

<img width="1106" alt="tuningmod-guid" src="https://github.com/user-attachments/assets/18d51757-c305-4914-b138-060c392a3b71" />

## Auto-Selecting the Tuning Pack and Game Mode with the Crafted Map

You may be worried that the player won't select the correct Tuning Pack or Game Mode to work with your intended Crafted Map. There is no need to specify this in your mod's description. We can have it done automatically.

1. Open your attrib/[your tuning pack mod].xml file using Notepad or another IDE program. You will see something that looks like this:
`<mod guid="352df66ef3c544e982c55273d7a41db6" locdb_path="..\locdb\game_mode_example.locdb" override_instances="True"></mod>`
1. Copy the value from the guid attribute. Yours will be different from this example.
1. Open your Crafted Map and click "Scenario" in the Scenario tree window.  
1. In the Properties pane for the scenario you will see a list of options. Under Tuning Pack > Mod GUID is the value of the tuning pack we just copied in the first steps.
1. To change the auto-selected Game Mode, you can change the Win Condition field under Win Condition.

<img width="403" alt="The Tuning Pack and Game Modes that will auto select when selecting your Crafted Map" src="https://github.com/user-attachments/assets/d880ffca-8bda-4e77-aa0d-abb6d97d2039" />



