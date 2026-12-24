local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- --- UI WINDOW ---
local Window = Rayfield:CreateWindow({
   Name = "🌠DAVI7 Internal",
   LoadingTitle = "🌠DAVI7 Internal Abrindo...",
   LoadingSubtitle = "CRIADO POR DAVI7ofcc",
   ConfigurationSaving = { Enabled = false }
})

local AimTab = Window:CreateTab("Combat (Aim)", 4483362458)
local VisTab = Window:CreateTab("Visuals (ESP)", 4483345998)


-- =========================================
-- DAVI7 INTERNAL | NPC ESP
-- =========================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

local NPCESP = false
local NPCName = true
local NPCDistance = true
local NPCHealth = true

local NPCColor = Color3.fromRGB(170, 80, 255)
local NPCObjects = {}

local function IsNPC(model)
    if not model:IsA("Model") then
        return false
    end

    if Players:GetPlayerFromCharacter(model) then
        return false
    end

    local humanoid = model:FindFirstChildOfClass("Humanoid")
    local root = model:FindFirstChild("HumanoidRootPart")

    return humanoid ~= nil and root ~= nil
end

local function RemoveNPC(model)
    local objects = NPCObjects[model]

    if objects then
        if objects.Highlight then
            objects.Highlight:Destroy()
        end

        if objects.Billboard then
            objects.Billboard:Destroy()
        end

        NPCObjects[model] = nil
    end
end

local function CreateNPCESP(model)
    if NPCObjects[model] or not IsNPC(model) then
        return
    end

    local highlight = Instance.new("Highlight")
    highlight.Name = "DAVI7_NPC_Highlight"
    highlight.FillColor = NPCColor
    highlight.OutlineColor = NPCColor
    highlight.FillTransparency = 0.75
    highlight.OutlineTransparency = 0
    highlight.Enabled = NPCESP
    highlight.Adornee = model
    highlight.Parent = model

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "DAVI7_NPC_Info"
    billboard.Size = UDim2.new(0, 180, 0, 55)
    billboard.StudsOffset = Vector3.new(0, 3, 0)
    billboard.AlwaysOnTop = true
    billboard.Enabled = NPCESP
    billboard.Adornee = model:FindFirstChild("Head")
        or model:FindFirstChild("HumanoidRootPart")
    billboard.Parent = model

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.TextColor3 = NPCColor
    label.TextStrokeTransparency = 0
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.Parent = billboard

    NPCObjects[model] = {
        Highlight = highlight,
        Billboard = billboard,
        Label = label
    }
end

local function ScanNPCs()
    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Model") and IsNPC(object) then
            CreateNPCESP(object)
        end
    end
end

-- DETECTAR NPCs NOVOS
Workspace.DescendantAdded:Connect(function(object)
    if object:IsA("Model") then
        task.delay(0.5, function()
            if object.Parent and IsNPC(object) then
                CreateNPCESP(object)
            end
        end)
    end
end)

Workspace.DescendantRemoving:Connect(function(object)
    if NPCObjects[object] then
        RemoveNPC(object)
    end
end)

-- ATUALIZAÇÃO
RunService.Heartbeat:Connect(function()
    for model, objects in pairs(NPCObjects) do
        if not model.Parent then
            RemoveNPC(model)
            continue
        end

        local humanoid = model:FindFirstChildOfClass("Humanoid")
        local root = model:FindFirstChild("HumanoidRootPart")
        local myCharacter = LocalPlayer.Character
        local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")

        if humanoid and root and myRoot then
            local distance = math.floor((root.Position - myRoot.Position).Magnitude)

            local info = {}

            if NPCName then
                table.insert(info, model.Name)
            end

            if NPCDistance then
                table.insert(info, distance .. "m")
            end

            if NPCHealth then
                table.insert(info, "HP: " .. math.floor(humanoid.Health))
            end

            objects.Label.Text = table.concat(info, " | ")
            objects.Highlight.Enabled = NPCESP
            objects.Billboard.Enabled = NPCESP
        end
    end
end)

-- =========================================
-- CONTROLES NA ABA VISUALS
-- =========================================

VisTab:CreateSection("🤖 NPC ESP")

VisTab:CreateToggle({
    Name = "🤖 Ativar NPC ESP",
    CurrentValue = false,
    Flag = "NPCESP",
    Callback = function(value)
        NPCESP = value

        if value then
            ScanNPCs()
        end

        for _, objects in pairs(NPCObjects) do
            objects.Highlight.Enabled = value
            objects.Billboard.Enabled = value
        end
    end
})

VisTab:CreateToggle({
    Name = "🏷️ Nome do NPC",
    CurrentValue = true,
    Flag = "NPCName",
    Callback = function(value)
        NPCName = value
    end
})

VisTab:CreateToggle({
    Name = "📏 Distância do NPC",
    CurrentValue = true,
    Flag = "NPCDistance",
    Callback = function(value)
        NPCDistance = value
    end
})

VisTab:CreateToggle({
    Name = "❤️ Vida do NPC",
    CurrentValue = true,
    Flag = "NPCHealth",
    Callback = function(value)
        NPCHealth = value
    end
})

VisTab:CreateColorPicker({
    Name = "🎨 Cor do NPC ESP",
    Color = NPCColor,
    Flag = "NPCESPColor",
    Callback = function(value)
        NPCColor = value

        for _, objects in pairs(NPCObjects) do
            objects.Highlight.FillColor = value
            objects.Highlight.OutlineColor = value
            objects.Label.TextColor3 = value
        end
    end
})


-- Variáveis de Controle
local TPWalkEnabled, TPWalkSpeed = false, 1
local SpeedBoostActive = false
local InfiniteJumpEnabled = false

-- --- ABA PRINCIPAL (MOVIMENTAÇÃO) ---
local MainTab = Window:CreateTab("Exploits", 4483362458)


MainTab:CreateSection("Exploits")



-- Slider de Velocidade para o TPWalk
MainTab:CreateSlider({
   Name = "Ajustar Ultra velocidade",
   Range = {1, 4},
   Increment = 0.1,
   CurrentValue = 1,
   Callback = function(Value) TPWalkSpeed = Value end,
})

-- Botão de Ativar TPWalk
MainTab:CreateToggle({
   Name = "Ativar Ultra velocidade",
   CurrentValue = false,
   Callback = function(Value)
      TPWalkEnabled = Value
      if TPWalkEnabled then
         spawn(function()
            while TPWalkEnabled do
               local char = game.Players.LocalPlayer.Character
               local hum = char and char:FindFirstChild("Humanoid")
               if hum and hum.MoveDirection.Magnitude > 0 then
                  char:TranslateBy(hum.MoveDirection * (TPWalkSpeed * 0.8))
               end
               task.wait(0.01)
            end
         end)
      end
   end,
})




-- Função Speed-Boost (85 Studs)
MainTab:CreateToggle({
   Name = "Ultra velocidade v2 Anti-ser-espulso (85 metros)",
   CurrentValue = false,
   Callback = function(Value)
      SpeedBoostActive = Value
      if SpeedBoostActive then
         spawn(function()
            while SpeedBoostActive do
               local char = game.Players.LocalPlayer.Character
               local hum = char and char:FindFirstChild("Humanoid")
               if hum and hum.MoveDirection.Magnitude > 0 then
                  char:TranslateBy(hum.MoveDirection * (85 * 0.012))
               end
               task.wait(0.01)
            end
         end)
      end
   end,
})





--// SERVICES
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

--// VARIABLES
local flying = false
local speed = 2
local noclip = false
local godmode = false
local walkspeed = 16
local infiniteJump = false


--// CHARACTER
local function getChar()
    return player.Character or player.CharacterAdded:Wait()
end

-- =======================
-- FLY
-- =======================
local bv, bg

