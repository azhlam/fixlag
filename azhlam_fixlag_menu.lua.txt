-- azhlam_fixlag_menu.luau
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local localPlayer = Players.LocalPlayer
if not localPlayer then
	warn("[AzhLam FixLag] LocalPlayer is nil.")
	return
end

local envTable = (typeof(getgenv) == "function" and getgenv()) or _G
local INSTANCE_KEY = "__AZHLAM_FIXLAG_INSTANCE__"

if envTable[INSTANCE_KEY] and typeof(envTable[INSTANCE_KEY].destroy) == "function" then
	pcall(envTable[INSTANCE_KEY].destroy)
end

local function getUiParent()
	if typeof(gethui) == "function" then
		local ok, hui = pcall(gethui)
		if ok and typeof(hui) == "Instance" then
			return hui
		end
	end
	local okCore = pcall(function()
		return CoreGui.Name
	end)
	if okCore then
		return CoreGui
	end
	return localPlayer:WaitForChild("PlayerGui")
end

-- Lưu trạng thái gốc để khôi phục khi chọn "Mặc định".
local originalLighting = {
	GlobalShadows = Lighting.GlobalShadows,
	FogEnd = Lighting.FogEnd,
	FogStart = Lighting.FogStart,
	Brightness = Lighting.Brightness,
	ClockTime = Lighting.ClockTime,
	Ambient = Lighting.Ambient,
	OutdoorAmbient = Lighting.OutdoorAmbient,
	ColorShift_Top = Lighting.ColorShift_Top,
	ColorShift_Bottom = Lighting.ColorShift_Bottom,
	EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
	EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
}

local originalTerrainState = nil
local originalPartState = setmetatable({}, { __mode = "k" })
local originalEffectState = setmetatable({}, { __mode = "k" })
local originalDecalState = setmetatable({}, { __mode = "k" })
-- Lưu { inst = inst, parent = prevParent } cho các object bị gỡ tạm thời ở chế độ Ultimate lag fix.
local removedRecords = {}
local removedSet = setmetatable({}, { __mode = "k" })

local connections = {}
local activeToken = 0
local currentPreset = "Default"
local showStats = true
local isMinimized = false
local isDestroyed = false

local BATCH_SIZE = 200

local PRESETS = {
	Default = {
		label = "Mặc định",
		desc = "Khôi phục toàn bộ đồ họa, ánh sáng, bầu trời và hiệu ứng gốc.",
	},
	Low = {
		label = "Nhẹ",
		desc = "Tắt bóng đổ nặng, giảm phản chiếu và hậu kỳ Lighting.",
	},
	Ultra = {
		label = "Siêu nhẹ",
		desc = "Đưa vật liệu về SmoothPlastic, tắt hạt/vệt sáng/hiệu ứng.",
	},
	Potato = {
		label = "Khoai tây",
		desc = "Ẩn decal/texture, tắt hiệu ứng và làm nhẹ ánh sáng.",
	},
	Ultimate = {
		label = "Ultimate lag fix",
		desc = "Xóa sạch bầu trời, mây, hiệu ứng, decal, màu/vật liệu nặng để tối đa FPS.",
	},
}

local REMOVABLE_CLASS_NAMES = {
	Sky = true,
	Atmosphere = true,
	Clouds = true,
	BloomEffect = true,
	BlurEffect = true,
	ColorCorrectionEffect = true,
	DepthOfFieldEffect = true,
	SunRaysEffect = true,
	ParticleEmitter = true,
	Trail = true,
	Beam = true,
	Fire = true,
	Smoke = true,
	Sparkles = true,
	Explosion = true,
	Highlight = true,
	SelectionBox = true,
	Decal = true,
	Texture = true,
	SurfaceAppearance = true,
}

local function trackConnection(conn)
	table.insert(connections, conn)
	return conn
end

local function isRemovableVisualObject(inst)
	if typeof(inst) ~= "Instance" then
		return false
	end
	if REMOVABLE_CLASS_NAMES[inst.ClassName] then
		return true
	end
	if inst:IsA("PostEffect") or inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam") then
		return true
	end
	if inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") or inst:IsA("Decal") or inst:IsA("Texture") then
		return true
	end
	return false
