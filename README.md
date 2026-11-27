
local MayconHub = {}

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local C = {
    Background = Color3.fromRGB(13, 13, 17),
    Panel = Color3.fromRGB(20, 19, 25),
    Card = Color3.fromRGB(28, 25, 33),
    Accent = Color3.fromRGB(155, 35, 70),
    Accent2 = Color3.fromRGB(210, 45, 85),
    Text = Color3.fromRGB(245, 240, 245),
    Muted = Color3.fromRGB(155, 145, 160),
    Border = Color3.fromRGB(55, 45, 55)
}

local function create(class, props, parent)
    local obj = Instance.new(class)
    for key, value in pairs(props or {}) do
        obj[key] = value
    end
    obj.Parent = parent
    return obj
end

local function round(obj, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius or 8)
    }, obj)
end

local function outline(obj)
    create("UIStroke", {
        Color = C.Border,
        Thickness = 1
    }, obj)
end

local function animate(obj, properties)
    TweenService:Create(
        obj,
        TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
        properties
    ):Play()
end

function MayconHub.Init()
    local player = Players.LocalPlayer
    local playerGui = player:WaitForChild("PlayerGui")

    local previous = playerGui:FindFirstChild("MayconHub")
    if previous then
        previous:Destroy()
    end

    local gui = create("ScreenGui", {
        Name = "MayconHub",
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    }, playerGui)

    local main = create("Frame", {
        Name = "Main",
        Size = UDim2.fromOffset(760, 485),
        Position = UDim2.new(0.5, -380, 0.5, -242),
        BackgroundColor3 = C.Background,
        BorderSizePixel = 0
    }, gui)

    round(main, 12)
    outline(main)

    local scale = create("UIScale", {
        Scale = 1
    }, main)

    local function resize()
        local camera = workspace.CurrentCamera
        if camera then
            local viewport = camera.ViewportSize
            scale.Scale = math.clamp(
                math.min(viewport.X / 820, viewport.Y / 540),
                0.55,
                1
            )
        end
    end

    resize()

    if workspace.CurrentCamera then
        workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(resize)
    end

    -- TOPBAR

    local top = create("Frame", {
        Size = UDim2.new(1, 0, 0, 48),
        BackgroundColor3 = C.Panel,
        BorderSizePixel = 0
    }, main)

    round(top, 12)

    create("TextLabel", {
        Position = UDim2.fromOffset(17, 0),
        Size = UDim2.fromOffset(210, 48),
        BackgroundTransparency = 1,
        Text = "MAYCON HUB",
        TextColor3 = C.Text,
        TextSize = 19,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    }, top)

    create("TextLabel", {
        Position = UDim2.fromOffset(145, 0),
        Size = UDim2.fromOffset(55, 48),
        BackgroundTransparency = 1,
        Text = "V3.0",
        TextColor3 = C.Accent2,
        TextSize = 12,
        Font = Enum.Font.GothamBold
    }, top)

    local close = create("TextButton", {
        Position = UDim2.new(1, -42, 0, 8),
        Size = UDim2.fromOffset(30, 30),
        BackgroundColor3 = C.Card,
        Text = "×",
        TextColor3 = C.Text,
        TextSize = 22,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false
    }, top)
    round(close, 7)

    local minimize = create("TextButton", {
        Position = UDim2.new(1, -80, 0, 8),
        Size = UDim2.fromOffset(30, 30),
        BackgroundColor3 = C.Card,
        Text = "−",
        TextColor3 = C.Text,
        TextSize = 22,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false
    }, top)
    round(minimize, 7)

    -- SIDEBAR

    local sidebar = create("Frame", {
        Position = UDim2.fromOffset(0, 48),
        Size = UDim2.new(0, 165, 1, -48),
        BackgroundColor3 = C.Panel,
        BorderSizePixel = 0
    }, main)

    create("TextLabel", {
        Position = UDim2.fromOffset(15, 15),
        Size = UDim2.new(1, -20, 0, 20),
        BackgroundTransparency = 1,
        Text = "MENU PRINCIPAL",
        TextColor3 = C.Muted,
        TextSize = 10,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    }, sidebar)

    local nav = create("Frame", {
        Position = UDim2.fromOffset(10, 45),
        Size = UDim2.new(1, -20, 0, 250),
        BackgroundTransparency = 1
    }, sidebar)

    create("UIListLayout", {
        Padding = UDim.new(0, 7),
        SortOrder = Enum.SortOrder.LayoutOrder
    }, nav)

    local content = create("Frame", {
        Position = UDim2.fromOffset(165, 48),
        Size = UDim2.new(1, -165, 1, -90),
        BackgroundTransparency = 1,
        ClipsDescendants = true
    }, main)

    local footer = create("Frame", {
        Position = UDim2.new(0, 165, 1, -42),
        Size = UDim2.new(1, -165, 0, 42),
        BackgroundColor3 = C.Panel,
        BorderSizePixel = 0
    }, main)

    create("TextLabel", {
        Position = UDim2.fromOffset(13, 0),
        Size = UDim2.new(1, -20, 1, 0),
        BackgroundTransparency = 1,
        Text = "MAYCON HUB V3.0  •  Visual Edition",
        TextColor3 = C.Muted,
        TextSize = 10,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    }, footer)

    -- PAGINAS

    local pages = {}
    local navButtons = {}

    local function newPage(name)
        local page = create("ScrollingFrame", {
            Name = name,
            Size = UDim2.fromScale(1, 1),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            ScrollBarImageColor3 = C.Accent,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            Visible = false
        }, content)

        create("UIPadding", {
            PaddingTop = UDim.new(0, 16),
            PaddingLeft = UDim.new(0, 16),
            PaddingRight = UDim.new(0, 16),
            PaddingBottom = UDim.new(0, 16)
        }, page)

        local layout = create("UIListLayout", {
            Padding = UDim.new(0, 11),
            SortOrder = Enum.SortOrder.LayoutOrder
        }, page)

        layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            page.CanvasSize = UDim2.new(
                0, 0, 0, layout.AbsoluteContentSize.Y + 35
            )
        end)

        pages[name] = page
        return page
    end

    local function heading(parent, text)
        create("TextLabel", {
            Size = UDim2.new(1, -5, 0, 30),
            BackgroundTransparency = 1,
            Text = text,
            TextColor3 = C.Text,
            TextSize = 17,
            Font = Enum.Font.GothamBold,
            TextXAlignment = Enum.TextXAlignment.Left
        }, parent)
    end

    local function card(parent, name, description)
        local frame = create("Frame", {
            Size = UDim2.new(1, -5, 0, 65),
            BackgroundColor3 = C.Card,
            BorderSizePixel = 0
        }, parent)

        round(frame, 8)
        outline(frame)

        create("TextLabel", {
            Position = UDim2.fromOffset(12, 7),
            Size = UDim2.new(1, -70, 0, 23),
            BackgroundTransparency = 1,
            Text = name,
            TextColor3 = C.Text,
            TextSize = 12,
            Font = Enum.Font.GothamSemibold,
            TextXAlignment = Enum.TextXAlignment.Left
        }, frame)

        create("TextLabel", {
            Position = UDim2.fromOffset(12, 32),
            Size = UDim2.new(1, -70, 0, 19),
            BackgroundTransparency = 1,
            Text = description or "Controle visual",
            TextColor3 = C.Muted,
            TextSize = 10,
            Font = Enum.Font.Gotham,
            TextXAlignment = Enum.TextXAlignment.Left
        }, frame)

        return frame
    end

    local function toggle(parent, name, description)
        local frame = card(parent, name, description)

        local button = create("TextButton", {
            Position = UDim2.new(1, -53, 0.5, -11),
            Size = UDim2.fromOffset(40, 22),
            BackgroundColor3 = C.Border,
            Text = "",
            AutoButtonColor = false
        }, frame)
        round(button, 20)

        local knob = create("Frame", {
            Position = UDim2.fromOffset(3, 3),
            Size = UDim2.fromOffset(16, 16),
            BackgroundColor3 = C.Text,
            BorderSizePixel = 0
        }, button)
        round(knob, 20)

        local enabled = false

        button.MouseButton1Click:Connect(function()
            enabled = not enabled

            animate(button, {
                BackgroundColor3 = enabled and C.Accent2 or C.Border
            })

            animate(knob, {
                Position = enabled
                    and UDim2.new(1, -19, 0, 3)
                    or UDim2.fromOffset(3, 3)
            })
        end)

        return function()
            return enabled
        end
    end

    local function selector(parent, name, options)
        local frame = card(parent, name, "Selecao visual")

        local button = create("TextButton", {
            Position = UDim2.new(1, -145, 0.5, -13),
            Size = UDim2.fromOffset(130, 26),
            BackgroundColor3 = C.Panel,
            Text = options[1],
            TextColor3 = C.Text,
            TextSize = 10,
            Font = Enum.Font.Gotham,
            AutoButtonColor = false
        }, frame)

        round(button, 6)
        outline(button)

        local index = 1

        button.MouseButton1Click:Connect(function()
            index = index % #options + 1
            button.Text = options[index]
        end)

        return function()
            return options[index]
        end
    end

    -- NAVEGACAO

    local function addNav(name, icon)
        local button = create("TextButton", {
            Size = UDim2.new(1, 0, 0, 39),
            BackgroundColor3 = C.Card,
            Text = icon .. "   " .. name,
            TextColor3 = C.Text,
            TextSize = 12,
            Font = Enum.Font.GothamSemibold,
            AutoButtonColor = false
        }, nav)

        round(button, 7)
        navButtons[name] = button

        button.MouseButton1Click:Connect(function()
            for pageName, page in pairs(pages) do
                page.Visible = pageName == name
            end

            for buttonName, navButton in pairs(navButtons) do
                animate(navButton, {
                    BackgroundColor3 = buttonName == name
                        and C.Accent or C.Card
                })
            end
        end)
    end

    -- CONSTRUIR ABAS

    local home = newPage("Inicio")
    local farm = newPage("Farm")
    local summons = newPage("Summons")
    local missions = newPage("Missoes")
    local settings = newPage("Settings")

    addNav("Inicio", "⌂")
    addNav("Farm", "⚔")
    addNav("Summons", "✦")
    addNav("Missoes", "☰")
    addNav("Settings", "⚙")

    heading(home, "Bem-vindo ao MAYCON HUB")
    card(home, "MAYCON HUB V3.0", "Anime Brawlers Simulator")
    card(home, "Status", "Interface carregada")
    card(home, "Modo", "Visual Edition")

    heading(farm, "Farm Center")
    toggle(farm, "Auto Click", "Alterna apenas o visual")
    toggle(farm, "Auto Farm", "Alterna apenas o visual")
    toggle(farm, "Auto Sell", "Alterna apenas o visual")
    selector(farm, "Velocidade", {"Normal", "Rapido", "Maximo"})

    heading(summons, "Summons Center")
    selector(summons, "Crystal", {
        "Universal Crystal",
        "Dragon Crystal",
        "Ninja Crystal",
        "Titan Crystal",
        "Vacuum Crystal",
        "Oni Crystal",
        "Hunter Crystal",
        "Ghoul Crystal"
    })

    selector(summons, "Quantidade", {
        "1", "3", "5", "10", "Max"
    })

    toggle(summons, "Auto Hatch", "Alterna apenas o visual")
    toggle(summons, "Mostrar raridades", "Filtro visual")

    selector(summons, "Raridade", {
        "Todas", "Common", "Rare", "Epic",
        "Legendary", "Mythic", "Secret"
    })

    heading(missions, "Mission Center")
    toggle(missions, "Auto Missions", "Alterna apenas o visual")
    card(missions, "Lista de missoes", "Painel demonstrativo")
    card(missions, "Progresso", "Sem leitura dos dados do jogo")

    heading(settings, "Configuracoes")
    toggle(settings, "Animacoes", "Controle visual")
    toggle(settings, "Efeitos", "Controle visual")
    selector(settings, "Tema", {"Wine", "Dark", "Red"})

    -- PAGINA INICIAL

    pages.Inicio.Visible = true
    navButtons.Inicio.BackgroundColor3 = C.Accent

    -- ARRASTAR JANELA

    local dragging = false
    local dragStart
    local startPosition

    top.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            dragStart = input.Position
            startPosition = main.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            local delta = input.Position - dragStart

            main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    -- MINIMIZAR

    local minimized = false

    minimize.MouseButton1Click:Connect(function()
        minimized = not minimized

        content.Visible = not minimized
        sidebar.Visible = not minimized
        footer.Visible = not minimized

        animate(main, {
            Size = minimized
                and UDim2.fromOffset(760, 48)
                or UDim2.fromOffset(760, 485)
        })
    end)

    -- FECHAR

    close.MouseButton1Click:Connect(function()
        gui:Destroy()
    end)

    return gui
end

return MayconHub
