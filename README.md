--[[
    ========================================================================
    [ Cosmic Winter Chrome - AI Ultimate GUI Edition ]
    UI & Merged Core by Gemini (Feat. Claude, Grok, GPT)
    Fixed: Perfect Snow Texture & Visibility Force
    ========================================================================
--]]

-- 플레이어와 서비스가 완전히 로드될 때까지 안전 대기
local Players = game:GetService("Players")
repeat task.wait(0.5) until Players.LocalPlayer
local player = Players.LocalPlayer
repeat task.wait(0.5) until player:FindFirstChild("PlayerGui")

local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")

--================================================
-- [초기 관리 변수 및 상태 테이블]
--================================================
local States = {
    ClaudeShadow = false,
    ClaudeChrome = false,
    ClaudeLoop = false,
    ClaudeSnow = false,
    GrokSkybox = false,
    GPTAtmosphere = false
}

local Connections = {}
local Instances = {}

--================================================
-- 1. [Grok] 🌌 진짜 우주 스카이박스 시스템
--================================================
local function ApplyGrokSkybox(state)
    if state then
        for _, v in pairs(Lighting:GetChildren()) do
            if v:IsA("Sky") then v:Destroy() end
        end
        local sky = Instance.new("Sky")
        sky.Name = "GrokRealSpaceSky"
        sky.SkyboxBk = "rbxassetid://159454299" 
        sky.SkyboxDn = "rbxassetid://159454299"
        sky.SkyboxFt = "rbxassetid://159454299"
        sky.SkyboxLf = "rbxassetid://159454299"
        sky.SkyboxRt = "rbxassetid://159454299"
        sky.SkyboxUp = "rbxassetid://159454299"
        sky.StarCount = 10000
        sky.SunAngularSize = 0
        sky.Parent = Lighting
        Instances.GrokSky = sky
    else
        if Instances.GrokSky then
            Instances.GrokSky:Destroy()
            Instances.GrokSky = nil
        end
    end
end

--================================================
-- 2. [Claude] ⚡ 그림자, 크롬 반사, 시간 루프
--================================================
local function ApplyClaudeShadow(state)
    if state then
        Lighting.Technology = Enum.Technology.Future
        Lighting.GlobalShadows = true
        Lighting.ShadowSoftness = 0.2
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") then obj.CastShadow = true end
        end
    else
        Lighting.GlobalShadows = false
    end
end

local function ApplyClaudeChrome(state)
    if state then
        Lighting.EnvironmentDiffuseScale = 1
        Lighting.EnvironmentSpecularScale = 1

        local materialReflectance = {
            [Enum.Material.Metal] = 0.7, [Enum.Material.DiamondPlate] = 0.7, [Enum.Material.Foil] = 0.7,
            [Enum.Material.Glass] = 0.6, [Enum.Material.Ice] = 0.6, [Enum.Material.Marble] = 0.5,
            [Enum.Material.SmoothPlastic] = 0.25, [Enum.Material.Plastic] = 0.15, [Enum.Material.Concrete] = 0.1,
        }

        local function applyMapChrome(obj)
            if not States.ClaudeChrome then return end
            if obj:IsA("BasePart") then
                obj.Reflectance = materialReflectance[obj.Material] or 0.08
            end
        end
        for _, obj in ipairs(Workspace:GetDescendants()) do applyMapChrome(obj) end
        Connections.ChromeAdded = Workspace.DescendantAdded:Connect(applyMapChrome)

        local GUN_REFLECTANCE = 0.55
        local function applyGunChrome(tool)
            if not States.ClaudeChrome then return end
            if not tool:IsA("Tool") and not tool:IsA("Accessory") then return end
            for _, part in ipairs(tool:GetDescendants()) do
                if part:IsA("BasePart") then part.Reflectance = GUN_REFLECTANCE end
            end
        end
        
        local function hookContainer(container)
            for _, child in ipairs(container:GetChildren()) do applyGunChrome(child) end
            Connections.GunAdded = container.ChildAdded:Connect(applyGunChrome)
        end
        
        task.spawn(function()
            hookContainer(player:WaitForChild("Backpack"))
            if player.Character then hookContainer(player.Character) end
            Connections.CharAdded = player.CharacterAdded:Connect(hookContainer)
        end)
    else
        if Connections.ChromeAdded then Connections.ChromeAdded:Disconnect() end
        if Connections.GunAdded then Connections.GunAdded:Disconnect() end
        if Connections.CharAdded then Connections.CharAdded:Disconnect() end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") then obj.Reflectance = 0 end
        end
    end