local function startFly()
    local character = getChar()
    local hrp = character:WaitForChild("HumanoidRootPart")
    local humanoid = character:WaitForChild("Humanoid")

    bv = Instance.new("BodyVelocity")
    bg = Instance.new("BodyGyro")

    bv.MaxForce = Vector3.new(9e9,9e9,9e9)
    bg.MaxTorque = Vector3.new(9e9,9e9,9e9)

    bv.Parent = hrp
    bg.Parent = hrp

    humanoid.PlatformStand = true
    flying = true

    RunService.RenderStepped:Connect(function()
        if not flying then
            if bv then bv:Destroy() end
            if bg then bg:Destroy() end
            humanoid.PlatformStand = false
            return
        end

        local cam = workspace.CurrentCamera
        local move = Vector3.zero

        if UIS:IsKeyDown(Enum.KeyCode.W) then move += cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then move -= cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then move -= cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then move += cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.new(0,1,0) end
        if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then move -= Vector3.new(0,1,0) end

        bv.Velocity = move * (speed * 50)
        bg.CFrame = cam.CFrame
    end)
end

local function stopFly()
    flying = false
end

-- =======================
-- NOCLIP
-- =======================
RunService.Stepped:Connect(function()
    if noclip and player.Character then
        for _,v in pairs(player.Character:GetDescendants()) do
            if v:IsA("BasePart") then
                v.CanCollide = false
            end
        end
    end
end)

-- =======================
-- GODMODE
-- =======================
RunService.Heartbeat:Connect(function()
    if godmode then
        local char = player.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.Health = hum.MaxHealth
            end
        end
    end
end)

-- =======================
-- WALKSPEED
-- =======================
RunService.Heartbeat:Connect(function()
    local char = player.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = walkspeed
        end
    end
end)

-- =======================
-- INFINITE JUMP
-- =======================
UIS.JumpRequest:Connect(function()
    if infiniteJump then
        local char = player.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end
    end
end)

-- =======================
-- UI
-- =======================
MainTab:CreateToggle({
   Name = "Fly",
   CurrentValue = false,
   Callback = function(v) if v then startFly() else stopFly() end end,
})

MainTab:CreateToggle({
   Name = "Noclip",
   CurrentValue = false,
   Callback = function(v) noclip = v end,
})

MainTab:CreateToggle({
   Name = "Godmode visual ",
   CurrentValue = false,
   Callback = function(v) godmode = v end,
})

MainTab:CreateToggle({
   Name = "Infinite Jump",
   CurrentValue = false,
   Callback = function(v) infiniteJump = v end,
})

MainTab:CreateSlider({
   Name = "Fly Speed",
   Range = {1, 10},
   Increment = 1,
   CurrentValue = 2,
   Callback = function(v) speed = v end,
})

MainTab:CreateSlider({
   Name = "WalkSpeed",
   Range = {16, 200},
   Increment = 2,
   CurrentValue = 16,
   Callback = function(v) walkspeed = v end,
})

local jumpPower = 50

MainTab:CreateSlider({
    Name = "🚀 JumpPower",
    Range = {50, 300},
    Increment = 5,
    CurrentValue = 50,
    Callback = function(value)
        jumpPower = value

        local character = player.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")

        if humanoid then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = value
        end
    end
})


-- --- VARIABLEN & DATEN ---
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local Settings = {
    -- Combat (Aimbot)
    AimbotEnabled = false,
    SilentAim = false, -- Schüsse treffen eher ohne direktes Zielen
    Smoothness = 0.5,
    AimbotPart = "Head",
    AimbotFOV = 150,
    ShowFOV = true,
    FOVColor = Color3.fromRGB(255, 0, 0),
    FOVThickness = 1,
    
    -- Visuals (ESP)
    ESPEnabled = false,
    ESPBoxes = false,
    ESPNames = false,
    ESPTracer = false, -- Snaplines / Tracker
    ESPColor = Color3.fromRGB(255, 0, 0),
    TracerOrigin = "Bottom", -- "Mouse" oder "Bottom"
    
    -- Warnings
    BackWarning = false, -- "Enemy Behind You"
}

-- --- DRAWING SETUP ---
local FOVCircle = Drawing.new("Circle")
FOVCircle.Filled = false
FOVCircle.Transparency = 1
FOVCircle.Visible = false

local WarningText = Drawing.new("Text")
WarningText.Visible = false
WarningText.Center = true
WarningText.Size = 30
WarningText.Outline = true
WarningText.Font = 2
WarningText.Color = Color3.new(1, 0, 0)
WarningText.Text = "⚠️ ATRAS DE TU ⚠️"


-- --- AIMBOT SEKTION ---
AimTab:CreateSection("Aimbot Settings")

AimTab:CreateToggle({
   Name = "Aimbot",
   CurrentValue = false,
   Callback = function(v) Settings.AimbotEnabled = v end
})

AimTab:CreateSlider({
   Name = "Smoothness / Strength",
   Range = {0, 1}, Increment = 0.1, CurrentValue = 0.5,
   Callback = function(v) Settings.Smoothness = v end
})

AimTab:CreateDropdown({
   Name = "Target Bone",
   Options = {"Head", "UpperTorso", "HumanoidRootPart"},
   CurrentOption = "Head",
   Callback = function(v) Settings.AimbotPart = v end
})

AimTab:CreateSection("FOV Customization")

AimTab:CreateToggle({
   Name = "Aimbot FOV ",
   CurrentValue = true,
   Callback = function(v) Settings.ShowFOV = v end
})

AimTab:CreateSlider({
   Name = "FOV Radius",
   Range = {50, 800}, Increment = 10, CurrentValue = 150,
   Callback = function(v) Settings.AimbotFOV = v end
})

AimTab:CreateColorPicker({
    Name = "FOV Color",
    Color = Color3.fromRGB(255, 0, 0),
    Callback = function(v) Settings.FOVColor = v end
})

-- --- VISUALS SEKTION ---
VisTab:CreateSection("ESP Options")

VisTab:CreateToggle({
   Name = " ESP ",
   CurrentValue = false,
   Callback = function(v) Settings.ESPEnabled = v end
})

VisTab:CreateToggle({
   Name = " Boxes ",
   CurrentValue = false,
   Callback = function(v) Settings.ESPBoxes = v end
})

VisTab:CreateToggle({
   Name = "Snaplines / Tracker",
   CurrentValue = false,
   Callback = function(v) Settings.ESPTracer = v end
})

VisTab:CreateToggle({
   Name = "Back-Warning (!)",
   CurrentValue = false,
   Callback = function(v) Settings.BackWarning = v end
})

VisTab:CreateColorPicker({
    Name = "Visual Color",
    Color = Color3.fromRGB(255, 0, 0),
    Callback = function(v) Settings.ESPColor = v end
})


-- --- CORE LOGIK ---

local function CreatePlayerVisuals(Player)
    local Box = Drawing.new("Square")
    local Line = Drawing.new("Line")
    
    RunService.RenderStepped:Connect(function()
        if Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") and Player.Character:FindFirstChild("Humanoid") and Player.Character.Humanoid.Health > 0 then
            local Root = Player.Character.HumanoidRootPart
            local Pos, OnScreen = Camera:WorldToViewportPoint(Root.Position)
            
            -- Box ESP
            if OnScreen and Settings.ESPEnabled and Settings.ESPBoxes then
                local Size = (Camera:WorldToViewportPoint(Root.Position - Vector3.new(0, 3, 0)).Y - Camera:WorldToViewportPoint(Root.Position + Vector3.new(0, 2.6, 0)).Y)
                Box.Visible = true
                Box.Size = Vector2.new(Size * 0.7, Size)
                Box.Position = Vector2.new(Pos.X - Box.Size.X/2, Pos.Y - Box.Size.Y/2)
                Box.Color = Settings.ESPColor
            else
                Box.Visible = false
            end

            -- Tracker / Snaplines
            if OnScreen and Settings.ESPEnabled and Settings.ESPTracer then
                Line.Visible = true
                Line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
                Line.To = Vector2.new(Pos.X, Pos.Y)
                Line.Color = Settings.ESPColor
            else
                Line.Visible = false
            end
        else
            Box.Visible = false
            Line.Visible = false
        end
    end)
end

