# Datapack Changes

- Added recipes for
  - Smelting (Furnace)
  - Crafting (Crafting Table)

## Smelting (Furnace)

| Input            | Output       |
|------------------|--------------|
| Raw Copper Block | Copper Block |
| Raw Gold Block   | Gold Block   |
| Raw Iron Block   | Iron Block   |
| Rotten Flesh     | Leather      |

## Crafting (Crafting Table)

- `Input` = the items you put into the crafting table
- `Output` = the crafted items you receive
- `Uncraft` = `Output` items that can (mostly) convert back to the `Input` items
- `Vanilla` = Recipe available in Vanilla
- Plural items are listed as singular
  - 5 Iron Ingots -> 5 Iron Ingot

### Armor for Animals

| Input                                 | Output                     | Uncraft           |
|---------------------------------------|:---------------------------|:------------------|
| `Vanilla`: 7 Leather                  | 1 Leather Horse Armor      | 7 Leather         |
| 5 Copper Ingot<br>1 Saddle            | 1 Copper Horse Armor       | 5 Copper Ingot    |
| 5 Iron Ingot<br>1 Saddle              | 1 Iron Horse Armor         | 5 Iron Ingot      |
| 5 Gold Ingot<br>1 Saddle              | 1 Golden Horse Armor       | 5 Gold Ingot      |
| 5 Diamond<br>1 Saddle                 | 1 Diamond Horse Armor      | 5 Diamond         |
| 5 Netherite Ingot<br>1 Saddle         | 1 Netherite Horse Armor    | 5 Netherite Ingot |
| `Vanilla`: 3 Leather, 1 Iron Ingot    | 1 Saddle                   | 3 Leather         |
| `Vanilla`: 6 Armadillo Scute          | 1 Wolf Armor               | 6 Armadillo Scute |
| 8 Copper Ingot<br>1 Nautilus Shell    | 1 Copper Nautilus Armor    | 8 Copper Ingot    |
| 8 Iron Ingot<br>1 Nautilus Shell      | 1 Iron Nautilus Armor      | 8 Iron Ingot      |
| 8 Gold Ingot<br>1 Nautilus Shell      | 1 Gold Nautilus Armor      | 8 Gold Ingot      |
| 8 Diamond<br>1 Nautilus Shell         | 1 Diamond Nautilus Armor   | 8 Diamond         |
| 8 Netherite Ingot<br>1 Nautilus Shell | 1 Netherite Nautilus Armor | 8 Netherite Ingot |

### Armor for Players

- Armor can be crafted back into their original material
- Conversions
  - 5 = Helmet
  - 8 = Chestplate
  - 7 = Leggings
  - 4 = Boots
- Armor
  - Copper Armor = Copper Ingot
  - Iron Armor = Iron Ingot
  - Golden Armor = Gold Ingot
  - Chainmail Armor = Iron Chain (Uncraft included)
  - Diamond Armor = Diamond
- 1 Turtle Helmet = 5 Turtle Scute

### Tools

- Tools can be crafted back into their original material
- Examples
  - Diamond Axe = 3 Diamond
  - Wooden Axe = 8 Stick
    - Wooden Axe = 3 Plank, 2 Stick
    - 2 Plank = 4 Stick (Vanilla Recipe)
    - 1 Plank = 2 Stick (Assumed Ratio)
    - 3 Plank = 6 Stick
    - 6 Stick + 2 Stick = 8 Stick Total
- Conversions
  - 3 = Axe
  - 2 = Hoe
  - 3 = Pickaxe
  - 1 = Shovel
  - 1 = Spear
  - 2 = Sword
  - 4 = Throwing Disc
- Tools
  - Wooden Tools = Sticks (See example above)
  - Stone Tools = Cobblestone
  - Copper Tools = Copper Ingot
  - Iron Tools = Iron Ingot
  - Golden Tools = Gold Ingot
  - Diamond Tools = Diamond
  - NOT INCLUDED: NETHERITE
- 1 Flint and Steel = 1 Iron Ingot

### Dirt

| Input                            |      Output      |
|:---------------------------------|:----------------:|
| 1 Wheat Seed<br>1 Dirt Block     |  1 Grass Block   |
| 4 Hanging Root<br>1 Dirt Block   |  1 Rooted Dirt   |
| 1 Brown Mushroom<br>1 Dirt Block |    1 Mycelium    |
| 1 Red Mushroom<br>1 Dirt Block   |    1 Mycelium    |
| 1 Crimson Fungus<br>1 Dirt Block | 1 Crimson Nylium |
| 1 Warped Fungus<br>1 Dirt Block  | 1 Warped Nylium  |

### Dyes

| Input                                       |   Output    |
|:--------------------------------------------|:-----------:|
| 1 Charcoal                                  | 1 Black Dye |
| 1 Coal                                      | 1 Black Dye |
| 1 Red Dye<br>1 Yellow Dye<br>1 Blue Dye<br> | 3 Brown Dye |
| 1 Yellow Dye<br>1 Blue Dye<br>              | 2 Green Dye |

### Fuel

| Input      | Output | Uncraft |
|:-----------|:------:|:-------:|
| 2 Charcoal | 2 Coal |  Input  |

