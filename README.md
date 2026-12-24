-- ServerScriptService/AdminTeleport (Script)
local Players = game:GetService("Players")
local ADMIN_IDS = {
	[123456789] = true, -- replace with your own UserId
}

local function getRoot(player)
	local char = player.Character
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function teleportTo(admin, target)
	local adminRoot, targetRoot = getRoot(admin), getRoot(target)
	if adminRoot and targetRoot then
		adminRoot.CFrame = targetRoot.CFrame * CFrame.new(0, 0, 3)
	end
end

Players.PlayerAdded:Connect(function(player)
	if not ADMIN_IDS[player.UserId] then return end
	local remote = Instance.new("RemoteEvent")
	remote.Name = "AdminTeleport"
	remote.Parent = game:GetService("ReplicatedStorage")
	remote.OnServerEvent:Connect(function(admin, targetName)
		if admin ~= player or not ADMIN_IDS[admin.UserId] then return end
		local target = Players:FindFirstChild(targetName)
		if target and target ~= admin then
			teleportTo(admin, target)
		end
	end)
end)