-- --- AIMBOT & WARNING UPDATES ---
RunService.RenderStepped:Connect(function()
    -- FOV Update
    FOVCircle.Visible = Settings.ShowFOV
    FOVCircle.Radius = Settings.AimbotFOV
    FOVCircle.Position = UserInputService:GetMouseLocation()
    FOVCircle.Color = Settings.FOVColor
    
    -- Aimbot Lock
    if Settings.AimbotEnabled and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local Target = nil
        local ShortestDist = Settings.AimbotFOV
        
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild(Settings.AimbotPart) then
                local Pos, OnScreen = Camera:WorldToViewportPoint(v.Character[Settings.AimbotPart].Position)
                if OnScreen then
                    local Dist = (Vector2.new(Pos.X, Pos.Y) - UserInputService:GetMouseLocation()).Magnitude
                    if Dist < ShortestDist then
                        Target = v
                        ShortestDist = Dist
                    end
                end
            end
        end
        
        if Target then
            Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, Target.Character[Settings.AimbotPart].Position), (1 - Settings.Smoothness))
        end
    end

    -- Warning Update
    local ShowWarning = false
    if Settings.BackWarning then
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
                local RelPos = Camera.CFrame:PointToObjectSpace(v.Character.HumanoidRootPart.Position)
                if RelPos.Z > 0 and (Camera.CFrame.Position - v.Character.HumanoidRootPart.Position).Magnitude < 50 then
                    ShowWarning = true
                end
            end
        end
    end
    WarningText.Visible = ShowWarning
    WarningText.Position = Vector2.new(Camera.ViewportSize.X / 2, 150)
end)

-- Initialisierung für Spieler
for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer then CreatePlayerVisuals(p) end end
Players.PlayerAdded:Connect(CreatePlayerVisuals)

Rayfield:Notify({Title = "DAVI7 Interno", Content = "DAVI7 INTERNAL ABERTO COM SUCESSO!", Duration = 3})

-- Serviços Globais
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

-- Garantindo a existência da tabela global Settings
getgenv().Settings = getgenv().Settings or {
    ESPEnabled = false,
    ESPBoxes = false,
    ESPTracer = false,
    BackWarning = false,
    ESPColor = Color3.fromRGB(255, 0, 0)
}

-- ========================================================
-- 1. MINI TELA FLUTUANTE (KEYBIND / STATUS LIST)
-- ========================================================
if CoreGui:FindFirstChild("RayfieldKeybindHUD") then
    CoreGui.RayfieldKeybindHUD:Destroy()
end

local KeybindHUD = Instance.new("ScreenGui")
KeybindHUD.Name = "RayfieldKeybindHUD"
KeybindHUD.Parent = CoreGui

local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 190, 0, 180)
Frame.Position = UDim2.new(0.02, 0, 0.3, 0)
Frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Frame.BackgroundTransparency = 0.35
Frame.BorderSizePixel = 0
Frame.Active = true
Frame.Draggable = true
Frame.Parent = KeybindHUD

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = Frame

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(60, 60, 60)
UIStroke.Thickness = 1.5
UIStroke.Parent = Frame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 25)
Title.BackgroundTransparency = 1
Title.Text = "  ⌨️  Binds"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 15
Title.Parent = Frame

local function CreateStatusLabel(text, yPos)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -10, 0, 20)
    label.Position = UDim2.new(0, 10, 0, yPos)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(200, 50, 50)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Font = Enum.Font.SourceSans
    label.TextSize = 14
    label.Parent = Frame
    return label
end

local AimbotText  = CreateStatusLabel("[M2] Aimbot: ", 28)
local GodText     = CreateStatusLabel("Godmode: ", 52)
local NoclipText  = CreateStatusLabel("Noclip: ", 76)
local InfJumpText = CreateStatusLabel("Inf Jump: ", 100)
local FlyText     = CreateStatusLabel("Fly: ", 124)

local aimbotHolding = false

local function UpdateStatus(label, name, enabled)
    label.Visible = enabled
    label.Text = name .. (enabled and ": ATIVADO" or "")
    label.TextColor3 = Color3.fromRGB(50, 220, 100)
end

-- Detecção do M2 para o Aimbot
UIS.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aimbotHolding = true
    end
end)

UIS.InputEnded:Connect(function(input, gameProcessed)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aimbotHolding = false
    end
end)

-- ========================================================
-- 2. LOOP DE MONITORAMENTO EM TEMPO REAL
-- ========================================================
task.spawn(function()
    while task.wait(0.1) do
        -- Acessa a tabela Settings global ou local
        local st = getgenv().Settings or Settings or {}

        -- 1. Aimbot (Segurando M2)
        AimbotText.Text = aimbotHolding and "[M2] Aimbot: " or "[M2] Aimbot: "
        AimbotText.TextColor3 = aimbotHolding and Color3.fromRGB(50, 220, 50) or Color3.fromRGB(200, 50, 50)

        -- 3. Godmode
        local isGod = (st.Godmode == true) or (getgenv().godmode == true) or (godmode == true)
        GodText.Text = isGod and "Godmode: " or "Godmode: "
        GodText.TextColor3 = isGod and Color3.fromRGB(50, 220, 50) or Color3.fromRGB(200, 50, 50)

        -- 4. Noclip
        local isNoclip = (st.Noclip == true) or (getgenv().noclip == true) or (noclip == true)
        NoclipText.Text = isNoclip and "Noclip: " or "Noclip: "
        NoclipText.TextColor3 = isNoclip and Color3.fromRGB(50, 220, 50) or Color3.fromRGB(200, 50, 50)

        -- 5. Inf Jump
        local isInfJump = (st.InfiniteJump == true) or (getgenv().infiniteJump == true) or (infiniteJump == true)
        InfJumpText.Text = isInfJump and "Inf Jump: " or "Inf Jump: "
        InfJumpText.TextColor3 = isInfJump and Color3.fromRGB(50, 220, 50) or Color3.fromRGB(200, 50, 50)

        -- 6. Fly
        local isFly = (st.Fly == true) or (getgenv().flying == true) or (flying == true)
        FlyText.Text = isFly and "Fly: " or "Fly: "
        FlyText.TextColor3 = isFly and Color3.fromRGB(50, 220, 50) or Color3.fromRGB(200, 50, 50)
    end
end)

local AntiRagdollText = CreateStatusLabel("Anti Ragdoll", 148)
UpdateStatus(AntiRagdollText, "Anti Ragdoll", AntiRagdollEnabled)

local SettingsTab = Window:CreateTab("Personalizar", 4483362458)

SettingsTab:CreateSection("Temas")

SettingsTab:CreateButton({
    Name = "Tema Padrão",
    Callback = function()
        Window.ModifyTheme("Default")
    end
})

SettingsTab:CreateButton({
    Name = "Tema Roxo",
    Callback = function()
        Window.ModifyTheme("Amethyst")
    end
})

SettingsTab:CreateButton({
    Name = "Tema Azul",
    Callback = function()
        Window.ModifyTheme("Ocean")
    end
})

SettingsTab:CreateButton({
    Name = "Tema Verde",
    Callback = function()
        Window.ModifyTheme("Green")
    end
})
 
-- =====================================
-- DAVI7 INTERNAL | CONTROLE DE PARTÍCULAS
-- =====================================

local ParticlesEnabled = false
local ParticleGui = nil

