###  !!!IMPORTANT!!!
**IF YOU HAVE EVER USED THE MOD IN A LOWER VERSION BEFORE YOU HAVE TO DELET THE 'firefly_spawns.json' MANUALY, START MINECRAFT WITH THE MOD AGAIN AND THAN THE FILE WILL RECREATE ITSELF, OTHERWISE THE FIREFLIES WILL NOT SPAWN!!!**

To edit the spawning Biomes of the firefly, go to the file 'firefly_spawns.json' in .minecraft/config/fireflies folder

type: REGISTRY_NAME, BIOME_DICT, BIOME_CATEGORY  
negate: true/false  
value: minecraft:jungle(REGISTRY_NAME), forest(BIOME_DICT), savanna(BIOME_CATEGORY), ...

## REGISTRY_NAME 
 'modid':'biomename'

## BIOME TAG
there are two types of biome tag with vanilla forge: forge and minecraft biome tags
to call a biome tag of the minecraft type just use: 
 "minecraft:'biome-tag-name'"
to call a biome tag of the forge type just use: 
 "forge:'biome-tag-name'"

all minecraft biome tags (Last updated 1.19):
 IS_DEEP_OCEAN
 IS_OCEAN
 IS_BEACH
 IS_RIVER
 IS_MOUNTAIN
 IS_BADLANDS
 IS_HILL
 IS_TAIGA
 IS_JUNGLE
 IS_FOREST
 IS_SAVANNA
 IS_OVERWORLD
 IS_NETHER
 IS_END
 STRONGHOLD_BIASED_TO
 HAS_BURIED_TREASURE
 HAS_DESERT_PYRAMID
 HAS_IGLOO
 HAS_JUNGLE_TEMPLE
 HAS_MINESHAFT
 HAS_MINESHAFT_MESA
 HAS_OCEAN_MONUMENT
 HAS_OCEAN_RUIN_COLD
 HAS_OCEAN_RUIN_WARM
 HAS_PILLAGER_OUTPOST
 HAS_RUINED_PORTAL_DESERT
 HAS_RUINED_PORTAL_JUNGLE
 HAS_RUINED_PORTAL_OCEAN
 HAS_RUINED_PORTAL_SWAMP
 HAS_RUINED_PORTAL_MOUNTAIN
 HAS_RUINED_PORTAL_STANDARD
 HAS_SHIPWRECK_BEACHED
 HAS_SHIPWRECK
 HAS_STRONGHOLD
 HAS_SWAMP_HUT
 HAS_VILLAGE_DESERT
 HAS_VILLAGE_PLAINS
 HAS_VILLAGE_SAVANNA
 HAS_VILLAGE_SNOWY
 HAS_VILLAGE_TAIGA
 HAS_WOODLAND_MANSION
 HAS_NETHER_FORTRESS
 HAS_NETHER_FOSSIL
 HAS_BASTION_REMNANT
 HAS_ANCIENT_CITY
 HAS_RUINED_PORTAL_NETHER
 HAS_END_CITY
 REQUIRED_OCEAN_MONUMENT_SURROUNDING
 MINESHAFT_BLOCKING
 PLAYS_UNDERWATER_MUSIC
 HAS_CLOSER_WATER_FOG
 WATER_ON_MAP_OUTLINES
 PRODUCES_CORALS_FROM_BONEMEAL
 WITHOUT_ZOMBIE_SIEGES
 WITHOUT_PATROL_SPAWNS
 WITHOUT_WANDERING_TRADER_SPAWNS
 SPAWNS_COLD_VARIANT_FROGS
 SPAWNS_WARM_VARIANT_FROGS
 ONLY_ALLOWS_SNOW_AND_GOLD_RABBITS
 REDUCED_WATER_AMBIENT_SPAWNS
 ALLOWS_TROPICAL_FISH_SPAWNS_AT_ANY_HEIGHT
 POLAR_BEARS_SPAWN_ON_ALTERNATE_BLOCKS
 MORE_FREQUENT_DROWNED_SPAWNS
 ALLOWS_SURFACE_SLIME_SPAWNS

all forge biome tags (Last updated 1.19):
 IS_HOT
 IS_HOT_OVERWORLD
 IS_HOT_NETHER
 IS_HOT_END
 IS_COLD
 IS_COLD_OVERWORLD
 IS_COLD_NETHER
 IS_COLD_END
 IS_SPARSE
 IS_SPARSE_OVERWORLD
 IS_SPARSE_NETHER
 IS_SPARSE_END
 IS_DENSE
 IS_DENSE_OVERWORLD
 IS_DENSE_NETHER
 IS_DENSE_END
 IS_WET
 IS_WET_OVERWORLD
 IS_WET_NETHER
 IS_WET_END
 IS_DRY
 IS_DRY_OVERWORLD
 IS_DRY_NETHER
 IS_DRY_END
 IS_CONIFEROUS
 IS_SPOOKY
 IS_DEAD
 IS_LUSH
 IS_MUSHROOM
 IS_MAGICAL
 IS_RARE
 IS_PLATEAU
 IS_MODIFIED
 IS_WATER
 IS_PLAINS
 IS_SWAMP
 IS_SANDY
 IS_SNOWY
 IS_WASTELAND
 IS_VOID
 IS_UNDERGROUND
 IS_PEAK
 IS_SLOPE
 IS_MOUNTAIN

## negate
they DONT spawn in this Biome

## Pools:
You can understand a pool with a layer system for example:  
you want the firefly to spawn in every cold forest, so you write
`    [`
      `{`
        `"type": "BIOME_DICT",`
        `"negate": false,`
        `"value": "forest"`
      `},`
      `{`
        `"type": "BIOME_DICT",`
        `"negate": false,`
        `"value": "cold"`
      `}`
    `]`

also you can make them dont spawn there:
      ....
        "negate": true,
        "value": "cold"
      ...

Pools are seperated with [ ]  
Here are 2 pools 1. plains biom, 2. every forest except cold forests
 {
   "biomes": [
     [
       {
        "type": "REGISTRY_NAME",
        "negate": false,
        "value": "minecraft:plains"
      }
    ],
    [
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "forest"
      },
      {
        "type": "BIOME_DICT",
        "negate": true,
        "value": "cold"
       }
     ]
   ]
 }