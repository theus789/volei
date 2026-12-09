local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer

local LOOP_DELAY = 0.25
local JITTER = 0.10
local HEARTBEAT = 100
local MAX_ERRORS = 20
local HITBOX_TTL = 3

local ARGS_HITBOX = {}
local ARGS_INTERACT = {}

local function log(m) print("[VL] " .. tostring(m)) end

local genv = (getgenv and getgenv()) or _G
genv.VOLLEY_STOP = false

local function getRF(name)
	local ok, rf = pcall(function()
		return RS.Packages._Index["sleitnick_knit@1.7.0"].knit.Services.BallService.RF[name]
	end)
	if ok and rf then return rf end

	local ok2, found = pcall(function()
		local pk = RS:FindFirstChild("Packages")
		if not pk then return nil end
		local index = pk:FindFirstChild("_Index")
		if not index then return nil end
		for _, folder in ipairs(index:GetChildren()) do
			if folder.Name:find("knit") then
				local knit = folder:FindFirstChild("knit")
				local services = knit and knit:FindFirstChild("Services")
				local ball = services and services:FindFirstChild("BallService")
				local rfFolder = ball and ball:FindFirstChild("RF")
				local inst = rfFolder and rfFolder:FindFirstChild(name)
				if inst then return inst end
			end
		end
		return nil
	end)
	if ok2 and found then return found end
	return nil
end

local function fire(rf, args)
	if not rf then return false, "remote nulo" end
	if rf:IsA("RemoteFunction") then
		local ok, res = pcall(rf.InvokeServer, rf, table.unpack(args or {}))
		return ok, res
	end
	if rf:IsA("RemoteEvent") then
		local ok, err = pcall(rf.FireServer, rf, table.unpack(args or {}))
		return ok, err
	end
	return false, "nao e remote"
end

local CreateHitbox = getRF("CreateHitbox")
local Interact = getRF("Interact")
log(("CreateHitbox=%s Interact=%s"):format(
	CreateHitbox and CreateHitbox.ClassName or "MISSING",
	Interact and Interact.ClassName or "MISSING"))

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

task.spawn(function()
	if not CreateHitbox and not Interact then
		log("nenhum remote encontrado")
		return
	end
	if #ARGS_HITBOX == 0 and #ARGS_INTERACT == 0 then
		log("ARGS vazios — preencha com { {Key = \"...\"} }")
		return
	end
	local cycle, errs, streak, lastBox = 0, 0, 0, 0
	while not genv.VOLLEY_STOP do
		if ready() then
			local ok, err = pcall(function()
				if os.clock() - lastBox > HITBOX_TTL then
					fire(CreateHitbox, ARGS_HITBOX)
					lastBox = os.clock()
				end
				fire(Interact, ARGS_INTERACT)
			end)
			cycle = cycle + 1
			if ok then
				streak = 0
				if cycle % HEARTBEAT == 0 then
					log(("ciclos=%d erros=%d"):format(cycle, errs))
				end
			else
				errs = errs + 1
				streak = streak + 1
				if streak <= 3 then log("erro: " .. tostring(err)) end
				if streak >= MAX_ERRORS then
					log("muitos erros seguidos — parando")
					break
				end
			end
		else
			task.wait(1)
		end
		task.wait(LOOP_DELAY + math.random() * JITTER)
	end
end)

print("[VL] fim do arquivo — se esta linha apareceu, o script carregou inteiro")
