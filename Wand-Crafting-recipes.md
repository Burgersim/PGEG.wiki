Wand crafting is done by right-clicking a block with a wand of the right level, and having enough mana. Here is an example of a recipe:

```{
  "type": "pgeg:crafting_wand",
  "group": "enchanting",
  "input": {
    "item": "minecraft:cauldron"
  },
  "result": "pgeg:spell_cauldron",
  "wands": [
    {
      "tag": "pgeg:wand_level_1"
    }
  ],
  "mana_cost": 20.0
}
```

This makes a spell cauldron out of a normal cauldron, by using at least a wand that is level 1, and using 20 of your Mana.