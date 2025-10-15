--[[ 
    XModded Simple Hub
    Funcionalidades:
    - NoClip (atravessar paredes)
    - Alterar Velocidade
    - Salvar e Teleportar para posição
    - Pulos infinitos
]]

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local savedPosition = nil
local noclipEnabled = false
local jumpPower = 50 -- padrão
local speed = 16 -- padrão

-- Criar GUI
local ScreenGui = Instance.new("ScreenGui", game:GetService("CoreGui"))
local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 300)
Frame.Position = UDim2.new(0, 50, 0, 50)
Frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
Frame.Active = true
Frame.Draggable = true

-- Função para criar botões
local function createButton(name, y, callback)
    local btn = Instance.new("TextButton", Frame)
    btn.Size = UDim2.new(0, 200, 0, 40)
    btn.Position = UDim2.new(0, 25, 0, y)
    btn.Text = name
    btn.BackgroundColor3 = Color3.fromRGB(50,50,50)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

-- NoClip
createButton("Ativar/Desativar NoClip", 10, function()
    noclipEnabled = not noclipEnabled
    if noclipEnabled then
        print("NoClip Ativado")
    else
        print("NoClip Desativado")
    end
end)

RunService.Stepped:Connect(function()
    if noclipEnabled and LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    elseif LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
end)

-- Velocidade
createButton("Aumentar Velocidade", 60, function()
    speed = speed + 10
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = speed
    end
end)

createButton("Reduzir Velocidade", 110, function()
    speed = speed - 10
    if speed < 0 then speed = 0 end
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = speed
    end
end)

-- Salvar posição
createButton("Salvar Posição", 160, function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        savedPosition = LocalPlayer.Character.HumanoidRootPart.Position
        print("Posição salva!")
    end
end)

createButton("Teleportar", 210, function()
    if savedPosition and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(savedPosition)
    end
end)

-- Pulso infinito
local jumping = false
createButton("Ativar/Desativar Pulos Infinitos", 260, function()
    jumping = not jumping
end)

RunService.RenderStepped:Connect(function()
    if jumping and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.JumpPower = jumpPower
        LocalPlayer.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)
