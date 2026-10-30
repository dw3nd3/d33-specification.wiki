# Tutorial

## Getting started

The first thing you need is a [d33 browser](3-Tools-and-projects). For this tutorial we will assume you are using [tr4sg0](https://github.com/dw3nd3/tr4sg0), a d33 browser made in python.

The first step is to open a URL where you know there will be a d33 room. For example, this very page:

```sh
python t40 "https://github.com/dw3nd3/d33-specification/wiki/1-Tutorial"
```

The browser will download the HTML and will find the following text:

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

The following window will open:

![Rendered room](image.png)

Now, move to the right with the arrow keys and interact with the sign using the <kbd>E</kbd> key. A text will be displayed.

![alt text](image-1.png)

Congratulations! You have just visited your first dw3nd3 room.

**What just happened?**

A d33 browser downloads web pages and files and searches within them a d33 room, which is defined exclusively between the markers `D33-ROOM` and `D33-END`; everyghing else is ignored. Then, it interprets the contents of the room and displays it on an interactive environment.

## Laying out the room

It is time to create our own room. First, create a `example.d33` file, you can copy the one used above.

As you will have noticed, the `LAY` directive defines the layout of the tiles using one character per tile. The first thing you must know is that every d33 room must be 16x16. This might seem too restrictive at first, but you'll get used to it.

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

You can also use other characteres instead of just the predefined ones.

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

With what we've seen, if you wanted to alter a single tile on the grid, you would need to reserve a specific character to use in the layout and then `MAP` the sprite and collision you wanted. But there's another way: using `MAP` with the **tile position**.

As the grid is 16x16, you can use two hexadecimal values to address a single tile. The higher value addresses the row from top to bottom and the lower one, the column from left to right.

```
MAP 1f wall[1]
```
 This makes solid the tile on the second row from the top, and the last column from the left.

## Building a narrative
### Room logic

The browser keeps its state as a set of unique **tokens**. This set is called **the inventory** and it's the base to program the logic of a room, which is based on rules that check the state of the inventory.

A rule is made of rule cases, and each rule cases has two parts:
- The antecedent. It is a set of tokens. If the antecedent is a subset of the inventory, the rule case is triggerable.
- The consequent. It is a sequence of commands that execute when the rule case is triggered.

### Set up interaction

When the avatar interacts with a tile, the browser checks if that tile has a rule set. In that case, it tries to trigger each rule case in order of definition, and stops when the first one is triggered, executing the commands of the consequent in order.

Let's see an example:

```
LAY ................
    .....@....O.....
    ................
    ..........T.....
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
    
MAP O rule[my_rule_1]
MAP T rule[my_rule_2]

RUL my_rule_1 _ :
    say[You found a key!]
    tok[has_the_key]

RUL my_rule_1 has_the_key :
    say[You save the key in the chest]
    del[has_the_key]

RUL my_rule_2 _ :
    say[Where is the key?]

RUL my_rule_2 has_the_key :
    say[I see you have the key]
```

As you see, the commands `tok` and `del` can be used to manage the inventory state, by adding and deleting tokens. Then, the rules

## Linking rooms

Now that you are able to create your own customized room with its own narrative logic, there's only one thing left to do: connect it to other rooms! It is very simple: use the `opn [url]` command and the browser will download the document or file from the URL to search for a new room.

For example, this rule can be applied to any tile to take you to the room in this page.

```
RUL my_door _: opn[https://github.com/dw3nd3/d33-specification/wiki/1-Tutorial]
```

## Reducing the room size

One last thing to do is understanding how `SPR` and `LAY` can use running length encoding to compress their content. Previously, we had use them taking their values one by one, but you can use a string to tell the browser to read a compressed version and decompress it on its own.

From previous examples we had:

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
Well, this can be reduced to:
```
SPR [9a6b2a1b4c1b2a1b4c1b2a1b4c1b2a1b4d1b2a6b9a]
MAP A sprite[my_sprite]
LAY [21.5A6.1@223.]
```
However, this is better done programatically than by hand. As well as being a browser, [tr4sg0](https://github.com/dw3nd3/tr4sg0) can also be used to minify a room:

```
t40 --minify route/to/room > minified_room
# Note that it outputs the room definition alone!
```

## Final considerations

That was it! You should have by now a full understanding of dw3nd3, be able to go out there and start hiding rooms wherever you like!

Here you have some recommendations taken directly from the final section of [the specification](2-Specification):

> Some considerations to keep in mind, although are not enforced by the standard.
> 
> - To keep some visual consistency between rooms, even with different palettes, it is advised to use the colors this way:
>     - First color (`a`) for solid.
>     - Second color (`b`) for background.
>     - Third color (`c`) for interactivity.
>     - Forth color (`d`) for details.
> - The default sprites and tile types are thought to provide a minimum of reusable entities with meaning: regular traversable tiles (`.`), walls (`#`), text signs to use with the `say` command (`T`), chests that keep tokens to obtain with `tok` (`O`) and doors to travel between rooms with `opn` (`E`). This provides some boilerplate elements to work with basic rooms.