SettingsTab:CreateToggle({
    Name = "🌠 Partículas no menu",
    CurrentValue = false,
    Callback = function(Value)
        ParticlesEnabled = Value

        if ParticleGui then
            ParticleGui:Destroy()
            ParticleGui = nil
        end

        if not Value then
            return
        end

        ParticleGui = Instance.new("ScreenGui")
        ParticleGui.Name = "DAVI7Particles"
        ParticleGui.ResetOnSpawn = false
        ParticleGui.IgnoreGuiInset = true
        ParticleGui.DisplayOrder = 1
        ParticleGui.Parent = game:GetService("CoreGui")

        for i = 1, 35 do
            local Particle = Instance.new("TextLabel")
            Particle.BackgroundTransparency = 1
            Particle.Text = "✦"
            Particle.TextColor3 = Color3.fromRGB(150, 100, 255)
            Particle.TextTransparency = 0.2
            Particle.TextSize = math.random(10, 18)
            Particle.Size = UDim2.fromOffset(20, 20)
            Particle.Position = UDim2.fromScale(math.random(), math.random())
            Particle.Parent = ParticleGui

            task.spawn(function()
                while ParticlesEnabled and Particle.Parent do
                    Particle:TweenPosition(
                        UDim2.fromScale(math.random(), math.random()),
                        Enum.EasingDirection.InOut,
                        Enum.EasingStyle.Sine,
                        math.random(3, 7),
                        true
                    )
                    task.wait(math.random(3, 7))
                end
            end)
        end
    end
})

-- ==========================================
-- DAVI7 INTERNAL | SKELETON ESP
-- Cole abaixo do Visual Color
-- ==========================================

local SkeletonPlayers = {}
local SkeletonEnabled = false
local SkeletonColor = Color3.fromRGB(255, 255, 255)
local SkeletonThickness = 2.5

local SkeletonLocalPlayer = Players.LocalPlayer
local SkeletonCamera = workspace.CurrentCamera

local SkeletonConnections = {
    {"UpperTorso", "LowerTorso"},
    {"UpperTorso", "LeftUpperArm"},
    {"LeftUpperArm", "LeftLowerArm"},
    {"LeftLowerArm", "LeftHand"},
    {"UpperTorso", "RightUpperArm"},
    {"RightUpperArm", "RightLowerArm"},
    {"RightLowerArm", "RightHand"},
    {"LowerTorso", "LeftUpperLeg"},
    {"LeftUpperLeg", "LeftLowerLeg"},
    {"LeftLowerLeg", "LeftFoot"},
    {"LowerTorso", "RightUpperLeg"},
    {"RightUpperLeg", "RightLowerLeg"},
    {"RightLowerLeg", "RightFoot"}
}

local function RemoveSkeleton(plr)
    local data = SkeletonPlayers[plr]
    if not data then return end

    for _, line in ipairs(data) do
        pcall(function()
            line:Remove()
        end)
    end

    SkeletonPlayers[plr] = nil
end

local function CreateSkeleton(plr)
    if plr == SkeletonLocalPlayer then return end

    RemoveSkeleton(plr)

    local character = plr.Character
    if not character then return end

    local lines = {}

    for _, connection in ipairs(SkeletonConnections) do
        local part1 = character:FindFirstChild(connection[1])
        local part2 = character:FindFirstChild(connection[2])

        -- Compatibilidade com personagens R6
        if not part1 or not part2 then
            if connection[1] == "UpperTorso" then
                part1 = character:FindFirstChild("Torso")
            end

            if connection[2] == "LeftUpperArm" then
                part2 = character:FindFirstChild("Left Arm")
            elseif connection[2] == "RightUpperArm" then
                part2 = character:FindFirstChild("Right Arm")
            elseif connection[2] == "LeftUpperLeg" then
                part2 = character:FindFirstChild("Left Leg")
            elseif connection[2] == "RightUpperLeg" then
                part2 = character:FindFirstChild("Right Leg")
            end
        end

        if part1 and part2 then
            local line = Drawing.new("Line")
            line.Color = SkeletonColor
            line.Thickness = SkeletonThickness
            line.Transparency = 1
            line.Visible = false

            table.insert(lines, {
                Drawing = line,
                Part1 = part1,
                Part2 = part2
            })
        end
    end

    SkeletonPlayers[plr] = lines
end

local function ClearSkeletons()
    for plr in pairs(SkeletonPlayers) do
        RemoveSkeleton(plr)
    end
end

VisTab:CreateSection("Skeleton ESP")

VisTab:CreateToggle({
    Name = "Skeleton ESP",
    CurrentValue = false,
    Callback = function(value)
        SkeletonEnabled = value

        if value then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= SkeletonLocalPlayer then
                    CreateSkeleton(plr)
                end
            end
        else
            ClearSkeletons()
        end
    end
})

VisTab:CreateColorPicker({
    Name = "Skeleton Color",
    Color = SkeletonColor,
    Callback = function(value)
        SkeletonColor = value

        for _, lines in pairs(SkeletonPlayers) do
            for _, data in ipairs(lines) do
                data.Drawing.Color = value
            end
        end
    end
})

VisTab:CreateSlider({
    Name = "Skeleton Thickness",
    Range = {1, 5},
    Increment = 0.5,
    CurrentValue = 2.5,
    Callback = function(value)
        SkeletonThickness = value

        for _, lines in pairs(SkeletonPlayers) do
            for _, data in ipairs(lines) do
                data.Drawing.Thickness = value
            end
        end
    end
})

Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(function()
        task.wait(1)

        if SkeletonEnabled then
            CreateSkeleton(plr)
        end
    end)
end)

Players.PlayerRemoving:Connect(RemoveSkeleton)

for _, plr in ipairs(Players:GetPlayers()) do
    if plr ~= SkeletonLocalPlayer then
        plr.CharacterAdded:Connect(function()
            task.wait(1)

            if SkeletonEnabled then
                CreateSkeleton(plr)
            end
        end)
    end
end

RunService.RenderStepped:Connect(function()
    if not SkeletonEnabled then return end

    for plr, lines in pairs(SkeletonPlayers) do
        for _, data in ipairs(lines) do
            local p1 = data.Part1
            local p2 = data.Part2
            local line = data.Drawing

            if p1 and p2 and p1.Parent and p2.Parent then
                local pos1, on1 = SkeletonCamera:WorldToViewportPoint(p1.Position)
                local pos2, on2 = SkeletonCamera:WorldToViewportPoint(p2.Position)

                if on1 and on2 and pos1.Z > 0 and pos2.Z > 0 then
                    line.From = Vector2.new(pos1.X, pos1.Y)
                    line.To = Vector2.new(pos2.X, pos2.Y)
                    line.Visible = true
                else
                    line.Visible = false
                end
            else
                line.Visible = false
            end
        end
    end
end)
  


-- ==========================================
-- DAVI7 INTERNAL | PLAYER NAMES + NEARBY LIST
-- ==========================================

local NearbyEnabled = false
local PlayerNamesEnabled = false
local NearbyRange = 1000

local NearbyGui = Instance.new("ScreenGui")
NearbyGui.Name = "DAVI7_NearbyPlayers"
NearbyGui.ResetOnSpawn = false
NearbyGui.Parent = game:GetService("CoreGui")

local NearbyFrame = Instance.new("Frame")
NearbyFrame.Size = UDim2.new(0, 220, 0, 260)
NearbyFrame.Position = UDim2.new(0, 20, 0.55, 0)
NearbyFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
NearbyFrame.BorderSizePixel = 0
NearbyFrame.Visible = false
NearbyFrame.Parent = NearbyGui

Instance.new("UICorner", NearbyFrame).CornerRadius = UDim.new(0, 8)

local NearbyTitle = Instance.new("TextLabel")
NearbyTitle.Size = UDim2.new(1, 0, 0, 35)
NearbyTitle.BackgroundTransparency = 1
NearbyTitle.Text = "PLAYERS PRÓXIMOS"
NearbyTitle.TextColor3 = Color3.new(1, 1, 1)
NearbyTitle.Font = Enum.Font.GothamBold
NearbyTitle.TextSize = 14
NearbyTitle.Parent = NearbyFrame

local NearbyList = Instance.new("ScrollingFrame")
NearbyList.Position = UDim2.new(0, 5, 0, 40)
NearbyList.Size = UDim2.new(1, -10, 1, -45)
NearbyList.BackgroundTransparency = 1
NearbyList.BorderSizePixel = 0
NearbyList.ScrollBarThickness = 3
NearbyList.CanvasSize = UDim2.new(0, 0, 0, 0)
NearbyList.Parent = NearbyFrame

