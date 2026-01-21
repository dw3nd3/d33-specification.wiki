# Specification

d33 v1.0

## Concepts

- **Room**. It is a 16x16 **grid** with a static **palette** of 4 colors. The equivalent of a webpage.
- **Tile**. It is a cell in the room grid. It renders as a 8x8 pixels sprite. Every tile contains a **tile dictionary**, where both keys and values are strings. User can store whatever they want here. 
- **Avatar**. It is the 1x1 tile controlled by the user. Its renderization is up to the client, but it must have this behaviour:
  - It moves through the grid in four directions, one tile at a time.
  - It can't move through solid tiles.
  - It must be able to interact with adjancent tiles, triggering one rule set per interaction. 
- **Sprite**. A 8x8 matrix with values from 0 to 3. Each cell is a pixel, and its value is used as an index to take the color from the palette.
- **Inventory**. A set of **tokens** stored in the client. Tokens in the inventory are only visible in the same host, so one room in `https://myweb.com/home.html` and another in `https://myweb.com/about.html` would share an inventory, but another in `https://example.com` would have it's own separate inventory. As d33 logic depends on tokens, this ensures each domain encapsulates its own.
- **Rule set**. A list of **rule cases**. Each rule case has two parts:
  - **Antecedent**. A set of tokens. If the antecedent of a rule case is a subset of the inventory, then the rule case can be triggered.
  - **Consequent**. A sequence of **commands**. These commands are executed in order when a rule case is triggered. Commands accept one and only one string argument.


## Format

```bnf
<room> ::= “D33-ROOM” <definition> “D33-END”
<definition> ::= <directive> <definition> | “”
<directive> ::= “PAL” <hex>{6} <hex>{6} <hex>{6} <hex>{6}
		| “SPR” <id> [a-d]{64}
		| “SPR” <id> <string>
		| “LAY” <char>{256}
		| “LAY” <string>
		| “MAP” <loc> <id> <string>
		| “RUL” <id> <rule-ant> “:” <rule-pos>
<loc> ::= <char> | <hex>{2}
<rule-ant> ::= <conjunction>
		| <conjunction> “;” <rule-ant>
<rule-pos> ::= <command>
		| <command> <rule-pos>
<conjunction> ::= <id>
		| <id> “,” <conjunction>
<command> ::= <id> <string>
<id> ::= [a-z_][a-z0-9_][a-z0-9_]+
<string> ::= “[“ [^]]* “]”
```

**Comments** are preprocessed out. They are enclosed between angular brackets (`<>`), to make the format compatible with HTML.

Note that IDs can't use uppercase characters.

### Directives

A room is defined by a set of directives. These are the standard directives:

- **`PAL`**. Defines the room's palette. The four colors are identified in order by the letters `a`, `b`, `c` and `d`.
- **`SPR`**. Defines a sprite with an ID. It can be used in two ways.
  - With a sequence of 64 characters with possible values: `a`, `b`, `c` or `d` corresponding to a colors in the palette.
  - With a string, containing a RLE (Running Length Encoding) compressed version of the sprite.
- **`LAY`**. Defines the layout of the room. It can also be used in two ways.
  - With a sequence of 256 characters, with any possible ASCII value except angular brackets (`<>`). Each char corresponds with a **kind of tile**, defined with the `MAP` directive.

  - With a string, containing the RLE compressed version of the layout.    
- **`MAP`**. Used to assign properties to tile dictionaries. There are two ways to identify the target tiles:
  - By its kind. You can assign values to multiple tiles identifying them by a char used in the `LAY` directive.
  - By its position. Setting values this way must override values set by tile kind, no matter the order of definition. You can address any tile in the room with a byte in hexadecimal, and given that the dimensions are fixed to 16x16, the first high nibble of the byte will refer to the row and the low nibble, to the column.
    - `00` is the top left.
    - `0f` is the top right.
    - `f0` is the bottom left.
    - `ff` is the bottom right.

- **`RUL`**. Used to add a rule case to a rule set with a given ID.
  - The antecedent and the consequent are separated by `:`.
  - Rule cases with the same consequent can be grouped in a single rule case, separating the antecedents with `,`
  - Rules cases are evaluated in order of definition, and only the first match is triggered.

### RLE compression

Both sprites and layout can be compressed using RLE encoding with the form of `<num><char>`. This means that the following:

```txt
SPR wall 
    aaaaaaaa
    abbbbbba
    abaaaaba
    abaaaaba
    abaaaaba
    abaaaaba
    abbbbbba
    aaaaaaaa
```

is equivalent to:

```txt
SPR wall [9a6b2a1b4a1b2a1b4a1b2a1b4a1b2a1b4a1b]
```

## Standard browser

Any d33 browser must:

- Use the `sprite` key of the tile dictionary to choose the sprite to render on a tile.
- Use the `wall` key of the tile dictionary to tell if a tile is solid.
- Use the `rule` key of the tile dictionary to choose the rule set to apply on user interaction.
- Provide fallback sprites for IDs `tile`, `sign`, `door`, `chest` and `wall`.
- Provide default tile kinds for characters dot `.`, `T`, `E`, `O` and `#` with the following dictionaries:
    - `.`:
      - `sprite`: `tile`
    - `T`:
      - `sprite`: `sign`
      - `wall`: `1`
    - `E`:
      - `sprite`: `door`
      - `wall`: `1`
    - `O`:
      - `sprite`: `chest`
      - `wall`: `1`
    - `#`:
      - `sprite`: `wall`
      - `wall`: `1`
- Use the special character `@` in the layout to determine the starting position of the avatar. Replace it with `.` after the avatar moves for the first time.
- Have an empty token `_` in the inventory, that is always present and can be used for default rule cases.
- Implement three standard commands:
    - `say`: displays the value.
    - `tok`: adds a token to the inventory.
    - `del`: removes a token from the inventory.
    - `opn`: loads a new room from a given URL.
  
It is up to the browser to decide what to do when:
- There are no `@` in the layout or more than one.
- There are more than one room defined in a URL.
- There are undefined sprites or rules.

## Recommendations

Some considerations to keep in mind, although are not enforced by the standard.

- To keep some visual consistency between rooms, even with different palettes, it is advised to use the colors this way:
    - First color (`a`) for solid.
    - Second color (`b`) for background.
    - Third color (`c`) for interactivity.
    - Forth color (`d`) for details.
- The default sprites and tile types are thought to provide a minimum of reusable entities with meaning: regular traversable tiles (`.`), walls (`#`), text signs to use with the `say` command (`T`), chests that keep tokens to obtain with `tok` (`O`) and doors to travel between rooms with `opn` (`E`). This provides some boilerplate elements to work with basic rooms.