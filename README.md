local Players = game:GetService("Players")
local RS      = game:GetService("ReplicatedStorage")
local player  = Players.LocalPlayer

-- ======================== CONFIG ========================
local LOOP_DELAY = 0.25   -- s entre ciclos
local JITTER     = 0.10   -- variação aleatória
local HEARTBEAT  = 100    -- print a cada N ciclos
local MAX_ERRORS = 20     -- erros seguidos antes de parar
local HITBOX_TTL = 3      -- s: recria a hitbox

local ARGS_HITBOX   = {}  -- ex.: { {Key = "abc123"} }
local ARGS_INTERACT = {}  -- ex.: { {Key = "abc123"} }

local AUTO_DISCOVER = true   -- liga Discover sozinho ao iniciar (ZeroFarm: sem clique)
local AUTO_LEVEL    = false  -- liga o loop de level sozinho
-- ========================================================

local function log(m)
	print("[VL] " .. tostring(m))
end

-- ===================== anti-duplicação =====================
local genv = (getgenv and getgenv()) or _G
local prev = genv.VOLLEY
if type(prev) == "table" and type(prev.stop) == "function" then
	pcall(prev.stop)
end

local VOLLEY = { running = false, discovering = false, stop = nil }
genv.VOLLEY = VOLLEY

-- ======================= remotes =========================
local function getRF(name)
	local ok, rf = pcall(function()
		return RS.Packages._Index["sleitnick_knit@1.7.0"].knit.Services.BallService.RF[name]
	end)
	if ok and rf then
		return rf
	end

	local ok2, found = pcall(function()
		local pk = RS:FindFirstChild("Packages")
		if not pk then
			return nil
		end
		local index = pk:FindFirstChild("_Index")
		if not index then
			return nil
		end
		for _, folder in ipairs(index:GetChildren()) do
			if folder.Name:find("knit") then
				local knit = folder:FindFirstChild("knit")
				local services = knit and knit:FindFirstChild("Services")
				local ball = services and services:FindFirstChild("BallService")
				local rfFolder = ball and ball:FindFirstChild("RF")
				local inst = rfFolder and rfFolder:FindFirstChild(name)
				if inst then
					return inst
				end
			end
		end
		return nil
	end)
	if ok2 and found then
		return found
	end
	return nil
end

-- retorna (ok, erro). NUNCA lança exceção para fora.
local function fire(rf, args)
	if not rf then
		return false, "remote nulo"
	end
	if rf:IsA("RemoteFunction") then
		local ok, res = pcall(rf.InvokeServer, rf, table.unpack(args or {}))
		if not ok then
			return false, res
		end
		return true, res
	end
	if rf:IsA("RemoteEvent") then
		local ok, err = pcall(rf.FireServer, rf, table.unpack(args or {}))
		if not ok then
			return false, err
		end
		return true, nil
	end
	return false, "nao e remote"
end

local CreateHitbox = getRF("CreateHitbox")
local Interact     = getRF("Interact")

log(("CreateHitbox=%s Interact=%s"):format(
	CreateHitbox and CreateHitbox.ClassName or "MISSING",
	Interact and Interact.ClassName or "MISSING"))

-- ======================= anti-idle ========================
pcall(function()
	local vu = game:GetService("VirtualUser")
	player.Idled:Connect(function()
		vu:CaptureController()
		vu:ClickButton2(Vector2.new())
	end)
end)

-- ==================== modo Discover ======================
local function ser(v, depth)
	depth = depth or 0
	if depth > 2 then
		return "..."
	end
	if type(v) == "table" then
		local out, n = {}, 0
		for k, val in pairs(v) do
			n = n + 1
			if n > 10 then
				out[#out + 1] = "..."
				break
			end
			out[#out + 1] = to
