local Players = game:GetService("Players")
local RS      = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer

-- ======================== CONFIG ========================
local DISCOVER = true          -- troque para false depois de capturar os args

local LOOP_DELAY = 0.25        -- s entre ciclos
local JITTER     = 0.10        -- variação aleatória (quebra cadência fixa)
local HEARTBEAT  = 100         -- print a cada N ciclos
local MAX_ERRORS = 20          -- erros seguidos antes de parar
local HITBOX_TTL = 3           -- s: recria a hitbox depois disso

-- preencha com o que o probe imprimir. Exemplo de formato:
-- local ARGS_HITBOX   = { {Key = "abc123"} }
-- local ARGS_INTERACT = { {Key = "abc123"} }
local ARGS_HITBOX   = {}
local ARGS_INTERACT = {}
-- ========================================================

local function log(msg)
	print("[VL] " .. tostring(msg))
end

-- guardas: sem args no modo loop não há o que executar
if not DISCOVER and #ARGS_HITBOX == 0 and #ARGS_INTERACT == 0 then
	log("ARGS vazios — rode primeiro com DISCOVER = true para capturar")
	return
end

-- não roda duas vezes na mesma tab
if getgenv and getgenv().VL_LEVEL_RUNNING then
	log("já está rodando nesta tab — abortado")
	return
end
if getgenv then
	getgenv().VL_LEVEL_RUNNING = true
	getgenv().VL_STOP = false
end

-- ================== acesso aos remotes ==================
local function getRF(name: string): Instance?
	-- caminho direto (rápido)
	local ok, rf = pcall(function(): Instance?
		return RS.Packages._Index["sleitnick_knit@1.7.0"].knit.Services.BallService.RF[name]
	end)
	if ok and rf then
		return rf
	end

	-- varredura: sobrevive a mudança de versão do Knit
	local ok2, rf2 = pcall(function(): Instance?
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
				local found = rfFolder and rfFolder:FindFirstChild(name)
				if found then
					return found
				end
			end
		end
		return nil -- caminho final explícito: silencia o aviso do Luau
	end)
	if ok2 and rf2 then
		return rf2
	end
	return nil
end

-- RemoteEvent -> FireServer | RemoteFunction -> InvokeServer
-- retorna (resultado, erro): nunca lança exceção para fora
local function fire(rf: Instance?, ...: any): (any, any)
	if not rf then
		return nil, "remote não encontrado"
	end
	if not rf:IsA("RemoteEvent") and not rf:IsA("RemoteFunction") then
		return nil, "não é remote"
	end

	if rf:IsA("RemoteFunction") then
		local ok, res = pcall(function()
			return rf:InvokeServer(...)
		end)
		if not ok then
			return nil, res
		end
		return res, nil
	end

	local ok, err = pcall(function()
		rf:FireServer(...)
	end)
	if not ok then
		return nil, err
	end
	return nil, nil -- retorno explícito: silencia o aviso do Luau
end

local CreateHitbox = getRF("CreateHitbox")
local Interact     = getRF("Interact")

log(("[INIT] CreateHitbox=%s Interact=%s"):format(
	CreateHitbox and CreateHitbox.ClassName or "MISSING",
	Interact and Interact.ClassName or "MISSING"))

if not CreateHitbox and not Interact then
	log("nenhum remote encontrado — abortando")
	if getgenv then
		getgenv().VL_LEVEL_RUNNING = false
	end
	return
end
