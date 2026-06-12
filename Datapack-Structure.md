A complete compat datapack for AT2 follows this directory structure:

```text
your_compat_pack/
├── pack.mcmeta
└── data/
    └── agritechtwo/
        ├── tags/
        │   └── item/
        │       └── tree_soils.json          ← add new soils to existing tags
        ├── data_maps/
        │   └── item/
        │       ├── fertilizers             ← new fertilizers
        │       └── soil_modifiers          ← soil growth modifiers
        └── recipe/
            └── planter/
                ├── crops/
                │   └── yourmod/
                │       ├── seed_one.json
                │       └── seed_two.json
                └── trees/
                    └── yourmod/
                        └── sapling_one.json
```

## pack.mcmeta
```json
{
  "pack": {
    "pack_format": 101.1,
    "description": "Your mod compatibility for Agritech"
  }
}
```
`pack_format 101.1` targets NeoForge `26.1.x.` Check [pack format versions](https://minecraft.wiki/w/Pack_format) if targeting a different version.

### Installation
Place the datapack folder (or zip it) into:
`saves/<world_name>/datapacks/`
Then run `/datapack enable "file/your_compat_pack"` in-game, or reload with `/reload`.

### Overriding Existing Recipes
To change drops or drop chances on an existing recipe, create a file at the exact same path as the original. 

Example — override wheat seeds to drop more wheat:
`data/agritechtwo/recipe/planter/crops/minecraft/wheat_seeds.json`

```json
{
  "type": "agritechtwo:crop",
  "seed": "minecraft:wheat_seeds",
  "soils": [
    "#agritechtwo:farmland_soils"
  ],
  "drops": [
    {
      "item": "minecraft:wheat",
      "min": 3,
      "max": 6,
      "chance": 1.0
    },
    {
      "item": "minecraft:wheat_seeds",
      "min": 1,
      "max": 2,
      "chance": 0.4
    }
  ]
}
```