end

local function detachAndRemember(inst)
	if not isRemovableVisualObject(inst) then
		return false
	end
	if removedSet[inst] then
		return true
	end

	local prevParent = inst.Parent
	if prevParent == nil then
		return true
	end

	-- Chỉ lưu bản ghi nếu object chưa được lưu; dùng Parent = nil để gỡ khỏi scene mà vẫn khôi phục được.
	local ok = pcall(function()
		inst.Parent = nil
	end)
	if ok then
		removedSet[inst] = true
		table.insert(removedRecords, {
			inst = inst,
			parent = prevParent,
		})
		return true
	end
	return false
end

local function restoreRemovedObjects()
	for i = #removedRecords, 1, -1 do
		local entry = removedRecords[i]
		local inst = entry.inst
		local targetParent = entry.parent
		if typeof(inst) == "Instance" and typeof(targetParent) == "Instance" and targetParent.Parent ~= nil then
			pcall(function()
				inst.Parent = targetParent
			end)
		end
		if typeof(inst) == "Instance" then
			removedSet[inst] = nil
		end
	end
	table.clear(removedRecords)
end

local function saveTerrainOriginal()
	if originalTerrainState ~= nil then
		return
	end
	local terrain = Workspace:FindFirstChildOfClass("Terrain")
	if not terrain then
		return
	end
	originalTerrainState = {
		terrain = terrain,
		WaterWaveSize = terrain.WaterWaveSize,
		WaterWaveSpeed = terrain.WaterWaveSpeed,
		WaterReflectance = terrain.WaterReflectance,
		WaterTransparency = terrain.WaterTransparency,
	}
end

local function applyTerrainPreset(presetKey)
	saveTerrainOriginal()
	if not originalTerrainState or not originalTerrainState.terrain then
		return
	end
	local terrain = originalTerrainState.terrain
	if presetKey == "Default" then
		pcall(function()
			terrain.WaterWaveSize = originalTerrainState.WaterWaveSize
			terrain.WaterWaveSpeed = originalTerrainState.WaterWaveSpeed
			terrain.WaterReflectance = originalTerrainState.WaterReflectance
			terrain.WaterTransparency = originalTerrainState.WaterTransparency
		end)
	elseif presetKey == "Ultra" or presetKey == "Potato" or presetKey == "Ultimate" then
		pcall(function()
			terrain.WaterWaveSize = 0
			terrain.WaterWaveSpeed = 0
			terrain.WaterReflectance = 0
			if presetKey == "Ultimate" then
				terrain.WaterTransparency = 1
			end
		end)
	end
end

local function savePartOriginal(part)
	if originalPartState[part] ~= nil then
		return
	end
	originalPartState[part] = {
		Material = part.Material,
		CastShadow = part.CastShadow,
		Reflectance = part.Reflectance,
		Color = part.Color,
		TopSurface = part.TopSurface,
		BottomSurface = part.BottomSurface,
	}
end

local function saveEffectOriginal(inst)
	if originalEffectState[inst] ~= nil then
		return
	end
	local state = { Enabled = inst.Enabled }
	if inst:IsA("ParticleEmitter") then
		state.Rate = inst.Rate
	end
	originalEffectState[inst] = state
end

local function saveDecalOriginal(inst)
	if originalDecalState[inst] ~= nil then
		return
	end
	originalDecalState[inst] = {
		Transparency = inst.Transparency,
	}
end

