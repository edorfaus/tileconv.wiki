This is a brief overview of the various retro consoles that are known to be supported (to at least some degree), and the tile graphics formats they support - with notes as to which of our codec(s) implement that format.

[TP]: https://pkg.go.dev/github.com/edorfaus/tileconv#TilePlanar
[RP]: https://pkg.go.dev/github.com/edorfaus/tileconv#RowPlanar
[TRPP]: https://pkg.go.dev/github.com/edorfaus/tileconv#TileRowPairPlanar
[P]: https://pkg.go.dev/github.com/edorfaus/tileconv#Packed

## NES / Famicom

Based on [this documentation](https://www.nesdev.org/wiki/PPU_pattern_tables).

Tiles are 2bpp planar-per-tile: first plane is all the low bits, second is all the high bits; each byte of a plane is one row.

Implemented by: [`tileconv.TilePlanar`][TP]`{BitDepth: tileconv.BD2}`

## SNES

Based on [this documentation](https://snes.nesdev.org/wiki/Tiles).

There are several different tile formats:
* 2bpp: planar-per-row, low bits are in the low byte of each VRAM word.  
  Implemented by:
    * [`tileconv.RowPlanar`][RP]`{BitDepth: tileconv.BD2}`
    * [`tileconv.TileRowPairPlanar`][TRPP]`{BitDepth: tileconv.BD2}`

* 4bpp: planar mixed: same as 2 consecutive 2bpp tiles, which means that each VRAM word contains 2 planes of one row, but the words for one row are separated.  
  Implemented by: [`tileconv.TileRowPairPlanar`][TRPP]`{BitDepth: tileconv.BD4}`

* 8bpp: planar mixed: same as 4 consecutive 2bpp tiles (or 2 consecutive 4bpp tiles).  
  Implemented by: [`tileconv.TileRowPairPlanar`][TRPP]`{BitDepth: tileconv.BD8}`

* mode 7: packed-pixel: 8-bit palette indices, stored in the high byte of each VRAM word. Since the hardware supports writing to only the high bytes, interleaving with zeroes is not necessary.  
  Implemented by: [`tileconv.Packed`][P]`{BitDepth: tileconv.BD8}`

There are also two Direct Color (DC) tile formats (variants of 8bpp and mode 7), that do not use a palette but directly encodes the colors for each pixel.
This library does not currently aim at supporting them (as it is focused on paletted images), but since they are technically similar to their non-DC counterparts, some workarounds can be viable:

* mode 7 Direct Color: packed-pixel: 8-bit color, BBGGGRRR format.  
  Not directly supported, but if your input image uses the correct palette, then the same codec as for mode 7 can be used.

* 8bpp Direct Color: incomplete planar mixed: the tile graphics do not encode all of the color information.  
  Not fully supported, but if you can handle the extra color bits (in the tilemap) yourself, and can have the input image only contain the color bits that go into the tile graphics area, using the correct palette, then the same codec as for 8bpp can be used.

## Game Boy

Based on [this documentation](https://gbdev.io/pandocs/Tile_Data.html).

Tiles are 2bpp planar-per-row: each row is one byte of the low bits, then one byte of the high bits, then repeat for the next row.

Implemented by:
* [`tileconv.RowPlanar`][RP]`{BitDepth: tileconv.BD2}`
* [`tileconv.TileRowPairPlanar`][TRPP]`{BitDepth: tileconv.BD2}`

## GBA

Based on [this documentation](https://problemkaputt.de/gbatek.htm#lcdvramcharacterdata).

There are two different tile formats:

* The 8bpp format is a basic packed-pixel format, one byte per pixel.  
  Implemented by: [`tileconv.Packed`][P]`{BitDepth: tileconv.BD8}`

* The 4bpp format is also a packed-pixel format, but with the nibbles swapped - for each pair of pixels, the leftmost one is placed in the low nibble of the byte.  
  This has not been implemented yet.
