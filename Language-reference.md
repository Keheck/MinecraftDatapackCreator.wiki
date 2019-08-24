Are you new? Did you forget how a certain command went? I can help you with that!

# Vanilla commands
## Run a vanilla command
`run: [command]`

example: `run: setblock 1 2 3 minecraft:stone`

# Variables

Variables hold numerical values to be used for later on. In Minecraft, these varibles are represented by scoreboard values.

Note: Since there is no way of knowing how the datapack will work, it can't do any variable checks (e.g. if it was declared or not)

## Creating a variable
`var: [name] = [value]`

example 1: `var: foo = 42`

## Variable operations

`var: [name1] [operation] [name2]`

`name1`: the name of the first operand

`name2`: the name of the second operand

`operation`: one of the following operations:
1. `=`: assignment; assigns the value of the second opereand to the value of the first operand
2. `+=`: addition; adds the value of the second operand to the value of the first operand
3. `-=`: subtraction; subtracts the value of the second operand from the value of the first operand
4. `*=`: multiplication; multiplies the value of the first operand with the value of the second operand
5. `/=`: division; divides the value of the first operand by the value of the second operand
6. `%=`: modulus; divides the value of the first operand by the value of the second operand and assigns the remainder to the first operand
7. `>`: greater than; assigns the value of the second operand if - and only if - the value of the first operand is the greater one
8. `<`: less than; assigns the value of the second operand if - and only if - the value of the first operand is the smaller one
9. `><` value flip; assigns the value of one operand to the other

example: `var: foo += bar`

Note: performing operations with numbers are currently **not** possible. To work around this issue, you can do something like this (the variable foo was already created):

`var: const = 42`

`var: foo *= const`

# Functions
Functions are the core element of datapacks. They are a file with a list of commands that are all executed in one tick

## Running a single function

`fnc: [namespace]->[name]`

`namespace`: The namespace the function is in (can be in a different datapack as well)

`name`: The name of the function

example: `fnc: foo->bar`

## Running a function alias

`fnc: [namespace]?[alias]`

`namespace`: The namespace the alias is in

`alias`: the json file holding all the function names

example: `fnc: foo?bar`

# Block variables
Block variables are used to hold coordinates of a position representing a block in minecraft.

Note: block variables are only accessible in the function they were declared in.

## Creating a block variable

`blk: [name] = [x],[y],[z]`

`name`: the name of the variable (can already be declared)

`x/y/z`: the coordinates

example: `blk: foo = 420, 69, 42`

## Setting the block type

`blk: [name].type=§[blockID]§[state]{nbt}`

`name`: the name of the variable

`blockID`: a valid block id (just the id, no prefix. will be fixed in the next update)

`state`: a blockstate (1)

`nbt`: the nbt data of the block (1)(2)

(1) can be omitted 

(2) has to be in json format (keys in quotes)

example 1: `blk: foo.type = §furnace§[facing=north]{"BurnTime":42}`

example 2: `blk: foo.type = $stone§`