local function applyLightingPreset(presetKey)
	for _, child in ipairs(Lighting:GetChildren()) do
		if presetKey == "Default" then
			if child:IsA("PostEffect") then
				pcall(function()
					child.Enabled = true
				end)
			end
		elseif presetKey == "Ultimate" then
			-- Xóa/gỡ bầu trời, khí quyển, mây và mọi hiệu ứng hậu kỳ trong Lighting.
			if isRemovableVisualObject(child) then
				detachAndRemember(child)
			end
		elseif child:IsA("PostEffect") then
			pcall(function()
				child.Enabled = false
			end)
		end
	end

	if presetKey == "Default" then
		Lighting.GlobalShadows = originalLighting.GlobalShadows
		Lighting.FogEnd = originalLighting.FogEnd
		Lighting.FogStart = originalLighting.FogStart
		Lighting.Brightness = originalLighting.Brightness
		Lighting.ClockTime = originalLighting.ClockTime
		Lighting.Ambient = originalLighting.Ambient
		Lighting.OutdoorAmbient = originalLighting.OutdoorAmbient
		Lighting.ColorShift_Top = originalLighting.ColorShift_Top
		Lighting.ColorShift_Bottom = originalLighting.ColorShift_Bottom
		Lighting.EnvironmentDiffuseScale = originalLighting.EnvironmentDiffuseScale
		Lighting.EnvironmentSpecularScale = originalLighting.EnvironmentSpecularScale
		return
	end

	Lighting.GlobalShadows = false
	Lighting.EnvironmentDiffuseScale = 0
	Lighting.EnvironmentSpecularScale = 0

	if presetKey == "Potato" then
		Lighting.FogEnd = 100000
	elseif presetKey == "Ultimate" then
		-- Triệt tiêu màu ánh sáng phức tạp, sương mù và đưa màu môi trường về trung tính phẳng.
		Lighting.FogEnd = 1000000
		Lighting.FogStart = 999999
		Lighting.Brightness = 1
		Lighting.ClockTime = 14
		Lighting.Ambient = Color3.fromRGB(160, 160, 160)
		Lighting.OutdoorAmbient = Color3.fromRGB(160, 160, 160)
		Lighting.ColorShift_Top = Color3.fromRGB(0, 0, 0)
		Lighting.ColorShift_Bottom = Color3.fromRGB(0, 0, 0)
	end
end

local function processInstanceForPreset(inst, presetKey)
	if typeof(inst) ~= "Instance" then
		return
	end

	if presetKey == "Default" then
		if inst:IsA("BasePart") then
			local orig = originalPartState[inst]
			if orig then
				inst.Material = orig.Material
				inst.CastShadow = orig.CastShadow
				inst.Reflectance = orig.Reflectance
				inst.Color = orig.Color
				inst.TopSurface = orig.TopSurface
				inst.BottomSurface = orig.BottomSurface
			end
		elseif inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam") or inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") then
			local orig = originalEffectState[inst]
			if orig then
				inst.Enabled = orig.Enabled
				if inst:IsA("ParticleEmitter") and orig.Rate ~= nil then
					inst.Rate = orig.Rate
				end
			end
		elseif inst:IsA("Decal") or inst:IsA("Texture") then
			local orig = originalDecalState[inst]
			if orig then
				inst.Transparency = orig.Transparency
			end
		end
		return
	end

	if presetKey == "Ultimate" then
		if isRemovableVisualObject(inst) then
			detachAndRemember(inst)
			return
		end

		if inst:IsA("BasePart") then
			savePartOriginal(inst)
			inst.CastShadow = false
			inst.Reflectance = 0
			inst.Material = Enum.Material.SmoothPlastic
			inst.TopSurface = Enum.SurfaceType.Smooth
			inst.BottomSurface = Enum.SurfaceType.Smooth
			-- Làm phẳng màu rực/chói để giảm sắc thái phức tạp và chói khung hình.
			local orig = originalPartState[inst]
			if orig and orig.Color then
				inst.Color = orig.Color:Lerp(Color3.fromRGB(150, 150, 150), 0.45)
			end
		end
		return
	end

	if inst.Parent == nil then
		return
	end

	if inst:IsA("BasePart") then
		savePartOriginal(inst)
		local orig = originalPartState[inst]
		if not orig then
			return
		end

		if presetKey == "Low" then
			inst.CastShadow = false
			inst.Reflectance = 0
		elseif presetKey == "Ultra" or presetKey == "Potato" then
			inst.CastShadow = false
			inst.Reflectance = 0
			if inst.Material ~= Enum.Material.Neon then
				inst.Material = Enum.Material.SmoothPlastic
			end
		end
		return
	end

	if inst:IsA("ParticleEmitter") or inst:IsA("Trail") or inst:IsA("Beam") or inst:IsA("Fire") or inst:IsA("Smoke") or inst:IsA("Sparkles") then
		saveEffectOriginal(inst)
		local orig = originalEffectState[inst]
		if not orig then
			return
		end

		if presetKey == "Low" then
			if inst:IsA("ParticleEmitter") and orig.Rate ~= nil then
				inst.Rate = math.max(1, math.floor(orig.Rate * 0.4))
			end
		elseif presetKey == "Ultra" or presetKey == "Potato" then
			inst.Enabled = false
		end
		return
	end

	if inst:IsA("Decal") or inst:IsA("Texture") then
		saveDecalOriginal(inst)
		local orig = originalDecalState[inst]
		if not orig then
			return
		end

		if presetKey == "Potato" then
			inst.Transparency = 1
		else
			inst.Transparency = orig.Transparency
		end
	end
