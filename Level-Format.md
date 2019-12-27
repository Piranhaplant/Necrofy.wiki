# General

Level pointers start at SNES $9F:8002 or PC $0F:8202. All pointers are 2 bytes each and are relative to the 9F bank.

All data is stored in little-endian format.

All pointers are in SNES format. 2 byte pointers are relative to the 9F bank.

# Level Format

## Header

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|TILESETPTR- BACKGRDPTR- TLSTCOLPTR- TLSTGFXPTR-
10|PALETTEPTR- SPRTPLTPTR- PLTANIMPTR- MNSTR VCTIM
20|ITEMS WIDTH HEIGT TLPRI HDTIL P1XPS P1YPS P2XPS
30|P2YPS MUSIC SOUND TITL1 TITL2 BONUS
```

* TILESETPTR - a pointer to the tileset's tile data. It stores the arrangements of tiles that make up each background tile
* BACKGRDPTR - a pointer to the arrangement of tiles in the background
* TLSTCOLPTR - a pointer to the collision data for the tileset
* TLSTGFXPTR - a pointer to the graphics for the tileset
* PALETTEPTR - a pointer to the palette for the tileset
* SPRTPLTPTR - a pointer to the sprite palette for the level
* PLLTANIMPTR - a pointer to the code for the palette animation
* MNSTR - a pointer to the level's respawning monster data
* VCTIM - a pointer to the level's victim and non-respawning monster data
* ITEMS - a pointer to the level's item data
* WIDTH - the width in tiles of the level background
* HEIGT - the height in tiles of the level background
* TLPRI - 8x8 graphics tiles strictly less than this value have priority
* HDTIL - Hide tiles. 8x8 graphics tiles strictly greater than this value will not be shown
* P1XPS - the starting x position of player 1
* P1YPS - the starting y position of player 1
* P2XPS - the starting x position of player 2
* P2YPS - the starting y position of player 2
* MUSIC - which song plays on the level
* SOUND - extra sounds that will be loaded for the level
* TITL1 - a pointer to the first page of the level title
* TITL2 - a pointer to the second page of the level title
* BONUS - a pointer to the bonus data

## Level monsters

The level monster data is listed directly after the header. Each has this format:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|CODEPOINTER EXTRADATA--
```

* CODEPOINTER - a pointer to the monster's code
  * $82:873C = UFO
  * $82:9569 = Giant Baby
  * $82:A8BB = Desert Snakeoid
  * $82:A8C3 = Grass Snakeoid
  * $82:AB95 = Palette fade
  * $82:D7CF = Tile animation
  * $83:AD33 = Giant Spider
* EXTRADATA - 4 bytes of extra data that can be used by the monster. For all standard monsters this is 2 bytes for the x position followed by 2 bytes for the y position, but for the palette fade and tile animation, the specifies a 4 byte pointer to additional data

### Palette Fade

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 
--+------------------------------------------------
00|NEWBGPALETT NEWSPRITEPL
```

* NEWBGPALETT - A pointer to the background palette to fade to
* NEWSPRITEPL - A pointer to the sprite palette to fade to

### Tile Animation

The tile animation data consists of a list of 2 byte pointers followed by 2 zero bytes. The data at each of the pointers is as follows:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 
--+------------------------------------------------
00|TILE- LENGT
```

* TILE - The 8x8 graphics tile number
* LENGT - The number of frames for this tile to be displayed

The first tile number indicates the graphics tile that will be animated. The end of the animation is indicated by a duration of either 0xFFFF or 0xFFFE. If the value is 0xFFFF, then the animation loops, otherwise it only plays once. The last tile number listed is used in place of the first tile when looping.

After all of the monsters is 4 zero bytes.

## Tile data

This data is compressed (see ZAMNCompress.cs). Once decompressed, this is the format:
Each tile gets 2 bytes. The first byte tells which graphics tile to use. The second bytes individual bits set properties for the tile.

XYTPPPPG

