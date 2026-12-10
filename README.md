
-- ANIME BRAWLERS HUB
-- Interface própria e sistema local de configurações.
-- Coloque como LocalScript em StarterPlayerScripts.

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local old = playerGui:FindFirstChild("AnimeBrawlersHub")
if old then old:Destroy() end

local settings = {
    AutoFarm = false,
    AutoBoss = false,
    AutoSummon = false,
    AutoPotions = false,
    AutoInventory = false,
    AutoTrials = false,
    AutoRifts = false,
    AutoRecover = true,
    Notifications = true
}

local colors = {
    Background = Color3.fromRGB(13, 15, 23),
    Panel = Color3.fromRGB(21, 24, 35),
    Element = Color3.fromRGB(29, 34, 48),
    Accent = Color3.fromRGB(120, 91, 255),
    Text = Color3.fromRGB(240, 241, 250),
    Muted = Color3.fromRGB(145, 151, 173),
    Green = Color3.fromRGB(70, 205, 140),
    Red = Color3.fromRGB(230, 85, 100)
}

local gui = Instance.new("ScreenGui")
gui.Name = "AnimeBrawlersHub"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(720, 455)
main.Position = UDim2.new(0.5, -360, 0.5, -227)
main.BackgroundColor3 = colors.Background
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 13)

local stroke = Instance.new("UIStroke")
stroke.Color = colors.Accent
stroke.Transparency = 0.65
stroke.Parent = main

local top = Instance.new("Frame")
top.Size = UDim2.new(1, 0, 0, 65)
top.BackgroundColor3 = colors.Panel
top.BorderSizePixel = 0
top.Parent = main
Instance.new("UICorner", top).CornerRadius = UDim.new(0, 13)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -30, 0, 30)
title.Position = UDim2.fromOffset(20, 8)
title.BackgroundTransparency = 1
title.Text = "ANIME BRAWLERS"
title.TextColor3 = colors.Text
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = top

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1, -30, 0, 20)
subtitle.Position = UDim2.fromOffset(21, 37)
subtitle.BackgroundTransparency = 1
subtitle.Text = "HUB  /  PERSONAL CONTROL CENTER"
subtitle.TextColor3 = colors.Muted
subtitle.Font = Enum.Font.Gotham
subtitle.TextSize = 10
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.Parent = top

local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 175, 1, -80)
sidebar.Position = UDim2.fromOffset(12, 75)
sidebar.BackgroundColor3 = colors.Panel
sidebar.BorderSizePixel = 0
sidebar.Parent = main
Instance.new("UICorner", sidebar).CornerRadius = UDim.new(0, 10)

local content = Instance.new("Frame")
content.Size = UDim2.new(1, -202, 1, -80)
content.Position = UDim2.fromOffset(190, 75)
content.BackgroundTransparency = 1
content.Parent = main

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -20, 0, 25)
status.Position = UDim2.fromOffset(10, 5)
status.BackgroundTransparency = 1
status.Text = "●  HUB ONLINE  |  LOCAL MODE"
status.TextColor3 = colors.Green
status.Font = Enum.Font.GothamBold
status.TextSize = 11
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = content

local page = Instance.new("Frame")
page.Size = UDim2.new(1, 0, 1, -38)
page.Position = UDim2.fromOffset(0, 35)
page.BackgroundColor3 = colors.Panel
page.BorderSizePixel = 0
page.Parent = content
Instance.new("UICorner", page).CornerRadius = UDim.new(0, 10)

local pageTitle = Instance.new("TextLabel")
pageTitle.Size = UDim2.new(1, -30, 0, 35)
pageTitle.Position = UDim2.fromOffset(15, 10)
pageTitle.BackgroundTransparency = 1
pageTitle.Text = "Dashboard"
pageTitle.TextColor3 = colors.Text
pageTitle.Font = Enum.Font.GothamBold
pageTitle.TextSize = 17
pageTitle.TextXAlignment = Enum.TextXAlignment.Left
pageTitle.Parent = page

local list = Instance.new("Frame")
list.Size = UDim2.new(1, -30, 1, -60)
list.Position = UDim2.fromOffset(15, 50)
list.BackgroundTransparency = 1
list.Parent = page

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 8)
layout.Parent = list

local pages = {
    Dashboard = {
        {"AutoFarm", "Auto Farm"},
        {"AutoBoss", "Boss Monitor"},
        {"AutoSummon", "Summon"},
        {"AutoPotions", "Potions"},
        {"AutoInventory", "Inventory"},
        {"AutoTrials", "Trials"},
        {"AutoRifts", "Rifts"}
    },
    Automation = {
        {"AutoFarm", "Auto Farm"},
        {"AutoBoss", "Auto Boss"},
        {"AutoTrials", "Auto Trials"},
        {"AutoRifts", "Auto Rifts"},
        {"AutoRecover", "Recovery Assistant"}
    },
    Settings = {
        {"Notifications", "Notifications"}
    }
}

local function clearRows()
    for _, child in ipairs(list:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
end

local function createToggle(key, label)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 43)
    row.BackgroundColor3 = colors.Element
    row.BorderSizePixel = 0
    row.Parent = list
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 7)

    local name = Instance.new("TextLabel")
    name.Size = UDim2.new(1, -100, 1, 0)
    name.Position = UDim2.fromOffset(13, 0)
    name.BackgroundTransparency = 1
    name.Text = label
    name.TextColor3 = colors.Text
    name.Font = Enum.Font.GothamMedium
    name.TextSize = 12
    name.TextXAlignment = Enum.TextXAlignment.Left
    name.Parent = row

    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(65, 27)
    button.Position = UDim2.new(1, -78, 0.5, -13)
    button.BorderSizePixel = 0
    button.Font = Enum.Font.GothamBold
    button.TextSize = 10
    button.Parent = row
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 6)

    local function refresh()
        button.Text = settings[key] and "ON" or "OFF"
        button.BackgroundColor3 = settings[key] and colors.Accent or colors.Background
        button.TextColor3 = colors.Text
    end

    refresh()

    button.MouseButton1Click:Connect(function()
        settings[key] = not settings[key]
        refresh()
        status.Text = "●  " .. label .. (settings[key] and " ENABLED" or " DISABLED")
    end)
end

local function showPage(name)
    clearRows()
    pageTitle.Text = name

    for _, item in ipairs(pages[name] or {}) do
        createToggle(item[1], item[2])
    end
end

local function createNav(name, position)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -16, 0, 38)
    button.Position = UDim2.fromOffset(8, position)
    button.BackgroundColor3 = colors.Element
    button.BorderSizePixel = 0
    button.Text = name
    button.TextColor3 = colors.Text
    button.Font = Enum.Font.GothamMedium
    button.TextSize = 12
    button.Parent = sidebar
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        showPage(name)
    end)
end

createNav("Dashboard", 12)
createNav("Automation", 58)
createNav("Settings", 104)

-- Arrastar a janela
local dragging = false
local dragStart, startPosition

top.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

top.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

showPage("Dashboard")
print("[Anime Brawlers Hub] Interface carregada.")
