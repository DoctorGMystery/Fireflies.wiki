To edit the spawning Biomes of the firefly, go to the file 'firefly_spawns.json' in .minecraft/config/fireflies folder

type: REGISTRY_NAME, BIOME_DICT, BIOME_CATEGORY  
negate: true/false  
value: minecraft:jungle(REGISTRY_NAME), forest(BIOME_DICT), savanna(BIOME_CATEGORY), ...

== REGISTRY_NAME 
'modid':'biomename'

== BIOME_DICT 
hot | cold | sparse | dense | wet | DRY | savanna | coniferous | jungle | spooky | dead | lush | mushroom | magical | rare | plateau | modified | ocean | river | water | mesa| forest | plains | mountain | hills | swamp | sandy | snowy | wasteland | beach | viod | overworld | nether | end

== BIOME_CATEGORY 
taiga | extreme_hills | jungle | mesa | plains | savanna | icy | the_end | beach | forest | ocean | desert | river | swamp | mushroom | nether | rain | snow | frozen

== negate
they DONT spawn in this Biome

== Pools:
You can understand a pool with a layer system for example:  
you want the firefly to spawn in every cold forest, so you write
    [
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "forest"
      },
      {
        "type": "BIOME_DICT",
        "negate": false,
        "value": "cold"
      }
    ]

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