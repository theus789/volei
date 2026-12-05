Para adicionar essa funcionalidade, precisamos mudar a lógica do script. Em vez de rodar o loop imediatamente, ele deve:

Esperar até que o jogador tenha um personagem e uma câmera definidos (ou seja, esteja na partida).
Mostrar a tela preta (um Frame preto cobrindo tudo).
Verificar o Nível periodicamente.
Parar se o nível for 15 ou mais.

Aqui está o código atualizado com essas funções. Copie e substitua o conteúdo do seu executor por este:

lua
Copiar
local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer
local cam = workspace.CurrentCamera

-- ==========================================
-- CONFIGURAÇÃO DE NÍVEL E TELA PRETA
-- ==========================================
local TARGET_LEVEL = 15 -- Nível para parar
local BLACK_SCREEN_ENABLED = true -- Se false, não mostra a tela preta

-- Cria a GUI da Tela Preta
local blackScreenGui = Instance.new("ScreenGui")
blackScreenGui.Name = "BlackScreenGUI"
blackScreenGui.ResetOnSpawn = false
blackScreenGui.Parent = player:WaitForChild("PlayerGui")

local blackFrame = Instance.new("Frame")
blackFrame.Name = "BlackScreen"
blackFrame.Size = UDim2.new(1, 0, 1, 0)
blackFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
blackFrame.BorderSizePixel = 0
blackFrame.Active = true
blackFrame.Visible = BLACK_SCREEN_ENABLED
blackFrame.Parent = blackScreenGui

-- Label para mostrar o nível atual (opcional, mas útil para saber o que está acontecendo)
local levelLabel = Instance.new("TextLabel")
levelLabel.Name = "LevelLabel"
levelLabel.Size = UDim2.new(0, 200, 0, 30)
levelLabel.Position = UDim2.new(0.5, -100, 0.1, 0)
levelLabel.BackgroundTransparency = 0.5
levelLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
levelLabel.Text = "Nível: Carregando..."
levelLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
levelLabel.TextSize = 18
levelLabel.Font = Enum.Font.SourceSansBold
levelLabel.Parent = blackScreenGui

-- ==========================================
-- FUNÇÕES AUXILIARES (Mantidas do original)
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

-- Interface UI Original
local sg = Instance.new("ScreenGui")
sg.Name = "level"
sg.ResetOnSpawn = false
sg.Parent = player:WaitForChild("PlayerGui")

local f = Instance.new("Frame")
f.Size = UDim2.new(0, 150, 0, 175)
f.Position = UDim2.new(0.05, 0, 0.3, 0)
f.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
f.BorderSizePixel = 0
f.Active = true
f.Draggable = true
f.Parent = sg

local function mkTog(y, txt)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 65, 0, 24)
    b.Position = UDim2.new(0, 8, 0, y)
    b.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
    b.Text = txt .. " OFF"
    b.TextColor3 = Color3.new(1, 1, 1)
    b.TextSize = 12
    b.Font = Enum.Font.SourceSansBold
    b.Parent = f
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
tb.TextColor3 = Color3
