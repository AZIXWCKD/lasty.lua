local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local StarterGui = game:GetService("StarterGui")
local player = Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")
local camera = workspace.CurrentCamera

local KEY = "azix"
local Whitelist = {
	[10370122094] = true
}

print("[GHSKE] Loading...")

local function checkKey()
	if Whitelist[player.UserId] then
		print("[GHSKE] Whitelisted - key skipped")
		return
	end
	local Screen = Instance.new("ScreenGui")
	Screen.Name = "KeySystem"
	Screen.ResetOnSpawn = false
	Screen.Parent = PlayerGui
	local Frame = Instance.new("Frame")
	Frame.Size = UDim2.new(0, 280, 0, 160)
	Frame.Position = UDim2.new(0.5, -140, 0.5, -80)
	Frame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
	Frame.BorderSizePixel = 1
	Frame.BorderColor3 = Color3.fromRGB(255, 255, 255)
	Frame.Parent = Screen
	local Title = Instance.new("TextLabel")
	Title.Size = UDim2.new(1, 0, 0, 35)
	Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
	Title.BorderSizePixel = 0
	Title.Text = "KEY SYSTEM"
	Title.TextColor3 = Color3.fromRGB(255, 255, 255)
	Title.Font = Enum.Font.GothamBold
	Title.TextSize = 16
	Title.Parent = Frame
	local Box = Instance.new("TextBox")
	Box.Size = UDim2.new(1, -30, 0, 35)
	Box.Position = UDim2.new(0, 15, 0, 50)
	Box.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	Box.BorderSizePixel = 1
	Box.BorderColor3 = Color3.fromRGB(80, 80, 80)
	Box.PlaceholderText = "Enter Key..."
	Box.Text = ""
	Box.TextColor3 = Color3.fromRGB(255, 255, 255)
	Box.Font = Enum.Font.Gotham
	Box.TextSize = 14
	Box.Parent = Frame
	local Submit = Instance.new("TextButton")
	Submit.Size = UDim2.new(1, -30, 0, 35)
	Submit.Position = UDim2.new(0, 15, 0, 100)
	Submit.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
	Submit.BorderSizePixel = 1
	Submit.BorderColor3 = Color3.fromRGB(255, 255, 255)
	Submit.Text = "Submit"
	Submit.TextColor3 = Color3.fromRGB(255, 255, 255)
	Submit.Font = Enum.Font.GothamBold
	Submit.TextSize = 14
	Submit.Parent = Frame
	local passed = false
	Submit.MouseButton1Click:Connect(function()
		if Box.Text == KEY or Whitelist[player.UserId] then
			passed = true
			Screen:Destroy()
		else
			player:Kick("Invalid Key / Not Whitelisted")
		end
	end)
	while not passed do
		task.wait(0.1)
		if not Screen.Parent then break end
	end
end
checkKey()
print("[GHSKE] Key check done")

if PlayerGui:FindFirstChild("MainCheatMenu") then PlayerGui.MainCheatMenu:Destroy() end

local isMobile = UserInputService.TouchEnabled
local Config = {
	Fly=false, Noclip=false, InfJump=false, Phase=false, Spin=false, Freeze=false,
	BunnyHop=false, Follow=false, Orbit=false,
	Track=false, ESP=false, BoxESP=false, Crosshair=false, FOV=false, FOVSize=130,
	Aimbot=false, AimbotSmooth=0.18, Triggerbot=false, Hitbox=false, HitboxSize=5,
	AntiSit=false, AntiFling=false, AntiVoid=false, AntiAFK=false, MenuVisible=true,
	BigHead=false, BigHeadSize=3, TrackThickness=1.3, FlySpeed=55, TeamCheck=true, ClickTP=false
}
local LineColor = Color3.fromRGB(255,255,255)
local FollowTarget = nil
local OrbitAngle = 0
local Waypoints = {}

local function notify(title, text)
	pcall(function()
		StarterGui:SetCore("SendNotification", {Title=title, Text=text, Duration=2})
	end)
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MainCheatMenu"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, isMobile and 300 or 330, 0, isMobile and 510 or 550)
MainFrame.Position = UDim2.new(1, isMobile and -310 or -350, 0.5, isMobile and -255 or -275)
MainFrame.BackgroundColor3 = Color3.fromRGB(10,10,10)
MainFrame.BorderSizePixel = 1
MainFrame.BorderColor3 = Color3.fromRGB(255,255,255)
MainFrame.Active = true
MainFrame.Parent = ScreenGui

local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1,0,0,34)
TitleBar.BackgroundColor3 = Color3.fromRGB(18,18,18)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,-70,1,0)
Title.Position = UDim2.new(0,10,0,0)
Title.BackgroundTransparency = 1
Title.Text = "GHSKE MENU"
Title.TextColor3 = Color3.fromRGB(255,255,255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 15
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.new(0,30,0,30)
MinimizeBtn.Position = UDim2.new(1,-32,0,2)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(30,30,30)
MinimizeBtn.Text = "–"
MinimizeBtn.TextColor3 = Color3.fromRGB(255,255,255)
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 18
MinimizeBtn.Parent = TitleBar

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0,30,0,30)
CloseBtn.Position = UDim2.new(1,-64,0,2)
CloseBtn.BackgroundColor3 = Color3.fromRGB(30,30,30)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255,255,255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 14
CloseBtn.Parent = TitleBar
CloseBtn.MouseButton1Click:Connect(function() MainFrame.Visible=false Config.MenuVisible=false end)