local NearbyLayout = Instance.new("UIListLayout")
NearbyLayout.Padding = UDim.new(0, 5)
NearbyLayout.Parent = NearbyList

-- NOMES ACIMA DOS JOGADORES
local NameObjects = {}

local function RemovePlayerName(plr)
    if NameObjects[plr] then
        NameObjects[plr]:Destroy()
        NameObjects[plr] = nil
    end
end

local function CreatePlayerName(plr)
    if plr == player then return end

    RemovePlayerName(plr)

    local character = plr.Character
    local head = character and character:FindFirstChild("Head")
    if not head then return end

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "DAVI7_PlayerName"
    billboard.Adornee = head
    billboard.Size = UDim2.new(0, 180, 0, 30)
    billboard.StudsOffset = Vector3.new(0, 2.5, 0)
    billboard.AlwaysOnTop = true

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = plr.Name
    label.TextColor3 = Color3.new(1, 1, 1)
    label.TextStrokeTransparency = 0
    label.Font = Enum.Font.GothamBold
    label.TextSize = 14
    label.Parent = billboard

    billboard.Parent = NearbyGui
    NameObjects[plr] = billboard
end

-- OPÇÕES RAYFIELD
VisTab:CreateSection("Player Names")

VisTab:CreateToggle({
    Name = "Mostrar nome dos jogadores",
    CurrentValue = false,
    Callback = function(value)
        PlayerNamesEnabled = value

        if value then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= player then
                    CreatePlayerName(plr)
                end
            end
        else
            for plr in pairs(NameObjects) do
                RemovePlayerName(plr)
            end
        end
    end
})

VisTab:CreateSection("Nearby Players")

VisTab:CreateToggle({
    Name = "Mostrar lista de jogadores próximos",
    CurrentValue = false,
    Callback = function(value)
        NearbyEnabled = value
        NearbyFrame.Visible = value
    end
})

VisTab:CreateSlider({
    Name = "Distância máxima",
    Range = {100, 2000},
    Increment = 100,
    CurrentValue = 1000,
    Callback = function(value)
        NearbyRange = value
    end
})

-- ATUALIZAÇÃO DA LISTA
task.spawn(function()
    while task.wait(0.5) do
        for _, item in ipairs(NearbyList:GetChildren()) do
            if item:IsA("TextLabel") then
                item:Destroy()
            end
        end

        local myChar = player.Character
        local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")

        local nearby = {}

        if myRoot then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= player then
                    local char = plr.Character
                    local root = char and char:FindFirstChild("HumanoidRootPart")
                    local hum = char and char:FindFirstChildOfClass("Humanoid")

                    if root and hum and hum.Health > 0 then
                        local distance = (root.Position - myRoot.Position).Magnitude

                        if distance <= NearbyRange then
                            table.insert(nearby, {
                                Name = plr.Name,
                                Distance = distance
                            })
                        end
                    end
                end
            end
        end

        table.sort(nearby, function(a, b)
            return a.Distance < b.Distance
        end)

        for _, data in ipairs(nearby) do
            local label = Instance.new("TextLabel")
            label.Size = UDim2.new(1, -5, 0, 25)
            label.BackgroundTransparency = 1
            label.Text = data.Name .. "  |  " ..
                math.floor(data.Distance) .. " studs"
            label.TextColor3 = Color3.fromRGB(255, 255, 255)
            label.Font = Enum.Font.Gotham
            label.TextSize = 12
            label.TextXAlignment = Enum.TextXAlignment.Left
            label.Parent = NearbyList
        end

        NearbyList.CanvasSize = UDim2.new(
            0, 0, 0, #nearby * 30
        )

        -- Atualiza os nomes se o personagem renascer
        if PlayerNamesEnabled then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= player then
                    local head = plr.Character and
                        plr.Character:FindFirstChild("Head")

                    if head and (not NameObjects[plr] or
                        NameObjects[plr].Adornee ~= head) then
                        CreatePlayerName(plr)
                    end
                end
            end
        end
    end
end)

Players.PlayerRemoving:Connect(function(plr)
    RemovePlayerName(plr)
end)





-- =====================================
-- DAVI7 INTERNAL | TELEPORT TO PLAYER
-- =====================================

local SelectedPlayer = nil

local function GetPlayerList()
    local names = {}

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player then
            table.insert(names, plr.Name)
        end
    end

    table.sort(names)
    return names
end

MainTab:CreateSection("Teleport Player e Spectate ")



-- =====================================
-- DAVI7 INTERNAL | SPECTATE CORRIGIDO
-- =====================================

local SelectedSpectate = nil
local Spectating = false

local function GetPlayersList()
    local List = {}

    for _, Plr in ipairs(Players:GetPlayers()) do
        if Plr ~= player then
            table.insert(List, Plr.Name)
        end
    end

    table.sort(List)
    return List
end

local SpectateDropdown = MainTab:CreateDropdown({
    Name = "Selecionar jogador",
    Options = GetPlayersList(),
    CurrentOption = {},
    MultipleOptions = false,

    Callback = function(Value)
        if typeof(Value) == "table" then
            SelectedSpectate = Value[1]
        else
            SelectedSpectate = Value
        end
    end
})

MainTab:CreateButton({
    Name = "🔄 Atualizar jogadores",
    Callback = function()
        local NewList = GetPlayersList()

        SpectateDropdown:Refresh(NewList)
        
        Rayfield:Notify({
            Title = "DAVI7 Spectate",
            Content = "Lista atualizada!",
            Duration = 3
        })
    end
})

MainTab:CreateButton({
    Name = "👁️ Spectar jogador",
    Callback = function()

        if not SelectedSpectate then
            Rayfield:Notify({
                Title = "Spectate",
                Content = "Selecione um jogador!",
                Duration = 3
            })
            return
        end

        local Target = Players:FindFirstChild(SelectedSpectate)

        if not Target then
            Rayfield:Notify({
                Title = "Spectate",
                Content = "Jogador não encontrado!",
                Duration = 3
            })
            return
        end

        local Character = Target.Character
        local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")

        if not Humanoid then
            Rayfield:Notify({
                Title = "Spectate",
                Content = "O jogador ainda não possui personagem.",
                Duration = 3
            })
            return
        end

        Camera = workspace.CurrentCamera
        Camera.CameraType = Enum.CameraType.Custom
        Camera.CameraSubject = Humanoid

        Spectating = true

        Rayfield:Notify({
            Title = "DAVI7 Spectate",
            Content = "Observando: " .. Target.Name,
            Duration = 3
        })
    end
})

MainTab:CreateButton({
    Name = "↩️ Parar Spectate",
    Callback = function()

        Camera = workspace.CurrentCamera

        local Character = player.Character
        local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")

        if Humanoid then
            Camera.CameraType = Enum.CameraType.Custom
            Camera.CameraSubject = Humanoid
            Spectating = false
        end

        Rayfield:Notify({
            Title = "DAVI7 Spectate",
            Content = "Spectate desativado!",
            Duration = 3
        })
    end
})


MainTab:CreateDropdown({
    Name = "Selecionar jogador",
    Options = GetPlayerList(),
    CurrentOption = {},
    MultipleOptions = false,

    Callback = function(value)
        if typeof(value) == "table" then
            SelectedPlayer = value[1]
        else
            SelectedPlayer = value
        end
    end
})

MainTab:CreateButton({
    Name = "Atualizar lista",
    Callback = function()
        Rayfield:Notify({
            Title = "Teleport",
            Content = "Reexecute o script para atualizar a lista.",
            Duration = 3
        })
    end
})

MainTab:CreateButton({
    Name = "🌠 Teleportar até jogador",
    Callback = function()
        if not SelectedPlayer then
            Rayfield:Notify({
                Title = "Teleport",
                Content = "Selecione um jogador primeiro!",
                Duration = 3
            })
            return
        end

        local target = Players:FindFirstChild(SelectedPlayer)
        local myChar = player.Character
        local targetChar = target and target.Character

        local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
        local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")

        if myRoot and targetRoot then
            myRoot.CFrame = targetRoot.CFrame * CFrame.new(0, 0, 3)

            Rayfield:Notify({
                Title = "Teleport",
                Content = "Teleport realizado!",
                Duration = 3
            })
        else
            Rayfield:Notify({
                Title = "Teleport",
                Content = "Personagem não encontrado.",
                Duration = 3
            })
        end
    end
})

