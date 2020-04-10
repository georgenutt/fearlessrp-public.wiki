## General Notes ##

* Tabs should be used in code rather than spaces. This allows for easier navigation of code.
* Semi-colons are not required at the EOL in Lua, and therefore should not be used.
* 
* 
## Variable Naming ##

Camelcase should be the standard used when naming variables.

```lua
//Do this
local totalAmount = 0

//Don't do this
local total_amount = 0
```

## Statements ##

### Parentheses ###

Statements should be wrapped in parentheses with no spaces before text

```lua
//Do this
if (money >= 500) then
    ...
end

//Don't do this
if money >= 500 then
    ...
end

//Or this
if ( money >= 500 ) then
    ...
end
```

### Padding ###
No line padding is required after the statement or before the end.

```lua
//Do this
if (x) then
    ...
end

//Don't do this
if (x) then

    ...

end
```

### Operators ###

Use && and || for and + or.

```lua
//Do this
if (x && y) then
    ...
end

//Don't do this
if (x and y) then
    ...
end
```