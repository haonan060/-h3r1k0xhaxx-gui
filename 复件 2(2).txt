local Players = game:GetService("Players")
local plr = Players.LocalPlayer
local pg = plr:WaitForChild("PlayerGui")
local root = (gethui and gethui()) or pg
local snds = game:GetService("SoundService")
for _, n in ipairs({"h3r1k0xhaxx's GUI"}) do
    local g = root:FindFirstChild(n) or pg:FindFirstChild(n)
    if g then g:Destroy() end
end
for _, n in ipairs({"h3r1k0x_FaceJump", "h3r1k0xFaceOverlay", "h3r1k0xHint", "h3r1k0xMessage", "h3r1k0x_AntiExit"}) do
    local d = pg:FindFirstChild(n) or root:FindFirstChild(n)
    if d then d:Destroy() end
end
for _, n in ipairs({"h3r1k0xMusic6129291390", "h3r1k0xAntiMusic"}) do
    local sd = snds:FindFirstChild(n)
    if sd then sd:Destroy() end
end
for _, v in ipairs(workspace:GetDescendants()) do
    if v.Name == "h3r1k0xFace" or v.Name == "h3r1k0xParticleAtt" or v.Name == "h3r1k0xParticles" then
        pcall(function() v:Destroy() end)
    end
end

local gui = Instance.new("ScreenGui")
gui.Name = "h3r1k0xhaxx's GUI"
gui.Parent = root
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local frame = Instance.new("Frame")
frame.Name = "Frame"
frame.Parent = gui
frame.Active = true
frame.BackgroundColor3 = Color3.fromRGB(27, 27, 27)
frame.BorderColor3 = Color3.fromRGB(93, 0, 173)
frame.BorderSizePixel = 5
frame.BorderMode = Enum.BorderMode.Middle
frame.Position = UDim2.new(0.5, -110, 0.5, -150)
frame.Size = UDim2.new(0, 220, 0, 300)
frame.ClipsDescendants = true

local title = Instance.new("TextLabel")
title.Name = "BigTitle"
title.Parent = frame
title.BackgroundTransparency = 1
title.BorderSizePixel = 0
title.Position = UDim2.new(0, 10, 0, 4)
title.Size = UDim2.new(0, 200, 0, 94)
title.FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json", Enum.FontWeight.Regular, Enum.FontStyle.Normal)
title.Text = "h3r1k0xhaxx's GUI"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.TextWrapped = true

local funcs = Instance.new("ScrollingFrame")
funcs.Name = "Functions"
funcs.Parent = frame
funcs.Active = true
funcs.BackgroundTransparency = 1
funcs.BorderSizePixel = 0
funcs.Position = UDim2.new(0, 8, 0, 100)
funcs.Size = UDim2.new(0, 204, 0, 192)
funcs.CanvasSize = UDim2.new(0, 0, 0, 608)
funcs.ScrollingEnabled = true
funcs.ScrollingDirection = Enum.ScrollingDirection.Y
funcs.ScrollBarThickness = 4
funcs.ScrollBarImageColor3 = Color3.fromRGB(93, 0, 173)
funcs.ClipsDescendants = true
funcs.ElasticBehavior = Enum.ElasticBehavior.Never

local skyId = "rbxassetid://124238502654403"
local buildId = "rbxassetid://104910246928231"
local particleId = "rbxassetid://119890417533796"
local screamId = "rbxassetid://6129291390"
local faceIds = {
    "rbxassetid://96408142588033",
    "rbxassetid://124848903020766",
    "rbxassetid://125186210919807",
}
local oldSky = "rbxassetid://135647542534697"
local oldBuild = "rbxassetid://99242940620598"
local oldParticle = "rbxassetid://79746152534141"
local oldFace1 = "rbxassetid://108316583469993"
for _, v in ipairs(workspace:GetDescendants()) do
    if v:IsA("ParticleEmitter") and v.Texture == oldParticle then pcall(function() v.Texture = particleId end) end
    if v:IsA("Texture") or v:IsA("Decal") then
        local t = v.Texture
        if t == oldBuild then pcall(function() v.Texture = buildId end) end
        if t == oldFace1 then pcall(function() v.Texture = faceIds[1] end) end
    end
