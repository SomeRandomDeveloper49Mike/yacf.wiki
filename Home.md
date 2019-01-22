## OLD WIKI! (incorrect)
Welcome to the yacf wiki!

YACF config files are simple and complicated at the same time! You can import libraries to config file, witch provide additional information for program witch uses yacf config files and a lot of other things.

# Getting Started
First, let's think why do we need our file. In my case, I'm going to use it for player data in some game.

```
*name: PlayerData ! this is the name of config data.
*addcompressedlib: %anydata.yaclf ! We need this to make our data not restricted to anything (TODO: rewrite this line)
*start
x: 123
y: 56
z: 134
position: & x & y & z ! position now contains x, y and z values.

name: __TheGodOfGame__
level: 113
*end
```
Yay!