local TabScroll = Instance.new("ScrollingFrame")
TabScroll.Size = UDim2.new(1,-8,0,30)
TabScroll.Position = UDim2.new(0,4,0,38)
TabScroll.BackgroundColor3 = Color3.fromRGB(16,16,16)
TabScroll.BorderSizePixel = 0
TabScroll.ScrollBarThickness = 3
TabScroll.ScrollBarImageColor3 = Color3.fromRGB(200,200,200)
TabScroll.ScrollingDirection = Enum.ScrollingDirection.X
TabScroll.CanvasSize = UDim2.new(0,580,0,0)
TabScroll.Parent = MainFrame

local TabList = Instance.new("UIListLayout")
TabList.FillDirection = Enum.FillDirection.Horizontal
TabList.Padding = UDim.new(0,4)
TabList.Parent = TabScroll

local function makeTab(name)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(0,72,0,26)
	b.BackgroundColor3 = Color3.fromRGB(28,28,28)
	b.BorderSizePixel = 0
	b.Text = name
	b.TextColor3 = Color3.fromRGB(220,220,220)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 12
	b.Parent = TabScroll
	return b
end

local TabMain = makeTab("Main")
local TabScripts = makeTab("Scripts")
local TabPain = makeTab("Pain")
local TabVisual = makeTab("Visual")
local TabPlayers = makeTab("Players")
local TabUtil = makeTab("Util")
local TabSet = makeTab("Settings")
TabMain.BackgroundColor3 = Color3.fromRGB(255,255,255)
TabMain.TextColor3 = Color3.fromRGB(0,0,0)

local function makePage()
	local p = Instance.new("ScrollingFrame")
	p.Size = UDim2.new(1,-10,1,-78)
	p.Position = UDim2.new(0,5,0,72)
	p.BackgroundTransparency = 1
	p.ScrollBarThickness = 4
	p.ScrollBarImageColor3 = Color3.fromRGB(180,180,180)
	p.CanvasSize = UDim2.new(0,0,0,1000)
	p.Visible = false
	p.Parent = MainFrame
	return p
end

local MainPage = makePage() MainPage.Visible = true
local ScriptsPage = makePage()
local PainPage = makePage()
local VisualPage = makePage()
local PlayersPage = makePage()
local UtilPage = makePage()
local SettingsPage = makePage()

local function switchTab(page, btn)
	MainPage.Visible=false ScriptsPage.Visible=false PainPage.Visible=false
	VisualPage.Visible=false PlayersPage.Visible=false UtilPage.Visible=false SettingsPage.Visible=false
	for _,t in pairs({TabMain,TabScripts,TabPain,TabVisual,TabPlayers,TabUtil,TabSet}) do
		t.BackgroundColor3 = Color3.fromRGB(28,28,28)
		t.TextColor3 = Color3.fromRGB(220,220,220)
	end
	page.Visible = true
	btn.BackgroundColor3 = Color3.fromRGB(255,255,255)
	btn.TextColor3 = Color3.fromRGB(0,0,0)
end

TabMain.MouseButton1Click:Connect(function() switchTab(MainPage,TabMain) end)
TabScripts.MouseButton1Click:Connect(function() switchTab(ScriptsPage,TabScripts) end)
TabPain.MouseButton1Click:Connect(function() switchTab(PainPage,TabPain) end)
TabVisual.MouseButton1Click:Connect(function() switchTab(VisualPage,TabVisual) end)
TabPlayers.MouseButton1Click:Connect(function() switchTab(PlayersPage,TabPlayers) end)
TabUtil.MouseButton1Click:Connect(function() switchTab(UtilPage,TabUtil) end)
TabSet.MouseButton1Click:Connect(function() switchTab(SettingsPage,TabSet) end)

local function makeLabel(parent,text,y)
	local l=Instance.new("TextLabel")
	l.Size=UDim2.new(1,-6,0,18) l.Position=UDim2.new(0,3,0,y)
	l.BackgroundTransparency=1 l.Text=text l.TextColor3=Color3.fromRGB(190,190,190)
	l.Font=Enum.Font.Gotham l.TextSize=12 l.TextXAlignment=Enum.TextXAlignment.Left l.Parent=parent
	return l
end
local function makeBtn(parent,text,y,func)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(1,-6,0,isMobile and 36 or 32) b.Position=UDim2.new(0,3,0,y)
	b.BackgroundColor3=Color3.fromRGB(25,25,25) b.BorderSizePixel=1 b.BorderColor3=Color3.fromRGB(55,55,55)
	b.Text=text b.TextColor3=Color3.fromRGB(255,255,255) b.Font=Enum.Font.Gotham b.TextSize=13 b.Parent=parent
	b.MouseButton1Click:Connect(func) return b