end
for _, v in ipairs(game:GetService("Lighting"):GetChildren()) do
    if v:IsA("Sky") then
        for _, prop in ipairs({"SkyboxBk", "SkyboxDn", "SkyboxFt", "SkyboxLf", "SkyboxRt", "SkyboxUp"}) do
            if v[prop] == oldSky then pcall(function() v[prop] = skyId end) end
        end
    end
end

local function inCharacter(v)
    for _, p in ipairs(Players:GetPlayers()) do
        local c = p.Character
        if c and (v == c or v:IsDescendantOf(c)) then return true end
    end
    local a = v
    while a and a ~= workspace do
        if a:IsA("Model") and a:FindFirstChildOfClass("Humanoid") then return true end
        a = a.Parent
    end
    return false
end

local function applySky()
    local lighting = game:GetService("Lighting")
    local skies = {}
    for _, v in ipairs(lighting:GetChildren()) do
        if v:IsA("Sky") then table.insert(skies, v) end
    end
    if #skies == 0 then
        local s = Instance.new("Sky")
        s.Parent = lighting
        table.insert(skies, s)
    end
    for _, s in ipairs(skies) do
        for _, prop in ipairs({"SkyboxBk", "SkyboxDn", "SkyboxFt", "SkyboxLf", "SkyboxRt", "SkyboxUp"}) do
            s[prop] = skyId
        end
    end
end

local function applyBuildTexture()
    local parts = {}
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") and not inCharacter(v) and v.Transparency < 1 then
            table.insert(parts, v)
            for _, c in ipairs(v:GetChildren()) do
                if c:IsA("Texture") or c:IsA("Decal") then
                    pcall(function() c.Texture = buildId end)
                end
            end
        end
    end
    for _, v in ipairs(parts) do
        local have = {}
        for _, c in ipairs(v:GetChildren()) do
            if c:IsA("Texture") and c.Name == "h3r1k0xBuild" then have[c.Face] = c end
        end
        for _, face in ipairs({Enum.NormalId.Front, Enum.NormalId.Back, Enum.NormalId.Left, Enum.NormalId.Right, Enum.NormalId.Top, Enum.NormalId.Bottom}) do
            local t = have[face]
            if not t then
                t = Instance.new("Texture")
                t.Name = "h3r1k0xBuild"
                t.Face = face
                t.StudsPerTileU = 10
                t.StudsPerTileV = 10
                t.Parent = v
            end
            t.Texture = buildId
        end
    end
end

local hintObj, msgObj
local bcMsg, bcHint

local function showHint(text)
    if hintObj then hintObj:Destroy() end
    hintObj = Instance.new("Hint")
    hintObj.Name = "h3r1k0xHint"
    hintObj.Text = text
    hintObj.Parent = pg
    local h = hintObj
    task.delay(15, function()
        if hintObj == h then
            h:Destroy()
            hintObj = nil
        end
    end)
end

local function showMessage()
    local text = "omg h3r1k0xhaxx"
    if bcMsg then bcMsg:Destroy() end
    if bcHint then bcHint:Destroy() end
    if msgObj then msgObj:Destroy() msgObj = nil end
    if hintObj then hintObj:Destroy() hintObj = nil end
    bcMsg = Instance.new("Message")
    bcMsg.Name = "NativeFullBroadcast"
    bcMsg.Text = text
    bcMsg.Parent = pg
    bcHint = Instance.new("Hint")
    bcHint.Name = "NativeTopBroadcast"
    bcHint.Text = text
    bcHint.Parent = pg
    local m, h = bcMsg, bcHint
    task.delay(15, function()
        if bcMsg == m then
            m:Destroy()
            bcMsg = nil
        end
        if bcHint == h then
            h:Destroy()
            bcHint = nil
        end
    end)
end

local function allHeads()
    local set, list = {}, {}
    local function add(m)
        if not m or set[m] then return end
        local h = m:FindFirstChild("Head")
        if h and h:IsA("BasePart") then
            set[m] = true
            table.insert(list, h)
        end
    end
    for _, p in ipairs(Players:GetPlayers()) do add(p.Character) end
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("Model") and v:FindFirstChildOfClass("Humanoid") then add(v) end
    end
    return list
