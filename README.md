# Butter---Hub
-- ============ DETECÇÃO DE EXECUTOR ============
local isXeno = pcall(function() return getgenv() end)
local success = pcall(function() return game:GetService("UserInputService") end)

-- ============ SERVIÇOS ============
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Mouse = LocalPlayer:GetMouse()

-- ============ VARIÁVEIS GLOBAIS ============
local espEnabled = false
local aimbotEnabled = false
local espHighlights = {}
local aimbotTarget = nil
local fovRadius = 300
local currentTransparency = 0.5
local aimbotSmoothness = 0.3
local currentColor = Color3.fromRGB(255, 0, 0)

print("[✓] Butter Hub carregando...")
print("[✓] Executado em: " .. (isXeno and "XENO ✨" or "OUTRO EXECUTOR"))

-- ============ CRIAR GUI HUB ============
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ButterHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = PlayerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 280, 0, 380)
mainFrame.Position = UDim2.new(0.02, 0, 0.05, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
mainFrame.BorderColor3 = Color3.fromRGB(255, 200, 0)
mainFrame.BorderSizePixel = 2
mainFrame.Parent = screenGui

-- ============ HEADER + DRAG ============
local header = Instance.new("TextLabel")
header.Name = "Header"
header.Size = UDim2.new(1, 0, 0, 40)
header.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
header.TextColor3 = Color3.fromRGB(0, 0, 0)
header.TextSize = 18
header.Font = Enum.Font.GothamBold
header.Text = "🧈 BUTTER HUB [XENO]"
header.BorderSizePixel = 0
header.Parent = mainFrame

local dragging = false
local dragStart, startPos

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = Mouse.Position
        startPos = mainFrame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = Mouse.Position - dragStart
        mainFrame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- ============ BOTÕES E SLIDERS ============
local function createButton(name, text, yPos)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(0.9, 0, 0, 40)
    button.Position = UDim2.new(0.05, 0, 0, yPos)
    button.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.TextSize = 14
    button.Font = Enum.Font.Gotham
    button.Text = text
    button.BorderSizePixel = 0

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = button
    button.Parent = mainFrame
    return button
end

local espButton = createButton("ESPButton", "🔴 ESP: OFF", 55)
local aimbotButton = createButton("AimbotButton", "🔴 AIMBOT: OFF", 105)

local function createSlider(labelText, yPos, default)
    local labelObj = Instance.new("TextLabel")
    labelObj.Size = UDim2.new(0.9, 0, 0, 18)
    labelObj.Position = UDim2.new(0.05, 0, 0, yPos)
    labelObj.BackgroundTransparency = 1
    labelObj.TextColor3 = Color3.fromRGB(200, 200, 200)
    labelObj.TextSize = 11
    labelObj.Font = Enum.Font.Gotham
    labelObj.Text = labelText
    labelObj.Parent = mainFrame

    local sliderBg = Instance.new("Frame")
    sliderBg.Size = UDim2.new(0.9, 0, 0, 8)
    sliderBg.Position = UDim2.new(0.05, 0, 0, yPos + 20)
    sliderBg.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    sliderBg.BorderSizePixel = 0
    sliderBg.Parent = mainFrame

    local sliderFill = Instance.new("Frame")
    sliderFill.Size = UDim2.new(default, 0, 1, 0)
    sliderFill.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
    sliderFill.BorderSizePixel = 0
    sliderFill.Parent = sliderBg

    return sliderBg, sliderFill, labelObj
end

local transSlider, transFill, transLabel = createSlider("Transparência: 0.5", 160, 0.5)
local fovSlider, fovFill, fovLabel = createSlider("FOV: 300px", 200, 0.3)
local smoothSlider, smoothFill, smoothLabel = createSlider("Suavidade: 0.3", 240, 0.3)

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(0.9, 0, 0, 80)
statusLabel.Position = UDim2.new(0.05, 0, 0, 280)
statusLabel.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextSize = 10
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextWrapped = true
statusLabel.BorderSizePixel = 0
Instance.new("UICorner", statusLabel).CornerRadius = UDim.new(0, 4)
statusLabel.Parent = mainFrame

-- ============ SLIDER LOGIC ============
local function setupSlider(sliderBg, fill, label, varRef)
    sliderBg.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            local conn
            conn = RunService.RenderStepped:Connect(function()
                local sliderPos = Mouse.X - sliderBg.AbsolutePosition.X
                local percentage = math.clamp(sliderPos / sliderBg.AbsoluteSize.X, 0, 1)
                
                if varRef == "transparency" then
                    currentTransparency = percentage
                    label.Text = "Transparência: " .. string.format("%.1f", percentage)
                    
                    -- Atualizar highlights
                    for _, hl in pairs(espHighlights) do
                        if hl and hl.Parent then
                            hl.FillTransparency = percentage
                        end
                    end
                elseif varRef == "fov" then
                    fovRadius = math.clamp(percentage * 900 + 100, 100, 1000)
                    label.Text = "FOV: " .. math.floor(fovRadius) .. "px"
                elseif varRef == "smooth" then
                    aimbotSmoothness = math.clamp(percentage, 0.1, 1)
                    label.Text = "Suavidade: " .. string.format("%.1f", aimbotSmoothness)
                end
                
                fill.Size = UDim2.new(percentage, 0, 1, 0)
            end)

            UserInputService.InputEnded:Connect(function(input2)
                if input2.UserInputType == Enum.UserInputType.MouseButton1 then
                    pcall(function() conn:Disconnect() end)
                end
            end)
        end
    end)
