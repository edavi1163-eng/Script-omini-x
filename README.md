-- Creat painel Omini X Definitivo
local player = game:GetService("Players").LocalPlayer
local gui = player.PlayerGui

-- Creat ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "OminiXDefinitivo"
screenGui.Parent = gui

-- Creat Frame
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0.3, 0, 0.5, 0)
frame.Position = UDim2.new(0.35, 0, 0.25, 0)
frame.BackgroundColor3 = Color3.new(0, 1, 0) -- Cor verde
frame.BackgroundTransparency = 0
frame.Parent = screenGui
frame.Draggable = true
frame.Active = true

-- Título
local title = Instance.new("TextLabel")
title.Text = "Omini X Definitivo"
title.Size = UDim2.new(0.8, 0, 0.2, 0)
title.Position = UDim2.new(0.1, 0, 0, 0)
title.BackgroundColor3 = Color3.new(0, 1, 0) -- Cor verde
title.TextColor3 = Color3.new(0, 0, 0) -- Cor preta
title.Parent = frame

-- Botão Minimizar
local minimizeButton = Instance.new("TextButton")
minimizeButton.Text = "-"
minimizeButton.Size = UDim2.new(0.2, 0, 0.2, 0)
minimizeButton.Position = UDim2.new(0.8, 0, 0, 0)
minimizeButton.Parent = frame
minimizeButton.MouseButton1Click:Connect(function()
    if frame.Size == UDim2.new(0.3, 0, 0.5, 0) then
        frame.Size = UDim2.new(0.3, 0, 0.05, 0)
    else
        frame.Size = UDim2.new(0.3, 0, 0.5, 0)
    end
end)

-- Botão God Mode
local godModeButton = Instance.new("TextButton")
godModeButton.Text = "God Mode"
godModeButton.Size = UDim2.new(0.8, 0, 0.2, 0)
godModeButton.Position = UDim2.new(0.1, 0, 0.3, 0)
godModeButton.Parent = frame
godModeButton.MouseButton1Click:Connect(function()
    local character = player.Character
    if character then
        character.Humanoid.MaxHealth = math.huge
        character.Humanoid.Health = math.huge
        character.Humanoid.BreakJointsOnDeath = false
        for _, descendant in pairs(character:GetDescendants()) do
            if descendant:IsA("BasePart") then
                descendant.CanCollide = false
                descendant.Anchored = true
            end
        end
    end
end)

-- Botão Bateria Infinita
local bateriaButton = Instance.new("TextButton")
bateriaButton.Text = "Bateria Infinita"
bateriaButton.Size = UDim2.new(0.8, 0, 0.2, 0)
bateriaButton.Position = UDim2.new(0.1, 0, 0.5, 0)
bateriaButton.Parent = frame
bateriaButton.MouseButton1Click:Connect(function()
    local character = player.Character
    if character then
        local humanoid = character:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.MaxHealth = math.huge
            humanoid.Health = math.huge
            local backpack = player:FindFirstChild("Backpack")
            if backpack then
                for _, tool in pairs(backpack:GetChildren()) do
                    if tool:IsA("Tool") then
                        local script = tool:FindFirstChild("Script")
                        if script then
                            local code = script.Source
                            code = code:gsub("local energy = 100", "local energy = math.huge")
                            code = code:gsub("energy -= 1", "-- energy -= 1")
                            script.Source = code
                        end
                    end
                end
            end
        end
    end
end)

-- Botão Voar
local flyButton = Instance.new("TextButton")
flyButton.Text = "Voar"
flyButton.Size = UDim2.new(0.8, 0, 0.2, 0)
flyButton.Position = UDim2.new(0.1, 0, 0.7, 0)
flyButton.Parent = frame
local flying = false
local bodyVelocity
flyButton.MouseButton1Click:Connect(function()
    local character = player.Character
    if character then
        if not flying then
            flying = true
            bodyVelocity = Instance.new("BodyVelocity")
            bodyVelocity.MaxForce = Vector3.new(0, 10000, 0)
            bodyVelocity.Velocity = Vector3.new(0, 10, 0)
            bodyVelocity.Parent = character.HumanoidRootPart
            flyButton.Text = "Parar de Voar"
        else
            flying = false
            bodyVelocity:Destroy()
            flyButton.Text = "Voar"
        end
    end
end)

-- Botão Fechar
local closeButton = Instance.new("TextButton")
closeButton.Text = "Fechar"
closeButton.Size = UDim2.new(0.8, 0, 0.2, 0)
closeButton.Position = UDim2.new(0.1, 0, 0.9, 0)
closeButton.Parent = frame
closeButton.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

