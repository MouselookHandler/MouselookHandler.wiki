Enabling mouselook while moving is more tricky when autorun should be included because of API limitations.  The code below is probably needlessly paranoid, though, but it seems to work.

Open the configuration panel (`/mh`), go to "Advanced" -> "Lua Chunk" and replace all text with this code:

```lua
local movements = {
  MoveAndSteer = false,
  MoveBackward = false,
  MoveForward  = false,
  StrafeLeft   = false,
  StrafeRight  = false,
}

for key, _ in pairs(movements) do
  hooksecurefunc(key .. "Start", function()
    movements[key] = true; MouselookHandler:update()
  end)
end

for key, _ in pairs(movements) do
  hooksecurefunc(key .. "Stop", function()
    movements[key] = false; MouselookHandler:update()
  end)
end

-- First heuristic.  After standing still for one second, assume autorun should
-- be disabled.
local frame = CreateFrame("Frame")
local time
local function monitorMovement(self, elapsed)
  if movements.MoveBackward then
    -- Autorun and backwards movement can be active at the same time and result
    -- in no movement.
    time = 0
    return
  end
  local isMoving = (GetUnitSpeed("player")) > 0
  if not isMoving then
    time = time + elapsed
  else
    time = 0
  end
  if time > 1 then
    time = 0
    movements.AutoRun = false
    frame:SetScript("OnUpdate", nil)
    MouselookHandler:update()
  end
end

-- Second heuristic.  Starting to move backward or forward while autorunning
-- cancels autorun.  I think this might solve everything.
for _, value in ipairs{"MoveBackward", "MoveForward"} do
  hooksecurefunc(value .. "Start", function()
    if movements.AutoRun then
      movements.AutoRun = false
      frame:SetScript("OnUpdate", nil)
    end
  end)
end

hooksecurefunc("ToggleAutoRun", function()
  local isMoving = (((GetUnitSpeed("player")) > 0))
  -- Third heuristic.  When enabling autorun while standing still, we still get
  -- a movement speed of zero here.  Disabling it implies we were moving.  Thus,
  -- always assume autorun was enabled if GetUnitSpeed() returned zero.
  if not isMoving then
    movements.AutoRun = true
  elseif movements.AutoRun then
    movements.AutoRun = false
    frame:SetScript("OnUpdate", nil)
  else
    movements.AutoRun = true
    time = 0
    frame:SetScript("OnUpdate", monitorMovement)
  end
  MouselookHandler:update()
end)

function MouselookHandler:predFun(enabled, inverted, clauseText, event, ...)
  for key, value in pairs(movements) do
    if value == true then return true end
  end
  return (enabled and not inverted) or (not enabled and inverted)
end
```