* X - Flip the tile horizontally
* Y - Flip the tile vertically
* T - Tile priority (not used here, actual tile priority is set in level header)
* P - The palette to use for the tile. Note that the lowest bit is always 0 since the tileset uses the upper 8 palettes
* G - Use the second graphics page (add 0x100 to the original tile number)

Each full background tile is made of 64 of these. The tileset has 256 background tiles.

Addresses:

* $9A:C000 = Castle
* $9B:8000 = Grass
* $9B:BCB5 = Pyramid/Beach
* $9C:8000 = Office
* $9C:B6EF = Mall

## Background data

This is just the numbers of the background tiles listed from left to right, top to bottom. Each tile is 2 bytes.

## Collision data

There are 2 bytes for each graphics tile. The bits set properties of the tile. What each bit does is currently undocumented.

Addresses:

* $9B:F4D1 = Grass
* $9B:F8D1 = Pyramid/Beach
* $9C:EAAB = Castle
* $9C:EEAB = Mall
* $9C:F2AB = Office

## Graphics data

The graphics are stored in 4bpp planar format. There are 512 tiles per tileset.

Addresses:

* $98:8000 = Grass
* $98:C000 = Pyramid/Beach
* $99:8000 = Castle
* $99:C000 = Mall
* $9A:8000 = Office

## Palette data

Standard 0BBBBBGG GGGRRRRR color format. 128 colors are in the palette.

Addresses: $9E:xx76

* 8E = Grass
* 90 = Fall grass
* 91 = Snowy grass
* 92 = Night grass
* 94 = Pyramid
* 95 = Beach/Desert
* 96 = Dark beach
* 97 = Cave
* 98 = Castle
* 99 = Night castle
* 9A = Bright castle
* 9B = Dark castle
* 9C = Mall
* 9D = Dark mall
* 9E = Office
* 9F = Dark fire cave
* A0 = Light office
* A1 = Dark office
* A2 = Fire cave

## Sprite palette

Standard palette format. Is always $9E:8F76

## Palette animation

Palette animation points to different code for each animation, so there is no standard format.

Addresses:

* $80:A0AD = Castle
* $80:A0EF = Grass
* $80:A137 = Beach
* $80:A222 = Pyramid
* $80:A264 = Fire cave

## Respawning monster data

Each monster has this format:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|DD XPOS- YPOS-- RR CODEPOINTER-
```

* DD - The delay between spawns
* XPOS - The x position of the respawn location
* YPOS - The y position of the respawn location
* RR - The radius of the respawn location
* CODEPOINTER - A pointer to the monsters code
  * $81:87F8 = Zombie
  * $81:88CA = Fast Zombie
  * $81:8C17 = Mummy
  * $81:8E89 = Clone
  * $81:8F1F = Fast clone
  * $81:99DF = Martian
  * $81:9A3E = Fast martian
  * $81:ABF5 = Werewolf
  * $81:B2B0 = Evil doll
  * $81:B664 = Flame guy
  * $81:C1FB = Ant from hole
  * $81:C321 = Ant from hiding
  * $81:C3B6 = Red ant from hole
  * $81:C87B = Football player
  * $81:CCCF = Blob
  * $81:D704 = Mushroom men
  * $81:E481 = Squidmen
  * $81:E51A = Fast squidmen
  * $82:990F = Tentacle
  * $83:B277 = Spider

After all monsters is 2 zero bytes.

## Victim data

Each victim has this format:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|XPOS- YPOS- 00 00 VN 00 CODEPOINTER
```

* XPOS - The x position of the victim
* YPOS - The y position of the victim
* VN - The victim number. This specifies which victims will be available when some are lost. The victims are eliminated from highest to lowest. For the 10th victim the number should be 0x10 not 0x0A.
* CODEPOINTER - A pointer to the victims code.
  * $83:9699 = Barbecue guy
  * $83:9776 = Baby
  * $83:9843 = Trampoline girl
  * $83:993D = Army guy
  * $83:9A89 = Dog
  * $83:9BAD = Dr. Bug
  * $83:9C6D = Teacher
  * $83:9E15 = Archaeologist
  * $83:9D00 = Pool Guy
  * $83:9EBE = Cheerleader
  * $83:9FE2 = Tourists