### Fungi

| Input               |         Output         |            Uncraft             |
|:--------------------|:----------------------:|:------------------------------:|
| 4 Brown Mushroom    | 1 Brown Mushroom Block |             Input              |
| 4 Red Mushroom      |  1 Red Mushroom Block  |             Input              |
| 1 Nether Wart Block |     9 Nether Wart      | `Vanilla`: 1 Nether Wart Block |

### Minecart + Rails

- Note on the Rail recipe:
  - Original Recipe to create Rail
    - 6 Iron Ingot + 1 Stick = 16 Rail
  - If divided by 2
    - 3 Iron Ingot = 8 Rail

| Input                   |    Output     | Uncraft                                                                |
|:------------------------|:-------------:|:-----------------------------------------------------------------------|
| 8 Rail                  | 3 Iron Ingot  | See Note Above                                                         |
| 1 Minecart              | 5 Iron Ingot  | `Vanilla`: 5 Iron Ingot                                                |
| 1 Minecart with Hopper  | 10 Iron Ingot | `Vanilla`: 1 Hopper (5 Iron Ingot, 1 Chest), 1 Minecart (5 Iron Ingot) |
| 1 Minecart with Chest   |  1 Minecart   | `Vanilla`: 1 Chest, 1 Minecart                                         |
| 1 Minecart with Furnace |  1 Minecart   | `Vanilla`: 1 Furnace (8 Stone-tier blocks), 1 Minecart                 |

### Ocean / Aquatic

| Input                                                            |       Output       |
|:-----------------------------------------------------------------|:------------------:|
| 4 Prismarine Shard<br>5 Prismarine Crystals<br>1 Diamond         | 1 Heart of the Sea |
| 1 Prismarine Shard<br>3 Prismarine Crystal<br>1 Heart of the Sea |     1 Trident      |

### Powerful / Endgame

| Input                                                                                  |          Output          |
|:---------------------------------------------------------------------------------------|:------------------------:|
| 1 End Rod<br>1 Nether Star<br>6 Phantom Membrane                                       |         1 Elytra         |
| 8 Gold Block<br>1 Golden Apple                                                         | 1 Enchanted Golden Apple |
| 2 Emerald Block<br>1 Eye of Ender<br>3 Gold Block<br>1 Diamond Block<br>2 Blaze Powder |    1 Totem of Undying    |

### Uncategorized

| Input                                               | Output              | Uncraft |
|:----------------------------------------------------|:--------------------|:-------:|
| 1 Lava Bucket<br>1 Water Bucket                     | 1 Obsidian          |         |
| 1 Ghast Tear<br>8 Obsidian                          | 8 Crying Obsidian   |         |
| 1 Blackstone<br>4 Gold Nugget                       | 1 Gilded Blackstone |         |
| 1 Stick<br>6 Stone<br>1 Gold Ingot<br>1 Gold Nugget | 1 Bell              |         |
| 1 Beetroot Soup                                     | 1 Bowl              |         |
| 1 Rabbit Stew                                       | 1 Bowl              |         |
| 9 Gravel                                            | 1 Flint             |         |
| 1 Filled Map                                        | 1 Map (Empty)       |         |
| 9 String                                            | 1 Cobweb            |  Input  |
| 1 Rabbit Hide<br>1 String                           | 1 Bundle            |         |
| 1 Honey Block<br>1 Piston                           | 1 Sticky Piston     |         |

### Uncraft

- Vanilla recipes that can now be un-crafted

| Input              | Output            |
|--------------------|-------------------|
| 1 Amethyst Block   | 4 Amethyst Shard  |
| 1 Block of Quartz  | 4 Nether Quartz   |
| 1 Bricks (Block)   | 4 Brick           |
| 1 Clay (Block)     | 4 Clay Ball       |
| 1 Glowstone        | 4 Glowstone Dust  |
| 1 Honeycomb Block  | 4 Honeycomb       |
| 1 Magma Block      | 4 Magma Cream     |
| 1 Melon            | 9 Melon Slice     |
| 1 Nether Bricks    | 4 Nether Brick    |
| 3 Bone Meal        | 1 Bone            |
| 4 Straw Bed        | 3 Hay Block       |
| 3 Moss Carpet      | 2 Moss Block      |
| 3 Pale Moss Carpet | 2 Pale Moss Block |

#### Snow / Ice

| Input               | Output       |
|---------------------|--------------|
| 1 Packed Ice        | 9 Ice        |
| 4 Packed Ice Bricks | 4 Packed Ice |
| 1 Blue Ice          | 9 Packed Ice |
| 1 Snow Block        | 4 Snowball   |
| 4 Snow Bricks       | 4 Snow Block |

#### Wool

| Input    | Output | Uncraft                         |
|----------|--------|---------------------------------|
| 1 Bed    | 3 Wool | `Vanilla` Bed: 3 Wool, 3 Planks |
| 3 Carpet | 2 Wool | `Vanilla` 2 Wool = 3 Carpet     |

- Black
- Blue
- Brown
- Cyan
- Gray
- Green
- Light Blue
- Light Gray
- Lime
- Magenta
- Orange
- Pink
- Purple
- Red
- White
- Yellow