end

local faceCoverToken = 0
local faceCoverOn = false

local function clearFaceCover()
    faceCoverOn = false
    faceCoverToken = faceCoverToken + 1
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("Decal") and v.Name == "h3r1k0xFace" then v:Destroy() end
    end
end

local function startFaceCover(fixedId)
    clearFaceCover()
    faceCoverOn = true
    faceCoverToken = faceCoverToken + 1
    local tok = faceCoverToken
    task.spawn(function()
        local i = 1
        while faceCoverOn and faceCoverToken == tok do
            local id = fixedId or faceIds[i]
            for _, head in ipairs(allHeads()) do
                if head and head.Parent then
                    local d = head:FindFirstChild("h3r1k0xFace")
                    if not d then
                        d = Instance.new("Decal")
                        d.Name = "h3r1k0xFace"
                        d.Face = Enum.NormalId.Front
                        d.ZIndex = 10
                        d.Parent = head
                    end
                    d.Texture = id
                end
            end
            i = i % #faceIds + 1
            task.wait(0.5)
        end
    end)
end

local overlayGui, overlayImg, overlayToken = nil, nil, 0

local function clearFaceOverlay()
    overlayToken = overlayToken + 1
    if overlayGui then
        overlayGui:Destroy()
        overlayGui = nil
    end
    overlayImg = nil
end

local function startFaceOverlay(dur, fixedId)
    clearFaceOverlay()
    overlayToken = overlayToken + 1
    local tok = overlayToken
    overlayGui = Instance.new("ScreenGui")
    overlayGui.Name = "h3r1k0xFaceOverlay"
    overlayGui.Parent = root
    overlayGui.ResetOnSpawn = false
    overlayGui.IgnoreGuiInset = true
    overlayGui.DisplayOrder = 2000
    overlayImg = Instance.new("ImageLabel")
    overlayImg.Name = "Face"
    overlayImg.Parent = overlayGui
    overlayImg.AnchorPoint = Vector2.new(0.5, 0.5)
    overlayImg.Position = UDim2.new(0.5, 0, 0.5, 0)
    overlayImg.Size = UDim2.new(1.08, 0, 1.08, 0)
    overlayImg.BackgroundTransparency = 1
    overlayImg.BorderSizePixel = 0
    overlayImg.ScaleType = Enum.ScaleType.Crop
    overlayImg.Image = fixedId or faceIds[1]
    task.spawn(function()
        local i = 1
        local untilTime = os.clock() + dur
        while overlayToken == tok and os.clock() < untilTime do
            if overlayImg and overlayImg.Parent then overlayImg.Image = fixedId or faceIds[i] end
            i = i % #faceIds + 1
            task.wait(0.12)
        end
        if overlayToken == tok then clearFaceOverlay() end
    end)
end

local particleToken = 0
local particleAtt = nil
local particleOn = false
local particleConns = {}

local function disconnectParticleConns()
    for _, c in ipairs(particleConns) do pcall(function() c:Disconnect() end) end
    particleConns = {}
end

local function clearParticles()
    particleOn = false
    particleToken = particleToken + 1
    disconnectParticleConns()
    for _, v in ipairs(workspace:GetDescendants()) do
        if v.Name == "h3r1k0xParticleAtt" or v.Name == "h3r1k0xParticles" then
            pcall(function() v:Destroy() end)
        end
    end
    particleAtt = nil
end

