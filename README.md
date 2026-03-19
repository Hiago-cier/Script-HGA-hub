local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "ADM_MENU"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- FRAME
local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 420, 0, 320)
frame.Position = UDim2.new(0.5, -210, 0.5, -160)
frame.BackgroundColor3 = Color3.fromRGB(80,0,0)
frame.Active = true
frame.Draggable = true

Instance.new("UICorner", frame)
local stroke = Instance.new("UIStroke", frame)
stroke.Color = Color3.fromRGB(255,0,0)

-- TITULO
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0,30)
title.Text = "🔥 ADM TROLL MENU 🔥"
title.BackgroundTransparency = 1
title.TextColor3 = Color3.new(1,1,1)

-- BOTÃO +
local toggleBtn = Instance.new("TextButton", frame)
toggleBtn.Size = UDim2.new(0,30,0,30)
toggleBtn.Position = UDim2.new(1,-35,0,5)
toggleBtn.Text = "+"
toggleBtn.BackgroundColor3 = Color3.fromRGB(0,0,0)
toggleBtn.TextColor3 = Color3.new(1,1,1)

local aberto = true
toggleBtn.MouseButton1Click:Connect(function()
	aberto = not aberto
	local size = aberto and UDim2.new(0,420,0,320) or UDim2.new(0,420,0,40)
	TweenService:Create(frame, TweenInfo.new(0.3), {Size = size}):Play()

	for _,v in pairs(frame:GetChildren()) do
		if v ~= toggleBtn and v ~= title then
			v.Visible = aberto
		end
	end
end)

-- TEXTBOX
local textbox = Instance.new("TextBox", frame)
textbox.Size = UDim2.new(0,200,0,30)
textbox.Position = UDim2.new(0.5,-100,0,40)
textbox.PlaceholderText = "Nome do player"

-- MENSAGEM NA TELA
function msg(text)
	game.StarterGui:SetCore("SendNotification", {
		Title = "ADM",
		Text = text,
		Duration = 3
	})
end

-- BOTÃO PADRÃO
function createButton(text, x, y, func)
	local b = Instance.new("TextButton", frame)
	b.Size = UDim2.new(0,120,0,35)
	b.Position = UDim2.new(0,x,0,y)
	b.Text = text
	b.BackgroundColor3 = Color3.fromRGB(0,0,0)
	b.TextColor3 = Color3.new(1,1,1)

	local ativo = false

	b.MouseButton1Click:Connect(function()
		ativo = not ativo
		b.BackgroundColor3 = ativo and Color3.fromRGB(0,150,0) or Color3.fromRGB(0,0,0)
		func(ativo)
	end)
end

function getTarget()
	return Players:FindFirstChild(textbox.Text)
end

-- FLY CORRIGIDO
local flyConn, bv, bg
createButton("FLY",20,90,function(on)
	local char = player.Character
	if not char then return end
	local hrp = char:WaitForChild("HumanoidRootPart")

	if on then
		bv = Instance.new("BodyVelocity", hrp)
		bv.MaxForce = Vector3.new(999999,999999,999999)

		bg = Instance.new("BodyGyro", hrp)
		bg.MaxTorque = Vector3.new(999999,999999,999999)

		flyConn = RunService.RenderStepped:Connect(function()
			bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * 60
			bg.CFrame = workspace.CurrentCamera.CFrame
		end)

		msg("Fly ativado")
	else
		if flyConn then flyConn:Disconnect() end
		if bv then bv:Destroy() end
		if bg then bg:Destroy() end

		msg("Fly desativado")
	end
end)

-- NOCLIP
local noclipConn
createButton("NOCLIP",160,90,function(on)
	if on then
		noclipConn = RunService.Stepped:Connect(function()
			for _,v in pairs(player.Character:GetDescendants()) do
				if v:IsA("BasePart") then
					v.CanCollide = false
				end
			end
		end)
		msg("Noclip ON")
	else
		if noclipConn then noclipConn:Disconnect() end
		msg("Noclip OFF")
	end
end)

-- MUSIC
local music
createButton("MUSIC",300,90,function(on)
	if on then
		music = Instance.new("Sound", workspace)
		music.SoundId = "rbxassetid://1843529608"
		music.Looped = true
		music.Volume = 5
		music:Play()
		msg("Música ON")
	else
		if music then music:Destroy() end
		msg("Música OFF")
	end
end)

-- EXPLODE VISUAL
createButton("EXPLODE",20,150,function()
	local t = getTarget()
	if t and t.Character then
		local ex = Instance.new("Explosion", workspace)
		ex.Position = t.Character.HumanoidRootPart.Position
		msg("Você explodiu "..t.Name)
	end
end)

-- VOID VISUAL
createButton("VOID",160,150,function()
	local t = getTarget()
	if t and t.Character then
		t.Character:MoveTo(Vector3.new(0,-300,0))
		msg("Você jogou "..t.Name.." no void")
	end
end)

-- FREEZE VISUAL
createButton("FREEZE",300,150,function()
	local t = getTarget()
	if t and t.Character then
		t.Character.HumanoidRootPart.Anchored = true
		msg(t.Name.." congelado")
	end
end)

-- SPIN VISUAL
createButton("SPIN",20,210,function()
	local t = getTarget()
	if t and t.Character then
		local bg = Instance.new("BodyAngularVelocity", t.Character.HumanoidRootPart)
		bg.AngularVelocity = Vector3.new(0,50,0)
		bg.MaxTorque = Vector3.new(0,999999,0)
		msg("Girando "..t.Name)
	end
end)

-- GOTO
createButton("GOTO",160,210,function()
	local t = getTarget()
	if t and t.Character then
		player.Character:MoveTo(t.Character.HumanoidRootPart.Position + Vector3.new(2,0,0))
	end
end)

-- VIEW
createButton("VIEW",300,210,function()
	local t = getTarget()
	if t and t.Character then
		workspace.CurrentCamera.CameraSubject = t.Character.Humanoid
	end
end)
