Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer
local cam = workspace.CurrentCamera

-- Função auxiliar para encontrar os Remotes com maior segurança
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

-- Interface UI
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
tb.TextColor3 = Color3.new(1, 1, 1)
tb.TextSize = 13
tb.Font = Enum.Font.SourceSans
tb.ClearTextOnFocus = false
tb.Parent = f

local jumpState = false
local lastPrint = 0
local serverTimeOffset = 0 -- Para sincronizar melhor com o servidor

local function getTimestamp()
    local ok, t = pcall(function()
        return workspace:GetServerTimeNow()
    end)
    if ok and typeof(t) == "number" then 
        -- Ajuste simples de offset se necessário
        return t 
    end
    return tick()
end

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

-- Ultra-fast TP (every frame)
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

-- Loop principal otimizado
task.spawn(function()
    while true do
        local waitT = tonumber(tb.Text) or 0.05
        local ball, bid = getBall()
        local hrp = getHRP()

        local look = cam and cam.CFrame.LookVector or Vector3.new(0, 0, -1)
        local move = hrp and hrp.CFrame.LookVector or Vector3.zero
        local tilt = Vector3.new(0, 1, 0)
        local ts = getTimestamp()

        -- Bloqueio de lógica se não houver bola ou HRP válido
        if not ball or not hrp then
            task.wait(waitT)
            continue
        end

        -- BLOCK
        if blkOn() then
            if bid == 0 or not ball then
                if tick() - lastPrint > 1 then
                    print("[BLOCK] No BID / ball found")
                    lastPrint = tick()
                end
            elseif not CreateHitbox or not Interact then
                if tick() - lastPrint > 1 then
                    print("[BLOCK] Missing remote(s)")
                    lastPrint = tick()
                end
            else
                -- Geração de chave mais única
                local key = "Block" .. math.random(1000000, 9999999) .. "_" .. tostring(ts)

                local success, err = pcall(function()
                    CreateHitbox:InvokeServer({
                        BallId = bid,
                        Charge = 1,
                        Key = key,
                        ClientTimestamp = ts,
                        Move = "Block"
                    })
                end)
                
                if not success then
                    -- Se falhar, pode ser anti-cheat bloqueando
                    if tick() - lastPrint > 2 then
                        print("[BLOCK] Invoke failed: " .. tostring(err))
                        lastPrint = tick()
                    end
                end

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
                if tick() - lastPrint > 1 then
                    print("[SPIKE] No BID / ball found")
                    lastPrint = tick()
                end
            elseif not Interact then
                if tick() - lastPrint > 1 then
                    print("[SPIKE] Missing Interact remote")
                    lastPrint = tick()
                end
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
            jumpState = not jumpState
            pcall(function()
                Jump:InvokeServer(jumpState)
            end)
        end

        task.wait(waitT)
    end
end)
