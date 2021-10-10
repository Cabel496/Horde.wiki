# Map Entities List:
- info_horde_enemy_spawn: An enemy spawn point. If this is present in a map, Horde will use those points to spawn enemies, instead of searching for info nodes.
Note that when fixed spawn points are present, enemies will no longer despawn due to distance mechanics.

- info_horde_ammobox_spawn: An ammo box spawn point. If this is present in a map, Horde will spawn ammo boxes only on those points.

- trigger_horde_buyzone: Brush trigger. If this is present, only players inside the trigger are able to open the shop.

- Spawn distribution setters: You only need to place ONE such entity in your map. It decides the spawn patterns of enemies. You can place it anywhere in the map.
  - info_horde_spawn_distribution_proximity: Default setting. Spawn enemies based on proximity (uses min/max distances).
  - info_horde_spawn_distribution_uniform: Spawn enemies randomly across all spawn points.
  - info_horde_spawn_distribution_proximity_noisy: Similar to the default setting, but allows few enemies to spawn randomly. Essentially a combination of uniform and proximity.

# Sample maps:
## hr_desolate 
- Workshop: (https://steamcommunity.com/sharedfiles/filedetails/?id=2592100078)
- VMF: (https://drive.google.com/file/d/193ua6L2tdiX9r0H0ng8mskUo7VKuoHIW/view?usp=sharing)

## hr_mobius
- Workshop: (https://steamcommunity.com/sharedfiles/filedetails/?id=2592096630)
- VMF: (https://drive.google.com/file/d/1JS-rgFYd4Ud06DwXyKvN9pOlqBhRPrtE/view?usp=sharing)

[[images/mapping.PNG]]