end

setupSlider(transSlider, transFill, transLabel, "transparency")
setupSlider(fovSlider, fovFill, fovLabel, "fov")
setupSlider(smoothSlider, smoothFill, smoothLabel, "smooth")

-- ============ FUNÇÕES AUXILIARES ============
local function isCharacterAlive(character)
    if not character then return false end
    local hum = character:FindFirstChild("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    return character:FindFirstChild("HumanoidRootPart") ~= nil
end

-- ============ ESP COM HIGHLIGHT ============
local function createESP(character, name)
    if espHighlights[name] or character == LocalPlayer.Character then return end

    pcall(function()
        local highlight = Instance.new("Highlight")
        highlight.Name = "ButterESP_" .. name
        highlight.Adornee = character
        highlight.FillColor = currentColor
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.FillTransparency = currentTransparency
        highlight.OutlineTransparency = 0
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Parent = character

        espHighlights[name] = highlight
    end)
end

local function removeAllESP()
    for name, hl in pairs(espHighlights) do
        if hl and hl.Parent then
            pcall(function() hl:Destroy() end)
        end
    end
    espHighlights = {}
end

local function scanForESP()
    if not espEnabled then return end
    pcall(function()
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("Model") and isCharacterAlive(obj) and obj ~= LocalPlayer.Character then
                local name = obj.Name
                if not espHighlights[name] then
                    createESP(obj, name)
                end
            end
        end
    end)
end

-- ============ AIMBOT - VISIBILITY CHECK ============
local function getIgnoreList()
    local ignore = {LocalPlayer.Character}
    for _, hl in pairs(espHighlights) do
        if hl and hl.Adornee then
            table.insert(ignore, hl.Adornee)
        end
    end
    return ignore
end

local function isPlayerVisible(character)
    if not character or not character:FindFirstChild("Head") then return false end

    local success, result = pcall(function()
        local head = character.Head
        local origin = Camera.CFrame.Position
        local direction = (head.Position - origin)

        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Blacklist
        params.FilterDescendantsInstances = getIgnoreList()

        local result = workspace:Raycast(origin, direction, params)
        return result == nil
    end)
    
    return success and result or false
end

local function isCharacterOnScreen(character)
    if not character or not character:FindFirstChild("Head") then return false end
    
    local success, result = pcall(function()
        local screenPos, onScreen = Camera:WorldToScreenPoint(character.Head.Position)
        if not onScreen then return false end

        local mousePos = Vector2.new(Mouse.X, Mouse.Y)
        local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
        return dist <= fovRadius
    end)
    
    return success and result or false
end

local function findClosestVisibleAlivePlayer()
    local closest = nil
    local closestDist = math.huge

    pcall(function()
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("Model") and isCharacterAlive(obj) and obj ~= LocalPlayer.Character then
                if isCharacterOnScreen(obj) and isPlayerVisible(obj) then
                    local headPos = obj.Head.Position
                    local screenPos = Camera:WorldToScreenPoint(headPos)
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(Mouse.X, Mouse.Y)).Magnitude

                    if dist < closestDist then
                        closestDist = dist
                        closest = obj
                    end
                end
            end
        end
    end)
    
    return closest
