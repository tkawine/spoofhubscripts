<div align="center">
  <img src="spoof.png" alt="Spoof Hub">
  <br>
	<br>
  <small>Spoof Hub, Keyless, Free and 10+ Games.</small>
</div>   

# Spoof Hub
> [!CAUTION]
> This is NOT the script loader, this repository is a CLOUD for the scripts,
> the loader and fully functional script loader is at https://github.com/tkawine/spoofloader

# What is Spoof Hub
Spoof Hub is an script made for a bunch of games, unknown or known, it supports games like
Stay Alive, running monkeys, and lots of other games.

# FAQ

### Why is it obfuscated?
Before you think, no, this is not a malware, this is 100% safe, we just obfuscate it
for the protection of ours scripts, the obfuscation is here to prevent lil skids
from skidding and taking credits on Spoof Hub.

### How does the logics work?
It may depend on the game you're talking about, for example
on Stay Alive script (Most Trending), it works by multiple logics and functions,
For example, before making the script, we had to dump the game

#### What is dumping? (Quick)
Dumping is get the functions, folders and logics from the game, which allows
to create an script like Spoof Hub, Dumps are made to get "Names" for parts (items, blocks or NPCs)
for example, Bon the Rabbit is a NPC, we used the Dumping logic and got its assets and functions,
which allowed to make the God Mode and the Monster ESP for him.

### Continuation of how logic work:
After dumping the game's Workspace, we make functions on the script for ESP, godmode, multiple functions,
we make TP scripts, Radar scripts (yes, radar) and a bunch of functions.

How it exactly works, Spoof Hub, after dumping, grabs the assets and makes functions on it
for example, the ESP uses Highlights, quick example on how they work.

Instead of
```lua
local function highlightPlayers()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= Players.LocalPlayer and player.Character then
            local character = player.Character

            -- Highlight each part of the character with a red box
            for _, part in pairs(character:GetChildren()) do
                if part:IsA("BasePart") then
                    createBoxHighlight(part)
                end
            end
        end
    end
end
```
For Player ESP, we use a much more complex way to do it
```lua
local function nameHas(obj, list)
	local n = string.lower(obj.Name)
	for _, k in ipairs(list) do
		if string.find(n, k, 1, true) then return true end
	end
	return false
end

local function isPlayerCharacter(model)
	return Players:GetPlayerFromCharacter(model) ~= nil
end

local function isMonster(model)
	if model == LP.Character then return false end
	if isPlayerCharacter(model) then return false end
	if not (model:FindFirstChildOfClass("Humanoid") or model:FindFirstChild("HumanoidRootPart")) then
		return false
	end
	if nameHas(model, MONSTER_KEYS) then return true end

	local p, depth = model.Parent, 0
	while p and p ~= Workspace and depth < 3 do
		local pn = string.lower(p.Name)
		if string.find(pn, "monster", 1, true) or string.find(pn, "enemy", 1, true)
			or string.find(pn, "npc", 1, true) or string.find(pn, "ai", 1, true) then
			return true
		end
		p, depth = p.Parent, depth + 1
	end
	return false
end

local function isRelic(obj)
	if not (obj:IsA("BasePart") or obj:IsA("Model")) then return false end
	if obj:IsDescendantOf(LP) then return false end
	if isPlayerCharacter(obj) then return false end
	if nameHas(obj, RELIC_KEYS) then return true end

	for _, d in ipairs(obj:GetDescendants()) do
		if d:IsA("ProximityPrompt") then
			local t = string.lower(d.ActionText .. " " .. d.ObjectText)
			if string.find(t, "collect", 1, true) or string.find(t, "pick", 1, true)
				or string.find(t, "grab", 1, true) or string.find(t, "take", 1, true) then
				return true
			end
		end
	end
	return false
end

local function objPos(obj)
	if obj:IsA("BasePart") then return obj.Position end
	local ok, pivot = pcall(function() return obj:GetPivot().Position end)
	return ok and pivot or nil
end
```
Our Version gives us Relics (Plushies), Monster and Player ESP.
```diff
+ Boxes, Tracers and more
```