end

local function ApplyClaudeLoop(state)
    if state then
        local cc = Lighting:FindFirstChild("RivalsStyleCC") or Instance.new("ColorCorrectionEffect")
        cc.Name = "RivalsStyleCC"
        cc.Contrast = 0.1
        cc.Saturation = 0.05
        cc.Parent = Lighting
        Instances.ClaudeCC = cc

        local bloom = Lighting:FindFirstChild("RivalsStyleBloom") or Instance.new("BloomEffect")
        bloom.Name = "RivalsStyleBloom"
        bloom.Intensity = 0.4
        bloom.Size = 24
        bloom.Threshold = 1.5
        bloom.Parent = Lighting
        Instances.ClaudeBloom = bloom

        local dof = Lighting:FindFirstChild("RivalsStyleDOF") or Instance.new("DepthOfFieldEffect")
        dof.Name = "RivalsStyleDOF"
        dof.FarIntensity = 0.2
        dof.FocusDistance = 50
        dof.InFocusRadius = 30
        dof.NearIntensity = 0
        dof.Parent = Lighting
        Instances.ClaudeDOF = dof

        local DAY_LENGTH_SECONDS = 480
        local presets = {
            {time = 6,  ambient = Color3.fromRGB(75, 70, 65),  outdoorAmbient = Color3.fromRGB(100, 95, 88),  tint = Color3.fromRGB(255, 245, 235), brightness = 2},
            {time = 12, ambient = Color3.fromRGB(70, 70, 70),  outdoorAmbient = Color3.fromRGB(95, 95, 95),   tint = Color3.fromRGB(255, 255, 255), brightness = 2.2},
            {time = 18, ambient = Color3.fromRGB(68, 60, 55),  outdoorAmbient = Color3.fromRGB(90, 78, 68),   tint = Color3.fromRGB(255, 225, 200), brightness = 1.8},
            {time = 0,  ambient = Color3.fromRGB(85, 85, 100), outdoorAmbient = Color3.fromRGB(100, 100, 120), tint = Color3.fromRGB(210, 215, 230), brightness = 1.6},
        }

        local function lerpColor3(c1, c2, alpha)
            return Color3.new(c1.R + (c2.R - c1.R) * alpha, c1.G + (c2.G - c1.G) * alpha, c1.B + (c2.B - c1.B) * alpha)
        end

        local function getPresetBlend(clockTime)
            for i = 1, #presets do
                local current = presets[i]
                local next_ = presets[i + 1] or presets[1]
                local nextTime = next_.time
                if nextTime < current.time then nextTime = nextTime + 24 end
                local t = clockTime
                if t < current.time then t = t + 24 end
                if t >= current.time and t <= nextTime then
                    local alpha = (t - current.time) / (nextTime - current.time)
                    return current, next_, alpha
                end
            end
            return presets[1], presets[1], 0
        end

        Lighting.ClockTime = 12
        Connections.TimeLoop = RunService.Heartbeat:Connect(function(dt)
            Lighting.ClockTime = (Lighting.ClockTime + (24 / DAY_LENGTH_SECONDS) * dt) % 24
            local current, next_, alpha = getPresetBlend(Lighting.ClockTime)

            Lighting.Ambient = lerpColor3(current.ambient, next_.ambient, alpha)
            Lighting.OutdoorAmbient = lerpColor3(current.outdoorAmbient, next_.outdoorAmbient, alpha)
            Lighting.Brightness = current.brightness + (next_.brightness - current.brightness) * alpha
            if cc then
                cc.TintColor = lerpColor3(current.tint, next_.tint, alpha)
            end
        end)
    else
        if Connections.TimeLoop then Connections.TimeLoop:Disconnect() end
        if Instances.ClaudeCC then Instances.ClaudeCC:Destroy() end
        if Instances.ClaudeBloom then Instances.ClaudeBloom:Destroy() end
        if Instances.ClaudeDOF then Instances.ClaudeDOF:Destroy() end
        Lighting.Ambient = Color3.fromRGB(128, 128, 128)
        Lighting.OutdoorAmbient = Color3.fromRGB(128, 128, 128)
        Lighting.Brightness = 2
    end
