Open the configuration panel (`/mh`), go to "Advanced" -> "Lua Chunk" and replace all text with this code:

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
  for key, value in pairs(movements) do
    if value == true then
      enabled = true
      break
    end
  end
  return (enabled and not inverted) or (not enabled and inverted)
end
```

Below is a previous version of the code above. It only differs in that holding the "invert mouselook" key won't have an effect while moving.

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
  for key, value in pairs(movements) do
    if value == true then return true end
  end
  return (enabled and not inverted) or
    (not enabled and inverted)
end
```