Open the configuration panel (`/mh`), go to "Advanced" and paste this into the "Macro conditions" text box:

    [combat]combat;nocombat

Go to the "Lua chunk" subitem and replace all text with this code: 

```lua
local movements = {
  MoveAndSteer = false,
  MoveBackward = false,
  MoveForward  = false,
  StrafeLeft   = false,
  StrafeRight  = false,
}

for key, value in pairs(movements) do
  hooksecurefunc(key .. "Start", function() movements[key] = true; MouselookHandler:update() end)
end

for key, value in pairs(movements) do
  hooksecurefunc(key .. "Stop", function() movements[key] = false; MouselookHandler:update() end)
end

function MouselookHandler:predFun(enabled, inverted, clauseText, event, ...)
  if clauseText == "combat" then enabled = true end
  for key, value in pairs(movements) do
    if value == true then
      enabled = true
      break
    end
  end
  return (enabled and not inverted) or (not enabled and inverted)
end
```