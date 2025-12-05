--====================================================
-- GUI TOTALMENTE CRIADA VIA SCRIPT
--====================================================

local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local humroot = char:WaitForChild("HumanoidRootPart")

-- Criar ScreenGui
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")
gui.IgnoreGuiInset = true
gui.ResetOnSpawn = false

-- Criar MainFrame
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 430, 0, 240)
frame.Position = UDim2.new(0.5, -215, 0.5, -120)
frame.BackgroundColor3 = Color3.fromRGB(35, 0, 45)
frame.BackgroundTransparency = 0
frame.BorderSizePixel = 0
frame.Parent = gui

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 22)

-- Título
local title = Instance.new("TextLabel")
title.Text = "PLATAFORMA CUSTOM"
title.Font = Enum.Font.GothamBold
title.TextSize = 32
title.TextColor3 = Color3.fromRGB(210, 80, 255)
title.BackgroundTransparency = 1
title.Size = UDim2.new(1, -70, 0, 50)
title.Position = UDim2.new(0, 20, 0, 5)
title.Parent = frame
-- Gradiente do título (efeito visual simples, sem animação)
local titleGradient = Instance.new("UIGradient")
titleGradient.Color = ColorSequence.new{
	ColorSequenceKeypoint.new(0, Color3.fromRGB(210, 80, 255)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(120, 60, 255))
}
titleGradient.Rotation = 0
titleGradient.Parent = title


-- BOTÃO X
local close = Instance.new("TextButton")
close.Text = "X"
close.Font = Enum.Font.GothamBold
close.TextSize = 28
close.TextColor3 = Color3.fromRGB(255, 255, 255)
close.BackgroundTransparency = 1
close.Size = UDim2.new(0, 40, 0, 40)
close.Position = UDim2.new(1, -50, 0, 5)
close.Parent = frame
-- Gradiente no texto do botão
local btnGradient = Instance.new("UIGradient")
btnGradient.Color = ColorSequence.new{
	ColorSequenceKeypoint.new(0, Color3.fromRGB(210, 80, 255)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(120, 60, 255))
}
btnGradient.Rotation = 0
btnGradient.Parent = btn


-- BOTÃO PRINCIPAL
local btn = Instance.new("TextButton")
btn.Size = UDim2.new(0, 370, 0, 70)
btn.Position = UDim2.new(0.5, -185, 0, 70)
btn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
btn.Text = "ATIVAR PLATAFORMA"
btn.Font = Enum.Font.GothamBold
btn.TextSize = 28
btn.TextColor3 = Color3.fromRGB(255, 255, 255)
btn.Parent = frame
-- --- deixar o texto branco (requisito para o UIGradient funcionar)
btn.TextColor3 = Color3.fromRGB(255, 255, 255)
btn.TextTransparency = 0
btn.TextStrokeTransparency = 1

-- Gradiente DO MESMO JEITO QUE O TÍTULO
local btnGradient = Instance.new("UIGradient")
btnGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(210, 80, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(120, 60, 255))
}
btnGradient.Rotation = 0
btnGradient.Parent = btn


local btnCorner = Instance.new("UICorner", btn)
btnCorner.CornerRadius = UDim.new(0, 14)

-- STATUS
local statusLabel = Instance.new("TextLabel")
statusLabel.Text = "Status: Inativo"
statusLabel.Font = Enum.Font.GothamMedium
statusLabel.TextSize = 18
statusLabel.TextColor3 = Color3.fromRGB(230, 230, 230)
statusLabel.BackgroundTransparency = 1
statusLabel.Size = UDim2.new(1, -20, 0, 40)
statusLabel.Position = UDim2.new(0, 20, 0, 160)
statusLabel.Parent = frame

---------------------------------------------------------
-- ANIMAÇÃO DO BOTÃO (melhorada)
---------------------------------------------------------
local TweenService = game:GetService("TweenService")

local function animateButton(button)
	local press = TweenService:Create(
		button,
		TweenInfo.new(0.08, Enum.EasingStyle.Quad),
		{
			Size = UDim2.new(0, 360, 0, 63),
			BackgroundColor3 = Color3.fromRGB(65, 65, 80)
		}
	)

	local release = TweenService:Create(
		button,
		TweenInfo.new(0.12, Enum.EasingStyle.Back),
		{
			Size = UDim2.new(0, 370, 0, 70),
			BackgroundColor3 = Color3.fromRGB(45, 45, 55)
		}
	)

	press:Play()
	press.Completed:Connect(function()
		release:Play()
	end)
end

---------------------------------------------------------
-- ANIMAÇÃO DO TÍTULO (brilho suave)
---------------------------------------------------------


---------------------------------------------------------
-- DRAG SYSTEM
---------------------------------------------------------
local UIS = game:GetService("UserInputService")
local dragging, dragStart, startPos

frame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = frame.Position
	end
end)

frame.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

---------------------------------------------------------
-- PLATAFORMAS COLORIDAS
---------------------------------------------------------
local active = false

local function spawnPlatform()
	local part = Instance.new("Part")
	part.Size = Vector3.new(6, 1, 6)
	part.Anchored = true
	part.CanCollide = true
	part.Material = Enum.Material.Neon
	part.Color = Color3.fromHSV(math.random(), 1, 1)
	part.Parent = workspace
	part.CFrame = humroot.CFrame * CFrame.new(0, -4, 0)
	game.Debris:AddItem(part, 3)
end

task.spawn(function()
	while true do
		if active then
			spawnPlatform()
		end
		task.wait(0.15)
	end
end)

---------------------------------------------------------
-- BOTÃO ATIVAR/DESATIVAR
---------------------------------------------------------
btn.MouseButton1Click:Connect(function()
	animateButton(btn)

	active = not active

	if active then
		btn.Text = "DESATIVAR PLATAFORMA"
		statusLabel.Text = "Status: Ativo"
		statusLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
	else
		btn.Text = "ATIVAR PLATAFORMA"
		statusLabel.Text = "Status: Inativo"
		statusLabel.TextColor3 = Color3.fromRGB(230, 230, 230)
	end
end)

---------------------------------------------------------
-- FECHAR
---------------------------------------------------------
close.MouseButton1Click:Connect(function()
	frame.Visible = false
end)




-- Script de Interface Arrastável com botão "Auto Kick" para Roblox
-- Interface menor e que pode ser movida pela tela

local player = game.Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")

-- Cria ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AutoKickGUI"
screenGui.Parent = PlayerGui

-- Frame principal (janela)
local frame = Instance.new("Frame")
frame.Name = "MainFrame"
frame.Size = UDim2.new(0, 180, 0, 80)
frame.Position = UDim2.new(0.4, 0, 0.4, 0)
frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 25)
title.Text = "Auto Kick"
title.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 20
title.BorderSizePixel = 0
title.Parent = frame

-- Botão de Kick
local button = Instance.new("TextButton")
button.Name = "AutoKickButton"
button.Text = "Kick"
button.Size = UDim2.new(1, -10, 0, 40)
button.Position = UDim2.new(0, 5, 0, 30)
button.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Font = Enum.Font.SourceSansBold
button.TextSize = 22
button.Parent = frame

-- Ação do botão
button.MouseButton1Click:Connect(function()
    player:Kick("Kicked by Script")
end)