end

-- Khởi tạo UI AzhLam FixLag.
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AzhLamFixLagUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.IgnoreGuiInset = true
screenGui.Parent = getUiParent()

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 296, 0, 324)
mainFrame.Position = UDim2.new(0.5, -148, 0.2, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(14, 15, 19)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = screenGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(0, 230, 180)
mainStroke.Thickness = 1.4
mainStroke.Parent = mainFrame

local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 38)
topBar.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
topBar.BorderSizePixel = 0
topBar.Parent = mainFrame
Instance.new("UICorner", topBar).CornerRadius = UDim.new(0, 10)

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -84, 1, 0)
titleLabel.Position = UDim2.new(0, 12, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "AzhLam FixLag"
titleLabel.TextColor3 = Color3.fromRGB(240, 255, 250)
titleLabel.TextSize = 15
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = topBar

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 30, 0, 26)
minBtn.Position = UDim2.new(1, -68, 0.5, -13)
minBtn.BackgroundColor3 = Color3.fromRGB(36, 40, 48)
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.TextSize = 16
minBtn.Font = Enum.Font.GothamBold
minBtn.BorderSizePixel = 0
minBtn.Parent = topBar
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 26)
closeBtn.Position = UDim2.new(1, -34, 0.5, -13)
closeBtn.BackgroundColor3 = Color3.fromRGB(165, 42, 42)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 13
closeBtn.Font = Enum.Font.GothamBold
closeBtn.BorderSizePixel = 0
closeBtn.Parent = topBar
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 6)

local contentFrame = Instance.new("Frame")
contentFrame.Name = "Content"
contentFrame.Size = UDim2.new(1, -20, 1, -48)
contentFrame.Position = UDim2.new(0, 10, 0, 42)
contentFrame.BackgroundTransparency = 1
contentFrame.Parent = mainFrame

local statsLabel = Instance.new("TextLabel")
statsLabel.Size = UDim2.new(1, 0, 0, 22)
statsLabel.Position = UDim2.new(0, 0, 0, 0)
statsLabel.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
statsLabel.Text = "FPS: -- | Ping: -- ms | Mức: Mặc định"
statsLabel.TextColor3 = Color3.fromRGB(0, 230, 180)
statsLabel.TextSize = 12
statsLabel.Font = Enum.Font.GothamMedium
statsLabel.BorderSizePixel = 0
statsLabel.Parent = contentFrame
Instance.new("UICorner", statsLabel).CornerRadius = UDim.new(0, 6)

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 34)
statusLabel.Position = UDim2.new(0, 0, 0, 28)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = PRESETS.Default.desc
statusLabel.TextColor3 = Color3.fromRGB(190, 196, 208)
statusLabel.TextSize = 11
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextWrapped = true
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.TextYAlignment = Enum.TextYAlignment.Top
statusLabel.Parent = contentFrame

local gridFrame = Instance.new("Frame")
gridFrame.Size = UDim2.new(1, 0, 0, 88)
gridFrame.Position = UDim2.new(0, 0, 0, 66)
gridFrame.BackgroundTransparency = 1
gridFrame.Parent = contentFrame