local VidaEscolhida = 100

MainTab:CreateSection("❤️ Controle de Vida")

MainTab:CreateSlider({
    Name = "Quantidade de vida",
    Range = {0, 1000},
    Increment = 10,
    Suffix = " HP",
    CurrentValue = 100,
    Callback = function(Value)
        VidaEscolhida = Value
    end
})

MainTab:CreateButton({
    Name = "❤️ Aplicar Vida",
    Callback = function()
        local Character = player.Character
        local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")

        if Humanoid then
            Humanoid.MaxHealth = VidaEscolhida
            Humanoid.Health = VidaEscolhida
        end
    end
})


-- =====================================
-- DAVI7 INTERNAL | RAINBOW FOV
-- =====================================

local RainbowFOV = false
local RainbowSpeed = 1

AimTab:CreateToggle({
    Name = "🌈 Rainbow FOV",
    CurrentValue = false,
    Callback = function(Value)
        RainbowFOV = Value
    end
})

AimTab:CreateSlider({
    Name = "Rainbow Speed",
    Range = {1, 10},
    Increment = 1,
    CurrentValue = 1,
    Callback = function(Value)
        RainbowSpeed = Value
    end
})

task.spawn(function()
    local hue = 0

    while task.wait(0.03) do
        if RainbowFOV then
            hue = (hue + 0.003 * RainbowSpeed) % 1
            Settings.FOVColor = Color3.fromHSV(hue, 1, 1)
        end
    end
end)



-- =====================================
-- 🌠 DAVI7 SARRADA TROLL
-- =====================================

local TargetPlayer = nil
local SarradaActive = false
local SarradaDistance = 3
local SarradaTrack = nil
local SarradaLoop = nil

local function GetTargetList()
    local list = {}

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player then
            table.insert(list, plr.Name)
        end
    end

    table.sort(list)
    return list
end

MainTab:CreateSection("🌠 DAVI7 SARRADA")

MainTab:CreateDropdown({
    Name = "Selecionar jogador",
    Options = GetTargetList(),
    CurrentOption = {},
    Callback = function(value)
        TargetPlayer = typeof(value) == "table"
            and value[1] or value
    end
})

MainTab:CreateSlider({
    Name = "Distância do jogador",
    Range = {2, 8},
    Increment = 1,
    CurrentValue = 3,
    Callback = function(value)
        SarradaDistance = value
    end
})

MainTab:CreateButton({
    Name = "🤣 COMEÇAR SARRADA",
    Callback = function()

        if SarradaActive then return end

        local target = TargetPlayer
            and Players:FindFirstChild(TargetPlayer)

        if not target then
            Rayfield:Notify({
                Title = "DAVI7 SARRADA",
                Content = "Selecione um jogador válido!",
                Duration = 3
            })
            return
        end

        local character = player.Character
        local humanoid = character
            and character:FindFirstChildOfClass("Humanoid")

        if not humanoid then return end

        SarradaActive = true

        -- Dança cômica no próprio personagem
        local animator = humanoid:FindFirstChildOfClass("Animator")

        if animator then
            local animation = Instance.new("Animation")
            animation.AnimationId = "rbxassetid://507771019"

            local success, track = pcall(function()
                return animator:LoadAnimation(animation)
            end)

            if success and track then
                SarradaTrack = track
                track.Looped = true
                track:Play()
            end
        end

        SarradaLoop = task.spawn(function()
            while SarradaActive do
                target = Players:FindFirstChild(TargetPlayer)

                local myChar = player.Character
                local targetChar = target and target.Character

                local myRoot = myChar
                    and myChar:FindFirstChild("HumanoidRootPart")

                local targetRoot = targetChar
                    and targetChar:FindFirstChild("HumanoidRootPart")

                if not myRoot or not targetRoot then
                    break
                end

                -- Mantém uma posição próxima, sem mover o alvo
                local offset = targetRoot.CFrame.LookVector
                    * SarradaDistance

                local destination = targetRoot.Position + offset

                local direction = targetRoot.Position - destination

                myRoot.CFrame = CFrame.lookAt(
                    destination,
                    targetRoot.Position
                )

                task.wait(0.15)
            end

            SarradaActive = false

            if SarradaTrack then
                SarradaTrack:Stop()
                SarradaTrack:Destroy()
                SarradaTrack = nil
            end
        end)

        Rayfield:Notify({
            Title = "DAVI7 SARRADA",
            Content = "Modo troll ativado!",
            Duration = 3
        })
    end
})

MainTab:CreateButton({
    Name = "⛔ PARAR SARRADA",
    Callback = function()
        SarradaActive = false

        if SarradaTrack then
            SarradaTrack:Stop()
            SarradaTrack:Destroy()
            SarradaTrack = nil
        end

        Rayfield:Notify({
            Title = "DAVI7 SARRADA",
            Content = "Modo troll desativado!",
            Duration = 3
        })
    end
})

MainTab:CreateSection("📷Camera")

MainTab:CreateSlider({
    Name = "FOV da câmera",
    Range = {40, 120},
    Increment = 1,
    CurrentValue = 70,
    Suffix = "°",
    Callback = function(Value)
        workspace.CurrentCamera.FieldOfView = Value
    end
})

MainTab:CreateButton({
    Name = "🔄 Restaurar FOV",
    Callback = function()
        workspace.CurrentCamera.FieldOfView = 70
    end
})


MainTab:CreateSlider({
    Name = "📷 Distância Máxima da Câmera",
    Range = {10, 1000},
    Increment = 5,
    Suffix = " studs",
    CurrentValue = 128,
    Callback = function(Value)
        game.Players.LocalPlayer.CameraMaxZoomDistance = Value
    end
})

MainTab:CreateButton({
    Name = "🔓 Remover Limite da Câmera",
    Callback = function()
        local player = game.Players.LocalPlayer
        player.CameraMinZoomDistance = 0.5
        player.CameraMaxZoomDistance = 1000
    end
})

MainTab:CreateButton({
    Name = "🔄 Restaurar Câmera",
    Callback = function()
        local player = game.Players.LocalPlayer
        player.CameraMinZoomDistance = 0.5
        player.CameraMaxZoomDistance = 128
    end
})


MainTab:CreateButton({
    Name = "❌ Fechar Menu Completamente",
    Callback = function()
        Rayfield:Destroy()
    end
})

-- HEALTH ESP
local Players = game:GetService("Players")

local HealthESPEnabled = false
local HealthESPObjects = {}

local function RemoveHealthESP(player)
    if HealthESPObjects[player] then
        HealthESPObjects[player]:Destroy()
        HealthESPObjects[player] = nil
    end
end

local function CreateHealthESP(player, character)
    RemoveHealthESP(player)

    if not HealthESPEnabled or player == Players.LocalPlayer then
        return
    end

    local humanoid = character:WaitForChild("Humanoid", 5)
    local root = character:WaitForChild("HumanoidRootPart", 5)

    if not humanoid or not root or not HealthESPEnabled then
        return
    end

    local gui = Instance.new("BillboardGui")
    gui.Name = "HealthESP"
    gui.Adornee = root
    gui.Size = UDim2.new(0, 80, 0, 12)
    gui.StudsOffset = Vector3.new(0, -3.5, 0)
    gui.AlwaysOnTop = true
    gui.Parent = root

    local background = Instance.new("Frame")
    background.Size = UDim2.new(1, 0, 1, 0)
    background.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    background.BorderSizePixel = 0
    background.Parent = gui

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, 0, 1, 0)
    bar.BackgroundColor3 = Color3.fromRGB(0, 255, 80)
    bar.BorderSizePixel = 0
    bar.Parent = background

    local function UpdateHealth()
        local percent = math.clamp(
            humanoid.Health / math.max(humanoid.MaxHealth, 1),
            0, 1
        )

        bar.Size = UDim2.new(percent, 0, 1, 0)
        bar.BackgroundColor3 = Color3.fromRGB(
            255 * (1 - percent),
            255 * percent,
            0
        )
    end

    humanoid.HealthChanged:Connect(UpdateHealth)
    UpdateHealth()

    HealthESPObjects[player] = gui
