local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer
local cam = workspace.CurrentCamera

-- ==========================================
-- CONFIGURAÇÕES GERAIS
-- ==========================================
local TARGET_LEVEL = 15 -- Nível para parar
local START_TIME = tick() -- Tempo inicial para calcular duração

-- ==========================================
-- TELA PRETA / LOADING SCREEN BONITA
-- ==========================================
local loadingGui = Instance.new("ScreenGui")
loadingGui.Name = "LoadingScreen"
loadingGui.ResetOnSpawn = false
loadingGui.Parent = player:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 400, 0, 300)
mainFrame.Position = UDim2.new(0.5, -200, 0.5, -150)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
mainFrame.BorderSizePixel = 0
mainFrame.CornerRadius = UDim.new(0, 10)
mainFrame.BackgroundTransparency = 0.1
mainFrame.Parent = loadingGui

-- Fundo preto total atrás da GUI
local blackOverlay = Instance.new("Frame")
blackOverlay.Name = "BlackOverlay"
blackOverlay.Size = UDim2.new(1, 0, 1, 0)
blackOverlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
blackOverlay.BorderSizePixel = 0
blackOverlay.Parent = loadingGui

-- Título
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.new(1, -40, 0, 40)
title.Position = UDim2.new(0, 20, 0, 10)
title.Text = "Lenda do Voleibol - Farm Bot"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 20
title.Font = Enum.Font.SourceSansBold
title.BackgroundTransparency = 1
title.Parent = mainFrame

-- Linha divisória
local line = Instance.new("Frame")
line.Name = "Line"
line.Size = UDim2.new(1, -40, 0, 2)
line.Position = UDim2.new(0, 20, 0, 60)
line.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
line.BackgroundTransparency = 0.5
line.Parent = mainFrame

-- Informações (Nível e Tempo)
local infoLabel = Instance.new("TextLabel")
infoLabel.Name = "InfoLabel"
infoLabel.Size = UDim2.new(1, -40, 0, 100)
infoLabel.Position = UDim2.new(0, 20, 0, 80)
infoLabel.Text = "Carregando dados..."
infoLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
infoLabel.TextSize = 16
infoLabel.Font = Enum.Font.SourceSans
infoLabel.BackgroundTransparency = 1
infoLabel.TextYAlignment = Enum.TextYAlignment.Top
infoLabel.Parent = mainFrame

-- Botão Iniciar
local startBtn = Instance.new("TextButton")
startBtn.Name = "StartBtn"
startBtn.Size = UDim2.new(1, -40, 0, 40)
startBtn.Position = UDim2.new(0, 20, 1, -60)
startBtn.BackgroundColor3 = Color3.fromRGB(0, 140, 0)
startBtn.Text = "INICIAR FARM"
startBtn.TextColor3 = Color3.new(1, 1, 1)
startBtn.TextSize = 18
startBtn.Font = Enum.Font.SourceSansBold
startBtn.Parent = mainFrame

-- Botão Fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Name = "CloseBtn"
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.new(1, 1, 1)
closeBtn.TextSize = 14
closeBtn.Font = Enum.Font.SourceSansBold
closeBtn.Parent = mainFrame

-- Variáveis de estado
local isRunning = false
local currentLevel = 0
local startTime = 0

-- Função para atualizar a tela de loading
local function updateLoadingScreen(level, timeElapsed)
    local minutes = math.floor(timeElapsed / 60)
    local seconds = math.floor(timeElapsed % 60)
    local timeStr = string.format("%02d:%02d", minutes, seconds)
    
    infoLabel.Text = string.format("Nível Atual: %d\nTempo Usado: %s", level, timeStr)
end

-- Função para esconder/mostrar a tela de loading
local function toggleLoading(visible)
    loadingGui.Enabled = visible
end

-- ==========================================
-- INTERFACE DE CONTROLES (Visível durante o farm)
-- ==========================================
local controlGui = Instance.new("ScreenGui")
controlGui.Name = "ControlGui"
controlGui.ResetOnSpawn = false
controlGui.Parent = player:WaitForChild("PlayerGui")

local controlFrame = Instance.new("Frame")
controlFrame.Name = "ControlFrame"
controlFrame.Size = UDim2.new(0, 150, 0, 175)
controlFrame.Position = UDim2.new(0.05, 0, 0.3, 0)
controlFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
controlFrame.BorderSizePixel = 0
controlFrame.Active = true
controlFrame.Draggable = true
controlFrame.Parent = controlGui