end
local function makeBox(parent,text,y)
	local b=Instance.new("TextBox")
	b.Size=UDim2.new(1,-6,0,isMobile and 34 or 30) b.Position=UDim2.new(0,3,0,y)
	b.BackgroundColor3=Color3.fromRGB(22,22,22) b.BorderSizePixel=1 b.BorderColor3=Color3.fromRGB(55,55,55)
	b.Text=text b.TextColor3=Color3.fromRGB(255,255,255) b.Font=Enum.Font.Gotham b.TextSize=13
	b.ClearTextOnFocus=false b.Parent=parent return b
end
local function makeToggle(parent,text,y,default,callback)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(1,-6,0,isMobile and 36 or 32) b.Position=UDim2.new(0,3,0,y)
	b.BackgroundColor3=default and Color3.fromRGB(255,255,255) or Color3.fromRGB(25,25,25)
	b.BorderSizePixel=1 b.BorderColor3=Color3.fromRGB(70,70,70)
	b.Text=text..": "..(default and "ON" or "OFF")
	b.TextColor3=default and Color3.fromRGB(0,0,0) or Color3.fromRGB(255,255,255)
	b.Font=Enum.Font.GothamBold b.TextSize=12 b.Parent=parent
	local state=default
	b.MouseButton1Click:Connect(function()
		state=not state
		b.Text=text..": "..(state and "ON" or "OFF")
		b.BackgroundColor3=state and Color3.fromRGB(255,255,255) or Color3.fromRGB(25,25,25)
		b.TextColor3=state and Color3.fromRGB(0,0,0) or Color3.fromRGB(255,255,255)
		callback(state)
		notify(text, state and "Enabled" or "Disabled")
	end)
	return b
end

