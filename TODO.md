Go to the Advanced tab in the options and enter this into the Macro conditions text box: `[mod:alt]alt;noalt`.

Then go to the Lua chunk tab and change it to this:

```lua
function MouselookHandler:predFun(enabled, inverted, clauseText, event, ...)
  if clauseText == "alt" then inverted = true else inverted = false end
  return (enabled and not inverted) or
    (not enabled and inverted)
end
```