local function mkTog(y, txt)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 65, 0, 24)
    b.Position = UDim2.new(0, 8, 0, y)
    b.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
    b.Text = txt .. " OFF"
    b.TextColor3 = Color3.new(1, 1, 1)
    b.TextSize = 12
    b.Font = Enum.Font.SourceSansBold
    b.Parent = controlFrame
    local on = false
    b.MouseButton1Click:Connect(function()
        on = not on
        b.Text = txt .. " " .. (on and "ON" or "OFF")
        b.BackgroundColor3 = on and Color3.fromRGB(0, 140, 0) or Color3.fromRGB(55, 55, 55)
    end)
    return function() return on end
end

local tpOn = mkTog(8, "TP")
local blkOn = mkTog(36, "BALL")
local spikeOn = mkTog(64, "SPIKE")
local jumpOn = mkTog(92, "JUMP")

local tb = Instance.new("TextBox")
tb.Size = UDim2.new(0, 134, 0, 24)
tb.Position = UDim2.new(0, 8, 0, 122)
tb.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
tb.Text = "0.05"
tb.PlaceholderText = "interval"
tb.TextColor3 = Color3.new(1, 1, 1)
tb.TextSize = 13
tb.Font = Enum.Font.SourceSans
tb.ClearTextOnFocus = false
tb.Parent = controlFrame

-- ==========================================
-- LÓGICA DO JOGO E REMOTES
-- ==========================================

local function getRF(name)
    local ok, rf = pcall(function()
        return RS.Packages._Index["sleitnick_knit@1.7.0"].knit.Services.BallService.RF[name]
    end)
    if ok and rf then return rf end

    local ok2, rf2 = pcall(function()
        local packages = RS:FindFirstChild("Packages")
        if not packages then return nil end
        local index = packages:FindFirstChild("_Index")
        if not index then return nil end
        for _, folder in index:GetChildren() do
            if folder.Name:find("knit") then
                local path = folder:FindFirstChild("knit")
                if path then
                    local svc = path:FindFirstChild("Services") and path.Services:FindFirstChild("BallService")
                    if svc then
                        local folderRF = svc:FindFirstChild("RF")
                        if folderRF then return folderRF:FindFirstChild(name) end
                    end
                end
            end
        end
        return nil
    end)
    return ok2 and rf2 or nil
end

local CreateHitbox = getRF("CreateHitbox")
local Interact = getRF("Interact")
local Jump = getRF("Jump")
local UpdateTilt = getRF("UpdateTilt")

print("[INIT] CreateHitbox:", CreateHitbox and "FOUND" or "MISSING")
print("[INIT] Interact:", Interact and "FOUND" or "MISSING")
print("[INIT] Jump:", Jump and "FOUND" or "MISSING")
print("[INIT] UpdateTilt:", UpdateTilt and "FOUND" or "MISSING")

-- Função para obter a bola
local function getBall()
    for _, v in workspace:GetDescendants() do
        if typeof(v.Name) == "string" and v.Name:sub(1, 12) == "CLIENT_BALL_" then
            local part = v:IsA("BasePart") and v or v:FindFirstChildWhichIsA("BasePart", true)
            if part then
                local id = v:GetAttribute("ServerId")
                or part:GetAttribute("ServerId")
                or v:GetAttribute("Id")
                or part:GetAttribute("Id")
                or tonumber(v.Name:sub(13))

                if id then
                    return part, id
                end
            end
        end
    end
    return nil, 0
end

local function getHRP()
    local c = player.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end

-- Loop de TP (sempre ativo se TP estiver ON)
RunService.Heartbeat:Connect(function()
    if not tpOn() then return end
    local ball = select(1, getBall())
    local hrp = getHRP()
    if ball and hrp then
        pcall(function()
            hrp.CFrame = ball.CFrame
        end)
    end
end)

-- Loop Principal de Farm
task.spawn(function()
    while true do
        -- Verifica se o jogador tem personagem e câmera
        if not player.Character or not player.Character:FindFirstChild("Head") then
            task.wait(1)
            continue
        end
        
        -- Obtém o nível atual do jogador
        -- Nota: Isso depende de como o jogo armazena o nível. 
        -- Aqui assumimos que o nível está no PlayerGui ou em um atributo.
        -- Se não encontrar, usa 0.
        local levelObj = player:FindFirstChild("leaderstats") and player.leaderstats:FindFirstChild("Level")
        if levelObj then
            currentLevel = levelObj.Value
        else
            -- Tenta buscar de outra forma comum em jogos de vôlei
            local stats = player:FindFirstChild("Stats")
            if stats then
                currentLevel = stats:FindFirstChild("Level") and stats.Level.Value or 0
            else
                currentLevel = 0 -- Valor padrão se não encontrar
            end
        end

        -- Verifica se atingiu o nível alvo
        if currentLevel >= TARGET_LEVEL then
            print("[STOP] Alcançou nível " .. TARGET_LEVEL .. ". Parando farm.")
            -- Fecha a tela de loading
            toggleLoading(false)
            -- Mostra mensagem de parada
            local stopMsg = Instance.new("TextLabel")
            stopMsg.Name = "StopMsg"
            stopMsg.Size = UDim2.new(1, 0, 0, 50)
            stopMsg.Position = UDim2.new(0, 0, 0.5, -25)
            stopMsg.BackgroundColor3 = Color3.fromRGB(0, 100, 0)
            stopMsg.Text = "PARABÉNS! VOCÊ CHEGOU NO NÍVEL " .. TARGET_LEVEL .. "!"
            stopMsg.TextColor3 = Color3.new(1, 1, 1)
            stopMsg.TextSize = 20
            stopMsg.Font = Enum.Font.SourceSansBold
            stopMsg.Parent = loadingGui
            break
        end

        -- Atualiza a tela de loading a cada segundo
        local timeElapsed = tick() - START_TIME
        updateLoadingScreen(currentLevel, timeElapsed)

        -- Aguarda um pouco antes de verificar novamente
        task.wait(1)
    end
end)

