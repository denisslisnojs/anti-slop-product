# Colour

Models return to the same few palettes: white with blue, cream with terracotta, near-black with one bright accent. A palette put together by a person with a trained eye breaks that habit. The ones below come from Sanzo Wada (1883 to 1967), a Japanese painter and costume designer who published studies of colour combinations in the 1930s. A later book collects 348 of them.

Skip the table when the product already has brand colours or a design system, or the user named the colours. The rules for using a palette still apply.

## What his combinations have in common

Measured on the 228 combinations of three or four colours:

- **One loud colour at most** in 210 of them. The rest are quieter.
- **Strong and quiet together** in 208. Equal strength everywhere is rare.
- **Clearly different lightness:** about a third of the scale between the lightest and the darkest.
- **Relatives and one stranger:** more than half join neighbouring hues with one from the far side.
- **No white, and black in only 17.** The ground is a colour too: mint, sky, pink, butter, navy, deep green, plum.

If you build a palette yourself, build it like this.

## How to use one

1. **Start from the atmosphere,** not from a favourite. Take a different ground for each of the three drafts, and not the ground of your last project. Do not take the first row.
2. **Give every colour a job:** ground, action, the others for content. The action colour appears on the action and nowhere else.
3. **Choose the strength of the ground.** Full for something opened for a minute, a presentation, a game. The calm version for a tool that is open all day. A small app can carry far more colour than you expect.
4. **Quieter versions keep their hue.** For a large area move the lightness towards the ground and lower the strength a little, for example in `oklch()`. Do not blend two colours of the palette, and do not lay one half transparent over another: opposite hues turn to mud.
5. **On a dark ground, yellow and orange stay small and bright.** Darkened, they become brown or olive. Give large areas a lighter step of the ground, or a blue, green, violet or red.
6. **Text is tinted** towards the palette, very dark or very light. Check it: 4.5 to 1 at least. Middle tones hold neither dark nor light text, so move their lightness until one of them passes.
7. **States need their own colours.** Error, warning and success must not be mistaken for content. If the palette has no fitting colour, add one and match its strength to the rest.
8. **Do not add more colours** to make it richer. Use another lightness of those you have.

The colours are from the 1930s, the screen is not. Large type, space, and current shapes keep it modern. Brown, mustard and olive in large areas, or paper texture around them, make it look old.

Look at the result on a real screen before you decide. Colours that look good as stripes can fail as an interface.

## Thirty combinations that work on screens

Chosen by eye from the 131 that contain a usable ground, tried on one sample screen, and checked: text on the ground has at least 7 to 1, the label on the action at least 4.5 to 1. The number is the one in the book. The roles, the calm grounds and the text colours are ours, not Wada's.

An asterisk means that the action is close in lightness to its ground. Its label carries it, so give it size and a clear shape, and do not use that colour for thin lines, icons or text.

