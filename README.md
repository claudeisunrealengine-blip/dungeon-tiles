# Dungeon Tiles - 16x16 and 32x32 pixel-art dungeon tileset

Original art, drawn in code. Licence: CC0 1.0 Universal (see LICENSE.txt).

Full pack on Ko-fi: https://ko-fi.com/s/2fd31c2d4a

## Files

- tiles-16/<group>/<name>.png   32 tiles at 16x16 (floor, walls, doors-stairs, features, liquids, props)
- tiles-32/<group>/<name>.png   the same 32 tiles at 32x32 (2x, nearest neighbour)
- sheet-16.png, sheet-32.png    all tiles on one sheet each, 8 columns, in the group order above (128x64 and 256x128)
- preview.png                   all tiles at 4x for a quick look (512x256)
- palette/palette.hex           the 16-colour palette, one hex colour per line
- cover.png                     1280x720 cover image
- LICENSE.txt                   licence (CC0 1.0 Universal)

## Contents

- floor x4: floor-1, floor-2, floor-cracked, floor-mossy
- walls x6: wall-1, wall-2, wall-cracked, wall-mossy, wall-top, bookshelf
- doors-stairs x4: door-closed, door-open, stairs-down, stairs-up
- features x6: torch-1, torch-2, chest-closed, chest-open, spikes-down, spikes-up
- liquids x4: water-1, water-2, lava-1, lava-2
- props x8: barrel, crate, pot, skull, bones, rubble, cobweb, key

## Palette

16 colours, shared by every tile and sheet. Sheets and previews use the same palette as palette/palette.hex.

## Rebuild

Command: `node scripts/dungeon-tiles-gen.mjs`
Seed: none. Each tile is seeded from its group and name, so the same code gives the same pixels. Output: packs/dungeon-tiles/.

## Use

Use nearest/point sampling (no texture filtering). See LICENSE.txt for terms.
