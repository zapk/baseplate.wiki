Colours used in TorqueScript messages (ex. \c1) do not work in Lua and will throw an error.

Baseplate exposes the global `color` (alias `colour` for real English) table for appending colours to chat strings.

ID | Name
-- | ----
0 | red
1 | blue
2 | green
3 | yellow
4 | cyan
5 | magenta `OR` purple
6 | white
7 | gray `OR` grey
8 | black

#### Example:
```Lua
BroadcastMessage(colors.red .. "This is red, " .. colors.blue .. "and this is blue!")
BroadcastMessage(colors[0] .. "This is red, " .. colors[1] .. "and this is blue!")
```