After the 10 victims, non-respawning monsters are listed with the same format, except the victim number is always 0.

Code pointers:

* $81:983A = Chainsaw maniac
* $81:A455 = Frankenstein
* $81:C28C = Ant
* $81:D2F1 = Grass plant
* $81:D2F9 = Castle plant
* $82:EF36 = Dracula
* $82:F25D = Fire
* $83:B55E = Dr. Tongue (disappears)
* $83:B7F6 = Giant head (credit level)

After all the monsters is 2 zero bytes.

## Item data

Each item has this format:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|XPOS- YPOS- NN
```

XPOS - The x position of the item
YPOS - The y position of the item
NN - The item numer
* 0000 = Squirtgun
* 0002 = Fire Extinguisher
* 0004 = Bubble Gun
* 0006 = Weed Whacker
* 0008 = Key
* 000A = Speed Shoes
* 000C = Monster Potion
* 000E = Blue Potion
* 0010 = Mystery Potion
* 0012 = Gray Potion (unused)
* 0014 = Hamburger
* 0016 = Pop Cans
* 0018 = Tomatoes
* 001A = Popsicles
* 001C = Bananas (unused)
* 001E = First Aid Kit
* 0020 = Plates
* 0022 = Silverware
* 0024 = Ancient Artifact
* 0026 = Bazooka
* 0028 = Footballs
* 002A = Flamethrower
* 002C = Pandora's Box
* 002E = Skull Key
* 0030 = Clowns
* 0032 = Pile of Keys (only used when a player dies)
* 0034 = Secret Level
* 0036 = 1up
* 0038 = Coins
* 003A = Dollar Bills

After all of the items is 2 zero bytes.

## Tile priority

This value always corresponds to the level's tileset:
* 0057 = Office
* 0059 = Pyramid
* 0069 = Mall
* 0070 = Grass/Castle

## Extra sounds

* 00 - Chainsaw maniacs
* 01 - Werewolves
* 02 - Unused
* 03 - Evil dolls

## Hidden tiles

This is always 01FF

## Music

* 0002 = Evening of the Undead
* 0003 = Title Screen
* 0004 = Pyramid of Fear
* 0005 = Terror in Aisle Five
* 0006 = Zombie Panic
* 0007 = Chainsaw Mayhem
* 0008 = Mars Needs Cheerleaders
* 0009 = Dr. Tongue's Castle
* 000A = Unused Song
* 000B = Titanic Toddler

## Level Titles

Each word has this format:

```
  |00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
--+-----------------------------------------------
00|XP YP PL PG
```

* XP - The x position of the word in tiles
* YP - The y position of the word in tiles
* PL - The palette of the word
  * 00 = Blue dripping letters
  * 02 = Green Block letters
  * 04 = Red/Orange block letters
  * 06 = Red dripping letters
* PG - The page it should go on
  * 01 = First page
  * 00 = Second page

Then the characters are listed. Each is 1 byte.
After each word is 0xFF, or 0x00 if it is the end of the page.

## Bonus data

All of the bonuses available in the level are listed. They are 2 bytes each.

* 0004 = All Victims Saved
* 0006 = Ten Cheerleader
* 0008 = Massive Destruction
* 000A = Pass Completion
* 000C = Weed Cutting
* 000E = No Bazooka Fired
* 0010 = Monster Frozen
* 0012 = Extermination
* 0014 = Chainsaw Begone
* 0016 = Fish Fry
* 0018 = Frankenstein Destroyed
* 001A = Martian Bubbled
* 001C = Alien Invasion Repulsed
* 001E = Vampire Destroyed
* 0020 = Secret Bonus

After all of the bonuses is 2 zero bytes.