| No. | Ground | Calm ground | Action | Others | Text | Label |
|---|---|---|---|---|---|---|
| **Mint** | | | | | | |
| 163 | Turquoise Green `#b5decc` | `#e8f8f1` | Antwarp Blue `#007190` | Apricot Yellow `#ffdd00` | `#0c252e` | `#edf7fb` |
| 272 | Turquoise Green `#b5decc` | `#e8f8f1` | Orange `#f37420` * | Pale Lemon Yellow `#ffefae`, Salvia Blue `#97acc8` | `#2f1c12` | `#2f1c12` |
| 300 | Turquoise Green `#b5decc` | `#e8f8f1` | Grenadine Pink `#f48067` * | Cream Yellow `#fdbf68`, Calamine Blue `#78cdd0` | `#301b17` | `#301b17` |
| 346 | Turquoise Green `#b5decc` | `#e8f8f1` | Rosolanc Purple `#b73f74` | Light Green Yellow `#c7d14f`, Andover Green `#6d7e77` | `#2f1a22` | `#fcf2f5` |
| **Sky and ice** | | | | | | |
| 167 | Pale King's Blue `#a7d4e4` | `#e5f7fe` | Vandar Poel's Blue `#064f6e` | Ecru `#c2ae93` | `#0f2430` | `#eef7fc` |
| 196 | Pale King's Blue `#a7d4e4` | `#e5f7fe` | Blue Violet `#6450a1` | Citron Yellow `#b2b73e` | `#221e31` | `#f5f4fd` |
| 213 | Pale King's Blue `#a7d4e4` | `#e5f7fe` | Apricot Yellow `#ffdd00` * | Vinaceous Cinnamon `#eea78c` | `#301c14` | `#301c14` |
| 250 | Nile Blue `#bce4e5` | `#e7f7f7` | Peach Red `#f15a30` * | Pyrite Yellow `#cab356`, Sea Green `#00b49b` | `#301b16` | `#301b16` |
| 345 | Nile Blue `#bce4e5` | `#e7f7f7` | Blue Violet `#6450a1` | Hay's Russet `#793327`, Venice Green `#62c6bf` | `#301b17` | `#fdf2f0` |
| **Pink and peach** | | | | | | |
| 273 | Hermosa Pink `#f9c1ce` | `#ffeef2` | Pansy Purple `#7d133a` | Sudan Brown `#a36752`, Neutral Gray `#b6bfc1` | `#301a1f` | `#fdf2f4` |
| 334 | Seashell Pink `#fdd4bd` | `#fff0e6` | Antwarp Blue `#007190` | Olive `#837e31`, Yellow Green `#afd472` | `#0c252e` | `#edf7fb` |
| **Butter** | | | | | | |
| 195 | Pale Lemon Yellow `#ffefae` | `#f8f4e3` | Spinel Red `#f27291` * | Neutral Gray `#b6bfc1` | `#301a1f` | `#301a1f` |
| 261 | Pale Lemon Yellow `#ffefae` | `#f8f4e3` | Red `#a72144` | Calamine Blue `#78cdd0`, Warm Gray `#a1a39a` | `#301a1d` | `#fdf2f3` |
| 281 | Pale Lemon Yellow `#ffefae` | `#f8f4e3` | Antwarp Blue `#007190` | Benzol Green `#00978d`, Cobalt Green `#96d1aa` | `#0c252e` | `#edf7fb` |
| **Cream and sand** | | | | | | |
| 135 | Sulpher Yellow `#f5ecc2` | `#f7f4e3` | Cossack Green `#437742` | Salvia Blue `#97acc8` | `#172617` | `#f1f7f0` |
| 209 | Ivory Buff `#ebd3a2` | `#faf3e3` | Yellow Orange `#f99d1b` * | Salvia Blue `#97acc8` | `#162232` | `#162232` |
| 326 | Sulpher Yellow `#f5ecc2` | `#f7f4e3` | Peach Red `#f15a30` * | Yellow Green `#afd472`, Night Green `#87c540` | `#301b16` | `#301b16` |
| **Navy** | | | | | | |
| 141 | Dark Tyrian Blue `#12354e` | `#12354e` | Orange `#f37420` | Yellow Green `#afd472` | `#eff6fd` | `#122431` |
| 232 | Deep Indigo `#051230` | `#051230` | Carmine `#cc1236` | Pinkish Cinnamon `#eeb480` | `#f1f5fe` | `#f1f5fe` |
| **Deep green** | | | | | | |
| 166 | Deep Slate Green `#112f2c` | `#112f2c` | Grenadine Pink `#f48067` | Naples Yellow `#fbe6a0` | `#edf8f6` | `#0a2724` |
| 271 | Deep Slate Green `#112f2c` | `#112f2c` | Pomegranite Purple `#b71f57` * | Cobalt Green `#96d1aa`, Green Blue `#099197` | `#edf8f6` | `#edf8f6` |
| 284 | Dusky Green `#004f46` | `#004f46` | Apricot Yellow `#ffdd00` | Eugenia Red `#e2625e`, Sea Green `#00b49b` | `#edf8f6` | `#0b2723` |
| **Violet and plum** | | | | | | |
| 265 | Dull Violet Black `#1e0e3f` | `#1e0e3f` | Apricot Yellow `#ffdd00` | Old Rose `#d46d7a`, Olive Yellow `#a6a159` | `#f5f4fd` | `#221e31` |
| 277 | Dull Violet Black `#1e0e3f` | `#1e0e3f` | Spinel Red `#f27291` | Rosolanc Purple `#b73f74`, Olive `#837e31` | `#f5f4fd` | `#221e31` |
| 295 | Dull Violet Black `#1e0e3f` | `#1e0e3f` | Yellow `#fff200` | Cream Yellow `#fdbf68`, Blue `#006eb8` | `#f5f4fd` | `#221e31` |
| 314 | Dusky Madder Violet `#4e1d4c` | `#4e1d4c` | Eosine Pink `#f37f94` | Hay's Russet `#793327`, Deep Lyons Blue `#1c4286` | `#faf2f9` | `#2b1b2a` |
| 331 | Dull Violet Black `#1e0e3f` | `#1e0e3f` | Indian Lake `#c53c69` | Light Mauve `#9a72aa`, Violet `#4f4086` | `#f5f4fd` | `#f5f4fd` |
| **Slate and near-black** | | | | | | |
| 202 | Slate Color `#34454c` | `#34454c` | Cobalt Green `#96d1aa` | Turquoise Green `#b5decc` | `#edf7fb` | `#0c252e` |
| 256 | Black `#111314` | `#111314` | Orange `#f37420` | Vinaceous Cinnamon `#eea78c`, Dull Viridian Green `#009465` | `#edf7fc` | `#0d252f` |
| 276 | Black `#111314` | `#111314` | Yellow Green `#afd472` | Eosine Pink `#f37f94`, Seashell Pink `#fdd4bd` | `#edf7fc` | `#0d252f` |

The screen values are approximate, because the book is printed. Some web versions convert the print values directly and give neon colours; these use a print profile.

All 348 are in the open data set [dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) (MIT), which corrects the data of [sanzo-wada](https://github.com/dblodorn/sanzo-wada) (MIT). You can look through them at [sanzo-wada.dmbk.io](https://sanzo-wada.dmbk.io/).
