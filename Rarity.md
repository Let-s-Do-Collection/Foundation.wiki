# Rarity (`net.satisfy.foundation.rarity`)

A rarity that isn't tied to the vanilla `Rarity` enum. It can be one solid color, a gradient over the item name, or a gradient that slowly scrolls. Foundation recolors the name in the tooltip, the held-item name above the hotbar, and adds a label line under the name.

## Using a rarity

```java
FoundationRarities.register(MY_SWORD.get(), FoundationRarity.LEGENDARY);
```

Register on the client or common side, it is just a lookup. Items without a rarity are untouched, so this works next to vanilla rarities.

## Built-in rarities

| Rarity | Label | Look | Colors | Frame |
|---|---|---|---|---|
| `COMMON` | Common | solid | `#C0CCC7` | ✔ |
| `UNCOMMON` | Uncommon | solid | `#99F189` | ✔ |
| `RARE` | Rare | solid | `#8DB6DC` | ✔ |
| `EPIC` | Epic | solid | `#BB75D3` | ✔ |
| `MYTHIC` | Mythic | gradient | `#FFD166` → `#E58B3A` | – |
| `LEGENDARY` | Legendary | gradient | `#F7CB58` → `#FFFF80` → `#F7CB58` | ✔ |
| `CELESTIAL` | Relic | gradient | `#8C8C8C` → `#E6E6E6` → `#8C8C8C` | ✔ |
| `DIVINE` | Artifact | gradient | `#FFF8E1` → `#FFD166` → `#E9A4C6` → `#FFF8E1` | – |
| `ETERNAL` | Endless | animated | `#FF4D4D` → `#FFA08A` → `#D42A2A`, one loop takes 8 seconds | ✔ |

The constant names are the ids (`celestial`, `divine`, `eternal`), the label is what players see.

## Your own rarity

```java
public static final FoundationRarity SUNSET = FoundationRarity.gradient("mymod:sunset", 0xFF8A5C, 0xFFD166);
public static final FoundationRarity AURORA = FoundationRarity.animated("mymod:aurora", 0x72C9E8, 0xB8F2C8, 0xD6B3FF);
public static final FoundationRarity MOSS   = FoundationRarity.solid("mymod:moss", 0x78C878);
```

* `solid(id, color)` – one color.
* `gradient(id, colors...)` – colors are spread evenly over the name, first to last.
* `animated(id, colors...)` – colors loop around the name and scroll over time, the last color blends back into the first.

Colors are `0xRRGGBB`.

## Label line

The tooltip gets a second line with the rarity name, colored like the item name. The key comes from the id:

| Id | Lang key |
|---|---|
| `"legendary"` (no namespace, Foundation) | `rarity.foundation.legendary` |
| `"mymod:sunset"` | `rarity.mymod.sunset` |

Foundation ships the texts for its nine rarities in English and German. For your own rarities add the key to **your** lang file:

```json
"rarity.mymod.sunset": "Sunset"
```

## Notes

* The name is recolored letter by letter, bold/italic/etc. of the original name are kept.
* Animation is time based, so it keeps moving while a tooltip is open and needs nothing from you.
* The hotbar name uses a mixin (`GuiMixin`) on `Gui#renderSelectedItemName`. If another mod replaces that call, only the hotbar name falls back to the vanilla color, tooltips still work.

## Tooltip frames

Items with a rarity get a framed tooltip: a nine-slice sprite around the tooltip and the item icon next to the name.
Foundation picks the sprite from the rarity id:

| Id | Sprite |
|---|---|
| `"legendary"` | `assets/foundation/textures/gui/sprites/tooltip/legendary.png` |
| `"mymod:sunset"` | `assets/mymod/textures/gui/sprites/tooltip/sunset.png` |

No sprite → normal tooltip, only the name color changes. Foundation ships frames for all built-in rarities except `MYTHIC` and `DIVINE`.

Your own frame needs a `.png.mcmeta` next to the texture:

```json
{"gui":{"scaling":{"type":"nine_slice","width":64,"height":74,"border":{"left":12,"top":36,"right":12,"bottom":12}}}}
```

The frame reaches 12 px around the tooltip, Foundation keeps the tooltip far enough from the screen edge.
Empty lines become small spacers, a footer line that is repeated (e.g. the mod name) is only shown once.

The same frames are used for creative tab tooltips, see [Creative Tabs](Creative-Tabs#tab-tooltips).

## Config

Players can switch both parts off in Foundation's config ([Config](Config)): `enableRarityColors` (name colors and label) and `enableImprovedTooltips` (frames).