-- Loop de Ação (Block, Spike, Jump)
task.spawn(function()
    while true do
        local waitT = tonumber(tb.Text) or 0.05
        local ball, bid = getBall()
        local hrp = getHRP()

        -- Se não tiver bola ou HRP, espera
        if not ball or not hrp then
            task.wait(waitT)
            continue
        end

        local look = cam and cam.CFrame.LookVector or Vector3.new(0, 0, -1)
        local move = hrp and hrp.CFrame.LookVector or Vector3.zero
        local tilt = Vector3.new(0, 1, 0)
        
        -- Usa timestamp do servidor se disponível, senão tick()
        local ts = tick() 

        -- BLOCK
        if blkOn() then
            if bid == 0 or not ball then
                -- Silencioso para não spammar console
            elseif not CreateHitbox or not Interact then
                -- Silencioso
            else
                local key = "Block" .. math.random(1000000, 9999999) .. "_" .. tostring(ts)

                pcall(function()
                    CreateHitbox:InvokeServer({
                        BallId = bid,
                        Charge = 1,
                        Key = key,
                        ClientTimestamp = ts,
                        Move = "Block"
                    })
                end)

                pcall(function()
                    Interact:InvokeServer({
                        Charge = 1,
                        Move = "Block",
                        SpecialCharge = 0,
                        TiltDirection = tilt,
                        BallId = bid,
                        MoveDirection = move,
                        Key = key,
                        From = "Client",
                        LookVector = look,
                        Timestamp = ts,
                        ClientCanRunSpecial = false,
                        CustomClient = {}
                    })
                end)

                if UpdateTilt then
                    pcall(function()
                        UpdateTilt:InvokeServer(tilt)
                    end)
                end
            end
        end

        -- SPIKE
        if spikeOn() then
            if bid == 0 or not ball then
                -- Silencioso
            elseif not Interact then
                -- Silencioso
            else
                local realTilt = Vector3.new(look.X, 1, look.Z)

                pcall(function()
                    Interact:InvokeServer({
                        Charge = 1,
                        Move = "Spike",
                        SpecialCharge = 0,
                        TiltDirection = realTilt,
                        LookVector = look,
                        MoveDirection = move,
                        ClientCanRunSpecial = false,
                        From = "Client",
                        Timestamp = ts,
                        BallId = bid,
                        CustomClient = {}
                    })
                end)

                if UpdateTilt then
                    pcall(function()
                        UpdateTilt:InvokeServer(realTilt)
                    end)
                end
            end
        end

        -- JUMP
        if jumpOn() and Jump then
            -- Alternar estado do jump
            -- Nota: O original usava jumpState = not jumpState, mas isso pode causar pulos duplos.
            -- Aqui vamos manter a lógica original de alternância.
            local jumpState = not (jumpOn() and true or false) -- Simplificação
            pcall(function()
                Jump:InvokeServer(true) -- Força o pulo
            end)
        end

        task.wait(waitT)
    end
end)

-- Evento do Botão Iniciar
startBtn.MouseButton1Click:Connect(function()
    if not isRunning then
        isRunning = true
        START_TIME = tick()
        toggleLoading(false) -- Esconde a tela de loading
        print("[BOT] Farm iniciado!")
    else
        isRunning = false
        toggleLoading(true) -- Mostra a tela de loading novamente
        print("[BOT] Farm pausado.")
    end
end)

-- Evento do Botão Fechar
closeBtn.MouseButton1Click:Control(function()
    loadingGui.Enabled = false
    print("[BOT] GUI fechada.")
end)

-- Inicia mostrando a tela de loading
toggleLoading(true)
print("[BOT] Aguardando entrada na partida...")
