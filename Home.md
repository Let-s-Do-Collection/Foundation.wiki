# [Let's Do] Foundation

The shared library behind the Let's Do mods (Minecraft 1.21.1, Fabric & NeoForge via Architectury).

Foundation holds the things every Let's Do mod needs but no single mod should own: HUD panels, tooltips, seats, storage
shelves, food with effects, particles, banners and a handful of helpers. Players never install it by hand – every mod
ships it inside its own jar (jar-in-jar), and the loader always picks the newest copy.

## What's inside

| Area | Package | What it gives you | Guide |
|---|---|---|---|
| HUD panels | `overlay` | "Look at a block, see what to do" panels | [Guide](HUD-Panels) |
| Creative tabs | `client.creative` | Categories as side tabs on the left of your creative tab | [Guide](Creative-Tabs) |
| Armor | `armor`, `client.armor` | Textured and dyeable armor items, custom 3D armor models, armor sets with set tooltips | [Guide](Armor) |
| Model templates | `assets/foundation/models` | Shared parent models for cabinets, drawers, tables and wall decorations | [Guide](Model-Templates) |
| Tooltips | `tooltip` | "Can be placed" + `[SHIFT]` details, coloured tooltip borders | [Guide](Tooltips) |
| Rarity | `rarity` | Custom item rarities: solid, gradient and animated name colors with a label line | [Guide](Rarity) |
| Particles | `particle`, `registry` | Soup, steam, water, dye splash, feather, firefly, drifting leaves/fluff | [Guide](Particles) |
| Ambience | `ambient` | Fireflies around lanterns at night | [Guide](Ambience) |
| Seats | `seat`, `block` | Chairs, benches, anything you can sit on | [Guide](Seats) |
| Storage | `storage` | Shelves / racks that show their items, ready-made wall shelf | [Guide](Storage) |
| Food | `food` | Food & drinks with effects, placeable dishes, ingredient effects | [Guide](Food) |
| Blocks | `block` | Facing, line-connecting, stackable, cake, berry bush, sink, wardrobe, dresser, window, shutter … | [Guide](Blocks) |
| Woods | `wood`, `client.wood` | Signs, hanging signs, boats and chest boats for custom wood types | [Guide](Woods) |
| Menus | `menu` | Filtered slots, result slots with XP | [Guide](Menus) |
| Mob AI | `entity.ai` | Attack goal that waits for the animation, random idle actions | [Guide](Mob-AI) |
| Banner | `banner` | The Completionist Banner every mod gets | [Guide](Banner) |
| Recipes | `recipe`, `compat` | Recipe unlock book, REI/JEI layout helpers | [Guide](Recipes) |
| Utilities | `util`, `render`, `text`, `advancement` | Registration, shapes, dyeing, item rendering, triggers … | [Guide](Utilities) |
| Compostables | `compostable` | Compostable items on Fabric and NeoForge | [Guide](Compostables) |
| Villager trades | `trade` | Sell and buy trades for emeralds | [Guide](Villager-Trades) |
| Zombie equipment | `entity.equipment` | Items for spawning zombies, without your own mixin | [Guide](Zombie-Equipment) |
| Flammables | `flammable` | Make blocks burn like wood, wool, hay or plants, or with custom fire odds | [Guide](Flammables) |
| Mimic blocks | `block.mimic`, `client.mimic` | Blocks that take on the texture of an applied block or show a stored block | [Guide](Mimic-Blocks) |

Coming from Farm & Charm's old helpers? See the [migration table](Migration).
