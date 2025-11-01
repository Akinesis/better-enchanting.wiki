# ⚙ Configuration and compatibility
You can find a configuration file named `enchantment_ingredients.json` that lets you edit which ingredients should be used for each enchantment.<br />

## Editing existing configuration :
The conif file is in Json format and consist of a sucetion of Json object index by the enchantment internal identifier (Ex. : `"minecraft:thorns"` reference the vanillia enchant [Thorns](https://minecraft.wiki/w/Thorns)).
Inside the brakets `[]` is a list of items defined by their internal identifier (E.G.: `"minecraft:cactus"` reference the Minecraft [cactus](https://minecraft.wiki/w/Cactus)),  and separated by a comma `,`. The first item correspond to the levl 1 enchant, the second item to the level 2 encahnt etc...
So in the above exemple for the Thorns enchant : <br/>
```
"minecraft:thorns": [
    "minecraft:cactus",
    "minecraft:pufferfish_bucket",
    "betterenchanting:essence_of_thorn"
]
```
The Thorns entry will require Cactus fot `Thorns I`, Pufferfish Buckt for `Thorn II` and an Essence Of Thorn for `Thorns III`.
Each enchantments entries are also separated by a comma `,`.<br/>
You can edit existing entries of present enchantment by modifying items entries for enchantments.
Be sure to respect the same naming convention as the one above. You can reference vanilla items or moded ones. If you do reference modded itmes, be sure to have the mod instaled as well, as it may crash your game if it's not.<br/>
If you do not put an item entry for each possible level, the missing ones will be replace by the [Barrier Block](https://minecraft.wiki/w/Barrier). If you put more entries than the max level for the enchantment (Ex. : putting a seconf entry for [Mending](https://minecraft.wiki/w/Mending)), the exceeding entries will be ingnored.

You can reference any items from Minecraft or another mod as long as you follow the standard naming convention `modName:item_name`.<br/>


## Adding configuration for modded enchantment :

To add compatibility for a modded enchantment not natively supported by the mod, simply put a new entry at the end en the file (the closing `}` at the end of the `enchantment_ingredients.json` file).
You have to respect the same naming convention and format explained in th precedent section.

Exemple for an hypotetical enchant named `My Custom Enchant` of the mod `My Custom Mod` with an internal name of `my_custom_mod:my_custom_enchant` and three levels will have the folowing entrie : 

```
 //[All the config file ...]
  "minecraft:channeling": [
    "betterenchanting:essence_of_channeling"
  ],
  "`my_custom_mod:my_custom_enchant": [
    "minecraft:bone_block",
    "the_bumblezone:porous_honeycomb_block",
    "my_custom_mod:my_rare_custom_item"
  ],
}
```

## Modifying indvidual costs of enchantment level :

You can change specicific ingredients and cost for each enchantment level separatly via the use of datapack.
By adding entry with the correct synthax in the repertory ```data/betterenchanting/enchanting``` you can choose which ingredient and in which quantity is requiered for each separate level of the enchant. Each new enchantement data need to be in their own file.
You can specify either or the the new ingredient or the quantity of said ingredient.
### Note : If you just whant to change the ingredeitns and not it's cost, i strongly zdvise to use the configuration system showned above.

**_Changing Mending ingredient and cost_**
```
{
  "enchantment": "minecraft:mending",
  "ingredients": [
    {
      "level": 1,
      "ingredient": "minecraft:cobblestone",
      "count": 64
    }
  ]
}
```

**_Changing Cost of Unbreaking 2 and changing cost and ingredients of Unbreaking 3_**
```
{
  "enchantment": "minecraft:unbreaking",
  "ingredients": [
    {
      "level": 2,
      "count": 64
    },
    {
      "level": 3,
      "ingredient": "minecraft:stone",
      "count": 27
    }
  ]
}
```

### This mod has full compatibility (with custom items and recipes) for the following mods :
- [https://modrinth.com/datapack/neoenchant](https://modrinth.com/datapack/neoenchant)
- [https://modrinth.com/mod/the-bumblezone-fabric](https://modrinth.com/mod/the-bumblezone-fabric)
- [https://modrinth.com/datapack/dungeons-and-taverns](https://modrinth.com/datapack/dungeons-and-taverns)
- [https://modrinth.com/mod/horseshoes](https://modrinth.com/mod/horseshoes)