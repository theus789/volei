-- Volleyball Legends — base de level para ZeroFarm (só print, sem UI)
local Players = game:GetService("Players")
local RS      = game:GetService("ReplicatedStorage")
local player  = Players.LocalPlayer

-- ===== ajustes =====
local LOOP_DELAY = 0.25   -- s entre ciclos
local JITTER     = 0.08   -- variação aleatória (evita cadência robótica)
local HEARTBEAT  = 100    -- print a cada N ciclos
local ARGS_HITBOX   = {}  -- <-- cole aqui os args reais
local ARGS_INTERACT = {}  -- <-- cole aqui os args reais
-- ====================

if getgenv and getgenv().VL_LEVEL_RUNNING then return end  -- não roda 2x na mesma tab
if getgenv then getgenv().VL_LEVEL_RUNNING = true end

local function log(m) print("[VL] " .. tostring(m)) end

local function getRF(name)
	local ok, rf = pcall(function()
		return RS.Packages._Index["sleitnick_knit@1.7.0"].knit.Services.BallService.RF[name]
	end)
	if ok and rf then return rf end

	local ok2, rf2 = pcall(function()
		local pk = RS:FindFirstChild("Packages")
		local index = pk and pk:FindFirstChild("_Index")
		if not index then return nil end
		for _, folder in ipairs(index:GetChildren()) do
			if folder.Name:find("knit") then
				local svc = folder:FindFirstChild("knit")
				svc = svc and svc:FindFirstChild("Services")
				svc = svc and svc:FindFirstChild("BallService")
				local rfFolder = svc and svc:FindFirstChild("RF")
				return rfFolder and rfFolder:FindFirstChild(name) or nil
			end
		end
	end)
	return ok2 and rf2 or nil
end

-- RemoteEvent usa FireServer, RemoteFunction usa InvokeServer: cobre os dois
local function fire(rf, ...)
	if not rf then return end
	if rf:IsA("RemoteFunction") then return rf:InvokeServer(...) end
	rf:FireServer(...)
end

local CreateHitbox = getRF("CreateHitbox")
local Interact     = getRF("Interact")
log(("CreateHitbox=%s Interact=%s"):format(
	CreateHitbox and CreateHitbox.ClassName or "MISSING",
	Interact and Interact.ClassName or "MISSING"))
if not CreateHitbox and not Interact then log("nenhum remote encontrado — abortando") return end

-- anti-idle: a tab fica sem input e o Roblox derruba por inatividade
pcall(function()
	local vu = game:GetService("VirtualUser")
	player.Idled:Connect(function()
		vu:CaptureController()
		vu:ClickButton2(Vector2.new())
	end)
end)

local function ready()
	local c = player.Character
	if not c then return false end
	local hum = c:FindFirstChildOfClass("Humanoid")
	local hrp = c:FindFirstChild("HumanoidRootPart")
	return hum and hrp and hum.Health > 0
end

local cycle, errors = 0, 0
while true do
	if not ready() then
		task.wait(1)                                  -- morreu / carregando: espera
	else
		local ok, err = pcall(function()
			fire(CreateHitbox, table.unpack(ARGS_HITBOX))
			fire(Interact,     table.unpack(ARGS_INTERACT))
		end)
		cycle = cycle + 1
		if not ok then
			errors = errors + 1
			if errors <= 3 then log("erro: " .. tostring(err)) end   -- sem spam
		elseif cycle % HEARTBEAT == 0 then
			log(("ciclos=%d erros=%d"):format(cycle, errors))
		end
	end
	task.wait(LOOP_DELAY + math.random() * JITTER)
end