end

-- ============ TOGGLES ============
local function toggleESP()
    espEnabled = not espEnabled
    if espEnabled then
        espButton.Text = "🟢 ESP: ON"
        espButton.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
        scanForESP()
    else
        espButton.Text = "🔴 ESP: OFF"
        espButton.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
        removeAllESP()
    end
end

local function toggleAimbot()
    aimbotEnabled = not aimbotEnabled
    if aimbotEnabled then
        aimbotButton.Text = "🟢 AIMBOT: ON"
        aimbotButton.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
    else
        aimbotButton.Text = "🔴 AIMBOT: OFF"
        aimbotButton.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
        aimbotTarget = nil
    end
end

espButton.MouseButton1Click:Connect(toggleESP)
aimbotButton.MouseButton1Click:Connect(toggleAimbot)

-- ============ AIMBOT LOOP ============
RunService.RenderStepped:Connect(function(dt)
    if not aimbotEnabled then return end

    local target = findClosestVisibleAlivePlayer()

    if target and target:FindFirstChild("Head") and isCharacterAlive(target) then
        pcall(function()
            local targetPos = target.Head.Position
            local cameraPos = Camera.CFrame.Position
            local direction = (targetPos - cameraPos)

            if direction.Magnitude > 0 then
                local directionNorm = direction.Unit
                local currentDirection = Camera.CFrame.LookVector

                local newDirection = currentDirection:Lerp(directionNorm, aimbotSmoothness)
                Camera.CFrame = CFrame.new(cameraPos, cameraPos + newDirection)

                aimbotTarget = target
            end
        end)
    else
        aimbotTarget = nil
    end
end)

-- ============ ESP VISIBILITY LOOP ============
RunService.RenderStepped:Connect(function()
    for name, hl in pairs(espHighlights) do
        if not hl or not hl.Parent then
            espHighlights[name] = nil
        end
    end
end)

-- ============ SCAN PERIODICAMENTE ============
RunService.Heartbeat:Connect(function()
    if espEnabled then
        pcall(function() scanForESP() end)
    end
end)

-- ============ STATUS UPDATE ============
RunService.Heartbeat:Connect(function()
    local aliveCount = 0
    pcall(function()
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("Model") and isCharacterAlive(obj) and obj ~= LocalPlayer.Character then
                aliveCount = aliveCount + 1
            end
        end
    end)

    local espStatus = espEnabled and "🟢" or "🔴"
    local aimbotStatus = aimbotEnabled and "🟢" or "🔴"
    local targetName = (aimbotTarget and isCharacterAlive(aimbotTarget) and aimbotTarget.Name) or "Nenhum"

    statusLabel.Text = espStatus .. " ESP\n" .. aimbotStatus .. " AIMBOT\n\nVivos: " .. aliveCount .. "\nAlvo: " .. targetName .. "\nFOV: " .. math.floor(fovRadius) .. "px"
end)

-- ============ KEYBINDS ============
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end

    if input.KeyCode == Enum.KeyCode.F then
        toggleESP()
    elseif input.KeyCode == Enum.KeyCode.G then
        toggleAimbot()
    elseif input.KeyCode == Enum.KeyCode.H then
        mainFrame.Visible = not mainFrame.Visible
    end
end)

-- ============ DETECTAR NOVAS HUMANOIDES ============
workspace.DescendantAdded:Connect(function(descendant)
    if espEnabled and descendant:IsA("Model") and isCharacterAlive(descendant) and descendant ~= LocalPlayer.Character then
        wait(0.1)
        pcall(function() createESP(descendant, descendant.Name) end)
    end
end)

-- ============ REMOVER HUMANOIDES DELETADAS ============
workspace.DescendantRemoving:Connect(function(descendant)
    if espHighlights[descendant.Name] then
        pcall(function()
            espHighlights[descendant.Name]:Destroy()
            espHighlights[descendant.Name] = nil
        end)
    end
    if aimbotTarget == descendant then
        aimbotTarget = nil
    end
end)

print("[✓] Butter Hub carregado com sucesso!")
print("[✓] F = ESP | G = AIMBOT | H = TOGGLE HUB")
print("[✓] Compatível com XENO e outros executores!")
