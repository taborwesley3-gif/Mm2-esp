--// Standalone Client Role Highlighter
--// Place in StarterPlayer > StarterPlayerScripts
--
--// Detects Knife/Gun in:
--//   1. Character (equipped)
--//   2. Backpack (hotbar/inventory)
--
--// Role persists after the tool is unequipped.
--// The role transfers when another player obtains the same tool.
--// Death clears the role.
--
--// Proximity override:
--// If YOU are within 150 studs of (-1, -66, -22),
--// players within 150 studs of YOU are displayed as innocent.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

--------------------------------------------------
-- SETTINGS
--------------------------------------------------

local ROLE_LOCATION = Vector3.new(-1, -66, -22)

local LOCATION_RADIUS = 150
local PLAYER_RADIUS = 150

-- How often to rescan inventories.
local SCAN_INTERVAL = 0.5

local COLORS = {
	Innocent = Color3.fromRGB(0, 255, 0),
	Murderer = Color3.fromRGB(255, 0, 0),
	Sheriff = Color3.fromRGB(0, 100, 255)
}

--------------------------------------------------
-- CURRENT ROLE HOLDERS
--------------------------------------------------

local murderer = nil
local sheriff = nil

--------------------------------------------------
-- PROXIMITY OVERRIDES
--------------------------------------------------

local proximityOverride = {}

--------------------------------------------------
-- CONNECTION STORAGE
--------------------------------------------------

local characterConnections = {}
local backpackConnections = {}

--------------------------------------------------
-- LAST INVENTORY SCAN
--------------------------------------------------

local lastScan = 0

--------------------------------------------------
-- GET ROLE
--------------------------------------------------

local function getRole(player)

	if player == murderer then
		return "Murderer"
	end

	if player == sheriff then
		return "Sheriff"
	end

	return "Innocent"
end

--------------------------------------------------
-- REMOVE VISUALS
--------------------------------------------------

local function removeVisuals(player)

	local character = player.Character

	if not character then
		return
	end

	local highlight = character:FindFirstChild("ClientRoleHighlight")

	if highlight then
		highlight:Destroy()
	end

	local billboard = character:FindFirstChild("ClientRoleBillboard")

	if billboard then
		billboard:Destroy()
	end
end

--------------------------------------------------
-- UPDATE VISUALS
--------------------------------------------------

local function updatePlayer(player)

	local character = player.Character

	if not character then
		return
	end

	removeVisuals(player)

	local role

	-- Proximity temporarily overrides the real role.
	if proximityOverride[player] then
		role = "Innocent"
	else
		role = getRole(player)
	end

	local color
	local text

	if role == "Murderer" then

		color = COLORS.Murderer
		text = "murderer"

	elseif role == "Sheriff" then

		color = COLORS.Sheriff
		text = "sheriff"

	else

		color = COLORS.Innocent
		text = "innocent"

	end

	--------------------------------------------------
	-- HIGHLIGHT
	--------------------------------------------------

	local highlight = Instance.new("Highlight")

	highlight.Name = "ClientRoleHighlight"
	highlight.FillColor = color
	highlight.OutlineColor = color

	highlight.FillTransparency = 0.5
	highlight.OutlineTransparency = 0

	highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop

	highlight.Parent = character

	--------------------------------------------------
	-- HEAD
	--------------------------------------------------

	local head = character:FindFirstChild("Head")

	if not head then
		return
	end

	--------------------------------------------------
	-- ROLE TEXT
	--------------------------------------------------

	local billboard = Instance.new("BillboardGui")

	billboard.Name = "ClientRoleBillboard"
	billboard.Adornee = head

	billboard.Size = UDim2.fromOffset(150, 40)
	billboard.StudsOffset = Vector3.new(0, 3, 0)

	billboard.AlwaysOnTop = true

	billboard.Parent = character

	local label = Instance.new("TextLabel")

	label.Size = UDim2.fromScale(1, 1)

	label.BackgroundTransparency = 1

	label.Text = text

	label.TextColor3 = color
	label.TextStrokeColor3 = Color3.new(0, 0, 0)
	label.TextStrokeTransparency = 0

	label.Font = Enum.Font.GothamBold
	label.TextScaled = true

	label.Parent = billboard
end

--------------------------------------------------
-- SET MURDERER
--------------------------------------------------

local function setMurderer(player)

	if murderer == player then
		return
	end

	-- Previous murderer becomes innocent.
	local previous = murderer

	murderer = player

	if previous and previous ~= player then
		updatePlayer(previous)
	end

	updatePlayer(player)