local function attachParticles()
    local char = plr.Character
    local hrp = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso"))
    if not hrp then return end
    if particleAtt and particleAtt.Parent == hrp then return end
    if particleAtt then particleAtt:Destroy() particleAtt = nil end
    particleAtt = Instance.new("Attachment")
    particleAtt.Name = "h3r1k0xParticleAtt"
    particleAtt.Parent = hrp
    local pe = Instance.new("ParticleEmitter")
    pe.Name = "h3r1k0xParticles"
    pe.Texture = particleId
    pe.Rate = 35
    pe.Lifetime = NumberRange.new(1, 2)
    pe.Speed = NumberRange.new(6, 12)
    pe.SpreadAngle = Vector2.new(180, 180)
    pe.Size = NumberSequence.new({NumberSequenceKeypoint.new(0, 3), NumberSequenceKeypoint.new(1, 0)})
    pe.Rotation = NumberRange.new(0, 360)
    pe.RotSpeed = NumberRange.new(-120, 120)
    pe.LightEmission = 1
    pe.Parent = particleAtt
end

local function paintEmitters()
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") then pcall(function() v.Texture = particleId end) end
    end
end

local function startParticles()
    clearParticles()
    particleOn = true
    particleToken = particleToken + 1
    local tok = particleToken
    paintEmitters()
    attachParticles()
    table.insert(particleConns, workspace.DescendantAdded:Connect(function(v)
        if particleOn and v:IsA("ParticleEmitter") then
            task.defer(function() if particleOn and v.Parent then pcall(function() v.Texture = particleId end) end end)
        end
    end))
    table.insert(particleConns, plr.CharacterAdded:Connect(function()
        task.wait(0.5)
        if particleOn then attachParticles() end
    end))
    task.spawn(function()
        while particleOn and particleToken == tok do
            attachParticles()
            paintEmitters()
            task.wait(2)
        end
    end)
end

local screamSound = nil

local function stopScream()
    if screamSound then
        screamSound:Destroy()
        screamSound = nil
    end
end

local function playScream(dur)
    stopScream()
    screamSound = Instance.new("Sound")
    screamSound.Name = "h3r1k0xMusic6129291390"
    screamSound.SoundId = screamId
    screamSound.Volume = 10
    screamSound.Looped = true
    screamSound.Parent = snds
    screamSound:Play()
    local s = screamSound
    task.delay(dur, function()
        if screamSound == s then
            s:Destroy()
            screamSound = nil
        end
    end)
end

local function faceJump(n)
    local id = faceIds[n] or faceIds[1]
    applyBuildTexture()
    startFaceOverlay(15, id)
    startFaceCover(id)
    startParticles()
    playScream(15)
end

local antiImage = faceIds[1]
local antiAlive = true
local antiBusy = false
local antiGui, antiSound
local antiHooked = setmetatable({}, {__mode = "k"})
local TeleportService = game:GetService("TeleportService")

local function stopAntiFx()
    if antiGui then antiGui:Destroy() antiGui = nil end
    if antiSound then antiSound:Destroy() antiSound = nil end
end

local function showAntiExitFx()
    stopAntiFx()
    antiGui = Instance.new("ScreenGui")
    antiGui.Name = "h3r1k0x_AntiExit"
    antiGui.Parent = root
    antiGui.ResetOnSpawn = false
    antiGui.IgnoreGuiInset = true
    antiGui.DisplayOrder = 2500
    local img = Instance.new("ImageLabel")
    img.Name = "AntiExitImage"
    img.Parent = antiGui
    img.Size = UDim2.new(1, 0, 1, 0)
    img.BackgroundTransparency = 1
    img.BorderSizePixel = 0
    img.ScaleType = Enum.ScaleType.Crop
    img.Image = antiImage
    antiSound = Instance.new("Sound")
    antiSound.Name = "h3r1k0xAntiMusic"
    antiSound.SoundId = screamId
    antiSound.Volume = 10
    antiSound.Looped = true
    antiSound.Parent = snds
    antiSound:Play()
    local g, sd = antiGui, antiSound
    task.delay(15, function()
        if antiGui == g then g:Destroy() antiGui = nil end
        if antiSound == sd then sd:Destroy() antiSound = nil end
    end)
end

local function rejoinSameServer()
    local ok = pcall(function()
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, plr)
    end)
    if not ok then
        pcall(function() TeleportService:Teleport(game.PlaceId, plr) end)
    end
end

local function triggerAntiExit()
    if antiBusy then return end
    antiBusy = true
    showAntiExitFx()
    task.delay(0.6, function()
        rejoinSameServer()
        task.wait(8)
        antiBusy = false
    end)