end

--================================================
-- 🔒 [Gemini Special] ❄️ 무적 보증 순정 텍스처 눈 시스템 이식
--================================================
local function ApplyClaudeSnow(state)
    if state then
        if Instances.SnowPart then Instances.SnowPart:Destroy() end
        if Connections.SnowFollow then Connections.SnowFollow:Disconnect() end

        local snowPart = Instance.new("Part")
        snowPart.Name = "OmniSnowPart"
        snowPart.Size = Vector3.new(160, 1, 160)
        snowPart.Anchored = true
        snowPart.CanCollide = false
        snowPart.CanQuery = false
        snowPart.Transparency = 1
        snowPart.Parent = workspace
        Instances.SnowPart = snowPart

        local emitter = Instance.new("ParticleEmitter")
        emitter.Name = "RealisticSnow"
        
        -- 절대 막히지 않는 로블록스 순정 원형 파티클 텍스처로 우회 대체
        emitter.Texture = "rbxassetid://258121975" 
        
        emitter.Color = ColorSequence.new(Color3.fromRGB(255, 255, 255))
        emitter.Size = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0.4),
            NumberSequenceKeypoint.new(0.5, 0.5),
            NumberSequenceKeypoint.new(1, 0.3),
        })
        emitter.Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0.2),
            NumberSequenceKeypoint.new(0.85, 0.2),
            NumberSequenceKeypoint.new(1, 1),
        })
        emitter.Lifetime = NumberRange.new(3, 5)
        emitter.Rate = 280 -- 눈발 밀도를 쪼금 더 늘려서 더 펑펑 내리게 조정
        emitter.Speed = NumberRange.new(10, 16)
        emitter.SpreadAngle = Vector2.new(25, 25)
        emitter.RotSpeed = NumberRange.new(-40, 40)
        emitter.Rotation = NumberRange.new(0, 360)
        emitter.Acceleration = Vector3.new(-1, -18, 0)
        emitter.Drag = 0.8
        
        -- 어두운 맵에서도 스스로 하얗게 빛나며 눈부시게 내리도록 자체 발광 속성 강화
        emitter.LightEmission = 0.85
        emitter.LightInfluence = 0
        
        emitter.EmissionDirection = Enum.NormalId.Bottom
        emitter.Enabled = true
        emitter.Parent = snowPart

        Connections.SnowFollow = RunService.RenderStepped:Connect(function()
            local camera = workspace.CurrentCamera
            if camera and snowPart then
                -- 카메라 머리 위 28포인트 허공에 정확하게 유지
                snowPart.CFrame = CFrame.new(camera.CFrame.Position + Vector3.new(0, 28, 0))
            end
        end)
    else
        if Connections.SnowFollow then 
            Connections.SnowFollow:Disconnect() 
            Connections.SnowFollow = nil
        end
        if Instances.SnowPart then 
            Instances.SnowPart:Destroy() 
            Instances.SnowPart = nil
        end
    end
end

--================================================
-- 3. [GPT] 🌫️ 대기 안개 효과
--================================================
local function ApplyGPTAtmosphere(state)
    if state then
        local old = Lighting:FindFirstChildOfClass("Atmosphere")
        if old then old:Destroy() end

        local atmosphere = Instance.new("Atmosphere")
        atmosphere.Name = "GPTAtmosphere"
        atmosphere.Density = 0.55
        atmosphere.Offset = 0.2
        atmosphere.Color = Color3.fromRGB(210, 210, 220)
        atmosphere.Decay = Color3.fromRGB(120, 120, 130)
        atmosphere.Glare = 0
        atmosphere.Haze = 4
        atmosphere.Parent = Lighting
        Instances.GPTAtmosphere = atmosphere

        Lighting.FogColor = Color3.fromRGB(200, 200, 210)
        Lighting.FogStart = 50
        Lighting.FogEnd = 300
    else
        if Instances.GPTAtmosphere then
            Instances.GPTAtmosphere:Destroy()
            Instances.GPTAtmosphere = nil
        end
        Lighting.FogStart = 0
        Lighting.FogEnd = 100000
    end
end