-- MAIN
makeLabel(MainPage,"Name: "..player.DisplayName,5)
makeLabel(MainPage,"UserId: "..player.UserId,25)
makeBtn(MainPage,"Rejoin",55,function() TeleportService:Teleport(game.PlaceId,player) end)
makeBtn(MainPage,"Server Hop",95,function()
	pcall(function()
		local data=HttpService:JSONDecode(game:HttpGet("https://games.roblox.com/v1/games/"..game.PlaceId.."/servers/Public?sortOrder=Asc&limit=50"))
		for _,s in pairs(data.data or {}) do
			if s.playing < s.maxPlayers and s.id ~= game.JobId then
				TeleportService:TeleportToPlaceInstance(game.PlaceId,s.id,player) break
			end
		end
	end)
end)
makeBtn(MainPage,"FPS Boost",135,function()
	settings().Rendering.QualityLevel=1
	for _,v in pairs(workspace:GetDescendants()) do
		if v:IsA("BasePart") then v.Material=Enum.Material.Plastic v.Reflectance=0
		elseif v:IsA("Decal") or v:IsA("Texture") then v.Transparency=1 end
	end
	notify("FPS Boost","Applied")
end)
makeBtn(MainPage,"Copy Position",175,function()
	local r=player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if r then
		pcall(function()
			setclipboard(string.format("%.1f, %.1f, %.1f",r.Position.X,r.Position.Y,r.Position.Z))
		end)
		notify("Copied","Position copied")
	end
end)
makeBtn(MainPage,"Reset Character",215,function() if player.Character then player.Character:BreakJoints() end end)
makeBtn(MainPage,"Save Waypoint",255,function()
	local r=player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if r then table.insert(Waypoints,r.CFrame) notify("Waypoint","Saved #"..#Waypoints) end
end)
makeBtn(MainPage,"TP to Last Waypoint",295,function()
	if #Waypoints>0 then
		local r=player.Character and player.Character:FindFirstChild("HumanoidRootPart")
		if r then r.CFrame=Waypoints[#Waypoints] end
	end
end)

-- SCRIPTS
makeBtn(ScriptsPage,"Renz Menu (eustazz)",5,function()
	local s,c=pcall(function() return game:HttpGet("https://raw.githubusercontent.com/AZIXWCKD/Ice/refs/heads/main/PVP%20MENUNIRENZ.txt",true) end)
	if s then c=c:gsub("\nend%)\n\n%-%- Soundboard","\n\n-- Soundboard") local f=loadstring(c) if f then f() end end
end)
makeBtn(ScriptsPage,"Azi menu (Sky'$)",45,function()
	local s,c=pcall(function() return game:HttpGet("https://raw.githubusercontent.com/AZIXWCKD/Myscript/refs/heads/main/xdxdnr82b.lua",true) end)
	if s then c=c:gsub("\nend%)\n\n%-%- Soundboard","\n\n-- Soundboard") local f=loadstring(c) if f then f() end end
end)
makeBtn(ScriptsPage,"mnx aimbot (not working)",85,function() warn("mnx not working") end)

-- PAIN
makeLabel(PainPage,"WalkSpeed",5)
local SpeedBox=makeBox(PainPage,"16",25)
SpeedBox.FocusLost:Connect(function()
	local v=tonumber(SpeedBox.Text)
	if v and player.Character and player.Character:FindFirstChildOfClass("Humanoid") then player.Character.Humanoid.WalkSpeed=v end
end)
makeLabel(PainPage,"JumpPower",65)
local JumpBox=makeBox(PainPage,"50",85)
JumpBox.FocusLost:Connect(function()
	local v=tonumber(JumpBox.Text)
	if v and player.Character and player.Character:FindFirstChildOfClass("Humanoid") then
		player.Character.Humanoid.UseJumpPower=true player.Character.Humanoid.JumpPower=v
	end
end)
makeLabel(PainPage,"HipHeight",125)
local HipBox=makeBox(PainPage,"0",145)
HipBox.FocusLost:Connect(function()
	local v=tonumber(HipBox.Text)
	if v and player.Character and player.Character:FindFirstChildOfClass("Humanoid") then player.Character.Humanoid.HipHeight=v end
end)
makeToggle(PainPage,"Fly",190,false,function(s) Config.Fly=s end)
makeToggle(PainPage,"Noclip",230,false,function(s) Config.Noclip=s end)
makeToggle(PainPage,"Infinite Jump",270,false,function(s) Config.InfJump=s end)
makeToggle(PainPage,"Phase",310,false,function(s) Config.Phase=s end)
makeToggle(PainPage,"Spin Bot",350,false,function(s) Config.Spin=s end)
makeToggle(PainPage,"Bunny Hop",390,false,function(s) Config.BunnyHop=s end)
makeToggle(PainPage,"Track All",430,false,function(s)
	Config.Track=s
	if not s then
		for _,v in pairs(TrackLabels) do if v then v:Destroy() end end TrackLabels={}
		for _,v in pairs(TrackLines) do pcall(function() v.Visible=false end) end
	end
end)
makeToggle(PainPage,"Big Head",470,false,function(s) Config.BigHead=s end)
makeLabel(PainPage,"Big Head Size",510)
local BigHeadBox=makeBox(PainPage,"3",530)
BigHeadBox.FocusLost:Connect(function()
	local v=tonumber(BigHeadBox.Text)
	if v then Config.BigHeadSize=math.clamp(v,1,15) end
end)
makeLabel(PainPage,"Fly Speed",570)
local FlySpeedBox=makeBox(PainPage,"55",590)
FlySpeedBox.FocusLost:Connect(function()
	local v=tonumber(FlySpeedBox.Text)
	if v then Config.FlySpeed=math.clamp(v,10,200) end
end)
makeToggle(PainPage,"Click TP",630,false,function(s) Config.ClickTP=s end)

-- VISUAL
makeToggle(VisualPage,"ESP Names",5,false,function(s) Config.ESP=s end)
makeToggle(VisualPage,"Box ESP",45,false,function(s) Config.BoxESP=s end)
makeToggle(VisualPage,"Crosshair",85,false,function(s) Config.Crosshair=s if CrosshairFrame then CrosshairFrame.Visible=s end end)
makeToggle(VisualPage,"FOV Circle",125,false,function(s) Config.FOV=s end)
makeLabel(VisualPage,"FOV Size",165)
local FOVBox=makeBox(VisualPage,"130",185)
FOVBox.FocusLost:Connect(function() local v=tonumber(FOVBox.Text) if v then Config.FOVSize=v end end)
makeToggle(VisualPage,"Aimbot",230,false,function(s) Config.Aimbot=s end)
makeToggle(VisualPage,"Team Check",270,false,function(s) Config.TeamCheck=s end)
makeToggle(VisualPage,"Triggerbot",310,false,function(s) Config.Triggerbot=s end)
makeToggle(VisualPage,"Hitbox Expander",350,false,function(s) Config.Hitbox=s end)
makeLabel(VisualPage,"Hitbox Size",390)
local HitBox=makeBox(VisualPage,"5",410)
HitBox.FocusLost:Connect(function() local v=tonumber(HitBox.Text) if v then Config.HitboxSize=v end end)

-- PLAYERS
local PlayerListFrame=Instance.new("Frame")
PlayerListFrame.Size=UDim2.new(1,-6,1,-50)
PlayerListFrame.Position=UDim2.new(0,3,0,45)
PlayerListFrame.BackgroundTransparency=1
PlayerListFrame.Parent=PlayersPage

local function refreshPlayerList()
	for _,v in pairs(PlayerListFrame:GetChildren()) do if v:IsA("Frame") then v:Destroy() end end
	local y=0
	for _,plr in ipairs(Players:GetPlayers()) do
		if plr~=player then
			local row=Instance.new("Frame")
			row.Size=UDim2.new(1,0,0,42) row.Position=UDim2.new(0,0,0,y)
			row.BackgroundColor3=Color3.fromRGB(20,20,20) row.BorderSizePixel=0 row.Parent=PlayerListFrame
			local name=Instance.new("TextLabel")
			name.Size=UDim2.new(0.40,0,1,0) name.Position=UDim2.new(0,6,0,0)
			name.BackgroundTransparency=1 name.Text=plr.DisplayName name.TextColor3=Color3.fromRGB(255,255,255)
			name.Font=Enum.Font.Gotham name.TextSize=12 name.TextXAlignment=Enum.TextXAlignment.Left
			name.TextTruncate=Enum.TextTruncate.AtEnd name.Parent=row
			local tpBtn=Instance.new("TextButton")
			tpBtn.Size=UDim2.new(0,50,0,28) tpBtn.Position=UDim2.new(0.43,0,0.5,-14)
			tpBtn.BackgroundColor3=Color3.fromRGB(35,35,35) tpBtn.BorderSizePixel=1 tpBtn.BorderColor3=Color3.fromRGB(90,90,90)
			tpBtn.Text="TP" tpBtn.TextColor3=Color3.fromRGB(255,255,255) tpBtn.Font=Enum.Font.GothamBold tpBtn.TextSize=12 tpBtn.Parent=row
			tpBtn.MouseButton1Click:Connect(function()
				local tr=plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
				local mr=player.Character and player.Character:FindFirstChild("HumanoidRootPart")
				if tr and mr then mr.CFrame=tr.CFrame+Vector3.new(0,4,0) end
			end)
			local specBtn=Instance.new("TextButton")
			specBtn.Size=UDim2.new(0,50,0,28) specBtn.Position=UDim2.new(0.62,0,0.5,-14)
			specBtn.BackgroundColor3=Color3.fromRGB(35,35,35) specBtn.BorderSizePixel=1 specBtn.BorderColor3=Color3.fromRGB(90,90,90)
			specBtn.Text="SPEC" specBtn.TextColor3=Color3.fromRGB(255,255,255) specBtn.Font=Enum.Font.GothamBold specBtn.TextSize=11 specBtn.Parent=row
			specBtn.MouseButton1Click:Connect(function()
				if plr.Character and plr.Character:FindFirstChildOfClass("Humanoid") then
					camera.CameraSubject=plr.Character.Humanoid FollowTarget=nil Config.Follow=false
				end
			end)
			local followBtn=Instance.new("TextButton")
			followBtn.Size=UDim2.new(0,50,0,28) followBtn.Position=UDim2.new(0.81,0,0.5,-14)
			followBtn.BackgroundColor3=Color3.fromRGB(35,35,35) followBtn.BorderSizePixel=1 followBtn.BorderColor3=Color3.fromRGB(90,90,90)
			followBtn.Text="FLW" followBtn.TextColor3=Color3.fromRGB(255,255,255) followBtn.Font=Enum.Font.GothamBold followBtn.TextSize=11 followBtn.Parent=row
			followBtn.MouseButton1Click:Connect(function()
				FollowTarget=plr Config.Follow=true notify("Follow","Following "..plr.DisplayName)
			end)
			y=y+46
		end
	end
	PlayersPage.CanvasSize=UDim2.new(0,0,0,y+60)
end
makeBtn(PlayersPage,"Refresh Player List",5,refreshPlayerList)
task.delay(1,refreshPlayerList)
Players.PlayerAdded:Connect(function() task.wait(0.5) refreshPlayerList() end)
Players.PlayerRemoving:Connect(function() task.wait(0.5) refreshPlayerList() end)

-- UTIL
makeToggle(UtilPage,"Anti Sit",5,false,function(s) Config.AntiSit=s end)
makeToggle(UtilPage,"Anti Fling",45,false,function(s) Config.AntiFling=s end)
makeToggle(UtilPage,"Anti Void",85,false,function(s) Config.AntiVoid=s end)
makeToggle(UtilPage,"Anti AFK",125,false,function(s) Config.AntiAFK=s end)
makeToggle(UtilPage,"Freeze Character",165,false,function(s) Config.Freeze=s end)
makeToggle(UtilPage,"Orbit Nearest",205,false,function(s) Config.Orbit=s end)
makeBtn(UtilPage,"Force Reset",250,function() if player.Character then player.Character:BreakJoints() end end)
makeBtn(UtilPage,"Unspectate / Stop Follow",290,function()
	if player.Character and player.Character:FindFirstChildOfClass("Humanoid") then camera.CameraSubject=player.Character.Humanoid end
	Config.Follow=false FollowTarget=nil Config.Orbit=false
end)

-- SETTINGS
makeLabel(SettingsPage,"Track Line Color",5)
makeBtn(SettingsPage,"White Lines",25,function() LineColor=Color3.fromRGB(255,255,255) end)
makeBtn(SettingsPage,"Black Lines",65,function() LineColor=Color3.fromRGB(0,0,0) end)
makeLabel(SettingsPage,"Track Line Thickness",105)
local ThickBox=makeBox(SettingsPage,"1.3",125)
ThickBox.FocusLost:Connect(function()
	local v=tonumber(ThickBox.Text)
	if v then Config.TrackThickness=math.clamp(v,0.5,6) end
end)
makeLabel(SettingsPage,"Aimbot Smooth (0.05-0.5)",165)
local SmoothBox=makeBox(SettingsPage,"0.18",185)
SmoothBox.FocusLost:Connect(function() local v=tonumber(SmoothBox.Text) if v then Config.AimbotSmooth=math.clamp(v,0.05,0.5) end end)

-- Crosshair + FOV
local CrosshairFrame=Instance.new("Frame")
CrosshairFrame.Size=UDim2.new(0,12,0,12) CrosshairFrame.Position=UDim2.new(0.5,-6,0.5,-6)
CrosshairFrame.BackgroundTransparency=1 CrosshairFrame.Visible=false CrosshairFrame.Parent=ScreenGui
local cH=Instance.new("Frame") cH.Size=UDim2.new(1,0,0,2) cH.Position=UDim2.new(0,0,0.5,-1)
cH.BackgroundColor3=Color3.new(1,1,1) cH.BorderSizePixel=0 cH.Parent=CrosshairFrame
local cV=Instance.new("Frame") cV.Size=UDim2.new(0,2,1,0) cV.Position=UDim2.new(0.5,-1,0,0)
cV.BackgroundColor3=Color3.new(1,1,1) cV.BorderSizePixel=0 cV.Parent=CrosshairFrame

local FOVCircle
pcall(function()
	FOVCircle=Drawing.new("Circle") FOVCircle.Thickness=1.5 FOVCircle.NumSides=48
	FOVCircle.Filled=false FOVCircle.Color=Color3.new(1,1,1) FOVCircle.Visible=false FOVCircle.Transparency=0.7
end)

local TrackLabels={} local TrackLines={} local ESPObjects={} local BoxObjects={}
local MaxTrackDist=2500

local function getScreenPoint(worldPos)
	local sp=camera:WorldToViewportPoint(worldPos)
	local size=camera.ViewportSize
	local pos=Vector2.new(sp.X,sp.Y)
	if sp.Z<0 then
		local center=Vector2.new(size.X/2,size.Y/2)
		local dir=(center-pos)
		if dir.Magnitude<0.1 then dir=Vector2.new(0,-1) end
		pos=center+dir.Unit*(math.max(size.X,size.Y)*0.55)
	end
	return Vector2.new(math.clamp(pos.X,-80,size.X+80),math.clamp(pos.Y,-80,size.Y+80))
end

local function clearESP()
	for _,v in pairs(ESPObjects) do pcall(function() v:Remove() end) end ESPObjects={}
	for _,v in pairs(BoxObjects) do pcall(function() v:Remove() end) end BoxObjects={}
end

local flyBV, flyBG
local spinAngle = 0
local antiAFKTimer = 0

RunService.RenderStepped:Connect(function(dt)
	local char=player.Character
	local hum=char and char:FindFirstChildOfClass("Humanoid")
	local root=char and char:FindFirstChild("HumanoidRootPart")

	if Config.Fly and root and hum then
		hum.PlatformStand=true
		if not flyBV then
			flyBV=Instance.new("BodyVelocity") flyBV.MaxForce=Vector3.new(9e9,9e9,9e9) flyBV.Parent=root
			flyBG=Instance.new("BodyGyro") flyBG.MaxTorque=Vector3.new(9e9,9e9,9e9) flyBG.P=3000 flyBG.Parent=root
		end
		local dir=Vector3.zero
		if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir=dir+camera.CFrame.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir=dir-camera.CFrame.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir=dir-camera.CFrame.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir=dir+camera.CFrame.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir=dir+Vector3.new(0,1,0) end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then dir=dir+Vector3.new(0,-1,0) end
		flyBV.Velocity=dir.Magnitude>0 and dir.Unit*(Config.FlySpeed or 55) or Vector3.zero
		flyBG.CFrame=camera.CFrame
	else
		if flyBV then flyBV:Destroy() flyBV=nil end
		if flyBG then flyBG:Destroy() flyBG=nil end
		if hum and not Config.Freeze then hum.PlatformStand=false end
	end

	if (Config.Noclip or Config.Phase) and char then
		for _,p in pairs(char:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide=false end end
	end

	if Config.BigHead and char then
		local head = char:FindFirstChild("Head")
		if head and head:IsA("BasePart") then
			head.Size = Vector3.new(Config.BigHeadSize, Config.BigHeadSize, Config.BigHeadSize)
			head.CanCollide = false
		end
	end

	if Config.Spin and root then spinAngle=spinAngle+dt*14 root.CFrame=CFrame.new(root.Position)*CFrame.Angles(0,spinAngle,0) end
	if Config.Freeze and root then root.Anchored=true elseif root and root.Anchored and not Config.Freeze then root.Anchored=false end
	if Config.BunnyHop and hum and root and hum:GetState()==Enum.HumanoidStateType.Running then hum.Jump=true end

	if Config.Follow and FollowTarget and FollowTarget.Character and FollowTarget.Character:FindFirstChild("HumanoidRootPart") and root then
		local targetPos=FollowTarget.Character.HumanoidRootPart.Position
		root.CFrame=CFrame.new(root.Position:Lerp(targetPos+Vector3.new(0,0,3),0.15))
	end

	if Config.Orbit and root then
		local nearest,dist=nil,90
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				local d=(plr.Character.HumanoidRootPart.Position-root.Position).Magnitude
				if d<dist then dist=d nearest=plr end
			end
		end
		if nearest then
			OrbitAngle=OrbitAngle+dt*2.5
			local tpos=nearest.Character.HumanoidRootPart.Position
			root.CFrame=CFrame.new(tpos+Vector3.new(math.cos(OrbitAngle)*8,3,math.sin(OrbitAngle)*8))
		end
	end

	if Config.AntiSit and hum and hum.Sit then hum.Sit=false end
	if Config.AntiVoid and root and root.Position.Y<-80 then root.CFrame=CFrame.new(root.Position.X,40,root.Position.Z) end
	if Config.AntiFling and root and root.Velocity.Magnitude>120 then root.Velocity=Vector3.zero root.RotVelocity=Vector3.zero end

	if Config.AntiAFK then
		antiAFKTimer=antiAFKTimer+dt
		if antiAFKTimer>30 then
			antiAFKTimer=0
			pcall(function() local vim=game:GetService("VirtualUser") vim:CaptureController() vim:ClickButton2(Vector2.new()) end)
		end
	end

	if FOVCircle then
		FOVCircle.Position=Vector2.new(camera.ViewportSize.X/2,camera.ViewportSize.Y/2)
		FOVCircle.Radius=Config.FOVSize FOVCircle.Visible=Config.FOV
	end

	-- Track
	if Config.Track and root then
		for _,v in pairs(TrackLabels) do if v then v:Destroy() end end TrackLabels={}
		for _,v in pairs(TrackLines) do pcall(function() v.Visible=false end) end
		local y,idx=470,0
		local myScreen=getScreenPoint(root.Position)
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				if not (Config.TeamCheck and plr.Team and player.Team and plr.Team == player.Team) then
					local tRoot=plr.Character.HumanoidRootPart
					local dist=(tRoot.Position-root.Position).Magnitude
					if dist<MaxTrackDist then
						idx=idx+1
						local l=Instance.new("TextLabel")
						l.Size=UDim2.new(1,0,0,14) l.Position=UDim2.new(0,3,0,y)
						l.BackgroundTransparency=1 l.Text=plr.DisplayName.." | "..math.floor(dist).."m"
						l.TextColor3=Color3.fromRGB(220,220,220) l.Font=Enum.Font.Gotham l.TextSize=11
						l.TextXAlignment=Enum.TextXAlignment.Left l.Parent=PainPage table.insert(TrackLabels,l) y=y+14
						local lin=TrackLines[idx]
						if not lin then
							local ok,n=pcall(function()
								local d=Drawing.new("Line")
								d.Thickness = Config.TrackThickness or 1.3
								d.Transparency=1
								return d
							end)
							if ok then lin=n TrackLines[idx]=lin end
						end
						if lin then
							lin.From=myScreen
							lin.To=getScreenPoint(tRoot.Position)
							lin.Color=LineColor
							lin.Thickness = Config.TrackThickness or 1.3
							lin.Visible=true
						end
					end
				end
			end
		end
		for i=idx+1,#TrackLines do pcall(function() TrackLines[i].Visible=false end) end
	else for _,v in pairs(TrackLines) do pcall(function() v.Visible=false end) end end

	-- ESP + Box
	if Config.ESP or Config.BoxESP then
		clearESP()
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player and plr.Character and plr.Character:FindFirstChild("Head") and plr.Character:FindFirstChildOfClass("Humanoid") then
				if not (Config.TeamCheck and plr.Team and player.Team and plr.Team == player.Team) then
					local head=plr.Character.Head local hrp=plr.Character:FindFirstChild("HumanoidRootPart") local h=plr.Character.Humanoid
					local sp,on=camera:WorldToViewportPoint(head.Position)
					if on then
						if Config.ESP then
							pcall(function()
								local dist = root and math.floor((head.Position - root.Position).Magnitude) or 0
								local t=Drawing.new("Text")
								t.Text = plr.DisplayName.." ["..math.floor(h.Health).."] "..dist.."m"
								t.Size=13 t.Center=true t.Outline=true t.Color=Color3.new(1,1,1)
								t.Position=Vector2.new(sp.X,sp.Y-30) t.Visible=true table.insert(ESPObjects,t)
							end)
						end
						if Config.BoxESP and hrp then
							pcall(function()
								local top=camera:WorldToViewportPoint(hrp.Position+Vector3.new(0,2.5,0))
								local bottom=camera:WorldToViewportPoint(hrp.Position-Vector3.new(0,2.5,0))
								local height=math.abs(top.Y-bottom.Y) local width=height*0.55
								local box=Drawing.new("Square") box.Size=Vector2.new(width,height)
								box.Position=Vector2.new(sp.X-width/2,sp.Y-height/2) box.Color=Color3.new(1,1,1)
								box.Thickness=1 box.Filled=false box.Visible=true table.insert(BoxObjects,box)
							end)
						end
					end
				end
			end
		end
	else clearESP() end

	-- Aimbot
	if Config.Aimbot and root then
		local closest,cDist=nil,Config.FOVSize
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player and plr.Character and plr.Character:FindFirstChild("Head") and plr.Character:FindFirstChildOfClass("Humanoid") and plr.Character.Humanoid.Health>0 then
				if not (Config.TeamCheck and plr.Team and player.Team and plr.Team == player.Team) then
					local head=plr.Character.Head
					local sp,onScreen=camera:WorldToViewportPoint(head.Position)
					if onScreen and sp.Z>0 then
						local d=(Vector2.new(sp.X,sp.Y)-Vector2.new(camera.ViewportSize.X/2,camera.ViewportSize.Y/2)).Magnitude
						if d<cDist then cDist=d closest=head end
					end
				end
			end
		end
		if closest then
			local newCF=CFrame.new(camera.CFrame.Position,closest.Position)
			camera.CFrame=camera.CFrame:Lerp(newCF,Config.AimbotSmooth)
		end
	end

	-- Triggerbot
	if Config.Triggerbot then
		local mouse=player:GetMouse()
		if mouse.Target then
			local model=mouse.Target:FindFirstAncestorOfClass("Model")
			if model then
				local plr=Players:GetPlayerFromCharacter(model)
				if plr and plr~=player then pcall(function() mouse1click() end) end
			end
		end
	end

	-- Hitbox
	if Config.Hitbox then
		for _,plr in ipairs(Players:GetPlayers()) do
			if plr~=player and plr.Character then
				for _,p in pairs(plr.Character:GetChildren()) do
					if p:IsA("BasePart") and p.Name~="HumanoidRootPart" then
						p.Size=Vector3.new(Config.HitboxSize,Config.HitboxSize,Config.HitboxSize)
						p.Transparency=0.6 p.CanCollide=false
					end
				end
			end
		end
	end
end)

UserInputService.JumpRequest:Connect(function()
	if Config.InfJump and player.Character and player.Character:FindFirstChildOfClass("Humanoid") then
		player.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

UserInputService.InputBegan:Connect(function(input,gp)
	if gp then return end
	if input.KeyCode==Enum.KeyCode.RightControl or input.KeyCode==Enum.KeyCode.LeftControl then
		Config.MenuVisible=not Config.MenuVisible MainFrame.Visible=Config.MenuVisible
	end
	if Config.ClickTP and (input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch) then
		local mouse=player:GetMouse()
		if mouse.Hit and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
			player.Character.HumanoidRootPart.CFrame=CFrame.new(mouse.Hit.Position+Vector3.new(0,3,0))
		end
	end
end)

local minimized=false
MinimizeBtn.MouseButton1Click:Connect(function()
	minimized=not minimized
	if minimized then
		MainFrame.Size=UDim2.new(0,MainFrame.Size.X.Offset,0,34) TabScroll.Visible=false
		for _,p in pairs({MainPage,ScriptsPage,PainPage,VisualPage,PlayersPage,UtilPage,SettingsPage}) do p.Visible=false end
		MinimizeBtn.Text="+"
	else
		MainFrame.Size=UDim2.new(0,isMobile and 300 or 330,0,isMobile and 510 or 550)
		TabScroll.Visible=true switchTab(MainPage,TabMain) MinimizeBtn.Text="–"
	end
end)

local dragging,dragStart,startPos
TitleBar.InputBegan:Connect(function(input)
	if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
		dragging=true dragStart=input.Position startPos=MainFrame.Position
	end
end)
TitleBar.InputEnded:Connect(function(input)
	if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragging=false end
end)
UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
		local delta=input.Position-dragStart
		MainFrame.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+delta.X,startPos.Y.Scale,startPos.Y.Offset+delta.Y)
	end
end)

local Resize=Instance.new("TextButton")
Resize.Size=UDim2.new(0,20,0,20) Resize.Position=UDim2.new(1,-20,1,-20)
Resize.BackgroundColor3=Color3.fromRGB(70,70,70) Resize.Text="" Resize.Parent=MainFrame
local resizing,rStart,rSize
Resize.InputBegan:Connect(function(input)
	if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
		resizing=true rStart=input.Position rSize=MainFrame.Size
	end
end)
UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then resizing=false end
end)
UserInputService.InputChanged:Connect(function(input)
	if resizing and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
		local d=input.Position-rStart
		MainFrame.Size=UDim2.new(0,math.clamp(rSize.X.Offset+d.X,270,420),0,math.clamp(rSize.Y.Offset+d.Y,360,680))
	end
end)

print("[GHSKE] Menu loaded successfully!")
pcall(function()
	StarterGui:SetCore("SendNotification",{Title="GHSKE Menu",Text="Loaded! RightCtrl to toggle",Duration=4})
end)
