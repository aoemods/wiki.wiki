## Custom UI icons

Generally the path is same as the one you can find by opening or extracting UI.sga & UIart.sga
Custom icon for your mod project should be placed within path similar to this:
```
\assets\ui\icons\
\assets\ui\icons\resources
```
This is useful only for tuning packs and generated maps as these definitely work as expected if done correctly.

Game Modes are based on last known attempt unable to use custom icon for lobby selection.

Variable for lua, can be used for binding:
```lua
icon = "pack://application:,,,/WPFGUI;component/icons/races/sultanate/upgrades/all_seeing_eye.png"
```
Xaml UI Element:
```xaml
 <Image Source="pack://application:,,,/WPFGUI;component/icons/races/common/abilities/leader_siege_damage.png"/>
```