end

local function RefreshHealthESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= Players.LocalPlayer and player.Character then
            CreateHealthESP(player, player.Character)
        end
    end
end

-- BOTÃO NA ABA VISUAL ESP
VisTab:CreateToggle({
    Name = "❤️ Health ESP",
    CurrentValue = false,
    Flag = "HealthESP",
    Callback = function(Value)
        HealthESPEnabled = Value

        if Value then
            RefreshHealthESP()
        else
            for player in pairs(HealthESPObjects) do
                RemoveHealthESP(player)
            end
        end
    end
})

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        if HealthESPEnabled then
            CreateHealthESP(player, character)
        end
    end)
end)

for _, player in ipairs(Players:GetPlayers()) do
    if player ~= Players.LocalPlayer then
        player.CharacterAdded:Connect(function(character)
            if HealthESPEnabled then
                CreateHealthESP(player, character)
            end
        end)
    end
end

MainTab:CreateSection("🧍 Personagem")

 
-- =====================================
-- DAVI7 INTERNAL | INVISÍVEL + TAMANHO
-- =====================================

local Character = player.Character
local OriginalScale = nil
local CurrentCharacter = nil

local InvisibleEnabled = false
local AnaoEnabled = false
local GiganteEnabled = false

local AnaoScale = 0.5
local GiganteScale = 2

-- =====================================
-- SISTEMA DE TAMANHO
-- =====================================

local function ApplyCharacterScale()
    local character = player.Character
    if not character then return end

    if CurrentCharacter ~= character then
        CurrentCharacter = character
        OriginalScale = character:GetScale()
    end

    if not OriginalScale then return end

    if GiganteEnabled then
        character:ScaleTo(OriginalScale * GiganteScale)
    elseif AnaoEnabled then
        character:ScaleTo(OriginalScale * AnaoScale)
    else
        character:ScaleTo(OriginalScale)
    end
end


MainTab:CreateToggle({
    Name = "🧍 Boneco Anão",
    CurrentValue = false,
    Callback = function(value)
        AnaoEnabled = value

        if value then
            GiganteEnabled = false
        end

        ApplyCharacterScale()
    end
})

MainTab:CreateSlider({
    Name = "📏 Ajustar tamanho do Anão",
    Range = {0.2, 0.9},
    Increment = 0.05,
    CurrentValue = 0.5,
    Callback = function(value)
        AnaoScale = value

        if AnaoEnabled then
            ApplyCharacterScale()
        end
    end
})

MainTab:CreateToggle({
    Name = "🦖 Boneco Gigante",
    CurrentValue = false,
    Callback = function(value)
        GiganteEnabled = value

        if value then
            AnaoEnabled = false
        end

        ApplyCharacterScale()
    end
})

MainTab:CreateSlider({
    Name = "📏 Ajustar tamanho do Gigante",
    Range = {2, 10},
    Increment = 0.5,
    CurrentValue = 2,
    Callback = function(value)
        GiganteScale = value

        if GiganteEnabled then
            ApplyCharacterScale()
        end
    end
})

MainTab:CreateButton({
    Name = "↩️ Restaurar tamanho normal",
    Callback = function()
        AnaoEnabled = false
        GiganteEnabled = false
        ApplyCharacterScale()
    end
})

-- =====================================
-- MODO INVISÍVEL VISUAL LOCAL
-- =====================================

local function SetLocalInvisible(character, enabled)
    for _, object in ipairs(character:GetDescendants()) do
        if object:IsA("BasePart") then
            object.LocalTransparencyModifier = enabled and 1 or 0

        elseif object:IsA("Decal") or object:IsA("Texture") then
            object.Transparency = enabled and 1 or 0
        end
    end
end

MainTab:CreateSection("👻 Modo Invisível")

MainTab:CreateToggle({
    Name = "👻 Invisível (beta e visual)",
    CurrentValue = false,

    Callback = function(value)
        InvisibleEnabled = value

        local character = player.Character
        if character then
            SetLocalInvisible(character, value)
        end
    end
})

-- =====================================
-- REAPLICAR AO RENASCER
-- =====================================

player.CharacterAdded:Connect(function(character)
    CurrentCharacter = character
    OriginalScale = nil

    task.wait(1)

    ApplyCharacterScale()
    SetLocalInvisible(character, InvisibleEnabled)
end)



-- =====================================
-- DAVI7 INTERNAL | ANTI RAGDOLL MOVE
-- =====================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local AntiRagdollEnabled = false
local AntiRagdollConnection

local function setupAntiRagdoll()

    if AntiRagdollConnection then
        AntiRagdollConnection:Disconnect()
    end

    AntiRagdollConnection = RunService.Heartbeat:Connect(function()

        if not AntiRagdollEnabled then return end

        local character = player.Character
        if not character then return end

        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid then return end

        if humanoid.PlatformStand then
            humanoid.PlatformStand = false
        end

        if humanoid:GetState() == Enum.HumanoidStateType.Physics then
            humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
        end

    end)
end

-- =====================================
-- BOTÃO EXPLOITS
-- =====================================

MainTab:CreateToggle({
    Name = "🛡️ Anti Ragdoll (Beta)",
    CurrentValue = false,
    Flag = "AntiRagdollMove",

    Callback = function(Value)

        AntiRagdollEnabled = Value

        if Value then
            setupAntiRagdoll()
        else
            if AntiRagdollConnection then
                AntiRagdollConnection:Disconnect()
                AntiRagdollConnection = nil
            end
        end

    end
})

-- =====================================
-- ANTI RAGDOLL | KEYBIND
-- =====================================

MainTab:CreateKeybind({
    Name = "⌨️ Bind Anti Ragdoll",
    CurrentKeybind = "G",
    HoldToInteract = false,
    Flag = "AntiRagdollBind",

    Callback = function()
        AntiRagdollEnabled = not AntiRagdollEnabled

        if AntiRagdollEnabled then
            setupAntiRagdoll()
        elseif AntiRagdollConnection then
            AntiRagdollConnection:Disconnect()
            AntiRagdollConnection = nil
        end

        Rayfield:Notify({
            Title = "DAVI7 Internal",
            Content = AntiRagdollEnabled and "Anti Ragdoll ativado!" or "Anti Ragdoll desativado!",
            Duration = 2
        })
    end
})
-- =====================================
-- DAVI7 INTERNAL | SPINNER + ANÃO
-- =====================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

-- CONFIGURAÇÕES
local SpinnerEnabled = false
local SpinnerSpeed = 360
local SpinnerConnection

local AnaoEnabled = false
local escalaOriginal = nil
local characterAtual = nil

-- =====================================
-- SPINNER
-- =====================================

local function iniciarSpinner()

    if SpinnerConnection then
        SpinnerConnection:Disconnect()
    end

    SpinnerConnection = RunService.Heartbeat:Connect(function(dt)

        if not SpinnerEnabled then return end

        local character = player.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")

        if root then
            root.CFrame = root.CFrame *
                CFrame.Angles(0, math.rad(SpinnerSpeed) * dt, 0)
        end

    end)
end

MainTab:CreateToggle({
    Name = "🌪️ Spinner",
    CurrentValue = false,
    Flag = "SpinnerToggle",

    Callback = function(Value)

        SpinnerEnabled = Value

        if Value then
            iniciarSpinner()
        elseif SpinnerConnection then
            SpinnerConnection:Disconnect()
            SpinnerConnection = nil
        end

    end
})

-- =====================================
-- VELOCIDADE DO SPINNER
-- =====================================