--================================================
-- 4. 🎛️ 최후의 보루: UI 강제 로드 프로세스 (DisplayOrder 완전 보호)
--================================================
local function CreateAndLoadUI()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "AIVisualToolkit_Final_v3"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.DisplayOrder = 999999

    local success, _ = pcall(function()
        ScreenGui.Parent = CoreGui
    end)

    if not success or not ScreenGui.Parent then
        ScreenGui.Parent = player:WaitForChild("PlayerGui")
    end

    -- 메인 프레임
    local Frame = Instance.new("Frame")
    Frame.Size = UDim2.new(0, 320, 0, 420)
    Frame.Position = UDim2.new(0.5, -160, 0.4, -210)
    Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    Frame.BorderSizePixel = 0
    Frame.Active = true
    Frame.Draggable = true
    Frame.Parent = ScreenGui

    local UICorner = Instance.new("UICorner")
    UICorner.CornerRadius = UDim.new(0, 10)
    UICorner.Parent = Frame

    local UIStroke = Instance.new("UIStroke")
    UIStroke.Color = Color3.fromRGB(50, 50, 60)
    UIStroke.Thickness = 2
    UIStroke.Parent = Frame

    -- 제목 바
    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(0.8, 0, 0, 45)
    Title.Position = UDim2.new(0.05, 0, 0, 0)
    Title.BackgroundTransparency = 1
    Title.Text = "🔮 AI Visual Engine"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 18
    Title.Font = Enum.Font.GothamBold
    Title.TextXAlignment = Enum.TextXAlignment.Left
    Title.Parent = Frame

    -- 닫기 (X) 버튼
    local CloseButton = Instance.new("TextButton")
    CloseButton.Size = UDim2.new(0, 30, 0, 30)
    CloseButton.Position = UDim2.new(1, -40, 0, 7)
    CloseButton.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
    CloseButton.Text = "✕"
    CloseButton.TextColor3 = Color3.fromRGB(255, 100, 100)
    CloseButton.TextSize = 14
    CloseButton.Font = Enum.Font.GothamBold
    CloseButton.Parent = Frame

    local CBCorner = Instance.new("UICorner")
    CBCorner.CornerRadius = UDim.new(0, 6)
    CBCorner.Parent = CloseButton

    local CBStroke = Instance.new("UIStroke")
    CBStroke.Color = Color3.fromRGB(60, 60, 70)
    CBStroke.Thickness = 1
    CBStroke.Parent = CloseButton

    -- 왼쪽 상단 열기 (O) 버튼 (기본 비활성화)
    local OpenButton = Instance.new("TextButton")
    OpenButton.Size = UDim2.new(0, 65, 0, 30)
    OpenButton.Position = UDim2.new(0, 10, 0, 10)
    OpenButton.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    OpenButton.Text = "🔮 열기"
    OpenButton.TextColor3 = Color3.fromRGB(120, 160, 255)
    OpenButton.TextSize = 13
    OpenButton.Font = Enum.Font.GothamBold
    OpenButton.Visible = false
    OpenButton.Parent = ScreenGui

    local OBCorner = Instance.new("UICorner")
    OBCorner.CornerRadius = UDim.new(0, 6)
    OBCorner.Parent = OpenButton

    local OBStroke = Instance.new("UIStroke")
    OBStroke.Color = Color3.fromRGB(50, 50, 60)
    OBStroke.Thickness = 1.5
    OBStroke.Parent = OpenButton

    -- 열기 / 닫기 기능 연동
    CloseButton.MouseButton1Click:Connect(function()
        Frame.Visible = false
        OpenButton.Visible = true
    end)

    OpenButton.MouseButton1Click:Connect(function()
        Frame.Visible = true
        OpenButton.Visible = false
    end)

    local Divider = Instance.new("Frame")
    Divider.Size = UDim2.new(0.9, 0, 0, 1)
    Divider.Position = UDim2.new(0.05, 0, 0, 45)
    Divider.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    Divider.BorderSizePixel = 0
    Divider.Parent = Frame

    -- 스크롤 컨테이너
    local Scroll = Instance.new("ScrollingFrame")
    Scroll.Size = UDim2.new(0.92, 0, 0, 340)
    Scroll.Position = UDim2.new(0.04, 0, 0, 55)
    Scroll.BackgroundTransparency = 1
    Scroll.BorderSizePixel = 0
    Scroll.ScrollBarThickness = 3
    Scroll.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 120)
    Scroll.CanvasSize = UDim2.new(0, 0, 0, 380)
    Scroll.Parent = Frame

    local UIListLayout = Instance.new("UIListLayout")
    UIListLayout.Padding = UDim.new(0, 12)
    UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    UIListLayout.Parent = Scroll

    -- 토글 버튼 생성 템플릿 함수
    local function CreateToggleButton(name, text, onClick)
        local ButtonFrame = Instance.new("Frame")
        ButtonFrame.Size = UDim2.new(0.95, 0, 0, 45)
        ButtonFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
        ButtonFrame.BorderSizePixel = 0
        ButtonFrame.Parent = Scroll

        local BCorn = Instance.new("UICorner")
        BCorn.CornerRadius = UDim.new(0, 8)
        BCorn.Parent = ButtonFrame

        local BStroke = Instance.new("UIStroke")
        BStroke.Color = Color3.fromRGB(45, 45, 55)
        BStroke.Thickness = 1
        BStroke.Parent = ButtonFrame

        local Label = Instance.new("TextLabel")
        Label.Size = UDim2.new(0.7, 0, 1, 0)
        Label.Position = UDim2.new(0.05, 0, 0, 0)
        Label.BackgroundTransparency = 1
        Label.Text = text
        Label.TextColor3 = Color3.fromRGB(200, 200, 200)
        Label.TextSize = 13
        Label.Font = Enum.Font.GothamSemibold
        Label.TextXAlignment = Enum.TextXAlignment.Left
        Label.Parent = ButtonFrame

        local Toggle = Instance.new("TextButton")
        Toggle.Size = UDim2.new(0, 50, 0, 25)
        Toggle.Position = UDim2.new(0.95, -55, 0.5, -12.5)
        Toggle.BackgroundColor3 = Color3.fromRGB(15, 15, 18)
        Toggle.Text = ""
        Toggle.Parent = ButtonFrame

        local TCorner = Instance.new("UICorner")
        TCorner.CornerRadius = UDim.new(1, 0)
        TCorner.Parent = Toggle

        local Indicator = Instance.new("Frame")
        Indicator.Size = UDim2.new(0, 19, 0, 19)
        Indicator.Position = UDim2.new(0, 3, 0.5, -9.5)
        Indicator.BackgroundColor3 = Color3.fromRGB(120, 120, 120)
        Indicator.BorderSizePixel = 0
        Indicator.Parent = Toggle

        local ICorn = Instance.new("UICorner")
        ICorn.CornerRadius = UDim.new(1, 0)
        ICorn.Parent = Indicator

        local active = false

        Toggle.MouseButton1Click:Connect(function()
            active = not active
            States[name] = active
            onClick(active)

            if active then
                TweenService:Create(Toggle, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(50, 100, 255)}):Play()
                TweenService:Create(Indicator, TweenInfo.new(0.2), {Position = UDim2.new(1, -22, 0.5, -9.5), BackgroundColor3 = Color3.fromRGB(255, 255, 255)}):Play()
            else
                TweenService:Create(Toggle, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(15, 15, 18)}):Play()
                TweenService:Create(Indicator, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0.5, -9.5), BackgroundColor3 = Color3.fromRGB(120, 120, 120)}):Play()
            end
        end)
    end

    --================================================
    -- 토글 버튼 라인업 생성
    --================================================
    CreateToggleButton("GrokSkybox", "🌌 [Grok] Real Space 스카이박스", ApplyGrokSkybox)
    CreateToggleButton("ClaudeShadow", "👤 [Claude] Future 그림자 효과", ApplyClaudeShadow)
    CreateToggleButton("ClaudeChrome", "✨ [Claude] 월드 & 장비 크롬 반사", ApplyClaudeChrome)
    CreateToggleButton("ClaudeLoop", "⏰ [Claude] 시간 루프 & 이펙트 필터", ApplyClaudeLoop)
    CreateToggleButton("ClaudeSnow", "❄️ [Claude] 극사실주의 눈 내리기", ApplyClaudeSnow)
    CreateToggleButton("GPTAtmosphere", "🌫️ [GPT] 몽환적인 대기 안개 효과", ApplyGPTAtmosphere)

    print("🚀 [Cosmic Winter UI] 우회 탑재 및 로드 완료!")
end

-- UI 빌드 실행
local uiSuccess, uiError = pcall(CreateAndLoadUI)
if not uiSuccess then
    warn("🚨 UI 로드에 치명적인 실패 발생! 에러 내용: " .. tostring(uiError))
end