local gridLayout = Instance.new("UIGridLayout")
gridLayout.CellSize = UDim2.new(0.485, 0, 0, 38)
gridLayout.CellPadding = UDim2.new(0.03, 0, 0, 8)
gridLayout.SortOrder = Enum.SortOrder.LayoutOrder
gridLayout.Parent = gridFrame

local presetButtons = {}
local basePresets = { "Default", "Low", "Ultra", "Potato" }

local ultimateBtn = Instance.new("TextButton")
ultimateBtn.Name = "UltimateBtn"
ultimateBtn.Size = UDim2.new(1, 0, 0, 38)
ultimateBtn.Position = UDim2.new(0, 0, 0, 160)
ultimateBtn.Text = "Ultimate lag fix"
ultimateBtn.TextSize = 13
ultimateBtn.Font = Enum.Font.GothamBold
ultimateBtn.BorderSizePixel = 0
ultimateBtn.Parent = contentFrame
Instance.new("UICorner", ultimateBtn).CornerRadius = UDim.new(0, 7)
presetButtons["Ultimate"] = ultimateBtn

local function refreshButtonVisuals()
	for key, btn in pairs(presetButtons) do
		local isSelected = (key == currentPreset)
		if key == "Ultimate" then
			btn.BackgroundColor3 = isSelected and Color3.fromRGB(235, 75, 75) or Color3.fromRGB(68, 24, 28)
			btn.TextColor3 = Color3.fromRGB(255, 245, 245)
		else
			btn.BackgroundColor3 = isSelected and Color3.fromRGB(0, 185, 145) or Color3.fromRGB(28, 31, 39)
			btn.TextColor3 = isSelected and Color3.fromRGB(10, 14, 16) or Color3.fromRGB(235, 240, 245)
		end
	end
end

local function applyGraphicsPreset(presetKey)
	if isDestroyed or not PRESETS[presetKey] then
		return
	end

	activeToken += 1
	local myToken = activeToken
	currentPreset = presetKey
	refreshButtonVisuals()

	if presetKey == "Default" then
		pcall(restoreRemovedObjects)
	end

	pcall(applyLightingPreset, presetKey)
	pcall(applyTerrainPreset, presetKey)
	statusLabel.Text = string.format("[%s] Đang xử lý...", PRESETS[presetKey].label)

	local okList, descendants = pcall(function()
		return Workspace:GetDescendants()
	end)
	if not okList or typeof(descendants) ~= "table" then
		statusLabel.Text = PRESETS[presetKey].desc
		return
	end

	local total = #descendants
	local index = 1
	local batchConn

	batchConn = RunService.Heartbeat:Connect(function()
		if isDestroyed or myToken ~= activeToken then
			batchConn:Disconnect()
			return
		end

		if index > total then
			batchConn:Disconnect()
			statusLabel.Text = string.format("[%s] Hoàn tất (%d đối tượng).", PRESETS[presetKey].label, total)
			return
		end

		local last = math.min(index + BATCH_SIZE - 1, total)
		for i = index, last do
			pcall(processInstanceForPreset, descendants[i], presetKey)
		end
		index = last + 1
	end)
	trackConnection(batchConn)
end

for idx, key in ipairs(basePresets) do
	local btn = Instance.new("TextButton")
	btn.Name = key .. "Btn"
	btn.LayoutOrder = idx
	btn.Text = PRESETS[key].label
	btn.TextSize = 13
	btn.Font = Enum.Font.GothamBold
	btn.BorderSizePixel = 0
	btn.Parent = gridFrame
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

	presetButtons[key] = btn
	trackConnection(btn.MouseButton1Click:Connect(function()
		applyGraphicsPreset(key)
	end))
end

trackConnection(ultimateBtn.MouseButton1Click:Connect(function()
	applyGraphicsPreset("Ultimate")
end))
refreshButtonVisuals()