MainTab:CreateSlider({
    Name = "⚡ Velocidade Spinner",
    Range = {0, 2000},
    Increment = 10,
    Suffix = " graus/s",
    CurrentValue = 360,
    Flag = "SpinnerSpeed",

    Callback = function(Value)
        SpinnerSpeed = Value
    end
})

-- =====================================
-- BONECO ANÃO
-- =====================================

local function alterarTamanho(ativar)

    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end

    if characterAtual ~= character then
        characterAtual = character
        escalaOriginal = nil
    end

    if escalaOriginal == nil then
        escalaOriginal = character:GetScale()
    end

    if ativar then
        character:ScaleTo(escalaOriginal * 0.5)
    else
        character:ScaleTo(escalaOriginal)
    end

end

MainTab:CreateToggle({
    Name = "🧍 Boneco Anão (Beta)",
    CurrentValue = false,
    Flag = "BonecoAnao",

    Callback = function(Value)

        AnaoEnabled = Value

        alterarTamanho(Value)

    end
})

-- =====================================
-- RESTAURAR APÓS RENASCER
-- =====================================

player.CharacterAdded:Connect(function(character)

    characterAtual = character
    escalaOriginal = nil

    task.wait(1)

    if AnaoEnabled then
        alterarTamanho(true)
    end

end)


-- =========================================
-- DAVI7 INTERNAL | GERENCIADOR DE LOCAIS
-- ABA: EXPLOITS
-- =========================================

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local locaisSalvos = {}
local localSelecionado = nil
local nomeLocal = ""

-- SEÇÃO
MainTab:CreateSection("📍 GERENCIADOR DE LOCAIS")

-- CAMPO DE NOME
MainTab:CreateInput({
    Name = "✏️ Nome do Local",
    PlaceholderText = "Digite o nome do local...",
    RemoveTextAfterFocusLost = false,

    Callback = function(Text)
        nomeLocal = Text
    end
})

-- DROPDOWN DO HISTÓRICO
local DropdownLocais = MainTab:CreateDropdown({
    Name = "📚 Histórico de Locais",
    Options = {"Nenhum local salvo"},
    CurrentOption = {"Nenhum local salvo"},
    MultipleOptions = false,

    Callback = function(Option)
        localSelecionado = Option[1]
    end
})

-- ATUALIZAR HISTÓRICO
local function atualizarHistorico()

    local opcoes = {}

    for nome in pairs(locaisSalvos) do
        table.insert(opcoes, nome)
    end

    table.sort(opcoes)

    if #opcoes == 0 then
        opcoes = {"Nenhum local salvo"}
    end

    DropdownLocais:Refresh(opcoes, true)
end

-- PEGAR POSIÇÃO
local function pegarPosicao()

    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if root then
        return root.CFrame
    end

    return nil
end

-- SALVAR LOCAL
MainTab:CreateButton({
    Name = "📌 Salvar Posição Atual",

    Callback = function()

        local posicao = pegarPosicao()

        if not posicao then
            warn("Personagem não encontrado!")
            return
        end

        if nomeLocal:gsub("%s+", "") == "" then
            warn("Digite um nome primeiro!")
            return
        end

        locaisSalvos[nomeLocal] = posicao

        atualizarHistorico()

        print("Local salvo: " .. nomeLocal)
    end
})

-- TELEPORTAR
MainTab:CreateButton({
    Name = "🌀 Ir até Local Selecionado",

    Callback = function()

        local destino = locaisSalvos[localSelecionado]

        if not destino then
            warn("Selecione um local válido!")
            return
        end

        local character = player.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")

        if root then
            root.CFrame = destino
        end
    end
})

-- RENOMEAR
MainTab:CreateButton({
    Name = "✏️ Renomear Local",

    Callback = function()

        if not localSelecionado or not locaisSalvos[localSelecionado] then
            warn("Selecione um local!")
            return
        end

        if nomeLocal:gsub("%s+", "") == "" then
            warn("Digite o novo nome!")
            return
        end

        local posicao = locaisSalvos[localSelecionado]

        locaisSalvos[localSelecionado] = nil
        locaisSalvos[nomeLocal] = posicao

        localSelecionado = nomeLocal

        atualizarHistorico()

        print("Local renomeado!")
    end
})

-- EXCLUIR
MainTab:CreateButton({
    Name = "🗑️ Excluir Local",

    Callback = function()

        if not localSelecionado or not locaisSalvos[localSelecionado] then
            warn("Selecione um local!")
            return
        end

        locaisSalvos[localSelecionado] = nil
        localSelecionado = nil

        atualizarHistorico()

        print("Local excluído!")
    end
})

PlayerTab:CreateSection("Teleport Player")


-- =========================================
-- DAVI7 INTERNAL | NPC ESP
-- =========================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

local NPCESP = false
local NPCName = true
local NPCDistance = true
local NPCHealth = true

local NPCColor = Color3.fromRGB(170, 80, 255)
local NPCObjects = {}

local function IsNPC(model)
    if not model:IsA("Model") then
        return false
    end

    if Players:GetPlayerFromCharacter(model) then
        return false
    end

    local humanoid = model:FindFirstChildOfClass("Humanoid")
    local root = model:FindFirstChild("HumanoidRootPart")

    return humanoid ~= nil and root ~= nil
end

local function RemoveNPC(model)
    local objects = NPCObjects[model]

    if objects then
        if objects.Highlight then
            objects.Highlight:Destroy()
        end

        if objects.Billboard then
            objects.Billboard:Destroy()
        end

        NPCObjects[model] = nil
    end
end

local function CreateNPCESP(model)
    if NPCObjects[model] or not IsNPC(model) then
        return
    end

    local highlight = Instance.new("Highlight")
    highlight.Name = "DAVI7_NPC_Highlight"
    highlight.FillColor = NPCColor
    highlight.OutlineColor = NPCColor
    highlight.FillTransparency = 0.75
    highlight.OutlineTransparency = 0
    highlight.Enabled = NPCESP
    highlight.Adornee = model
    highlight.Parent = model

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "DAVI7_NPC_Info"
    billboard.Size = UDim2.new(0, 180, 0, 55)
    billboard.StudsOffset = Vector3.new(0, 3, 0)
    billboard.AlwaysOnTop = true
    billboard.Enabled = NPCESP
    billboard.Adornee = model:FindFirstChild("Head")
        or model:FindFirstChild("HumanoidRootPart")
    billboard.Parent = model

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.TextColor3 = NPCColor
    label.TextStrokeTransparency = 0
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.Parent = billboard

    NPCObjects[model] = {
        Highlight = highlight,
        Billboard = billboard,
        Label = label
    }
end

local function ScanNPCs()
    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Model") and IsNPC(object) then
            CreateNPCESP(object)
        end
    end
end

-- DETECTAR NPCs NOVOS
Workspace.DescendantAdded:Connect(function(object)
    if object:IsA("Model") then
        task.delay(0.5, function()
            if object.Parent and IsNPC(object) then
                CreateNPCESP(object)
            end
        end)
    end
end)

Workspace.DescendantRemoving:Connect(function(object)
    if NPCObjects[object] then
        RemoveNPC(object)
    end
end)

-- ATUALIZAÇÃO
RunService.Heartbeat:Connect(function()
    for model, objects in pairs(NPCObjects) do
        if not model.Parent then
            RemoveNPC(model)
            continue
        end

        local humanoid = model:FindFirstChildOfClass("Humanoid")
        local root = model:FindFirstChild("HumanoidRootPart")
        local myCharacter = LocalPlayer.Character
        local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")

        if humanoid and root and myRoot then
            local distance = math.floor((root.Position - myRoot.Position).Magnitude)

            local info = {}

            if NPCName then
                table.insert(info, model.Name)
            end

            if NPCDistance then
                table.insert(info, distance .. "m")
            end

            if NPCHealth then
                table.insert(info, "HP: " .. math.floor(humanoid.Health))
            end

            objects.Label.Text = table.concat(info, " | ")
            objects.Highlight.Enabled = NPCESP
            objects.Billboard.Enabled = NPCESP
        end
    end
end)