end

--------------------------------------------------
-- SET SHERIFF
--------------------------------------------------

local function setSheriff(player)

	if sheriff == player then
		return
	end

	-- Previous sheriff becomes innocent.
	local previous = sheriff

	sheriff = player

	if previous and previous ~= player then
		updatePlayer(previous)
	end

	updatePlayer(player)
end

--------------------------------------------------
-- PLAYER DIED
--------------------------------------------------

local function playerDied(player)

	if murderer == player then
		murderer = nil
	end

	if sheriff == player then
		sheriff = nil
	end

	proximityOverride[player] = nil

end

--------------------------------------------------
-- FIND TOOL IN PLAYER
--------------------------------------------------

local function getPlayerTool(player, wantedTool)

	--------------------------------------------------
	-- CHECK CHARACTER
	--------------------------------------------------

	local character = player.Character

	if character then

		for _, object in ipairs(character:GetChildren()) do

			if object:IsA("Tool") then

				if string.lower(object.Name) == wantedTool then
					return object
				end

			end

		end

	end

	--------------------------------------------------
	-- CHECK BACKPACK
	--------------------------------------------------

	local backpack = player:FindFirstChildOfClass("Backpack")

	if backpack then

		for _, object in ipairs(backpack:GetChildren()) do

			if object:IsA("Tool") then

				if string.lower(object.Name) == wantedTool then
					return object
				end

			end

		end

	end

	return nil
end

--------------------------------------------------
-- SCAN ONE PLAYER
--------------------------------------------------

local function scanPlayerInventory(player)

	-- Don't scan dead players as role holders.
	local character = player.Character

	if character then

		local humanoid = character:FindFirstChildOfClass("Humanoid")

		if humanoid and humanoid.Health <= 0 then
			return
		end
	end

	--------------------------------------------------
	-- KNIFE
	--------------------------------------------------

	local knife = getPlayerTool(player, "knife")

	if knife then

		-- Whoever currently has a knife gets murderer.
		setMurderer(player)

	end

	--------------------------------------------------
	-- GUN
	--------------------------------------------------

	local gun = getPlayerTool(player, "gun")

	if gun then

		-- Whoever currently has a gun gets sheriff.
		setSheriff(player)

	end

end

--------------------------------------------------
-- SCAN ALL PLAYERS
--------------------------------------------------

local function scanAllPlayers()

	for _, player in ipairs(Players:GetPlayers()) do

		scanPlayerInventory(player)

	end

end

--------------------------------------------------
-- CHARACTER SETUP
--------------------------------------------------

local function setupCharacter(player, character)

	--------------------------------------------------
	-- CLEAN OLD CONNECTIONS
	--------------------------------------------------

	if characterConnections[player] then

		for _, connection in ipairs(characterConnections[player]) do
			connection:Disconnect()
		end

	end

	characterConnections[player] = {}

	--------------------------------------------------
	-- RESET PROXIMITY OVERRIDE
	--------------------------------------------------

	proximityOverride[player] = nil

	--------------------------------------------------
	-- INITIAL VISUAL
	--------------------------------------------------

	updatePlayer(player)

	--------------------------------------------------
	-- HUMANOID
	--------------------------------------------------

	local humanoid = character:WaitForChild("Humanoid", 5)

	if humanoid then

		table.insert(
			characterConnections[player],

			humanoid.Died:Connect(function()

				playerDied(player)

			end)
		)

	end

	--------------------------------------------------
	-- CHARACTER CHILD CHANGED
	--------------------------------------------------

	table.insert(
		characterConnections[player],

		character.ChildAdded:Connect(function(object)

			if object:IsA("Tool") then

				task.defer(function()
					scanPlayerInventory(player)
				end)

			end

		end)
	)

end

--------------------------------------------------
-- BACKPACK SETUP
--------------------------------------------------

local function setupBackpack(player)

	local backpack = player:FindFirstChildOfClass("Backpack")

	if not backpack then
		return
	end

	--------------------------------------------------
	-- CLEAN OLD CONNECTIONS
	--------------------------------------------------

	if backpackConnections[player] then

		for _, connection in ipairs(backpackConnections[player]) do
			connection:Disconnect()
		end

	end

	backpackConnections[player] = {}

	--------------------------------------------------
	-- TOOL ADDED TO BACKPACK
	--------------------------------------------------

	table.insert(
		backpackConnections[player],

		backpack.ChildAdded:Connect(function(object)

			if not object:IsA("Tool") then
				return
			end

			task.defer(function()
				scanPlayerInventory(player)
			end)

		end)
	)