local toggleStatsBtn = Instance.new("TextButton")
toggleStatsBtn.Size = UDim2.new(1, 0, 0, 32)
toggleStatsBtn.Position = UDim2.new(0, 0, 0, 206)
toggleStatsBtn.BackgroundColor3 = Color3.fromRGB(28, 31, 39)
toggleStatsBtn.Text = "Hiển thị FPS / Ping: BẬT"
toggleStatsBtn.TextColor3 = Color3.fromRGB(220, 226, 236)
toggleStatsBtn.TextSize = 12
toggleStatsBtn.Font = Enum.Font.GothamMedium
toggleStatsBtn.BorderSizePixel = 0
toggleStatsBtn.Parent = contentFrame
Instance.new("UICorner", toggleStatsBtn).CornerRadius = UDim.new(0, 7)

trackConnection(toggleStatsBtn.MouseButton1Click:Connect(function()
	showStats = not showStats
	toggleStatsBtn.Text = showStats and "Hiển thị FPS / Ping: BẬT" or "Hiển thị FPS / Ping: TẮT"
	if not showStats then
		statsLabel.Text = string.format("Mức đồ họa hiện tại: %s", PRESETS[currentPreset].label)
	end
end))

trackConnection(Workspace.DescendantAdded:Connect(function(inst)
	if isDestroyed or currentPreset == "Default" then
		return
	end
	pcall(processInstanceForPreset, inst, currentPreset)
end))

trackConnection(Lighting.ChildAdded:Connect(function(child)
	if isDestroyed or currentPreset ~= "Ultimate" then
		return
	end
	if isRemovableVisualObject(child) then
		pcall(detachAndRemember, child)
	end
end))

-- Kéo thả trên cảm ứng và chuột.
local dragging = false
local dragInput, dragStart, startPos

trackConnection(topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position

		local endConn
		endConn = input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
				if endConn then
					endConn:Disconnect()
				end
			end
		end)
		trackConnection(endConn)
	end
end))

trackConnection(topBar.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end))

trackConnection(UserInputService.InputChanged:Connect(function(input)
	if dragging and input == dragInput then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end))

trackConnection(minBtn.MouseButton1Click:Connect(function()
	isMinimized = not isMinimized
	contentFrame.Visible = not isMinimized
	minBtn.Text = isMinimized and "+" or "-"
	mainFrame.Size = isMinimized and UDim2.new(0, 296, 0, 38) or UDim2.new(0, 296, 0, 324)
end))

local frameCounter = 0
local elapsedStats = 0
trackConnection(RunService.RenderStepped:Connect(function(dt)
	if isDestroyed or not showStats or typeof(dt) ~= "number" or dt <= 0 then
		return
	end
	frameCounter += 1
	elapsedStats += dt
	if elapsedStats < 0.5 then
		return
	end

	local fps = math.floor((frameCounter / elapsedStats) + 0.5)
	frameCounter = 0
	elapsedStats = 0

	local pingMs = -1
	local okPing, rawPing = pcall(function()
		return localPlayer:GetNetworkPing()
	end)
	if okPing and typeof(rawPing) == "number" then
		pingMs = math.floor((rawPing * 1000) + 0.5)
	end

	local pingText = (pingMs >= 0) and (tostring(pingMs) .. " ms") or "N/A"
	statsLabel.Text = string.format("FPS: %d | Ping: %s | Mức: %s", fps, pingText, PRESETS[currentPreset].label)
end))

local function destroyAll()
	if isDestroyed then
		return
	end
	isDestroyed = true
	activeToken += 1

	for _, conn in ipairs(connections) do
		pcall(function()
			conn:Disconnect()
		end)
	end
	table.clear(connections)
	table.clear(removedRecords)

	if screenGui then
		pcall(function()
			screenGui:Destroy()
		end)
	end

	if envTable[INSTANCE_KEY] and envTable[INSTANCE_KEY].destroy == destroyAll then
		envTable[INSTANCE_KEY] = nil
	end
end

trackConnection(closeBtn.MouseButton1Click:Connect(destroyAll))

envTable[INSTANCE_KEY] = {
	destroy = destroyAll,
	setPreset = applyGraphicsPreset,
}

print("[AzhLam FixLag] Loaded with Ultimate lag fix.")