end

local function isLeaveControl(v)
    if not (v:IsA("TextButton") or v:IsA("ImageButton")) then return false end
    local txt = ""
    pcall(function() txt = tostring(v.Text) end)
    local s = string.lower(tostring(v.Name) .. " " .. txt)
    return string.find(s, "leave", 1, true) or string.find(s, "exit", 1, true) or string.find(s, "quit", 1, true)
        or string.find(s, "disconnect", 1, true) or string.find(s, "离开", 1, true) or string.find(s, "退出", 1, true)
        or string.find(s, "断开连接", 1, true)
end

local function hookLeaveButton(btn)
    if antiHooked[btn] then return end
    antiHooked[btn] = true
    for _, sig in ipairs({btn.Activated, btn.MouseButton1Click, btn.MouseButton1Down, btn.TouchTap}) do
        local ok, conns = pcall(getconnections, sig)
        if ok and conns then
            for _, c in ipairs(conns) do
                pcall(function() c:Disable() end)
                pcall(function() c:Disconnect() end)
            end
        end
    end
    for _, sig in ipairs({btn.Activated, btn.MouseButton1Click, btn.TouchTap}) do
        pcall(function()
            sig:Connect(function() triggerAntiExit() end)
        end)
    end
end

local function scanLeaveButtons()
    pcall(function()
        local cg = game:GetService("CoreGui")
        for _, v in ipairs(cg:GetDescendants()) do
            if not antiHooked[v] and isLeaveControl(v) then
                hookLeaveButton(v)
            end
        end
    end)
end

scanLeaveButtons()
task.spawn(function()
    while antiAlive do
        scanLeaveButtons()
        task.wait(0.25)
    end
end)

local menuToken = 0
local menuConn = game:GetService("GuiService").MenuOpened:Connect(function()
    menuToken = menuToken + 1
    local tok = menuToken
    task.spawn(function()
        local untilTime = os.clock() + 3
        while antiAlive and menuToken == tok and os.clock() < untilTime do
            scanLeaveButtons()
            task.wait(0.05)
        end
    end)
end)

local tpConn = plr.OnTeleport:Connect(function(state)
    if state == Enum.TeleportState.Started and not antiBusy then
        triggerAntiExit()
    end
end)

local function antiCleanup()
    antiAlive = false
    stopAntiFx()
    pcall(function() menuConn:Disconnect() end)
    pcall(function() tpConn:Disconnect() end)
end

local curTrack, trackPaused, pauseBtn = nil, false, nil

local function stopTrack()
    if curTrack then curTrack:Destroy() curTrack = nil end
    trackPaused = false
    if pauseBtn then pauseBtn.Text = "pause" end
end

local function playTrack(id)
    stopTrack()
    curTrack = Instance.new("Sound")
    curTrack.Name = "h3r1k0xMusicTrack"
    curTrack.SoundId = id
    curTrack.Volume = 5
    curTrack.Looped = true
    curTrack.Parent = snds
    curTrack:Play()
end

local function togglePauseTrack()
    if not curTrack then return end
    if trackPaused then
        curTrack:Resume()
        trackPaused = false
        if pauseBtn then pauseBtn.Text = "pause" end
    else
        curTrack:Pause()
        trackPaused = true
        if pauseBtn then pauseBtn.Text = "resume" end
    end
end

local baseColor = Color3.fromRGB(0, 0, 0)
local downColor = Color3.fromRGB(93, 0, 173)
local UIS = game:GetService("UserInputService")
local dragType, dragStart, frameStart, dragMoved

local function startDrag(input)
    local t = input.UserInputType
    if t ~= Enum.UserInputType.MouseButton1 and t ~= Enum.UserInputType.Touch then return end
    if dragType then return end
    local p, fa, fs = input.Position, funcs.AbsolutePosition, funcs.AbsoluteSize
    if p.X >= fa.X and p.X <= fa.X + fs.X and p.Y >= fa.Y and p.Y <= fa.Y + fs.Y then return end
    dragType, dragStart, frameStart, dragMoved = t, input.Position, frame.Position, false