end

--------------------------------------------------
-- PLAYER SETUP
--------------------------------------------------

local function setupPlayer(player)

	--------------------------------------------------
	-- CHARACTER
	--------------------------------------------------

	player.CharacterAdded:Connect(function(character)

		task.spawn(function()

			setupCharacter(player, character)

			-- Backpack may be recreated on respawn.
			task.wait(0.2)

			setupBackpack(player)

			task.wait(0.2)

			scanPlayerInventory(player)

		end)

	end)

	--------------------------------------------------
	-- BACKPACK
	--------------------------------------------------

	task.spawn(function()

		local backpack = player:WaitForChild("Backpack", 10)

		if backpack then

			setupBackpack(player)

			scanPlayerInventory(player)

		end

	end)

	--------------------------------------------------
	-- EXISTING CHARACTER
	--------------------------------------------------

	if player.Character then

		task.spawn(function()

			setupCharacter(player, player.Character)

			setupBackpack(player)

			scanPlayerInventory(player)

		end)

	end

end

--------------------------------------------------
-- PROXIMITY SYSTEM
--------------------------------------------------

local function updateProximityOverrides()

	local localCharacter = LocalPlayer.Character

	if not localCharacter then
		return
	end

	local localRoot =
		localCharacter:FindFirstChild("HumanoidRootPart")

	if not localRoot then
		return
	end

	--------------------------------------------------
	-- CHECK DISTANCE TO SPECIAL LOCATION
	--------------------------------------------------

	local distanceFromLocation =
		(localRoot.Position - ROLE_LOCATION).Magnitude

	local nearRoleLocation =
		distanceFromLocation <= LOCATION_RADIUS

	--------------------------------------------------
	-- NOT NEAR LOCATION
	--------------------------------------------------

	if not nearRoleLocation then

		for player in pairs(proximityOverride) do

			proximityOverride[player] = nil

			if player.Parent == Players then
				updatePlayer(player)
			end

		end

		return
	end

	--------------------------------------------------
	-- NEAR LOCATION
	--------------------------------------------------

	for _, player in ipairs(Players:GetPlayers()) do

		if player ~= LocalPlayer then

			local character = player.Character

			local root =
				character and character:FindFirstChild("HumanoidRootPart")

			local shouldOverride = false

			if root then

				local distance =
					(root.Position - localRoot.Position).Magnitude

				if distance <= PLAYER_RADIUS then
					shouldOverride = true
				end

			end

			--------------------------------------------------
			-- ENTERED RANGE
			--------------------------------------------------

			if shouldOverride then

				if not proximityOverride[player] then

					proximityOverride[player] = true

					updatePlayer(player)

				end

			--------------------------------------------------
			-- LEFT RANGE
			--------------------------------------------------

			elseif proximityOverride[player] then

				proximityOverride[player] = nil

				updatePlayer(player)

			end

		end

	end

end

--------------------------------------------------
-- PERIODIC INVENTORY SCAN
--------------------------------------------------

RunService.Heartbeat:Connect(function()

	--------------------------------------------------
	-- PROXIMITY
	--------------------------------------------------

	updateProximityOverrides()

	--------------------------------------------------
	-- INVENTORY SCAN
	--------------------------------------------------

	local now = os.clock()

	if now - lastScan >= SCAN_INTERVAL then

		lastScan = now

		scanAllPlayers()

	end

end)

--------------------------------------------------
-- EXISTING PLAYERS
--------------------------------------------------

for _, player in ipairs(Players:GetPlayers()) do

	setupPlayer(player)

end

--------------------------------------------------
-- NEW PLAYERS
--------------------------------------------------

Players.PlayerAdded:Connect(function(player)

	setupPlayer(player)

end)

--------------------------------------------------
-- PLAYER LEAVING
--------------------------------------------------

Players.PlayerRemoving:Connect(function(player)

	if murderer == player then
		murderer = nil
	end

	if sheriff == player then
		sheriff = nil
	end

	proximityOverride[player] = nil

	--------------------------------------------------
	-- Disconnect character connections
	--------------------------------------------------

	if characterConnections[player] then

		for _, connection in ipairs(characterConnections[player]) do
			connection:Disconnect()
		end

		characterConnections[player] = nil

	end

	--------------------------------------------------
	-- Disconnect backpack connections
	--------------------------------------------------

	if backpackConnections[player] then

		for _, connection in ipairs(backpackConnections[player]) do
			connection:Disconnect()
		end

		backpackConnections[player] = nil

	end

end)
