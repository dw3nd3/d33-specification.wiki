# Tutorial

## Getting started

The first thing you need is a [d33 browser](4-Tools.md). For this tutorial we will assume you are using **tr4sg0**, a d33 browser made in python.

Create an `example.d33` file with the following contents:

```txt
D33-ROOM
LAY ################
    #..............#
    #..@........T..#
    #..............#
    ############.###
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    #..............#
    ################
    MAP T rule[greet]
    RUL greet _ : say[Hello World!]
D33-END
```

and then use tr4sg0 to open it:

```sh
python t40.py example.d33
```

Congratulations! You have just created and opened your first dw3nd3 room. Move around with the arrow keys and interact with the world using the <kbd>E</kbd> key.

Try modifying the file by adding anything before `D33-ROOM` or `D33-END` and load it again. You will see nothing changes. This is because a d33 room is defined between them, and everything else is ignored. This makes it possible to embed rooms inside HTML pages, code comments and very different file formats.

## Laying out the room

As you will have noticed, the `LAY` directive defines the layout of the tiles. The first thing you must know is that every d33 room must be 16x16. This might seem too restrictive at first, but you'll get used to it.

There are some predefined tiles you can use:

|Character|Tile|
|---|---|
`.`| Empty
`#`| Wall
`T`| Sign
`O`| Chest
`E`| Door

The special character `@` is used to set the starting point of your avatar, but counts as `.` for all other purposes. These tiles are solid except the empty one.

## Customizing the room

### Color palette and custom sprites

Every room has a four color palette. You can set it with with the `PAL` directive and four hex values:

```
PAL 000000 ffffff ff0000 0000ff
```

Each color corresponds, in order, to a letter: `a`, `b`, `c` and `d`, respectively. With this, you can define your own sprites. A sprite always takes the space of a single tile, which has the dimensions of 8x8 pixels.

Sprites are defined by the `SPR` directive and an ID. This must be at least 3 characteres long, and be lowercase.

```
SPR my_sprite
    aaaaaaaa
    abbbbbba
    abccccba
    abccccba
    abccccba
    abddddba
    abbbbbba
    aaaaaaaa
```

Then, you can change the sprite for a given character in the layout, using `MAP`. In this example we overwrite the default sprite for `T`.

```
MAP T sprite[my_sprite]
```

And here we set the sprite for a new character in the layout.

```
MAP A sprite[my_sprite]
LAY ................
    .....AAAAA......
    @...............
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
    ................
```

### Solid tiles

With the `MAP` directive you can also change the collision flag of a tile, to make it solid:
```
MAP A wall[1]
```

### Altering single tiles

Up to this point, if you wanted to alter a single tile on the grid, you would need to reserve a specific character to use in the layout, and then set the sprite and collision you needed. But there's another way: using `MAP` with the tile position.

As the grid is 16x16, you can use two hexadecimal values (that make up a byte) to address a single tile.

```
MAP 1f wall[1]
```
 This makes solid the tile on the second row from the top, and the last column from the left.

## Building a narrative
### The inventory: the client's state


### Basic rule usage

To interact with a tile


## Linking rooms

## Reducing the room size