end

local function dragMove(input)
    if not dragType or input.UserInputType ~= dragType then return end
    local dx, dy = input.Position.X - dragStart.X, input.Position.Y - dragStart.Y
    if not dragMoved and math.abs(dx) + math.abs(dy) > 6 then dragMoved = true end
    if dragMoved then
        frame.Position = UDim2.new(frameStart.X.Scale, frameStart.X.Offset + dx, frameStart.Y.Scale, frameStart.Y.Offset + dy)
    end
end

local function endDrag(input)
    if dragType and input.UserInputType == dragType then dragType = nil end
end

frame.InputBegan:Connect(startDrag)
title.InputBegan:Connect(startDrag)
local conn1 = UIS.InputChanged:Connect(dragMove)
local conn2 = UIS.InputEnded:Connect(endDrag)
gui.Destroying:Connect(function()
    conn1:Disconnect()
    conn2:Disconnect()
    clearFaceOverlay()
    clearFaceCover()
    clearParticles()
    stopScream()
    stopTrack()
    if hintObj then hintObj:Destroy() end
    if msgObj then msgObj:Destroy() end
    antiCleanup()
end)

local fontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json", Enum.FontWeight.Regular, Enum.FontStyle.Normal)

local function makeButton(label, order, callback)
    local b = Instance.new("TextButton")
    b.Name = label
    b.Parent = funcs
    b.BackgroundColor3 = baseColor
    b.BorderColor3 = Color3.fromRGB(93, 0, 173)
    b.BorderSizePixel = 1
    b.Position = UDim2.new(0, 4, 0, 4 + (order - 1) * 38)
    b.Size = UDim2.new(0, 196, 0, 30)
    b.FontFace = fontFace
    b.TextScaled = true
    b.TextWrapped = true
    b.Text = label
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.AutoButtonColor = false
    b.Active = false
    b.Selectable = false
    local pressType, startPos, moved
    b.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            pressType, startPos, moved = input.UserInputType, input.Position, false
            b.BackgroundColor3 = downColor
        end
    end)
    b.InputChanged:Connect(function(input)
        if pressType and input.UserInputType == pressType and (input.Position - startPos).Magnitude > 8 then
            moved = true
        end
    end)
    b.InputEnded:Connect(function(input)
        if pressType and input.UserInputType == pressType then
            b.BackgroundColor3 = baseColor
            if not moved then callback() end
            pressType = nil
        end
    end)
    return b
end

makeButton("sky", 1, applySky)
makeButton("sky2", 2, applySky)
makeButton("hint", 3, function() showHint("h3r1k0xhaxx fuck this game") end)
makeButton("hint2", 4, function() showHint("h3r1k0xhaxx on here") end)
makeButton("hint3", 5, function() showHint("加入QQ群聊1098815286获取同款脚本") end)
makeButton("facejump1", 6, function() faceJump(1) end)
makeButton("facejump2", 7, function() faceJump(2) end)
makeButton("facejump3", 8, function() faceJump(3) end)
makeButton("build", 9, applyBuildTexture)
makeButton("facecover", 10, function() if faceCoverOn then clearFaceCover() else startFaceCover() end end)
makeButton("particle", 11, function() if particleOn then clearParticles() else startParticles() end end)
makeButton("message", 12, showMessage)
makeButton("Jump style2", 13, function() playTrack("rbxassetid://104357803186796") end)
makeButton("跳跃风格", 14, function() playTrack("rbxassetid://1839246711") end)
makeButton("Chinese", 15, function() playTrack("rbxassetid://1845918434") end)
pauseBtn = makeButton("pause", 16, togglePauseTrack)

_G.__h3r1k0x = {
    gui = gui,
    build = applyBuildTexture,
    facecover = function() startFaceCover() end,
    particle = function() startParticles() end,
    overlay = function(s) startFaceOverlay(s or 15) end,
    facejump = function(n) faceJump(n or 1) end,
    stop = function()
        clearFaceOverlay()
        clearFaceCover()
        clearParticles()
        stopScream()
    end,
    destroy = function()
        if gui then gui:Destroy() end
    end,
}