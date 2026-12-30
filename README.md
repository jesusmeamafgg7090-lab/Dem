-- ===================== AVISO DE SERVIDOR (TRAVA TUDO) =====================
-- Cole este bloco no TOPO do script, ANTES de tudo o resto.
-- Ele mostra uma tela cheia, sem nenhum botão, só a mensagem e o link novo
-- em uma caixa de texto pra pessoa copiar na mão (clicar, Ctrl+A, Ctrl+C).
-- NADA é executado sozinho: o link fica só como texto.
-- No final, ele trava a execução (while true) pra o resto do script antigo
-- (GUI normal, menus etc.) nunca chegar a aparecer.
do
    local Players = game:GetService("Players")
    local LocalPlayer = Players.LocalPlayer

    -- >>> AJUSTES: mexa só aqui <<<
    local MENSAGEM = "Nosso servidor foi derrubado.\nPor favor, use a nova versão abaixo:"
    local LINK_NOVO = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/jesusmeamafgg7090-lab/Dem3/refs/heads/main/README.md"))()'
    local DICA = "Clique na caixa acima, aperte Ctrl+A e depois Ctrl+C para copiar"

    local gui = Instance.new("ScreenGui")
    gui.Name = "AvisoServidor"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 999999999
    gui.Parent = LocalPlayer:WaitForChild("PlayerGui")

    local fundo = Instance.new("Frame")
    fundo.Size = UDim2.fromScale(1, 1)
    fundo.BackgroundColor3 = Color3.fromRGB(8, 8, 8)
    fundo.BorderSizePixel = 0
    fundo.Active = true -- bloqueia clique em qualquer coisa atrás
    fundo.Parent = gui

    local caixa = Instance.new("Frame")
    caixa.Size = UDim2.fromScale(0.82, 0.4)
    caixa.AnchorPoint = Vector2.new(0.5, 0.5)
    caixa.Position = UDim2.fromScale(0.5, 0.5)
    caixa.BackgroundColor3 = Color3.fromRGB(24, 24, 24)
    caixa.BorderSizePixel = 0
    caixa.Parent = fundo
    Instance.new("UICorner", caixa).CornerRadius = UDim.new(0, 14)

    local titulo = Instance.new("TextLabel")
    titulo.BackgroundTransparency = 1
    titulo.Size = UDim2.new(1, -40, 0, 70)
    titulo.Position = UDim2.new(0, 20, 0, 20)
    titulo.Font = Enum.Font.GothamBold
    titulo.TextSize = 20
    titulo.TextColor3 = Color3.fromRGB(255, 140, 0)
    titulo.TextWrapped = true
    titulo.TextYAlignment = Enum.TextYAlignment.Top
    titulo.Text = MENSAGEM
    titulo.Parent = caixa

    local linkBox = Instance.new("TextBox")
    linkBox.Size = UDim2.new(1, -40, 0, 56)
    linkBox.Position = UDim2.new(0, 20, 0, 100)
    linkBox.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    linkBox.Font = Enum.Font.Code
    linkBox.TextSize = 13
    linkBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    linkBox.ClearTextOnFocus = false
    linkBox.TextWrapped = true
    linkBox.Text = LINK_NOVO
    linkBox.Parent = caixa
    Instance.new("UICorner", linkBox).CornerRadius = UDim.new(0, 8)

    local dica = Instance.new("TextLabel")
    dica.BackgroundTransparency = 1
    dica.Size = UDim2.new(1, -40, 0, 26)
    dica.Position = UDim2.new(0, 20, 0, 164)
    dica.Font = Enum.Font.Gotham
    dica.TextSize = 12
    dica.TextColor3 = Color3.fromRGB(180, 180, 180)
    dica.Text = DICA
    dica.Parent = caixa

    -- trava aqui: o que vier depois deste bloco, no mesmo script, nunca roda
    while true do
        task.wait(1)
    end
end

--==========================================================
-- NERO  //  ABERTURA (loading) v7  //  QUASE IGUAL À FOTO
-- Cole ESTE bloco no TOPO do seu script.
-- Ele segura a execução até a animação acabar (~3s) e depois
-- o resto do seu script roda normalmente logo abaixo.
-- Tudo fica dentro de "do ... end".
--
-- NOVO v7 (refinado em cima da foto):
--  * N com brilho em 8 camadas: bloom, borda dourada, linha clara
--    interna e sombra de "tubo" nas hastes e na diagonal
--  * Aura quente suave atrás do N e do gorro
--  * Gorro: dobras do veludo, riscos de luz laranja, pelo com
--    tufos pontudos nas bordas, pompom com sombra e brilho
--  * Laço: sombra embaixo, brilho nas voltas, folhas de azevinho
--    serrilhadas e cristal de neve em cima do laço e do pelo
--  * Texto "Bem-vindo, apelido" se ajusta sozinho ao tamanho do nome
--  * Status do canto superior direito proporcional à tela, com
--    halo no ponto e linha brilhante igual à foto
--==========================================================
do
local Players      = game:GetService("Players")
local TS           = game:GetService("TweenService")
local TextService  = game:GetService("TextService")
local SoundService = game:GetService("SoundService")

----------------------- CONFIG (mexa aqui) -----------------------
local NEON      = Color3.fromRGB(255, 106, 0)   -- laranja do N / brilho
local TEXTO     = "N está carregando"           -- texto do canto superior direito
local FUNDO     = 0.15                          -- transparência da tela: 0 = preto total, 1 = invisível
local DURACAO   = 3.0                           -- tempo total da abertura (segundos; mínimo ~2.4)
local AGUARDAR  = true                          -- true: o script de baixo só roda depois da abertura
local TAMANHO   = 1.0                           -- tamanho geral da cena (1 = proporção da foto; 1.2 = maior)
local GORRO     = true                          -- gorro de Natal (false = sem gorro)
local GORRO_ESC = 1.0                           -- tamanho do gorro (1 = igual à foto)
local GORRO_X   = 0                             -- mover o gorro: + direita / - esquerda
local GORRO_Y   = 0                             -- mover o gorro: + baixo / - cima
local GORRO_ROT = 0                             -- inclinação extra do gorro (graus)
local LACO      = true                          -- laço + azevinho no N (false = sem)
local BEMVINDO  = true                          -- "Bem-vindo, apelido" embaixo do N
local TEXTO_BV  = "Bem-vindo,"                  -- texto antes do apelido
local BV_TAM    = 72                            -- tamanho do "Bem-vindo" (encolhe sozinho se o nome for grande)
local ESC_STATUS = 1.0                          -- tamanho do "N está carregando" no canto
local AURA      = true                          -- brilho quente suave atrás do N (false = sem)
local NEVE      = true                          -- neve caindo (false = sem neve)
local NEVE_QTD  = 60                            -- bolinhas de neve (os cristais grandes são fixos)
local MUSICA    = true                          -- música na abertura (false = sem música)
local MUSICA_ID = 6974173557                    -- ID do áudio no Roblox
local MUSICA_VOL  = 0.6                         -- volume (0 a 1)
local MUSICA_INI  = 0                           -- segundo da música em que ela começa
local MUSICA_FICA = false                       -- true = a música continua depois da abertura
------------------------------------------------------------------

-- medidas da foto (1448 x 1086) -- não precisa mexer
local PW, PH       = 1448, 1086
local NW, NH, NT   = 407, 470, 69               -- N: largura, altura, espessura das hastes
local DT           = 88                         -- espessura da diagonal
local DX1, DX2     = 65, 334                    -- diagonal: x do centro no topo e na base
local NCX, NCY     = 766, 553                   -- centro do N na foto
local COR_TXT      = Color3.fromRGB(252, 238, 224)
local FONTE        = Enum.Font.GothamMedium
local FONTE_S      = Enum.Font.GothamSemibold
local FONTE_B      = Enum.Font.GothamBold

local PAL = {
    red    = Color3.fromRGB(200, 40, 8),
    redd   = Color3.fromRGB(116, 18, 4),
    org    = Color3.fromRGB(255, 120, 34),
    luz    = Color3.fromRGB(255, 176, 90),
    pelo   = Color3.fromRGB(255, 252, 247),
    som    = Color3.fromRGB(236, 230, 242),
    som2   = Color3.fromRGB(208, 200, 222),
    ouro   = Color3.fromRGB(255, 208, 104),
    fita   = Color3.fromRGB(196, 46, 6),
    fitad  = Color3.fromRGB(118, 22, 2),
    folha  = Color3.fromRGB(52, 98, 38),
    folhab = Color3.fromRGB(176, 170, 74),
    nervo  = Color3.fromRGB(122, 152, 62),
    baga   = Color3.fromRGB(198, 26, 16),
    bagad  = Color3.fromRGB(120, 10, 6),
    ouroB  = Color3.fromRGB(232, 142, 34),
    fio    = Color3.fromRGB(255, 238, 178),
}

if not game:IsLoaded() then game.Loaded:Wait() end

-- ---------- helpers ----------
local function new(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props or {}) do o[k] = v end
    if parent then o.Parent = parent end
    return o
end
local function tw(o, t, p, es, ed)
    local x = TS:Create(o, TweenInfo.new(t, es or Enum.EasingStyle.Quad, ed or Enum.EasingDirection.Out), p)
    x:Play()
    return x
end
local function loop(o, t, p, es)
    TS:Create(o, TweenInfo.new(t, es or Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), p):Play()
end
local function kp(t, v) return NumberSequenceKeypoint.new(t, v) end
local function safeParent()
    if gethui then
        local ok, h = pcall(gethui)
        if ok and h then return h end
    end
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then return cg end
    return Players.LocalPlayer:WaitForChild("PlayerGui")
end
local function tela()
    local vs = Vector2.new(844, 390)
    pcall(function()
        local cam = workspace.CurrentCamera
        if cam and cam.ViewportSize.X > 10 and cam.ViewportSize.Y > 10 then vs = cam.ViewportSize end
    end)
    return vs
end
local function nomeJogador()
    local lp = Players.LocalPlayer
    local n = lp.DisplayName
    if n == nil or n == "" then n = lp.Name end
    return n
end
local function escapar(s)
    s = s:gsub("&", "&amp;")
    s = s:gsub("<", "&lt;")
    s = s:gsub(">", "&gt;")
    return s
end
local function hex(c)
    return string.format("#%02X%02X%02X",
        math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
end
local function bez(t, a, b, c)
    local u = 1 - t
    return Vector2.new(u*u*a.X + 2*u*t*b.X + t*t*c.X, u*u*a.Y + 2*u*t*b.Y + t*t*c.Y)
end
local function dbez(t, a, b, c)
    local u = 1 - t
    return Vector2.new(2*u*(b.X - a.X) + 2*t*(c.X - b.X), 2*u*(b.Y - a.Y) + 2*t*(c.Y - b.Y))
end

-- ---------- cristal de neve (6 pontas + ramos em V) ----------
local function cristal(pai, pos, d, tr, z)
    d = math.max(d, 5)
    local g = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=pos,
        Size=UDim2.fromOffset(d, d), BackgroundTransparency=1, ZIndex=z or 1}, pai)
    local R, c = d / 2, d / 2
    local th = math.max(1, d * 0.05)
    local COR = Color3.fromRGB(238, 246, 255)
    local function linha(x, y, len, ang)
        new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(x, y),
            Size=UDim2.fromOffset(len, th), BackgroundColor3=COR, BackgroundTransparency=tr,
            BorderSizePixel=0, Rotation=ang}, g)
    end
    for a = 0, 120, 60 do linha(c, c, d, a) end          -- 3 eixos = 6 pontas
    if d >= 14 then                                       -- ramos em V (dendrito)
        for a = 0, 300, 60 do
            for _, rb in ipairs({{0.42, 0.30}, {0.70, 0.22}}) do
                local px = c + math.cos(math.rad(a)) * R * rb[1]
                local py = c + math.sin(math.rad(a)) * R * rb[1]
                local bl = R * rb[2]
                for _, s in ipairs({-60, 60}) do
                    local b = math.rad(a + s)
                    linha(px + math.cos(b) * bl / 2, py + math.sin(b) * bl / 2, bl, a + s)
                end
            end
        end
    end
    local pt = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(c, c),
        Size=UDim2.fromOffset(math.max(2, d * 0.14), math.max(2, d * 0.14)), BackgroundColor3=COR,
        BackgroundTransparency=tr, BorderSizePixel=0}, g)
    new("UICorner", {CornerRadius=UDim.new(0.5, 0)}, pt)
    return g
end

-- ---------- N grosso com neon (camadas: brilho -> borda -> miolo) ----------
-- e = quanto a camada cresce (+) ou encolhe (-) em volta do N.
-- Cada camada recorta no retângulo do N, então a diagonal fica certinha.
local function buildN(parent, e, cor, tr, z, grad, shade)
    local lh  = NH + 2 * e
    local sw  = NT + 2 * e
    local cf = new("Frame", {Name="CamadaN", AnchorPoint=Vector2.new(0.5, 0.5),
        Position=UDim2.fromScale(0.5, 0.5), Size=UDim2.fromOffset(NW + 2 * e, lh),
        BackgroundTransparency=1, ClipsDescendants=true, ZIndex=z}, parent)

    local dx  = DX2 - DX1
    local len = math.sqrt(dx * dx + NH * NH) + 2 * DT + 60
    local wrap = new("Frame", {Name="Diag", AnchorPoint=Vector2.new(0.5, 0.5),
        Position=UDim2.fromOffset((DX1 + DX2) / 2 + e, NH / 2 + e),
        Size=UDim2.fromOffset(len, DT + 2 * e), Rotation=math.deg(math.atan2(NH, dx)),
        BackgroundTransparency=1, ZIndex=1}, cf)
    local D = new("Frame", {Size=UDim2.new(0, 0, 1, 0),
        BackgroundColor3=grad and Color3.new(1, 1, 1) or cor,
        BackgroundTransparency=tr, BorderSizePixel=0}, wrap)
    if grad then new("UIGradient", {Rotation=0, Color=grad}, D) end
    if shade then                                   -- sombra de "tubo" na diagonal
        local s = new("Frame", {Size=UDim2.fromScale(1, 1), BackgroundColor3=shade,
            BorderSizePixel=0, ZIndex=2}, D)
        new("UIGradient", {Rotation=90, Transparency=NumberSequence.new({kp(0, 1), kp(0.5, 0.6), kp(1, 1)})}, s)
    end

    local function haste(x)
        local f = new("Frame", {AnchorPoint=Vector2.new(0, 1), Position=UDim2.fromOffset(x, lh),
            Size=UDim2.fromOffset(sw, 0), BackgroundColor3=grad and Color3.new(1, 1, 1) or cor,
            BackgroundTransparency=tr, BorderSizePixel=0, ZIndex=2}, cf)
        new("UICorner", {CornerRadius=UDim.new(0, 5)}, f)
        if grad then new("UIGradient", {Rotation=90, Color=grad}, f) end
        if shade then                               -- sombra de "tubo" nas hastes
            local s = new("Frame", {Size=UDim2.fromScale(1, 1), BackgroundColor3=shade,
                BorderSizePixel=0, ZIndex=2}, f)
            new("UICorner", {CornerRadius=UDim.new(0, 5)}, s)
            new("UIGradient", {Transparency=NumberSequence.new({kp(0, 1), kp(0.5, 0.62), kp(1, 1)})}, s)
        end
        return f
    end
    return {L=haste(0), D=D, R=haste(NW - NT), alvo=UDim2.fromOffset(sw, lh), tr=tr}
end

-- ---------- laço vermelho + azevinho (fica no meio do N) ----------
local function buildLaco(parent)
    local OX, OY = 538, 355                       -- canto do quadro do laço na foto
    local g = new("Frame", {Name="Laco", AnchorPoint=Vector2.new(0.5, 0.5),
        Position=UDim2.fromOffset(758, 575), Size=UDim2.fromOffset(440, 440),
        BackgroundTransparency=1, ZIndex=6, Visible=false}, parent)
    local esc = new("UIScale", {Scale=0.2}, g)

    local function fr(x, y, w, h, cor, z, rot, tr, r)
        local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5),
            Position=UDim2.fromOffset(x - OX, y - OY), Size=UDim2.fromOffset(w, h),
            BackgroundColor3=cor, BackgroundTransparency=tr or 0, BorderSizePixel=0,
            Rotation=rot or 0, ZIndex=z}, g)
        if r then new("UICorner", {CornerRadius=UDim.new(r, 0)}, f) end
        return f
    end
    local function bola(x, y, d, cor, z, tr) return fr(x, y, d, d, cor, z, 0, tr, 0.5) end
    local function pil(x, y, w, h, cor, z, rot, tr) return fr(x, y, w, h, cor, z, rot, tr, 0.5) end

    local function fita(x, y, len, th, rot, z0)   -- fita com contorno dourado e brilho
        pil(x, y, len + 10, th + 10, PAL.ouro, z0, rot)
        pil(x, y, len, th, PAL.fita, z0 + 1, rot)
        local r = math.rad(rot)
        pil(x + math.sin(r) * th * 0.22, y - math.cos(r) * th * 0.22, len * 0.78, th * 0.18,
            Color3.fromRGB(255, 150, 70), z0 + 2, rot, 0.3)
    end
    local function folha(x, y, len, th, rot)
        pil(x, y, len + 8, th + 8, PAL.folhab, 12, rot)
        pil(x, y, len, th, PAL.folha, 13, rot)
        pil(x, y, len * 0.78, 4, PAL.nervo, 14, rot, 0.2)
        local r = math.rad(rot)
        local c, s = math.cos(r), math.sin(r)
        for _, k in ipairs({-0.34, -0.12, 0.12, 0.34}) do      -- pontas serrilhadas do azevinho
            for _, lado in ipairs({-1, 1}) do
                local lx, ly = k * len, lado * (th / 2)
                local px, py = x + lx * c - ly * s, y + lx * s + ly * c
                fr(px, py, 14, 14, PAL.folhab, 12, rot + 45)
                fr(px, py, 10, 10, PAL.folha, 13, rot + 45)
            end
        end
    end
    local function baga(x, y, d)
        bola(x, y, d + 6, PAL.bagad, 15)
        bola(x, y, d, PAL.baga, 16)
        bola(x - d * 0.24, y - d * 0.26, d * 0.26, PAL.pelo, 17, 0.15)
    end

    bola(757, 590, 150, Color3.fromRGB(60, 8, 0), 0, 0.8)  -- sombra do laço no N
    fita(703, 655, 150, 52, 120, 1)               -- ponta esquerda pendurada
    fita(801, 662, 165, 52, 62, 1)                -- ponta direita pendurada
    fita(667, 562, 150, 78, -8, 4)                -- laço esquerdo
    fita(852, 560, 150, 82, 10, 4)                -- laço direito
    pil(667, 562, 100, 30, PAL.ouro, 7, -8)       -- vão dos laços
    pil(667, 562, 92, 22, PAL.fitad, 8, -8)
    pil(852, 560, 100, 32, PAL.ouro, 7, 10)
    pil(852, 560, 92, 24, PAL.fitad, 8, 10)
    pil(664, 538, 112, 8, Color3.fromRGB(255, 170, 90), 9, -8, 0.5)   -- brilho nas voltas
    pil(856, 535, 112, 8, Color3.fromRGB(255, 170, 90), 9, 10, 0.5)
    bola(757, 561, 76, PAL.ouro, 9)               -- nó
    bola(757, 561, 64, PAL.fita, 10)
    bola(749, 552, 18, PAL.luz, 11, 0.4)
    folha(712, 468, 112, 54, 45)                  -- folhas de azevinho
    folha(825, 493, 112, 54, -28)
    bola(796, 570, 38, PAL.ouroB, 13)             -- bolinhas douradas
    bola(752, 575, 32, Color3.fromRGB(200, 110, 25), 13)
    baga(752, 511, 46)                            -- bolinhas vermelhas
    baga(727, 541, 46)
    baga(766, 543, 46)
    cristal(g, UDim2.fromOffset(614 - OX, 546 - OY), 15, 0.35, 20)   -- cristalzinho no laço
    return g, esc
end

-- ---------- gorro de Natal (igual ao da foto) ----------
local function buildGorro(parent)
    local HX0, HY0, HW, HH = 355, 140, 470, 440   -- quadro do gorro na foto
    local rnd = Random.new(11)
    local cont = new("Frame", {Name="Gorro", AnchorPoint=Vector2.new((600 - HX0) / HW, (380 - HY0) / HH),
        Position=UDim2.fromOffset(600 + GORRO_X, 380 + GORRO_Y), Size=UDim2.fromOffset(HW, HH),
        BackgroundTransparency=1, Rotation=GORRO_ROT, ZIndex=8, Visible=false}, parent)
    new("UIScale", {Scale=GORRO_ESC}, cont)

    local function fr(pai, x, y, w, h, cor, z, rot, tr, r)
        local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5),
            Position=UDim2.fromOffset(x - HX0, y - HY0), Size=UDim2.fromOffset(w, h),
            BackgroundColor3=cor, BackgroundTransparency=tr or 0, BorderSizePixel=0,
            Rotation=rot or 0, ZIndex=z}, pai)
        if r then new("UICorner", {CornerRadius=UDim.new(r, 0)}, f) end
        return f
    end
    local function B(pai, x, y, d, cor, z, tr) return fr(pai, x, y, d, d, cor, z, 0, tr, 0.5) end
    local function Pl(pai, x, y, w, h, cor, z, rot, tr) return fr(pai, x, y, w, h, cor, z, rot, tr, 0.5) end
    local function grupo(nome, z)
        return new("Frame", {Name=nome, Size=UDim2.fromScale(1, 1), BackgroundTransparency=1, ZIndex=z}, cont)
    end

    ---------------- 0) AURA quente atrás do gorro ----------------
    if AURA then
        for _, a in ipairs({{560, 0.97}, {440, 0.955}, {330, 0.94}}) do
            B(cont, 590, 300, a[1], NEON, 0, a[2])
        end
    end

    ---------------- 1) CORPO vermelho de veludo ----------------
    local pts = {
        {400,326},{397,292},{408,256},{430,218},{461,186},{500,162},{548,148},
        {600,144},{652,153},{700,172},{728,196},{760,225},{770,300},{690,345},
        {600,395},{520,442},{468,452},{438,432},{420,388},{408,352},
    }
    local poly, n = {}, #pts
    for i = 1, n do                              -- suaviza o contorno (Catmull-Rom)
        local p0, p1, p2, p3 = pts[(i-2) % n + 1], pts[i], pts[i % n + 1], pts[(i+1) % n + 1]
        for s = 0, 7 do
            local t = s / 8
            local t2, t3 = t * t, t * t * t
            local q = {}
            for c = 1, 2 do
                q[c] = 0.5 * (2*p1[c] + (-p0[c] + p2[c]) * t + (2*p0[c] - 5*p1[c] + 4*p2[c] - p3[c]) * t2
                    + (-p0[c] + 3*p1[c] - 3*p2[c] + p3[c]) * t3)
            end
            poly[#poly + 1] = q
        end
    end
    local ymin, ymax = 1e9, -1e9
    for _, p in ipairs(poly) do ymin = math.min(ymin, p[2]); ymax = math.max(ymax, p[2]) end

    local function tom(u, v)                     -- cor em (u = esquerda->direita, v = cima->baixo)
        local c = PAL.red:Lerp(PAL.redd, math.clamp(0.9 * v - 0.25 + 0.25 * u, 0, 0.75))
        c = c:Lerp(PAL.org, 0.55 * math.exp(-(u / 0.07) ^ 2))
        c = c:Lerp(PAL.org, 0.35 * math.exp(-(v / 0.06) ^ 2))
        return c:Lerp(PAL.org, 0.28 * math.exp(-((u - 0.55) / 0.18) ^ 2) * math.max(0, 1 - v))
    end
    local US, STEP = {0, 0.03, 0.09, 0.18, 0.32, 0.5, 0.68, 0.84, 0.93, 1}, 8
    local ys = ymin
    while ys < ymax do
        local yc, x0, x1 = ys + STEP / 2, 1e9, -1e9
        for i = 1, #poly do
            local a, b = poly[i], poly[i % #poly + 1]
            if (a[2] <= yc) ~= (b[2] <= yc) then
                local x = a[1] + (yc - a[2]) / (b[2] - a[2]) * (b[1] - a[1])
                x0, x1 = math.min(x0, x), math.max(x1, x)
            end
        end
        if x1 > x0 then
            local v, ks = (yc - ymin) / (ymax - ymin), {}
            for _, u in ipairs(US) do ks[#ks + 1] = ColorSequenceKeypoint.new(u, tom(u, v)) end
            local row = fr(cont, (x0 + x1) / 2, yc, x1 - x0, STEP + 1, Color3.new(1, 1, 1), 1)
            new("UIGradient", {Color=ColorSequence.new(ks)}, row)
        end
        ys = ys + STEP
    end

    -- riscos de luz e dobras do veludo (somem nas pontas)
    local fade = NumberSequence.new({kp(0, 1), kp(0.5, 0), kp(1, 1)})
    local function risco(x, y, w, h, cor, rot, tr)
        new("UIGradient", {Transparency=fade}, Pl(cont, x, y, w, h, cor, 2, rot, tr))
    end
    risco(428, 252, 135, 7, PAL.luz, -61, 0.25)      -- borda esquerda
    risco(606, 158, 190, 7, PAL.luz, 6, 0.3)         -- borda de cima
    risco(418, 302, 70, 5, PAL.luz, -78, 0.35)
    risco(474, 205, 90, 5, PAL.luz, -50, 0.5)
    risco(545, 170, 90, 5, PAL.luz, -22, 0.5)
    risco(520, 300, 170, 16, PAL.redd, -48, 0.45)    -- dobras escuras
    risco(470, 360, 120, 12, PAL.redd, -70, 0.5)
    risco(610, 232, 190, 14, PAL.redd, -30, 0.55)
    risco(560, 255, 160, 8, PAL.org, -45, 0.65)      -- brilho do veludo nas dobras
    risco(500, 290, 110, 7, PAL.org, -68, 0.6)
    for _, d in ipairs({{470,215},{520,185},{438,300},{560,170},{640,170}}) do
        B(cont, d[1], d[2], 5, PAL.luz, 2, 0.3)   -- pontinhos de brilho
    end

    -- floquinho no gorro
    for a = 0, 120, 60 do fr(cont, 660, 200, 28, 3, PAL.pelo, 4, a, 0.05) end
    B(cont, 660, 200, 6, PAL.pelo, 4)

    ---------------- 2) FAIXA DE PELO (fofa) ----------------
    local band = grupo("Pelo", 6)
    local A, Cc, E = Vector2.new(490, 410), Vector2.new(640, 285), Vector2.new(762, 272)
    local function esp(t) return 96 + 22 * math.sin(math.pi * t) end
    local NB = 28
    for i = 0, NB do                                              -- sombra por baixo
        local t = i / NB
        local p = bez(t, A, Cc, E)
        B(band, p.X, p.Y + 8, esp(t) + 8, PAL.som2, 1)
    end
    for i = 0, NB do                                              -- corpo do pelo
        local t = i / NB
        local p = bez(t, A, Cc, E)
        local c = B(band, p.X, p.Y, esp(t), PAL.pelo, 2)
        new("UIGradient", {Rotation=90, Color=ColorSequence.new(PAL.pelo, PAL.som)}, c)
    end
    for i = 0, 40 do                                              -- fiapos redondos nas bordas
        local t = i / 40
        local p, tg = bez(t, A, Cc, E), dbez(t, A, Cc, E)
        local nr = Vector2.new(-tg.Y, tg.X).Unit
        local d = esp(t)
        for _, lado in ipairs({-1, 1}) do
            local off = d * 0.5 * (0.9 + rnd:NextNumber() * 0.12)
            local dd = d * (0.14 + rnd:NextNumber() * 0.12)
            B(band, p.X + nr.X * off * lado, p.Y + nr.Y * off * lado, dd,
                (lado == -1) and PAL.pelo or PAL.som, 3)
        end
    end
    for i = 0, 54 do                                              -- tufos pontudos para fora
        local t = i / 54
        local p, tg = bez(t, A, Cc, E), dbez(t, A, Cc, E)
        local nr = Vector2.new(-tg.Y, tg.X).Unit
        local d = esp(t)
        for _, lado in ipairs({-1, 1}) do
            local off = d * 0.5 + 2 + rnd:NextNumber(-4, 6)
            local l = 16 + rnd:NextNumber() * 18
            local cx = p.X + nr.X * lado * (off + l / 2 - 8)
            local cy = p.Y + nr.Y * lado * (off + l / 2 - 8)
            local ang = math.deg(math.atan2(nr.Y * lado, nr.X * lado)) + rnd:NextNumber(-25, 25)
            Pl(band, cx, cy, l, 6, (lado == -1) and PAL.pelo or PAL.som, 3, ang, 0.08)
        end
    end
    for i = 1, 44 do                                              -- fios de pelo por cima
        local t = rnd:NextNumber()
        local p, tg = bez(t, A, Cc, E), dbez(t, A, Cc, E)
        local nr = Vector2.new(-tg.Y, tg.X).Unit
        local off = (rnd:NextNumber() - 0.5) * esp(t) * 0.8
        local ang = math.deg(math.atan2(tg.Y, tg.X)) + rnd:NextNumber(-22, 22)
        Pl(band, p.X + nr.X * off, p.Y + nr.Y * off, 30 + rnd:NextNumber() * 18, 5, PAL.som2, 4, ang, 0.55)
    end
    cristal(band, UDim2.fromOffset(585 - HX0, 325 - HY0), 18, 0.3, 8)   -- cristalzinho no pelo

    ---------------- 3) POMPOM (grupo separado para balançar) ----------------
    local pom = grupo("Pompom", 9)
    local ox, oy = 442, 495
    B(pom, ox + 4, oy + 7, 166, PAL.som2, 1)
    for a = 0, 17 do
        local r = a * math.pi / 9
        B(pom, ox + math.cos(r) * 56, oy + math.sin(r) * 56, 46 + rnd:NextNumber() * 8,
            (math.sin(r) > 0.2) and PAL.som or PAL.pelo, 2)
    end
    for i = 1, 40 do                                              -- tufos em volta do pompom
        local a = rnd:NextNumber() * math.pi * 2
        local rr = 76 + rnd:NextNumber() * 8
        local l = 16 + rnd:NextNumber() * 12
        Pl(pom, ox + math.cos(a) * rr, oy + math.sin(a) * rr, l, 6,
            (math.sin(a) > 0.2) and PAL.som or PAL.pelo, 2, math.deg(a), 0.1)
    end
    local m = B(pom, ox - 2, oy - 3, 132, PAL.pelo, 3)
    new("UIGradient", {Rotation=60, Color=ColorSequence.new(PAL.pelo, PAL.som)}, m)
    B(pom, ox + 14, oy + 16, 96, PAL.som2, 3, 0.55)               -- sombra lilás embaixo à direita
    for a = 0, 9 do
        local r = a * math.pi / 5 + 0.3
        B(pom, ox - 2 + math.cos(r) * 48, oy - 3 + math.sin(r) * 48, 24 + rnd:NextNumber() * 8,
            (math.sin(r) > 0.3) and PAL.som or PAL.pelo, 4)
    end
    B(pom, ox - 26, oy - 30, 50, Color3.new(1, 1, 1), 5, 0.12)   -- brilho em cima à esquerda

    return cont, pom
end

-- ---------- neve: cristais + bolinhas + bokeh ----------
local function neve(parent, vs, S)
    local r = Random.new()
    local pai = new("CanvasGroup", {Name="Neve", Size=UDim2.fromScale(1, 1),
        BackgroundTransparency=1, ZIndex=2}, parent)
    local function cair(f, x0, y0, v, dx)                 -- v = telas por segundo
        tw(f, math.max(0.5, (1.1 - y0) / v), {Position=UDim2.fromScale(x0 + dx, 1.1)}, Enum.EasingStyle.Linear)
    end
    local function fx(x) return (vs.X / 2 + (x - 724) * S) / vs.X end   -- foto -> tela (fração)
    local function fy(y) return (vs.Y / 2 + (y - 543) * S) / vs.Y end

    -- bokeh (círculos fraquinhos ao fundo)
    for _, b in ipairs({{185,610,64},{1305,862,64},{325,715,52},{1305,768,44},{130,350,22},
                        {1137,263,24},{720,100,22},{1100,640,40}}) do
        local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromScale(fx(b[1]), fy(b[2])),
            Size=UDim2.fromOffset(b[3] * S, b[3] * S), BackgroundColor3=NEON,
            BackgroundTransparency=0.94, BorderSizePixel=0}, pai)
        new("UICorner", {CornerRadius=UDim.new(0.5, 0)}, f)
    end

    -- cristais nas posições da foto (x, y, tamanho, transparência)
    for _, c in ipairs({
        {315,222,68,0.25},{298,653,74,0.25},{1053,520,68,0.25},{998,270,46,0.3},
        {885,98,30,0.3},{153,107,28,0.4},{397,166,26,0.55},{1127,733,42,0.3},
        {530,694,30,0.35},{1156,237,22,0.6},{1166,157,18,0.55},{33,155,22,0.55},
        {120,845,24,0.4},{179,528,18,0.4},{740,727,20,0.45},{45,940,22,0.6},
        {468,992,18,0.5},{878,1034,22,0.45},{1167,998,26,0.5},{1030,708,16,0.4},
        {1353,327,14,0.5},{1388,585,18,0.55},{439,620,16,0.6},
    }) do
        local x0, y0 = fx(c[1]), fy(c[2])
        local g = cristal(pai, UDim2.fromScale(x0, y0), c[3] * S, c[4])
        cair(g, x0, y0, r:NextNumber(0.13, 0.22), r:NextNumber(-0.02, 0.02))
        tw(g, 3, {Rotation=(r:NextNumber(0, 1) > 0.5) and 40 or -40}, Enum.EasingStyle.Linear)
    end
    -- alguns cristais extras para encher as laterais da tela
    for i = 1, math.max(4, math.floor(NEVE_QTD / 10)) do
        local x0, y0 = r:NextNumber(0.02, 0.98), r:NextNumber(-0.05, 0.7)
        local g = cristal(pai, UDim2.fromScale(x0, y0), r:NextNumber(9, 15), r:NextNumber(0.3, 0.55))
        cair(g, x0, y0, r:NextNumber(0.15, 0.26), r:NextNumber(-0.04, 0.04))
        tw(g, 3, {Rotation=(r:NextNumber(0, 1) > 0.5) and 90 or -90}, Enum.EasingStyle.Linear)
    end
    -- bolinhas finas (as maiores são mais suaves e rápidas = profundidade)
    for i = 1, NEVE_QTD do
        local d = r:NextNumber(1.6, 4.2)
        local q = d / 4.2
        local x0, y0 = r:NextNumber(0, 1), r:NextNumber(-0.1, 0.75)
        local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromScale(x0, y0),
            Size=UDim2.fromOffset(d, d), BackgroundColor3=Color3.fromRGB(235, 244, 255),
            BackgroundTransparency=0.2 + 0.45 * q * q, BorderSizePixel=0}, pai)
        new("UICorner", {CornerRadius=UDim.new(1, 0)}, f)
        cair(f, x0, y0, 0.2 + 0.28 * q, r:NextNumber(-0.05, 0.02))
    end
    return pai
end

local function run()
    local parent = safeParent()
    pcall(function() local o = parent:FindFirstChild("NERO_ABERTURA") if o then o:Destroy() end end)
    local gui = new("ScreenGui", {Name="NERO_ABERTURA", ResetOnSpawn=false, IgnoreGuiInset=true,
        ZIndexBehavior=Enum.ZIndexBehavior.Sibling, DisplayOrder=1000}, parent)

    local som
    local ok, err = pcall(function()
        local t0 = os.clock()
        local vs = tela()
        local S = math.min(vs.X / PW, vs.Y / PH) * TAMANHO

        -- música da abertura
        if MUSICA then
            local okS, s = pcall(function()
                return new("Sound", {Name="NERO_MUSICA", SoundId="rbxassetid://" .. tostring(MUSICA_ID),
                    Volume=MUSICA_VOL, TimePosition=MUSICA_INI, Looped=false}, SoundService)
            end)
            if okS then
                som = s
                pcall(function() som:Play() end)
                if MUSICA_FICA then pcall(function() som.Ended:Connect(function() som:Destroy() end) end) end
            end
        end

        -- tela preta
        local fundo = new("Frame", {Name="Fundo", Size=UDim2.fromScale(1, 1), BackgroundColor3=Color3.new(0, 0, 0),
            BackgroundTransparency=1, BorderSizePixel=0, ZIndex=1}, gui)
        tw(fundo, 0.25, {BackgroundTransparency=FUNDO})

        -- neve (atrás de tudo)
        local neveCG
        if NEVE then neveCG = neve(gui, vs, S) end

        -- cena (tudo desenhado nas coordenadas da foto e escalado para a tela)
        local cena = new("CanvasGroup", {Name="Cena", AnchorPoint=Vector2.new(0.5, 0.5),
            Position=UDim2.fromScale(0.5, 0.5), Size=UDim2.fromOffset(PW, PH),
            BackgroundTransparency=1, ZIndex=3}, gui)
        new("UIScale", {Scale=S}, cena)

        -- aura quente atrás do N
        if AURA then
            for _, a in ipairs({{900, 0.975}, {680, 0.965}, {480, 0.95}}) do
                local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(NCX, NCY),
                    Size=UDim2.fromOffset(a[1], a[1]), BackgroundColor3=NEON, BackgroundTransparency=1,
                    BorderSizePixel=0, ZIndex=1}, cena)
                new("UICorner", {CornerRadius=UDim.new(0.5, 0)}, f)
                tw(f, 0.7, {BackgroundTransparency=a[2]})
            end
        end

        -- N grosso com neon
        local logo = new("Frame", {Name="N", AnchorPoint=Vector2.new(0.5, 0.5),
            Position=UDim2.fromOffset(NCX, NCY), Size=UDim2.fromOffset(NW, NH),
            BackgroundTransparency=1, ZIndex=2}, cena)
        local camadas, brilhos = {}, {}
        for _, d in ipairs({
            {e=64, cor=NEON, tr=0.975, z=1, brilho=true},
            {e=46, cor=NEON, tr=0.95,  z=2, brilho=true},
            {e=28, cor=NEON, tr=0.90,  z=3, brilho=true},
            {e=13, cor=NEON, tr=0.78,  z=4, brilho=true},
            {e=5,  cor=Color3.fromRGB(255, 170, 60), tr=0.45, z=5, brilho=true},
            {e=0,  cor=Color3.fromRGB(255, 206, 112), tr=0, z=6},          -- borda dourada
            {e=-3, cor=PAL.fio, tr=0.12, z=7},                             -- linha clara interna
            {e=-6, cor=Color3.fromRGB(246, 104, 8), tr=0, z=8,             -- miolo laranja
             grad=ColorSequence.new(Color3.fromRGB(255, 140, 32), Color3.fromRGB(236, 86, 0)),
             shade=Color3.fromRGB(170, 44, 0)},
        }) do
            local c = buildN(logo, d.e, d.cor, d.tr, d.z, d.grad, d.shade)
            camadas[#camadas + 1] = c
            if d.brilho then brilhos[#brilhos + 1] = c end
        end

        -- laço + azevinho e gorro (começam escondidos)
        local laco, lacoEsc
        if LACO then laco, lacoEsc = buildLaco(cena) end
        local gorro, pom
        if GORRO then gorro, pom = buildGorro(cena) end

        -- "Bem-vindo, apelido" + linha brilhante
        local bv, lnGlow, lnMain, lnCore
        if BEMVINDO then
            local nome = nomeJogador()
            local tam = BV_TAM
            pcall(function()
                local w = TextService:GetTextSize(TEXTO_BV .. " " .. nome, BV_TAM, FONTE_B,
                    Vector2.new(4000, 300)).X
                if w > 760 then tam = math.max(28, math.floor(BV_TAM * 760 / w)) end
            end)
            bv = new("TextLabel", {Name="BemVindo", AnchorPoint=Vector2.new(0.5, 0.5),
                Position=UDim2.fromOffset(732, 858), Size=UDim2.fromOffset(1100, 100),
                BackgroundTransparency=1, RichText=true,
                Text=TEXTO_BV .. ' <font color="' .. hex(NEON) .. '">' .. escapar(nome) .. '</font>',
                TextColor3=COR_TXT, Font=FONTE_B, TextSize=tam, TextTransparency=1,
                TextXAlignment=Enum.TextXAlignment.Center, ZIndex=3}, cena)
            local function linha(h, tr, cor, w, grad)
                local f = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(725, 899),
                    Size=UDim2.fromOffset(0, h), BackgroundColor3=cor, BackgroundTransparency=tr,
                    BorderSizePixel=0, ZIndex=3}, cena)
                new("UIGradient", {Transparency=grad}, f)
                f:SetAttribute("w", w)
                return f
            end
            local gGlow = NumberSequence.new({kp(0, 1), kp(0.5, 0), kp(1, 1)})
            local gMain = NumberSequence.new({kp(0, 1), kp(0.2, 0.55), kp(0.5, 0), kp(0.8, 0.55), kp(1, 1)})
            lnGlow = linha(18, 0.82, NEON, 740, gGlow)
            lnMain = linha(4, 0, NEON, 740, gMain)
            lnCore = linha(4, 0, Color3.fromRGB(255, 214, 150), 260, gMain)
        end

        -- status no canto superior direito (proporcional à tela)
        local K    = math.max(0.62, vs.Y / PH) * ESC_STATUS
        local tsz  = math.floor(23 * K + 0.5)
        local largura, dw = #TEXTO * tsz * 0.55, tsz * 1.1
        pcall(function()
            largura = TextService:GetTextSize(TEXTO, tsz, FONTE_S, Vector2.new(1000, 100)).X + 2
            dw = TextService:GetTextSize(" ...", tsz, FONTE_S, Vector2.new(1000, 100)).X + 4
        end)
        local dotD   = math.floor(18 * K + 0.5)
        local gap    = math.floor(19 * K + 0.5)
        local rowH   = math.floor(tsz * 1.35)
        local rowW   = dotD + gap + largura + dw
        local margem = math.floor(46 * K)
        local topo   = math.floor(53 * K - rowH / 2)
        local caixa = new("Frame", {Name="Status", AnchorPoint=Vector2.new(1, 0),
            Position=UDim2.new(1, rowW + 60, 0, topo), Size=UDim2.fromOffset(rowW, rowH),
            BackgroundTransparency=1, ZIndex=4}, gui)

        local halo = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(dotD / 2, rowH / 2),
            Size=UDim2.fromOffset(dotD * 2.4, dotD * 2.4), BackgroundColor3=NEON,
            BackgroundTransparency=0.86, BorderSizePixel=0}, caixa)
        new("UICorner", {CornerRadius=UDim.new(1, 0)}, halo)
        local ponto = new("Frame", {AnchorPoint=Vector2.new(0.5, 0.5), Position=UDim2.fromOffset(dotD / 2, rowH / 2),
            Size=UDim2.fromOffset(dotD, dotD), BackgroundColor3=NEON, BorderSizePixel=0}, caixa)
        new("UICorner", {CornerRadius=UDim.new(1, 0)}, ponto)
        loop(ponto, 0.5, {BackgroundTransparency=0.55})
        loop(halo, 0.5, {BackgroundTransparency=0.95})

        new("TextLabel", {Size=UDim2.fromOffset(largura, rowH), Position=UDim2.fromOffset(dotD + gap, 0),
            BackgroundTransparency=1, Text=TEXTO, TextColor3=COR_TXT, Font=FONTE_S, TextSize=tsz,
            TextXAlignment=Enum.TextXAlignment.Left, TextYAlignment=Enum.TextYAlignment.Center}, caixa)
        local pontos = new("TextLabel", {Size=UDim2.fromOffset(dw + 10, rowH),
            Position=UDim2.fromOffset(dotD + gap + largura - 2, 0),
            BackgroundTransparency=1, Text=" .", TextColor3=COR_TXT, Font=FONTE_S, TextSize=tsz,
            TextXAlignment=Enum.TextXAlignment.Left, TextYAlignment=Enum.TextYAlignment.Center}, caixa)

        -- linha laranja embaixo do status (some nas pontas, brilha no meio)
        local gS = NumberSequence.new({kp(0, 1), kp(0.2, 0.5), kp(0.5, 0), kp(0.8, 0.5), kp(1, 1)})
        local ly = math.floor(rowH / 2 + 30 * K)
        local lx, lw = math.floor(-6 * K), rowW + math.floor(26 * K)
        local sGl = new("Frame", {Position=UDim2.fromOffset(lx, ly - 3), Size=UDim2.fromOffset(lw, 7),
            BackgroundColor3=NEON, BackgroundTransparency=0.6, BorderSizePixel=0}, caixa)
        new("UIGradient", {Transparency=gS}, sGl)
        local sLn = new("Frame", {Position=UDim2.fromOffset(lx, ly - 1), Size=UDim2.fromOffset(lw, 2),
            BackgroundColor3=NEON, BorderSizePixel=0}, caixa)
        new("UIGradient", {Transparency=gS}, sLn)

        tw(caixa, 0.4, {Position=UDim2.new(1, -margem, 0, topo)}, Enum.EasingStyle.Back)

        -- pontinhos:  .   ..   ...
        local rodando = true
        task.spawn(function()
            local seq, i = {" .", " ..", " ..."}, 0
            while rodando and gui.Parent do
                i = i % 3 + 1
                pontos.Text = seq[i]
                task.wait(0.3)
            end
        end)

        -- desenha o N (sobe, desce na diagonal, sobe)
        local function crescer(nome, dur)
            for _, n in ipairs(camadas) do
                local alvo = (nome == "D") and UDim2.new(1, 0, 1, 0) or n.alvo
                tw(n[nome], dur, {Size=alvo}, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
            end
            task.wait(dur)
        end
        task.wait(0.1)
        crescer("L", 0.25)
        crescer("D", 0.3)
        crescer("R", 0.25)

        -- brilho do N respirando
        for _, c in ipairs(brilhos) do
            for _, nome in ipairs({"L", "D", "R"}) do
                loop(c[nome], 0.9, {BackgroundTransparency=math.max(0, c.tr - 0.18)})
            end
        end

        -- laço aparece com um "pop"
        if laco then
            laco.Visible = true
            tw(lacoEsc, 0.45, {Scale=1}, Enum.EasingStyle.Back)
        end

        -- gorro cai no N (quica) e depois balança de leve
        if gorro then
            task.spawn(function()
                local gx, gy = gorro.Position.X.Offset, gorro.Position.Y.Offset
                gorro.Position = UDim2.fromOffset(gx - 20, gy - 110)
                gorro.Rotation = GORRO_ROT - 30
                gorro.Visible = true
                tw(gorro, 0.6, {Position=UDim2.fromOffset(gx, gy), Rotation=GORRO_ROT}, Enum.EasingStyle.Bounce)
                task.wait(0.7)
                if gui.Parent then
                    loop(gorro, 1.2, {Rotation=GORRO_ROT + 3})
                    loop(pom, 0.7, {Position=UDim2.fromOffset(2, 4)})
                end
            end)
        end

        -- boas-vindas sobem suavemente e a linha se abre
        if bv then
            task.spawn(function()
                task.wait(0.15)
                if gui.Parent then
                    tw(bv, 0.5, {TextTransparency=0, Position=UDim2.fromOffset(732, 840)})
                    for _, ln in ipairs({lnGlow, lnMain, lnCore}) do
                        tw(ln, 0.7, {Size=UDim2.fromOffset(ln:GetAttribute("w"), ln.Size.Y.Offset)})
                    end
                end
            end)
        end

        -- espera o resto do tempo
        local resto = DURACAO - (os.clock() - t0) - 0.8
        if resto > 0 then task.wait(resto) end
        rodando = false
        pontos.Text = " ..."

        -- clarão final e saída suave
        for _, c in ipairs(brilhos) do
            for _, nome in ipairs({"L", "D", "R"}) do
                tw(c[nome], 0.2, {BackgroundTransparency=math.max(0.25, c.tr - 0.4)})
            end
        end
        task.wait(0.25)
        if som and not MUSICA_FICA then tw(som, 0.55, {Volume=0}) end   -- música some junto
        tw(fundo, 0.5, {BackgroundTransparency=1})
        tw(cena, 0.5, {GroupTransparency=1})
        if neveCG then tw(neveCG, 0.5, {GroupTransparency=1}) end
        for _, d in ipairs(caixa:GetDescendants()) do
            if d:IsA("TextLabel") then
                tw(d, 0.5, {TextTransparency=1})
            elseif d:IsA("Frame") then
                tw(d, 0.5, {BackgroundTransparency=1})
            end
        end
        task.wait(0.55)
    end)

    if not ok then warn("[NERO abertura] " .. tostring(err)) end
    if som and not MUSICA_FICA then pcall(function() som:Destroy() end) end
    gui:Destroy()
end

if AGUARDAR then run() else task.spawn(run) end
end
--==================== FIM DA ABERTURA ====================

-- ==========================================================
-- NERO FE v20.0 [PREMIUM OMNI EDITION]
-- Logica Avançada, Adaptador de Jogos Dinâmico e Interface Premium
-- Criadores: Dark & DemonFrota
-- ==========================================================
getgenv().NERO_FE_LOADED = nil 
task.wait(0.1)
getgenv().NERO_FE_LOADED = true

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RS = game:GetService("RunService")
local TS = game:GetService("TweenService")
local StarterGui = game:GetService("StarterGui")
local Lighting = game:GetService("Lighting")
local LP = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local NERO = {
    ESP = false, Aimbot = false, Fly = false, Noclip = false,
    Kick = false, Shaders = false, Emotes = false, Antifling = false,
    Imortal = false, Tornado = false, Invisible = false,
    Backpack = false, Beijo = false, FlipCar = false, Launch = false,
    Speed = false, SpeedVal = 50, Jump = false,
    FOV = 150, TornadoRaio = 50, TornadoForca = 1000,
    TargetName = "", SavedPos = nil,
    Rainbow = false, Trail = false, DiscoSky = false, Spinbot = false, MoonGravity = false,
    Connections = {},
    
    -- [PREMIUM OMNI MODES]
    QuantumTrigger = false, AetherMagnet = false, ChronosOverdrive = false,
    MatrixDesync = false, GameSpecificMod1 = false, GameSpecificMod2 = false,
    
    -- [FUNÇÕES PREMIUM]
    Blackhole = false, Midas = false, FlingAura = false,
    TimeStop = false, Hitbox = false, UltraInstinct = false, FakeLag = false,
    
    -- [NOVAS FUNÇÕES VISÍVEIS FE]
    FlingAll = false, GlitchWalk = false, ChatSpam = false
}

local C = {
    bg = Color3.fromRGB(0, 0, 0),         
    surface = Color3.fromRGB(15, 15, 15),    
    tabBg = Color3.fromRGB(10, 10, 10),      
    primary = Color3.fromRGB(255, 85, 0),  -- Laranja mais forte
    text = Color3.fromRGB(255, 255, 255),
    subtext = Color3.fromRGB(160, 160, 170),
    premium = Color3.fromRGB(255, 165, 50), -- Laranja premium mais forte
    premiumBg = Color3.fromRGB(20, 10, 0)
}

local GameName = "Universal Sandbox"
local placeId = game.PlaceId

if placeId == 2753915549 or placeId == 4442272186 then
    GameName = "Blox Fruits"
elseif placeId == 4924922222 then
    GameName = "Brookhaven RP"
elseif placeId == 13772394625 then
    GameName = "Blade Ball"
elseif placeId == 6872265039 then
    GameName = "BedWars"
else
    pcall(function()
        local marketInfo = game:GetService("MarketplaceService"):GetProductInfo(placeId)
        if marketInfo and marketInfo.Name then GameName = marketInfo.Name end
    end)
end

local function Notify(texto)
    pcall(function()
        StarterGui:SetCore("SendNotification", { Title = "NERO FE", Text = texto, Duration = 3, Icon = "rbxassetid://10859948480" })
    end)
end

-- Gui declarada aqui em cima para o PremiumNotify enxergar (antes ele lia um "Gui" global vazio)
local Gui

local function PremiumNotify(title, desc)
    task.spawn(function()
        if not Gui:FindFirstChild("PremiumNotifyContainer") then
            local pContainer = Instance.new("Frame", Gui)
            pContainer.Name = "PremiumNotifyContainer"
            pContainer.Size = UDim2.new(0, 280, 1, 0)
            pContainer.Position = UDim2.new(1, -290, 0, 0)
            pContainer.BackgroundTransparency = 1
        end
        local pNotify = Instance.new("Frame")
        pNotify.Size = UDim2.new(0, 260, 0, 70)
        pNotify.Position = UDim2.new(1, 30, 0.8, 0)
        pNotify.BackgroundColor3 = Color3.fromRGB(18, 17, 20)
        pNotify.Parent = Gui
        Instance.new("UICorner", pNotify).CornerRadius = UDim.new(0, 12)
        local stroke = Instance.new("UIStroke", pNotify)
        stroke.Color = C.premium; stroke.Thickness = 1.5
        local gradient = Instance.new("UIGradient", pNotify)
        gradient.Color = ColorSequence.new({ ColorSequenceKeypoint.new(0, C.primary), ColorSequenceKeypoint.new(1, C.premium) })
        
        local tLbl = Instance.new("TextLabel", pNotify)
        tLbl.Size = UDim2.new(1, -20, 0, 25); tLbl.Position = UDim2.new(0, 12, 0, 6)
        tLbl.BackgroundTransparency = 1; tLbl.Text = "👑 " .. title:upper()
        tLbl.TextColor3 = Color3.fromRGB(255, 255, 255); tLbl.Font = Enum.Font.GothamBold
        tLbl.TextSize = 13; tLbl.TextXAlignment = Enum.TextXAlignment.Left
        
        local dLbl = Instance.new("TextLabel", pNotify)
        dLbl.Size = UDim2.new(1, -24, 0, 35); dLbl.Position = UDim2.new(0, 12, 0, 28)
        dLbl.BackgroundTransparency = 1; dLbl.Text = desc
        dLbl.TextColor3 = Color3.fromRGB(200, 200, 210); dLbl.Font = Enum.Font.Gotham
        dLbl.TextSize = 10; dLbl.TextXAlignment = Enum.TextXAlignment.Left; dLbl.TextWrapped = true
        
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://138084657"; sound.Volume = 0.6; sound:Play()
        game.Debris:AddItem(sound, 2)
        
        TS:Create(pNotify, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(1, -280, 0.8, 0)}):Play()
        task.wait(3.5)
        TS:Create(pNotify, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Position = UDim2.new(1, 30, 0.8, 0)}):Play()
        task.wait(0.3)
        pNotify:Destroy()
    end)
end

-- ==================== CONFETES (DESATIVADO) ====================
local function DispararConfetes(alvoGui)
    -- vazio de propósito: não mostra nada
end

local function getSafeParent()
    if gethui then return gethui() end
    local success, coreGui = pcall(function() return game:GetService("CoreGui") end)
    if success and coreGui then return coreGui end
    return LP:WaitForChild("PlayerGui")
end

local targetParent = getSafeParent()
local oldGui = targetParent:FindFirstChild("NERO_HTML")
if oldGui then oldGui:Destroy() end

Gui = Instance.new("ScreenGui")
Gui.Name = "NERO_HTML"
Gui.ResetOnSpawn = false
Gui.Parent = targetParent
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.IgnoreGuiInset = true

-- ===== TAMANHO EXATO SOLICITADO: 480x360 E CENTRALIZADO =====
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 360, 0, 301)  -- Ajustado perfeitamente para 480x360
Main.AnchorPoint = Vector2.new(0.5, 0.5) 
Main.Position = UDim2.new(0.5, 0, 0.5, 0)  
Main.BackgroundColor3 = C.bg
Main.BorderSizePixel = 0
Main.Parent = Gui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 24)  -- Alterado para 24px

local BorderGlow = Instance.new("UIStroke", Main)
BorderGlow.Color = C.primary; BorderGlow.Thickness = 2
BorderGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
local TweenInfoPulse = TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
TS:Create(BorderGlow, TweenInfoPulse, {Transparency = 0.8}):Play()

-- ==================== ABAS VERTICAIS NA DIREITA ====================
local TabFrame = Instance.new("ScrollingFrame")
TabFrame.Size = UDim2.new(0, 90, 1, -40)
TabFrame.Position = UDim2.new(1, -110, 0, 20)
TabFrame.BackgroundTransparency = 1
TabFrame.ScrollBarThickness = 2
TabFrame.ScrollBarImageColor3 = C.primary
TabFrame.ScrollingDirection = Enum.ScrollingDirection.Y
TabFrame.CanvasSize = UDim2.new(0, 0, 0, 420)
TabFrame.Parent = Main
TabFrame.Active = false
TabFrame.Selectable = false

local tabs = {}
local tabNames = {"HUNTERS", "MAYHEM", "Teleporte", "VISUAIS", "CRÉDITOS", "NEXUS", "OMNIVERSE", "CATACLYSM", "MATRIX", "MIRAGE", "OVERDRIVE", "NETWORK", "shaders"}
local tabContainers = {}

local tabBtnHeight = 30
local tabBtnGap = 5

for i, name in ipairs(tabNames) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, tabBtnHeight)
    btn.Position = UDim2.new(0, 0, 0, (i-1) * (tabBtnHeight + tabBtnGap))
    btn.BackgroundColor3 = i == 1 and C.primary or C.tabBg
    btn.Text = name
    btn.TextColor3 = i == 1 and C.text or (name == "OMNIVERSE" and C.premium or C.primary)
    btn.TextSize = 8; btn.Font = Enum.Font.GothamBold; btn.Parent = TabFrame
    btn.ZIndex = 2
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 10)

    if i == 1 then
        local bs = Instance.new("UIStroke", btn); bs.Color = C.primary; bs.Transparency = 0.6
    elseif name == "OMNIVERSE" then
        local bs = Instance.new("UIStroke", btn); bs.Color = C.premium; bs.Transparency = 0.4
    end

    local cont = Instance.new("ScrollingFrame")
    cont.Size = UDim2.new(1, -130, 1, -40)
    cont.Position = UDim2.new(0, 20, 0, 20)
    cont.BackgroundTransparency = 1
    cont.ScrollBarThickness = 2
    cont.ScrollBarImageColor3 = C.primary
    cont.CanvasSize = UDim2.new(0, 0, 0, 650)
    cont.Visible = i == 1; cont.Parent = Main
    cont.ZIndex = 1
    tabContainers[i] = cont
    table.insert(tabs, btn)
end
TabFrame.CanvasSize = UDim2.new(0, 0, 0, #tabNames * (tabBtnHeight + tabBtnGap))

-- troca de aba (o clique normal e a busca usam a mesma função)
local function SelecionarAba(i)
    for j, b in ipairs(tabs) do
        local active = (j == i)
        if tabNames[j] == "OMNIVERSE" then
            b.BackgroundColor3 = active and C.premium or C.tabBg
            b.TextColor3 = active and Color3.fromRGB(0,0,0) or C.premium
        else
            b.BackgroundColor3 = active and C.primary or C.tabBg
            b.TextColor3 = active and C.text or C.primary
        end
        tabContainers[j].Visible = active
        local stroke = b:FindFirstChildOfClass("UIStroke")
        if stroke then stroke:Destroy() end
        if active then
            local bs = Instance.new("UIStroke", b)
            bs.Color = tabNames[j] == "OMNIVERSE" and C.premium or C.primary; bs.Transparency = 0.5
        end
    end
end

for i, btn in ipairs(tabs) do
    btn.MouseButton1Click:Connect(function()
        SelecionarAba(i)
    end)
end

-- ==================== BOTÃO DE FECHAR ====================
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -40, 0, 10)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "X"
CloseBtn.TextColor3 = C.subtext
CloseBtn.TextSize = 18; CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.ZIndex = 100
CloseBtn.Parent = Main

-- ==========================================================
-- GUI ARRASTÁVEL
-- Segure e arraste pelas BORDAS da janela (a faixa de 20px em volta).
-- Não atrapalha rolar as abas nem os toggles, porque a faixa
-- fica só na margem, fora das listas.
-- A janela nunca sai da tela e lembra onde você deixou.
-- ==========================================================
do
    -- >>> AJUSTE: espessura da faixa de arrastar (em pixels) <<<
    local ARRASTAR_BORDA = 20

    local arrastando = false
    local entradaAtual = nil
    local inicioToque = Vector2.new(0, 0)
    local inicioCentro = Vector2.new(0, 0)

    -- onde está o centro da janela, em pixels
    local function centroAtual()
        local p, t = Main.Position, Gui.AbsoluteSize
        return Vector2.new(p.X.Scale * t.X + p.X.Offset, p.Y.Scale * t.Y + p.Y.Offset)
    end

    -- põe o centro da janela num lugar, sempre mantendo ela inteira dentro da tela
    local function aplicarCentro(cx, cy)
        local t = Gui.AbsoluteSize
        if t.X <= 0 or t.Y <= 0 then return end
        local mw, mh = Main.AbsoluteSize.X / 2, Main.AbsoluteSize.Y / 2
        if t.X > mw * 2 then cx = math.clamp(cx, mw, t.X - mw) else cx = t.X / 2 end
        if t.Y > mh * 2 then cy = math.clamp(cy, mh, t.Y - mh) else cy = t.Y / 2 end
        Main.Position = UDim2.new(cx / t.X, 0, cy / t.Y, 0)
    end

    local function parar()
        arrastando = false
        entradaAtual = nil
    end

    local function comecar(input)
        if arrastando then return end
        local tipo = input.UserInputType
        if tipo ~= Enum.UserInputType.MouseButton1 and tipo ~= Enum.UserInputType.Touch then return end
        arrastando = true
        entradaAtual = input
        inicioToque = Vector2.new(input.Position.X, input.Position.Y)
        inicioCentro = centroAtual()
        local con
        con = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                if entradaAtual == input then parar() end
                con:Disconnect()
            end
        end)
    end

    local function criarAlca(nome, pos, tam)
        local f = Instance.new("Frame")
        f.Name = nome
        f.BackgroundTransparency = 1
        f.BorderSizePixel = 0
        f.Active = true
        f.Position = pos
        f.Size = tam
        f.ZIndex = 3
        f.Parent = Main
        f.InputBegan:Connect(comecar)
    end

    local B = ARRASTAR_BORDA
    criarAlca("AlcaTopo",  UDim2.new(0, 0, 0, 0),  UDim2.new(1, 0, 0, B))
    criarAlca("AlcaBaixo", UDim2.new(0, 0, 1, -B), UDim2.new(1, 0, 0, B))
    criarAlca("AlcaEsq",   UDim2.new(0, 0, 0, 0),  UDim2.new(0, B, 1, 0))
    criarAlca("AlcaDir",   UDim2.new(1, -B, 0, 0), UDim2.new(0, B, 1, 0))

    UIS.InputChanged:Connect(function(input)
        if not arrastando then return end
        local tipo = input.UserInputType
        if tipo == Enum.UserInputType.MouseMovement then
            -- soltou o botão fora da janela? então para de arrastar
            if not UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
                parar()
                return
            end
        elseif tipo == Enum.UserInputType.Touch then
            if input ~= entradaAtual then return end -- só o dedo que começou o arrasto
        else
            return
        end
        local d = Vector2.new(input.Position.X, input.Position.Y) - inicioToque
        aplicarCentro(inicioCentro.X + d.X, inicioCentro.Y + d.Y)
    end)

    UIS.InputEnded:Connect(function(input)
        if not arrastando then return end
        if input == entradaAtual then
            parar()
        elseif input.UserInputType == Enum.UserInputType.MouseButton1
            and entradaAtual and entradaAtual.UserInputType == Enum.UserInputType.MouseButton1 then
            parar()
        end
    end)

    -- minimizou? para o arrasto. Voltou? garante que a janela está dentro da tela
    -- (ex.: se você girou o celular enquanto ela estava fechada)
    Main:GetPropertyChangedSignal("Visible"):Connect(function()
        parar()
        if Main.Visible then
            local c = centroAtual()
            aplicarCentro(c.X, c.Y)
        end
    end)
end

-- ==================== BOTÃO MINIMIZAR (N) ====================
-- >>> AJUSTES DO BOTÃO N: mexa só aqui <<<
local N_ESPERA        = 3    -- segundos parado antes de começar a ficar transparente
local N_TEMPO_SUMIR   = 1.2  -- quanto tempo a animação de ficar transparente leva
local N_TEMPO_VOLTAR  = 0.2  -- quanto tempo a animação de voltar ao normal leva
local N_TRANSPARENCIA = 0.8  -- 0 = normal, 1 = invisível (mesmo invisível, o botão continua clicável)

local NFContainer = Instance.new("Frame")
NFContainer.Size = UDim2.new(0, 50, 0, 50)
NFContainer.Position = UDim2.new(0, 15, 0, 75)  
NFContainer.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
NFContainer.Visible = false
NFContainer.Parent = Gui
Instance.new("UICorner", NFContainer).CornerRadius = UDim.new(0, 25)

local NFStroke = Instance.new("UIStroke", NFContainer)
NFStroke.Color = C.primary; NFStroke.Thickness = 1.2  -- Borda mais fina
NFStroke.Transparency = 0  -- Sem transparência (cor mais forte)
-- (o pulso antigo da borda foi tirado: ele brigava com o efeito de transparência e causava bug)

local NFBtn = Instance.new("TextButton")
NFBtn.Size = UDim2.new(1,0,1,0)
NFBtn.BackgroundTransparency = 1
NFBtn.Text = "N"
NFBtn.TextColor3 = C.primary
NFBtn.TextSize = 20
NFBtn.Font = Enum.Font.GothamBold
NFBtn.Parent = NFContainer

do
    local nTweens = {}
    local nId = 0
    local nHover = false

    local function nCancelar()
        for _, t in ipairs(nTweens) do t:Cancel() end
        nTweens = {}
    end

    -- anima fundo, borda e letra do N juntos, sempre cancelando a animação anterior
    local function nIrPara(valor, tempo)
        nCancelar()
        local info = TweenInfo.new(tempo, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
        nTweens[1] = TS:Create(NFContainer, info, {BackgroundTransparency = valor})
        nTweens[2] = TS:Create(NFStroke, info, {Transparency = valor})
        nTweens[3] = TS:Create(NFBtn, info, {TextTransparency = valor})
        for _, t in ipairs(nTweens) do t:Play() end
    end

    -- deixa o N normal e agenda ele ficar transparente depois de N_ESPERA segundos
    local function nAcordar()
        nId += 1
        local meuId = nId
        nIrPara(0, N_TEMPO_VOLTAR)
        task.delay(N_ESPERA, function()
            if meuId ~= nId then return end       -- apareceu outra coisa nesse meio tempo
            if not NFContainer.Visible then return end
            if nHover then return end             -- mouse em cima: não some
            nIrPara(N_TRANSPARENCIA, N_TEMPO_SUMIR)
        end)
    end

    -- volta tudo ao normal na hora (sem animação) e cancela qualquer contagem
    local function nResetar()
        nId += 1
        nHover = false
        nCancelar()
        NFContainer.BackgroundTransparency = 0
        NFStroke.Transparency = 0
        NFBtn.TextTransparency = 0
    end

    -- encostou/clicou no N: acorda (e a abertura da GUI acontece no clique, mesmo transparente)
    NFBtn.InputBegan:Connect(function(input)
        local tipo = input.UserInputType
        if tipo == Enum.UserInputType.MouseButton1 or tipo == Enum.UserInputType.Touch then
            nAcordar()
        end
    end)

    -- no PC: mouse em cima segura o N visível; saiu, começa a contar de novo
    NFBtn.MouseEnter:Connect(function()
        nHover = true
        nAcordar()
    end)
    NFBtn.MouseLeave:Connect(function()
        nHover = false
        if NFContainer.Visible then nAcordar() end
    end)

    CloseBtn.MouseButton1Click:Connect(function()
        Main.Visible = false
        NFContainer.Visible = true
        nAcordar()
    end)

    NFBtn.MouseButton1Click:Connect(function()
        Main.Visible = true
        NFContainer.Visible = false
        nResetar()
        -- (a janela volta exatamente onde você deixou, sem resetar a posição)
    end)
end

-- ==========================================================
-- BARRA DE PESQUISA + BUSCA ANIMADA (já dentro da GUI)
-- Usa direto as abas (tabs / tabContainers / TabFrame) do script,
-- sem procurar nada na tela e sem nenhum "return" que pare o script.
-- Fica filha do Main: some no Minimizar e volta quando abrir.
-- Acha tanto ABAS quanto TOGGLES (pelo nome do toggle ou da descrição).
-- ==========================================================
do
    -- >>> AJUSTES: mexa só aqui <<<
    local LUPA_X            = 0.647  -- posição horizontal da lupa (0 = esquerda do Main, 1 = direita)
    local LUPA_Y            = 0.030  -- posição vertical da lupa (0 = topo do Main)
    local LUPA_PX           = 12     -- tamanho da lupa em pixels
    local CAIXA_CENTRALIZAR = true   -- true = a caixa fica no MEIO EXATO entre o canto esquerdo do Main e a lupa (ignora o CAIXA_X)
    local CAIXA_X           = 0.325  -- só vale se CAIXA_CENTRALIZAR = false: onde a caixa começa (lado esquerdo)
    local CAIXA_L           = 0.300  -- largura da caixa (fração do Main)
    local CAIXA_ALTURA      = 15     -- altura da caixa em pixels
    local PLACEHOLDER       = "Pesquisar..."
    local COR_PLACEHOLDER   = C.primary                 -- cor do "Pesquisar..." (laranja)
    local FONTE_TEXTO       = Enum.Font.SourceSansLight -- fonte fina (sem negrito, sem brilho)
    local TAMANHO_TEXTO     = 13     -- tamanho do texto (essa fonte fina é menor, por isso 13)
    local TEXTO_ALINHAR     = "centro" -- onde o texto fica dentro da caixa: "esquerda", "centro" ou "direita"
    local BUSCA_ANIMADA     = true   -- true = ao digitar, um "dedo" rola e toca na aba certa; false = só troca a aba, sem dedo
    local MOSTRAR_TOGGLE    = true   -- true = depois da aba, o dedo também vai até o toggle e pisca ele (só mostra, NÃO liga)
    local BUSCA_INTELIGENTE = true   -- true = se não achar igualzinho, a busca corrige erro de digitação e entende palavras parecidas (ex.: "aimbott" acha "Aimbot", "voo" acha "Fly")
    local ESPERA_DIGITAR    = 0.6    -- segundos de pausa depois de digitar antes de buscar

    local Debris  = game:GetService("Debris")
    local LARANJA = C.primary
    local PRETO   = Color3.fromRGB(0, 0, 0)

    local Barra = Instance.new("Frame")
    Barra.Name = "NeroPesquisa"
    Barra.BackgroundTransparency = 1
    Barra.BorderSizePixel = 0
    Barra.Active = false
    Barra.Size = UDim2.new(1, 0, 1, 0)
    Barra.ZIndex = 200
    Barra.Parent = Main

    -- ---------- LUPA (traço + bolinha laranja + bolinha preta dentro) ----------
    local Lupa = Instance.new("Frame")
    Lupa.Name = "Lupa"
    Lupa.BackgroundTransparency = 1
    Lupa.BorderSizePixel = 0
    Lupa.AnchorPoint = Vector2.new(0.5, 0.5)
    Lupa.Position = UDim2.new(LUPA_X, 0, LUPA_Y, 0)
    Lupa.Size = UDim2.new(0, LUPA_PX, 0, LUPA_PX)
    Lupa.ZIndex = 21
    Lupa.Parent = Barra

    local Alca = Instance.new("Frame")
    Alca.Name = "Traco"
    Alca.AnchorPoint = Vector2.new(0.5, 0.5)
    Alca.Position = UDim2.new(0.755, 0, 0.755, 0)
    Alca.Size = UDim2.new(0.55, 0, 0.11, 0)
    Alca.Rotation = 45
    Alca.BackgroundColor3 = LARANJA
    Alca.BorderSizePixel = 0
    Alca.ZIndex = 22
    Alca.Parent = Lupa
    Instance.new("UICorner", Alca).CornerRadius = UDim.new(1, 0)

    local Anel = Instance.new("Frame")
    Anel.Name = "BolinhaLaranja"
    Anel.Position = UDim2.new(0, 0, 0, 0)
    Anel.Size = UDim2.new(0.68, 0, 0.68, 0)
    Anel.BackgroundColor3 = LARANJA
    Anel.BorderSizePixel = 0
    Anel.ZIndex = 22
    Anel.Parent = Lupa
    Instance.new("UICorner", Anel).CornerRadius = UDim.new(1, 0)

    local Furo = Instance.new("Frame")
    Furo.Name = "BolinhaPreta"
    Furo.Position = UDim2.new(0.16, 0, 0.16, 0)
    Furo.Size = UDim2.new(0.68, 0, 0.68, 0)
    Furo.BackgroundColor3 = PRETO
    Furo.BorderSizePixel = 0
    Furo.ZIndex = 23
    Furo.Parent = Anel
    Instance.new("UICorner", Furo).CornerRadius = UDim.new(1, 0)

    -- ---------- CAIXA DE TEXTO ----------
    -- o meio entre o canto esquerdo do Main (0) e a lupa (LUPA_X) é LUPA_X / 2
    local caixaX = CAIXA_X
    if CAIXA_CENTRALIZAR then
        caixaX = LUPA_X / 2 - CAIXA_L / 2
    end

    local Caixa = Instance.new("TextBox")
    Caixa.Name = "CaixaPesquisa"
    Caixa.AnchorPoint = Vector2.new(0, 0.5)
    Caixa.Position = UDim2.new(caixaX, 0, LUPA_Y, 0)
    Caixa.Size = UDim2.new(CAIXA_L, 0, 0, CAIXA_ALTURA)
    Caixa.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    Caixa.BorderSizePixel = 0
    Caixa.ClearTextOnFocus = false
    Caixa.Text = ""
    Caixa.PlaceholderText = PLACEHOLDER
    Caixa.PlaceholderColor3 = COR_PLACEHOLDER      -- "Pesquisar..." laranja
    Caixa.TextColor3 = Color3.fromRGB(255, 255, 255)
    Caixa.Font = FONTE_TEXTO                       -- fonte fina
    Caixa.TextSize = TAMANHO_TEXTO
    Caixa.TextTransparency = 0
    Caixa.TextStrokeTransparency = 1               -- sem contorno/brilho no texto
    Caixa.TextXAlignment = (TEXTO_ALINHAR == "esquerda" and Enum.TextXAlignment.Left)
        or (TEXTO_ALINHAR == "direita" and Enum.TextXAlignment.Right)
        or Enum.TextXAlignment.Center
    Caixa.TextYAlignment = Enum.TextYAlignment.Center
    Caixa.ZIndex = 21
    Caixa.Parent = Barra
    Instance.new("UICorner", Caixa).CornerRadius = UDim.new(0.5, 0)

    local Borda = Instance.new("UIStroke")
    Borda.Color = LARANJA
    Borda.Thickness = 1
    Borda.Transparency = 0.45
    -- ESSE era o "bloom": o contorno estava grudado no TEXTO (modo padrão).
    -- Agora ele contorna só a caixa, e o texto fica limpo.
    Borda.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    Borda.Parent = Caixa

    local Margem = Instance.new("UIPadding")
    Margem.PaddingLeft = UDim.new(0, 8)
    Margem.PaddingRight = UDim.new(0, 8)
    Margem.Parent = Caixa

    Caixa.Focused:Connect(function() Borda.Transparency = 0 end)
    Caixa.FocusLost:Connect(function() Borda.Transparency = 0.45 end)

    -- ==================== BUSCA ====================
    local MAPA_ACENTOS = {
        a = {"á", "à", "â", "ã", "ä", "Á", "À", "Â", "Ã", "Ä"},
        e = {"é", "è", "ê", "ë", "É", "È", "Ê", "Ë"},
        i = {"í", "ì", "î", "ï", "Í", "Ì", "Î", "Ï"},
        o = {"ó", "ò", "ô", "õ", "ö", "Ó", "Ò", "Ô", "Õ", "Ö"},
        u = {"ú", "ù", "û", "ü", "Ú", "Ù", "Û", "Ü"},
        c = {"ç", "Ç"},
    }
    local ACENTOS = {} -- "á" -> "a", "Ç" -> "c" ...
    for letra, lista in pairs(MAPA_ACENTOS) do
        for _, ch in ipairs(lista) do ACENTOS[ch] = letra end
    end

    -- minúsculo, sem acento e sem espaços nas pontas ("CRÉDITOS" vira "creditos")
    local function normalizar(t)
        t = tostring(t or "")
        t = t:gsub("[\194-\244][\128-\191]*", ACENTOS)
        t = t:lower()
        t = t:gsub("^%s+", "")
        t = t:gsub("%s+$", "")
        return t
    end

    -- nota do quanto o texto combina com o termo: 3 = igual, 2 = começa com, 1 = contém, 0 = não tem
    local function pontuar(texto, termo)
        local t = normalizar(texto)
        if t == termo then return 3 end
        if t:sub(1, #termo) == termo then return 2 end
        if t:find(termo, 1, true) then return 1 end
        return 0
    end

    -- ==================== BUSCA INTELIGENTE (a "IA" que corrige erro de digitação) ====================
    -- Só entra em ação quando a busca normal NÃO achou nada. Ela:
    --   1) corrige letra trocada, faltando ou sobrando ("aimbott", "blackhoel", "imortl")
    --   2) entende som parecido (ss/s, ph/f, ck/k, y/i, w/v, c/k, z/s, h mudo...)
    --   3) entende palavras parecidas em português e inglês (grupos logo abaixo)
    -- Roda 100% dentro do script: sem internet e sem chave.

    -- grupos de palavras que querem dizer a mesma coisa: digitou uma, acha as outras
    -- (pode colocar os seus: {"palavra1", "palavra2", ...} — só palavras soltas, sem espaço)
    local SINONIMOS = {
        {"voar", "voo", "voador", "fly", "flight"},
        {"atravessar", "parede", "fantasma", "noclip", "ghost"},
        {"velocidade", "correr", "corrida", "rapido", "speed", "run"},
        {"pular", "pulo", "salto", "jump"},
        {"invisivel", "invisible", "invisibilidade"},
        {"mira", "mirar", "aimbot", "aim"},
        {"imortal", "imortalidade", "invencivel", "god", "godmode"},
        {"buraco", "negro", "blackhole"},
        {"gravidade", "lua", "lunar", "moon", "gravity", "moongravity"},
        {"arcoiris", "rainbow", "colorido"},
        {"tornado", "redemoinho", "furacao"},
        {"carro", "veiculo", "car", "flipcar", "virar"},
        {"mochila", "backpack", "inventario"},
        {"beijo", "kiss"},
        {"lag", "fakelag", "travar"},
        {"spam", "chatspam", "flood", "chat"},
        {"teleporte", "teleportar", "teleport"},
        {"esp", "wallhack", "paredes"},
        {"hitbox", "hit"},
        {"tempo", "time", "timestop"},
        {"sombra", "sombras", "shader", "shaders", "luz", "grafico", "graficos"},
        {"emote", "emotes", "danca", "dancar", "dance"},
        {"antitapa", "antifling", "antipain", "pain", "tapa", "fling", "flingall"},
        {"rede", "network", "internet", "ping"},
        {"creditos", "credito", "credits", "criadores"},
        {"rastro", "rastros", "trail"},
        {"disco", "discosky", "ceu", "sky"},
        {"girar", "giro", "spin", "spinbot"},
        {"ouro", "midas", "gold"},
        {"kick", "expulsar", "chutar"},
        {"lancar", "lancamento", "launch"},
        {"instinto", "instinct", "ultra", "ultrainstinct"},
    }

    -- "som" da palavra: deixa palavras que se pronunciam parecido com a mesma cara
    local function fonetica(w)
        w = w:gsub("ph", "f")
        w = w:gsub("ch", "x")
        w = w:gsub("sh", "x")
        w = w:gsub("ck", "k")
        w = w:gsub("qu", "k")
        w = w:gsub("c([eiy])", "s%1")
        w = w:gsub("c", "k")
        w = w:gsub("q", "k")
        w = w:gsub("z", "s")
        w = w:gsub("x", "s")
        w = w:gsub("y", "i")
        w = w:gsub("w", "v")
        w = w:gsub("h", "")
        local n
        repeat -- letra repetida vira uma só ("aimbott" -> "aimbot")
            w, n = w:gsub("(%a)%1", "%1")
        until n == 0
        return w
    end

    -- quantas letras de diferença (trocada, faltando, sobrando ou duas letras invertidas)
    local function distancia(a, b, max)
        local la, lb = #a, #b
        if math.abs(la - lb) > max then return max + 1 end
        if la == 0 then return lb end
        if lb == 0 then return la end
        local d = {}
        for i = 0, la do d[i] = {[0] = i} end
        for j = 0, lb do d[0][j] = j end
        for i = 1, la do
            local ai = a:byte(i)
            for j = 1, lb do
                local bj = b:byte(j)
                local v = math.min(d[i-1][j] + 1, d[i][j-1] + 1, d[i-1][j-1] + (ai == bj and 0 or 1))
                if i > 1 and j > 1 and ai == b:byte(j-1) and a:byte(i-1) == bj then
                    v = math.min(v, d[i-2][j-2] + 1)
                end
                d[i][j] = v
            end
        end
        return d[la][lb]
    end

    -- quantos erros aceita, conforme o tamanho da palavra digitada
    local function tolerancia(n)
        if n <= 2 then return 0 end
        if n <= 5 then return 1 end
        if n <= 8 then return 2 end
        return 3
    end

    -- nota de uma palavra digitada (c) contra uma palavra do texto (t), as duas já no "som"
    local function notaPalavra(c, t)
        if c == t then return 2.5 end
        local n = #c
        if n >= 2 and t:sub(1, n) == c then return 2 end
        if n >= 3 and t:find(c, 1, true) then return 1 end
        local tol = tolerancia(n)
        if tol == 0 then return 0 end
        local melhor = 0
        local d = distancia(c, t, tol)
        if d <= tol then melhor = 0.95 - 0.2 * d end
        if n >= 3 and #t > n then -- digitou só o começo da palavra e ainda errou uma letra
            local dp = distancia(c, t:sub(1, n), tol)
            if dp <= tol and 0.8 - 0.2 * dp > melhor then melhor = 0.8 - 0.2 * dp end
        end
        return melhor
    end

    local GRUPOS = {}
    for _, g in ipairs(SINONIMOS) do
        local fg = {}
        for _, w in ipairs(g) do table.insert(fg, fonetica(normalizar(w))) end
        table.insert(GRUPOS, fg)
    end

    -- prepara o que foi digitado: cada palavra + as palavras parecidas dos grupos
    local function prepararConsulta(termo)
        local consulta = {}
        for w in normalizar(termo):gmatch("%w+") do
            local f = fonetica(w)
            local cands = {{f, 1}}
            if #w >= 3 then -- palavras curtas demais não puxam sinônimos
                for _, g in ipairs(GRUPOS) do
                    local casa = false
                    for _, gw in ipairs(g) do
                        if notaPalavra(f, gw) >= 0.7 then casa = true; break end
                    end
                    if casa then
                        for _, gw in ipairs(g) do table.insert(cands, {gw, 0.85}) end
                    end
                end
            end
            table.insert(consulta, cands)
        end
        if #consulta == 0 then return nil end
        return consulta
    end

    -- nota de um texto da GUI contra o que foi digitado (todas as palavras digitadas precisam combinar)
    local function pontuarInteligente(texto, consulta)
        if texto == nil or texto == "" then return 0 end
        local t = normalizar(texto)
        local palavras = {}
        for w in t:gmatch("%w+") do table.insert(palavras, fonetica(w)) end
        if #palavras == 0 then return 0 end
        local junto = table.concat(palavras) -- pra achar palavra colada ("flingaura")
        local total = 0
        for _, cands in ipairs(consulta) do
            local melhor = 0
            for _, cand in ipairs(cands) do
                local c, peso = cand[1], cand[2]
                for _, w in ipairs(palavras) do
                    local n = notaPalavra(c, w) * peso
                    if n > melhor then melhor = n end
                end
                if #c >= 4 and junto:find(c, 1, true) and peso > melhor then melhor = peso end
            end
            if melhor == 0 then return 0 end
            total = total + melhor
        end
        return total / #consulta
    end

    -- varre as abas e os toggles e devolve: número da aba, se ela já está aberta, e o texto (toggle) achado dentro dela (ou nil)
    -- pontuarFn(texto) dá a nota de cada texto
    local function varrer(pontuarFn)
        local melhorI, melhorEl, melhorNota = nil, nil, 0
        for i, btn in ipairs(tabs) do
            local cont = tabContainers[i]
            local notaAba = pontuarFn(btn.Text)
            local notaEl, el = 0, nil
            for _, d in ipairs(cont:GetDescendants()) do
                if d:IsA("TextLabel") or d:IsA("TextButton") then
                    local n = pontuarFn(d.Text)
                    if n > notaEl then notaEl, el = n, d end -- empate: fica o primeiro
                end
            end
            local nota, alvo = notaAba, nil
            if notaEl > 0 and notaEl >= notaAba then nota, alvo = notaEl, el end
            if nota > 0 then
                -- vence a maior nota; empate: a aba que já está aberta, depois a mais acima da lista
                if nota > melhorNota or (nota == melhorNota and cont.Visible) then
                    melhorI, melhorEl, melhorNota = i, alvo, nota
                end
            end
        end
        if not melhorI then return nil, false, nil end
        return melhorI, tabContainers[melhorI].Visible, melhorEl
    end

    -- busca normal primeiro; se não achar nada, entra a busca inteligente
    local function buscar(termo)
        local i, aberta, el = varrer(function(t) return pontuar(t, termo) end)
        if i or not BUSCA_INTELIGENTE then return i, aberta, el end
        local consulta = prepararConsulta(termo)
        if not consulta then return nil, false, nil end
        return varrer(function(t) return pontuarInteligente(t, consulta) end)
    end

    -- ---------- "dedo" que toca nas abas e nos toggles ----------
    local Dedo = Instance.new("Frame")
    Dedo.Name = "DedoBusca"
    Dedo.AnchorPoint = Vector2.new(0.5, 0.5)
    Dedo.Size = UDim2.new(0, 14, 0, 14)
    Dedo.BackgroundColor3 = LARANJA
    Dedo.BackgroundTransparency = 1
    Dedo.BorderSizePixel = 0
    Dedo.Visible = false
    Dedo.ZIndex = 60
    Dedo.Parent = Barra
    Instance.new("UICorner", Dedo).CornerRadius = UDim.new(1, 0)

    local DedoBorda = Instance.new("UIStroke")
    DedoBorda.Color = Color3.fromRGB(255, 255, 255)
    DedoBorda.Thickness = 1.5
    DedoBorda.Transparency = 1
    DedoBorda.Parent = Dedo

    local destaque -- a moldura laranja que pisca no toggle achado

    local function posLocal(px, py)
        return UDim2.new(0, px - Barra.AbsolutePosition.X, 0, py - Barra.AbsolutePosition.Y)
    end

    local function limparDestaque()
        if destaque then
            destaque:Destroy()
            destaque = nil
        end
    end

    local function esconderDedo()
        limparDestaque()
        Dedo.Visible = false
        Dedo.BackgroundTransparency = 1
        DedoBorda.Transparency = 1
        Dedo.Size = UDim2.new(0, 14, 0, 14)
    end

    local function mover(px, py, tempo)
        TS:Create(
            Dedo,
            TweenInfo.new(tempo, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut),
            {Position = posLocal(px, py)}
        ):Play()
        task.wait(tempo)
    end

    local function ondaToque(px, py)
        local r = Instance.new("Frame")
        r.AnchorPoint = Vector2.new(0.5, 0.5)
        r.Position = posLocal(px, py)
        r.Size = UDim2.new(0, 8, 0, 8)
        r.BackgroundTransparency = 1
        r.BorderSizePixel = 0
        r.ZIndex = 59
        r.Parent = Barra
        Instance.new("UICorner", r).CornerRadius = UDim.new(1, 0)
        local s = Instance.new("UIStroke")
        s.Color = LARANJA
        s.Thickness = 2
        s.Parent = r
        TS:Create(r, TweenInfo.new(0.35), {Size = UDim2.new(0, 36, 0, 36)}):Play()
        TS:Create(s, TweenInfo.new(0.35), {Transparency = 1}):Play()
        Debris:AddItem(r, 0.45)
    end

    local function tocar()
        TS:Create(Dedo, TweenInfo.new(0.08), {Size = UDim2.new(0, 9, 0, 9)}):Play()
        task.wait(0.1)
        TS:Create(Dedo, TweenInfo.new(0.12), {Size = UDim2.new(0, 14, 0, 14)}):Play()
    end

    -- moldura laranja que pisca em volta do toggle achado
    local function destacar(linha, vivo)
        limparDestaque()
        local o = Instance.new("Frame")
        o.Name = "DestaqueBusca"
        o.BackgroundTransparency = 1
        o.BorderSizePixel = 0
        o.Position = posLocal(linha.AbsolutePosition.X, linha.AbsolutePosition.Y)
        o.Size = UDim2.new(0, linha.AbsoluteSize.X, 0, linha.AbsoluteSize.Y)
        o.ZIndex = 58
        o.Parent = Barra
        Instance.new("UICorner", o).CornerRadius = UDim.new(0, 14)
        local s = Instance.new("UIStroke")
        s.Color = LARANJA
        s.Thickness = 2
        s.Transparency = 1
        s.Parent = o
        destaque = o
        for _ = 1, 3 do
            TS:Create(s, TweenInfo.new(0.2), {Transparency = 0}):Play()
            task.wait(0.22)
            if not vivo() then return end
            TS:Create(s, TweenInfo.new(0.2), {Transparency = 0.8}):Play()
            task.wait(0.22)
            if not vivo() then return end
        end
        TS:Create(s, TweenInfo.new(0.2), {Transparency = 1}):Play()
        task.wait(0.22)
        if destaque == o then limparDestaque() end
    end

    -- a "linha" do toggle: o quadro que guarda o nome + a chavinha
    local function acharLinha(el, cont)
        local linha = el
        while linha.Parent and linha.Parent ~= cont do
            local p = linha.Parent
            if p.ClassName ~= "Frame" or p.AbsoluteSize.Y > 90 then break end
            linha = p
        end
        return linha
    end

    -- a chavinha (44x24) dentro da linha; se não tiver, aponta pro meio da linha
    local function acharChave(linha)
        for _, d in ipairs(linha:GetDescendants()) do
            if d:IsA("Frame") and d.Size.X.Offset == 44 and d.Size.Y.Offset == 24 then
                return d
            end
        end
        return linha
    end

    local idBusca = 0

    -- leva o dedo até o toggle: rola a lista da aba se precisar, toca e pisca
    local function mostrarToggle(i, el, vivo)
        local cont = tabContainers[i]
        task.wait(0.15) -- deixa a aba nova terminar de aparecer
        if not vivo() then return end
        if not el:IsDescendantOf(cont) then return end
        local linha = acharLinha(el, cont)

        local topo = cont.AbsolutePosition.Y
        local base = topo + cont.AbsoluteSize.Y
        local lh = linha.AbsoluteSize.Y
        local ly = linha.AbsolutePosition.Y

        -- toggle fora da área visível? o dedo rola a lista até ele
        if ly < topo or ly + lh > base then
            local maximo = math.max(0, cont.AbsoluteCanvasSize.Y - cont.AbsoluteSize.Y)
            local noCanvas = ly - topo + cont.CanvasPosition.Y
            local destino = math.clamp(noCanvas - (cont.AbsoluteSize.Y - lh) / 2, 0, maximo)
            local descendo = destino > cont.CanvasPosition.Y
            local cx = cont.AbsolutePosition.X + cont.AbsoluteSize.X / 2
            local y1 = topo + cont.AbsoluteSize.Y * (descendo and 0.8 or 0.2)
            local y2 = topo + cont.AbsoluteSize.Y * (descendo and 0.2 or 0.8)

            mover(cx, y1, 0.35)
            if not vivo() then return end

            local info = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
            TS:Create(Dedo, info, {Position = posLocal(cx, y2)}):Play()
            TS:Create(cont, info, {CanvasPosition = Vector2.new(0, destino)}):Play()
            task.wait(0.6)
            if not vivo() then return end
            ly = linha.AbsolutePosition.Y
        end

        -- se mesmo assim não coube na área visível, não aponta (evita desenhar fora da aba)
        if ly < topo - 1 or ly + lh > base + 1 then return end

        local alvo = acharChave(linha)
        local bx = alvo.AbsolutePosition.X + alvo.AbsoluteSize.X / 2
        local by = alvo.AbsolutePosition.Y + alvo.AbsoluteSize.Y / 2
        mover(bx, by, 0.4)
        if not vivo() then return end

        ondaToque(bx, by)
        tocar()
        if not vivo() then return end
        destacar(linha, vivo)
    end

    local function animarAte(i, meuId, alvoEl, jaAberta)
        local btn = tabs[i]
        if not btn then return end
        local function vivo() return meuId == idBusca and Barra.Parent ~= nil and Main.Visible end
        local mostrar = MOSTRAR_TOGGLE and alvoEl ~= nil

        -- o dedo nasce na lupa
        Dedo.Position = posLocal(
            Lupa.AbsolutePosition.X + Lupa.AbsoluteSize.X / 2,
            Lupa.AbsolutePosition.Y + Lupa.AbsoluteSize.Y / 2
        )
        Dedo.Visible = true
        TS:Create(Dedo, TweenInfo.new(0.15), {BackgroundTransparency = 0.1}):Play()
        TS:Create(DedoBorda, TweenInfo.new(0.15), {Transparency = 0}):Play()
        task.wait(0.2)
        if not vivo() then return end

        -- 1) a aba (só se ela ainda não estiver aberta)
        if not jaAberta then
            -- se a aba está fora da área visível, rola a lista até ela
            local area = TabFrame
            local acima = btn.AbsolutePosition.Y < area.AbsolutePosition.Y
            local abaixo = (btn.AbsolutePosition.Y + btn.AbsoluteSize.Y) > (area.AbsolutePosition.Y + area.AbsoluteSize.Y)
            if acima or abaixo then
                local maximo = math.max(0, area.AbsoluteCanvasSize.Y - area.AbsoluteSize.Y)
                local destino = math.clamp(btn.Position.Y.Offset - (area.AbsoluteSize.Y - btn.AbsoluteSize.Y) / 2, 0, maximo)
                local descendo = destino > area.CanvasPosition.Y
                local cx = area.AbsolutePosition.X + area.AbsoluteSize.X / 2
                local y1 = area.AbsolutePosition.Y + area.AbsoluteSize.Y * (descendo and 0.8 or 0.2)
                local y2 = area.AbsolutePosition.Y + area.AbsoluteSize.Y * (descendo and 0.2 or 0.8)

                mover(cx, y1, 0.35)
                if not vivo() then return end

                local info = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
                TS:Create(Dedo, info, {Position = posLocal(cx, y2)}):Play()
                TS:Create(area, info, {CanvasPosition = Vector2.new(0, destino)}):Play()
                task.wait(0.55)
                if not vivo() then return end
            end

            -- vai até a aba e toca
            local bx = btn.AbsolutePosition.X + btn.AbsoluteSize.X / 2
            local by = btn.AbsolutePosition.Y + btn.AbsoluteSize.Y / 2
            mover(bx, by, 0.4)
            if not vivo() then return end

            ondaToque(bx, by)
            tocar()
            if not vivo() then return end
            SelecionarAba(i)
        end

        -- 2) o toggle (depois que a aba abriu)
        if mostrar then
            mostrarToggle(i, alvoEl, vivo)
            if not vivo() then return end
        end

        -- some
        task.wait(mostrar and 0.1 or 0.35)
        if not vivo() then return end
        TS:Create(Dedo, TweenInfo.new(0.2), {BackgroundTransparency = 1}):Play()
        TS:Create(DedoBorda, TweenInfo.new(0.2), {Transparency = 1}):Play()
        task.wait(0.22)
        if meuId == idBusca then esconderDedo() end
    end

    local function agendarBusca(espera)
        idBusca += 1
        local meuId = idBusca
        esconderDedo()
        task.delay(espera, function()
            if meuId ~= idBusca or not Barra.Parent or not Main.Visible then return end
            esconderDedo()
            local termo = normalizar(Caixa.Text)
            if termo == "" then return end
            local i, jaAberta, el = buscar(termo)
            if not i then return end
            if jaAberta and not (el and MOSTRAR_TOGGLE and BUSCA_ANIMADA) then return end
            if BUSCA_ANIMADA then
                animarAte(i, meuId, el, jaAberta)
            else
                SelecionarAba(i)
            end
        end)
    end

    Caixa:GetPropertyChangedSignal("Text"):Connect(function()
        agendarBusca(ESPERA_DIGITAR)
    end)

    -- Enter busca na hora
    Caixa.FocusLost:Connect(function(enter)
        if enter then agendarBusca(0.05) end
    end)

    -- minimizou? cancela a busca, esconde o dedo e solta o teclado
    Main:GetPropertyChangedSignal("Visible"):Connect(function()
        if not Main.Visible then
            idBusca += 1
            esconderDedo()
            Caixa:ReleaseFocus()
        end
    end)

    -- arrastou a janela no meio da animação? cancela o dedo (ele apontaria pro lugar antigo)
    Main:GetPropertyChangedSignal("Position"):Connect(function()
        if Dedo.Visible or destaque then
            idBusca += 1
            esconderDedo()
        end
    end)
end

-- ==================== FUNÇÕES DE UI ====================
local function createToggle(name, parent, y)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 44); frame.Position = UDim2.new(0, 0, 0, y)
    frame.BackgroundColor3 = C.surface; frame.BorderSizePixel = 0; frame.Parent = parent
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 20)
    
    local stroke = Instance.new("UIStroke", frame); stroke.Color = C.primary; stroke.Transparency = 0.7

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 180, 1, 0); label.Position = UDim2.new(0, 15, 0, 0)
    label.BackgroundTransparency = 1; label.Text = name; label.TextColor3 = C.text
    label.TextSize = 12; label.Font = Enum.Font.GothamMedium; label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local toggleBg = Instance.new("Frame")
    toggleBg.Size = UDim2.new(0, 44, 0, 24); toggleBg.Position = UDim2.new(1, -55, 0, 10)
    toggleBg.BackgroundColor3 = C.tabBg; toggleBg.Parent = frame
    Instance.new("UICorner", toggleBg).CornerRadius = UDim.new(0, 12)

    local toggleKnob = Instance.new("Frame")
    toggleKnob.Size = UDim2.new(0, 20, 0, 20); toggleKnob.Position = UDim2.new(0, 2, 0, 2)
    toggleKnob.BackgroundColor3 = C.text; toggleKnob.Parent = toggleBg
    Instance.new("UICorner", toggleKnob).CornerRadius = UDim.new(0, 10)

    local toggleBtn = Instance.new("TextButton")
    toggleBtn.Size = UDim2.new(1, 0, 1, 0); toggleBtn.BackgroundTransparency = 1; toggleBtn.Text = ""; toggleBtn.Parent = frame

    return toggleBg, toggleKnob, toggleBtn
end

local function createPremiumToggle(name, desc, parent, y)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 50); frame.Position = UDim2.new(0, 0, 0, y)
    frame.BackgroundColor3 = C.premiumBg; frame.BorderSizePixel = 0; frame.Parent = parent
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 16)
    
    local stroke = Instance.new("UIStroke", frame); stroke.Color = C.premium; stroke.Thickness = 1; stroke.Transparency = 0.5

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 180, 0, 24); label.Position = UDim2.new(0, 15, 0, 4)
    label.BackgroundTransparency = 1; label.Text = name; label.TextColor3 = C.premium
    label.TextSize = 12; label.Font = Enum.Font.GothamBold; label.TextXAlignment = Enum.TextXAlignment.Left; label.Parent = frame

    local sublabel = Instance.new("TextLabel")
    sublabel.Size = UDim2.new(0, 180, 0, 16); sublabel.Position = UDim2.new(0, 15, 0, 24)
    sublabel.BackgroundTransparency = 1; sublabel.Text = desc; sublabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    sublabel.TextSize = 9; sublabel.Font = Enum.Font.Gotham; sublabel.TextXAlignment = Enum.TextXAlignment.Left; sublabel.Parent = frame

    local toggleBg = Instance.new("Frame")
    toggleBg.Size = UDim2.new(0, 44, 0, 24); toggleBg.Position = UDim2.new(1, -55, 0, 13)
    toggleBg.BackgroundColor3 = Color3.fromRGB(35, 30, 25); toggleBg.Parent = frame
    Instance.new("UICorner", toggleBg).CornerRadius = UDim.new(0, 12)

    local toggleKnob = Instance.new("Frame")
    toggleKnob.Size = UDim2.new(0, 20, 0, 20); toggleKnob.Position = UDim2.new(0, 2, 0, 2)
    toggleKnob.BackgroundColor3 = Color3.fromRGB(220, 220, 220); toggleKnob.Parent = toggleBg
    Instance.new("UICorner", toggleKnob).CornerRadius = UDim.new(0, 10)

    local toggleBtn = Instance.new("TextButton")
    toggleBtn.Size = UDim2.new(1, 0, 1, 0); toggleBtn.BackgroundTransparency = 1; toggleBtn.Text = ""; toggleBtn.Parent = frame

    return toggleBg, toggleKnob, toggleBtn
end

local function updateToggle(bg, knob, on, isPremium)
    local activeColor = isPremium and C.premium or C.primary
    local inactiveColor = isPremium and Color3.fromRGB(35, 30, 25) or C.tabBg
    if on then
        TS:Create(knob, TweenInfo.new(0.15), {Position = UDim2.new(1, -22, 0, 2)}):Play()
        TS:Create(bg, TweenInfo.new(0.15), {BackgroundColor3 = activeColor}):Play()
    else
        TS:Create(knob, TweenInfo.new(0.15), {Position = UDim2.new(0, 2, 0, 2)}):Play()
        TS:Create(bg, TweenInfo.new(0.15), {BackgroundColor3 = inactiveColor}):Play()
    end
end

local function findTarget()
    local name = NERO.TargetName:lower()
    if name == "" then return nil end
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild("Head") and p.Name:lower():find(name) then
            return p.Character
        end
    end
    return nil
end



-- ==================== ABA 1: PLAYERS ====================
local ETog, EKnob, EBtn = createToggle("ESP", tabContainers[1], 0)
local ATog, AKnob, ABtn = createToggle("Aimbot", tabContainers[1], 48)
local FTog, FKnob, FBtn = createToggle("Fly (Necessita Recarregar)", tabContainers[1], 96)
local NTog, NKnob, NBtn = createToggle("Noclip", tabContainers[1], 144)
local SpTog, SpKnob, SBtn = createToggle("Speed Mod", tabContainers[1], 192)
local JpTog, JpKnob, JpBtn = createToggle("Jump Infinito", tabContainers[1], 240)
local ImTog, ImKnob, ImBtn = createToggle("Imortalidade", tabContainers[1], 288)

-- ==================== ABA 2: TROLLING ====================
local ToTog, ToKnob, ToBtn = createToggle("Tornado Orbit", tabContainers[2], 48)
local InvTog, InvKnob, InvBtn = createToggle("Invisível (Client)", tabContainers[2], 96)
local BpTog, BpKnob, BpBtn = createToggle("Backpack (Montar)", tabContainers[2], 144)
local BjTog, BjKnob, BjBtn = createToggle("Beijo / Kiss", tabContainers[2], 192)
local LauTog, LauKnob, LauBtn = createToggle("Launch Fling (E)", tabContainers[2], 240)

local TargetInput = Instance.new("TextBox")
TargetInput.Size = UDim2.new(1, 0, 0, 44); TargetInput.Position = UDim2.new(0, 0, 0, 288)
TargetInput.BackgroundColor3 = C.surface; TargetInput.TextColor3 = C.text
TargetInput.TextSize = 12; TargetInput.Font = Enum.Font.Gotham; TargetInput.PlaceholderText = "Nome do Alvo para Troll..."
TargetInput.Text = ""; TargetInput.Parent = tabContainers[2]
Instance.new("UICorner", TargetInput).CornerRadius = UDim.new(0, 20)
local tis = Instance.new("UIStroke", TargetInput)
tis.Color = C.primary; tis.Transparency = 0.7
TargetInput.FocusLost:Connect(function() NERO.TargetName = TargetInput.Text; Notify("Alvo focado: " .. TargetInput.Text) end)
-- ==================== ABA 3: TP (TELEPORTE) ====================
-- Usa as variáveis do script mãe: C, LP, Players, Notify, NERO, tabContainers.
local function createTabButton(name, parent, y, clickFunc)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 44); btn.Position = UDim2.new(0, 0, 0, y)
    btn.BackgroundColor3 = C.surface; btn.Text = name; btn.TextColor3 = C.text
    btn.TextSize = 12; btn.Font = Enum.Font.GothamMedium; btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 20)
    local s = Instance.new("UIStroke", btn); s.Color = C.primary; s.Transparency = 0.7
    btn.MouseButton1Click:Connect(clickFunc)
    return btn
end

do
    local built, buildErr = pcall(function()
        local Players = game:GetService("Players")
        local Workspace = game:GetService("Workspace")
        local LP = LP or Players.LocalPlayer
        local tab = tabContainers[3]
        local tabIsScroll = tab:IsA("ScrollingFrame")

        local GREEN = Color3.fromRGB(70, 220, 120)    -- amigos: nome e contornos
        local GREEN_BG = Color3.fromRGB(35, 150, 80)  -- amigos: fundo dos botões
        local RED = Color3.fromRGB(235, 90, 90)
        local MAX_SAVED = 15                          -- máximo de locais salvos

        local function say(msg) pcall(Notify, msg) end
        local function track(conn)
            if NERO and NERO.Connections then table.insert(NERO.Connections, conn) end
            return conn
        end
        local function setSavedPos(cf) if NERO then NERO.SavedPos = cf end end

        local entries, friends, lastKnown = {}, {}, {}
        local saved, savedSeq = {}, 0
        local spectating, busy, destroyed = nil, false, false

        -- ================= PERSONAGEM =================
        local function rootOf(p)
            local c = p.Character
            return c and c:FindFirstChild("HumanoidRootPart")
        end

        local function getMe()
            local char = LP.Character
            if not char then return nil end
            local root = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChildOfClass("Humanoid")
            if root and hum and hum.Health > 0 then return char, root, hum end
            return nil
        end

        -- distância do centro do HumanoidRootPart até o chão (R6 e R15)
        local function standHeight(hum, root)
            local h = hum.HipHeight
            if hum.RigType == Enum.HumanoidRigType.R6 then h = h + 2 end
            return h + root.Size.Y / 2
        end

        -- parâmetros de raycast/overlap: ignora todos os personagens e peças sem colisão
        local function newParams()
            local list = {}
            for _, pl in ipairs(Players:GetPlayers()) do
                if pl.Character then table.insert(list, pl.Character) end
            end
            local rp = RaycastParams.new()
            rp.FilterType = Enum.RaycastFilterType.Exclude
            rp.FilterDescendantsInstances = list
            rp.RespectCanCollide = true
            local op = OverlapParams.new()
            op.FilterType = Enum.RaycastFilterType.Exclude
            op.FilterDescendantsInstances = list
            op.RespectCanCollide = true
            op.MaxParts = 1
            return rp, op
        end

        -- ================= TP INTELIGENTE =================
        -- p = posição do HumanoidRootPart. "Livre" = nenhuma peça sólida no espaço do corpo
        local function bodyClear(p, standH, op)
            local top = p.Y + standH * 0.85
            local bottom = p.Y - standH + 1.4
            local h = math.max(top - bottom, 0.5)
            local cf = CFrame.new(p.X, bottom + h / 2, p.Z)
            return #Workspace:GetPartBoundsInBox(cf, Vector3.new(2.2, h, 2.2), op) == 0
        end

        -- varre uma coluna X/Z de cima pra baixo e devolve o ponto seguro mais perto de refY
        local function scanFloors(x, z, refY, standH, rp, op)
            local best, bestDy
            local bottomY = refY - 400
            local origin = Vector3.new(x, refY + 60, z)
            for _ = 1, 14 do
                local len = origin.Y - bottomY
                if len <= 0.5 then break end
                local hit = Workspace:Raycast(origin, Vector3.new(0, -len, 0), rp)
                if not hit then break end
                if hit.Normal.Y >= 0.55 then
                    local p = Vector3.new(x, hit.Position.Y + standH + 0.05, z)
                    if bodyClear(p, standH, op) then
                        local dy = math.abs(p.Y - refY)
                        if not bestDy or dy < bestDy then best, bestDy = p, dy end
                    end
                end
                origin = Vector3.new(x, hit.Position.Y - 0.3, z)
            end
            return best, bestDy
        end

        -- destino fixo (spawn, local salvo...): chão sólido + corpo livre
        local function findStatic(pos, standH, rp, op)
            -- 1) o ponto exato já serve?
            if bodyClear(pos, standH, op) then
                local f = Workspace:Raycast(pos, Vector3.new(0, -(standH + 4), 0), rp)
                if f and f.Normal.Y >= 0.55 then
                    return Vector3.new(pos.X, f.Position.Y + standH + 0.05, pos.Z), true
                end
            end
            -- 2) mesma coluna, outro andar/superfície
            local p = scanFloors(pos.X, pos.Z, pos.Y, standH, rp, op)
            if p then return p, true end
            -- 3) círculos ao redor
            for _, r in ipairs({ 4, 8, 14, 22 }) do
                local best, bestDy
                for i = 0, 7 do
                    local a = i * math.pi / 4
                    local c, dy = scanFloors(pos.X + math.cos(a) * r, pos.Z + math.sin(a) * r, pos.Y, standH, rp, op)
                    if c and (not bestDy or dy < bestDy) then best, bestDy = c, dy end
                end
                if best then return best, true end
            end
            return nil, false
        end

        -- destino em player: cai ao lado dele (atrás, direita, esquerda, frente), nunca em beira de buraco
        local function findNearPlayer(tcf, standH, rp, op)
            local tpos = tcf.Position
            local grounded = Workspace:Raycast(tpos, Vector3.new(0, -(standH + 6), 0), rp) ~= nil
            local look = Vector3.new(tcf.LookVector.X, 0, tcf.LookVector.Z)
            look = look.Magnitude > 0.01 and look.Unit or Vector3.new(0, 0, -1)
            local right = Vector3.new(-look.Z, 0, look.X)
            local dirs = { -look, right, -right, look }
            for _, dist in ipairs({ 4, 7 }) do
                for _, d in ipairs(dirs) do
                    local p = tpos + d * dist
                    if bodyClear(p, standH, op) then
                        if not grounded then return p, false end
                        local f = Workspace:Raycast(p, Vector3.new(0, -(standH + 4), 0), rp)
                        if f and f.Normal.Y >= 0.55 then
                            return Vector3.new(p.X, f.Position.Y + standH + 0.05, p.Z), true
                        end
                    end
                end
            end
            return tpos, grounded
        end

        local function yawCF(pos, look)
            if look and Vector3.new(look.X, 0, look.Z).Magnitude > 0.01 then
                return CFrame.lookAt(pos, pos + Vector3.new(look.X, 0, look.Z))
            end
            return CFrame.new(pos)
        end

        -- pede pro jogo carregar o mapa ao redor do destino (StreamingEnabled)
        local function streamAround(pos)
            if Workspace.StreamingEnabled then
                pcall(function() LP:RequestStreamAroundAsync(pos, 3) end)
            end
        end

        -- só um teleporte por vez
        local function guard(fn)
            if busy then say("Aguarde o teleporte atual..."); return end
            busy = true
            local ok, err = pcall(fn)
            busy = false
            if not ok then
                warn("[NERO/TP] " .. tostring(err))
                say("Erro ao teleportar, tente de novo")
            end
        end

        -- move o personagem; se o mapa pode estar carregando, segura parado até o chão aparecer
        local function moveTo(char, root, hum, cf, standH, needFloor)
            if hum.SeatPart then hum.Sit = false; task.wait(0.12) end
            local hold = needFloor and Workspace.StreamingEnabled and not root.Anchored
            if hold then root.Anchored = true end
            local okMove, errMove = pcall(function()
                char:PivotTo(cf)
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
                if hold then
                    local rp = newParams()
                    local t0 = os.clock()
                    while os.clock() - t0 < 2.5 do
                        if Workspace:Raycast(cf.Position, Vector3.new(0, -(standH + 6), 0), rp) then break end
                        task.wait(0.1)
                    end
                end
            end)
            if hold then root.Anchored = false end
            if not okMove then
                warn("[NERO/TP] " .. tostring(errMove))
                return false
            end
            root.AssemblyLinearVelocity = Vector3.zero
            if needFloor then
                task.wait(0.4)
                local r2 = char:FindFirstChild("HumanoidRootPart")
                if r2 and r2.Position.Y < cf.Position.Y - 20 then -- caiu pelo mapa: volta uma vez
                    char:PivotTo(cf)
                    r2.AssemblyLinearVelocity = Vector3.zero
                end
            end
            return true
        end

        local function goStatic(pos, look, msg)
            guard(function()
                local char, root, hum = getMe()
                if not char then say("Personagem indisponível!"); return end
                local standH = standHeight(hum, root)
                if Workspace.StreamingEnabled and (root.Position - pos).Magnitude > 150 then
                    say("Carregando o destino...")
                end
                streamAround(pos)
                local rp, op = newParams()
                local spot, found = findStatic(pos, standH, rp, op)
                if not found and Workspace.StreamingEnabled then
                    local t0 = os.clock()
                    while not found and os.clock() - t0 < 3 do
                        task.wait(0.3)
                        rp, op = newParams()
                        spot, found = findStatic(pos, standH, rp, op)
                    end
                end
                if not found then
                    spot = pos
                    say("Sem chão sólido no destino, indo direto pro ponto")
                end
                if moveTo(char, root, hum, yawCF(spot, look), standH, found) then
                    say(msg)
                else
                    say("Falha ao teleportar, tente de novo")
                end
            end)
        end

        local function tpToPlayer(p)
            guard(function()
                local char, root, hum = getMe()
                if not char then say("Personagem indisponível!"); return end
                local tRoot = rootOf(p)
                if not tRoot and Workspace.StreamingEnabled and lastKnown[p.UserId] then
                    say("Carregando a área de " .. p.Name .. "...")
                    streamAround(lastKnown[p.UserId])
                    local t0 = os.clock()
                    while not tRoot and os.clock() - t0 < 3 do
                        task.wait(0.2)
                        tRoot = rootOf(p)
                    end
                end
                if not tRoot then say("Player indisponível ou fora do alcance!"); return end
                local tcf = tRoot.CFrame
                if (root.Position - tcf.Position).Magnitude > 120 then streamAround(tcf.Position) end
                local standH = standHeight(hum, root)
                local rp, op = newParams()
                local spot, grounded = findNearPlayer(tcf, standH, rp, op)
                if moveTo(char, root, hum, yawCF(spot, tcf.Position - spot), standH, grounded) then
                    say("Teleportado para " .. p.Name)
                else
                    say("Falha ao teleportar, tente de novo")
                end
            end)
        end

        -- procura o spawn de verdade (SpawnLocation do seu time/neutro, ou o primeiro habilitado)
        local function findSpawn()
            local rl = LP.RespawnLocation
            if rl and rl:IsDescendantOf(Workspace) then return rl end
            local first
            for _, d in ipairs(Workspace:GetDescendants()) do
                if d:IsA("SpawnLocation") and d.Enabled then
                    first = first or d
                    if d.Neutral or (LP.Team ~= nil and d.TeamColor == LP.TeamColor) then return d end
                end
            end
            if first then return first end
            for _, nm in ipairs({ "SpawnLocation", "Spawns", "Spawn" }) do
                local o = Workspace:FindFirstChild(nm)
                if o then
                    if o:IsA("BasePart") then return o end
                    local bp = o:FindFirstChildWhichIsA("BasePart", true)
                    if bp then return bp end
                end
            end
            return nil
        end

        local function tpSpawn()
            local sp = findSpawn()
            if sp then
                goStatic(sp.CFrame * Vector3.new(0, sp.Size.Y / 2 + 3.5, 0), sp.CFrame.LookVector, "Teleportado para o início")
            else
                goStatic(Vector3.new(0, 50, 0), nil, "Teleportado para o início")
            end
        end

        -- ================= INTERFACE: PESQUISA + LISTA =================
        local Search = Instance.new("TextBox")
        Search.Size = UDim2.new(1, 0, 0, 36)
        Search.BackgroundColor3 = C.surface
        Search.BorderSizePixel = 0
        Search.Text = ""
        Search.PlaceholderText = "Pesquisar player (nome ou @conta)"
        Search.PlaceholderColor3 = Color3.fromRGB(150, 150, 160)
        Search.TextColor3 = C.text
        Search.TextSize = 12
        Search.Font = Enum.Font.GothamMedium
        Search.TextXAlignment = Enum.TextXAlignment.Left
        Search.ClearTextOnFocus = false
        Search.Parent = tab
        Instance.new("UICorner", Search).CornerRadius = UDim.new(0, 20)
        local sPad = Instance.new("UIPadding", Search)
        sPad.PaddingLeft = UDim.new(0, 14); sPad.PaddingRight = UDim.new(0, 14)
        local sStroke = Instance.new("UIStroke", Search)
        sStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        sStroke.Color = C.primary; sStroke.Transparency = 0.7

        local PlayerListScroll = Instance.new("ScrollingFrame")
        PlayerListScroll.Size = UDim2.new(1, 0, 0, 180)
        PlayerListScroll.Position = UDim2.new(0, 0, 0, 240)
        PlayerListScroll.BackgroundColor3 = C.surface
        PlayerListScroll.BackgroundTransparency = 0.5
        PlayerListScroll.BorderSizePixel = 0
        PlayerListScroll.ScrollBarThickness = 3
        PlayerListScroll.ScrollBarImageColor3 = C.primary
        PlayerListScroll.ScrollingDirection = Enum.ScrollingDirection.Y
        PlayerListScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
        PlayerListScroll.Parent = tab
        Instance.new("UICorner", PlayerListScroll).CornerRadius = UDim.new(0, 12)

        local ListLayout = Instance.new("UIListLayout")
        ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
        ListLayout.Padding = UDim.new(0, 6)
        ListLayout.Parent = PlayerListScroll

        local ListPadding = Instance.new("UIPadding")
        ListPadding.PaddingTop = UDim.new(0, 4)
        ListPadding.PaddingLeft = UDim.new(0, 4)
        ListPadding.PaddingRight = UDim.new(0, 4)
        ListPadding.PaddingBottom = UDim.new(0, 4)
        ListPadding.Parent = PlayerListScroll

        local EmptyLabel = Instance.new("TextLabel")
        EmptyLabel.Size = UDim2.new(1, 0, 0, 28)
        EmptyLabel.BackgroundTransparency = 1
        EmptyLabel.TextColor3 = C.text
        EmptyLabel.TextTransparency = 0.45
        EmptyLabel.TextSize = 11
        EmptyLabel.Font = Enum.Font.GothamMedium
        EmptyLabel.LayoutOrder = 100000
        EmptyLabel.Visible = false
        EmptyLabel.Parent = PlayerListScroll

        -- posiciona tudo e ajusta o scroll (único scroll: o da aba; a lista cresce junto)
        local function relayout()
            local y = 192
            for _, s in ipairs(saved) do
                s.btn.Position = UDim2.new(0, 0, 0, y)
                y = y + 48
            end
            Search.Position = UDim2.new(0, 0, 0, y)
            y = y + 42
            local contentH = ListLayout.AbsoluteContentSize.Y + 8
            local h = 180
            if tabIsScroll then h = math.max(contentH, 56) end
            PlayerListScroll.Position = UDim2.new(0, 0, 0, y)
            PlayerListScroll.Size = UDim2.new(1, 0, 0, h)
            PlayerListScroll.CanvasSize = UDim2.new(0, 0, 0, contentH)
            PlayerListScroll.ScrollingEnabled = not tabIsScroll
            if tabIsScroll then tab.CanvasSize = UDim2.new(0, 0, 0, y + h + 10) end
        end

        -- ================= LOCAIS SALVOS =================
        local function removeSaved(item)
            for i, s in ipairs(saved) do
                if s == item then table.remove(saved, i); break end
            end
            if item.btn then item.btn:Destroy() end
            local last = saved[#saved]
            setSavedPos(last and last.cf or nil)
            relayout()
            say("Local " .. item.id .. " removido")
        end

        local function addSaved(cf)
            savedSeq = savedSeq + 1
            local item = { id = savedSeq, cf = cf }
            item.btn = createTabButton("Local " .. item.id, tab, 0, function()
                goStatic(item.cf.Position, item.cf.LookVector, "Teleportado para o Local " .. item.id)
            end)
            local del = Instance.new("TextButton")
            del.Size = UDim2.new(0, 30, 0, 30)
            del.Position = UDim2.new(1, -38, 0.5, -15)
            del.BackgroundTransparency = 1
            del.Text = "X"
            del.TextColor3 = RED
            del.TextSize = 12
            del.Font = Enum.Font.GothamBold
            del.ZIndex = item.btn.ZIndex + 1
            del.Parent = item.btn
            del.MouseButton1Click:Connect(function() removeSaved(item) end)
            table.insert(saved, item)
            relayout()
            return item
        end

        local function saveHere()
            local char, root = getMe()
            if not char then say("Personagem indisponível!"); return end
            if #saved >= MAX_SAVED then
                say("Limite de " .. MAX_SAVED .. " locais. Apague algum (X)")
                return
            end
            local cf = root.CFrame
            local item = addSaved(cf)
            setSavedPos(cf)
            say("Local salvo com sucesso! (Local " .. item.id .. ")")
        end

        -- ================= BOTÕES FIXOS (mesma posição de antes) =================
        createTabButton("Teleportar para spawn (Spawn)", tab, 0, tpSpawn)

        createTabButton("Teleportar para local", tab, 48, function()
            goStatic(Vector3.new(0, 25, 0), nil, "Teleportado para o local desejado")
        end)

        createTabButton("Salvar Local", tab, 96, saveHere)

        createTabButton("Local Salvo", tab, 144, function()
            local sp = NERO and NERO.SavedPos
            if sp then
                goStatic(sp.Position, sp.LookVector, "Teleportado para o local salvo")
            else
                say("Nenhum local foi salvo ainda!")
            end
        end)

        -- ================= CÂMERA (VER / VOLTAR) =================
        local function applyStyle(e)
            local fr = friends[e.userId] == true
            local spec = (spectating == e.player)
            local col = fr and GREEN or C.primary
            e.stroke.Color = col
            e.stroke.Transparency = fr and 0.45 or 0.8
            e.name.TextColor3 = fr and GREEN or C.text
            e.tp.BackgroundColor3 = fr and GREEN_BG or C.primary
            e.cam.BackgroundColor3 = spec and (fr and GREEN_BG or C.primary) or C.surface
            e.cam.Text = spec and "VOLTAR" or "VER"
            e.camStroke.Color = col
        end

        local function refreshStyles()
            for _, e in pairs(entries) do applyStyle(e) end
        end

        local function stopSpectate(silent)
            spectating = nil
            local cam = Workspace.CurrentCamera
            local c = LP.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            if cam and h then cam.CameraSubject = h end
            refreshStyles()
            if not silent then say("Câmera resetada!") end
        end

        local function startSpectate(p)
            local c = p.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            local cam = Workspace.CurrentCamera
            if not (h and cam) then say("Impossível visualizar!"); return end
            spectating = p
            cam.CameraSubject = h
            refreshStyles()
            say("Observando " .. p.Name)
        end

        -- ================= LISTA DE PLAYERS =================
        -- amigos primeiro, depois ordem alfabética
        local function sortList()
            local arr = {}
            for _, e in pairs(entries) do table.insert(arr, e) end
            table.sort(arr, function(a, b)
                local fa, fb = friends[a.userId] == true, friends[b.userId] == true
                if fa ~= fb then return fa end
                if a.dispL ~= b.dispL then return a.dispL < b.dispL end
                return a.userId < b.userId
            end)
            for i, e in ipairs(arr) do e.card.LayoutOrder = i end
        end

        -- pesquisa por nome de exibição OU nome da conta (@)
        local function applyFilter()
            local q = string.lower(Search.Text)
            q = string.gsub(q, "^%s+", "")
            q = string.gsub(q, "%s+$", "")
            q = string.gsub(q, "^@", "")
            local shown, total = 0, 0
            for _, e in pairs(entries) do
                total = total + 1
                local match = (q == "")
                    or (string.find(e.nameL, q, 1, true) ~= nil)
                    or (string.find(e.dispL, q, 1, true) ~= nil)
                e.card.Visible = match
                if match then shown = shown + 1 end
            end
            EmptyLabel.Text = (total == 0) and "Nenhum outro player no servidor" or "Nenhum player encontrado"
            EmptyLabel.Visible = (shown == 0)
        end

        local function resolveFriend(e)
            if friends[e.userId] ~= nil then return end
            task.spawn(function()
                for attempt = 1, 3 do
                    local okF, res = pcall(LP.IsFriendsWith, LP, e.userId)
                    if okF then friends[e.userId] = (res == true); break end
                    task.wait(2 * attempt)
                end
                if e.card.Parent and friends[e.userId] ~= nil then
                    applyStyle(e)
                    sortList()
                end
            end)
        end

        local function addEntry(p)
            if p == LP or entries[p.UserId] then return nil end
            local e = { player = p, userId = p.UserId, conns = {} }
            e.nameL = string.lower(p.Name)
            e.dispL = string.lower(p.DisplayName)

            local Card = Instance.new("Frame")
            Card.Size = UDim2.new(1, 0, 0, 40)
            Card.BackgroundColor3 = C.surface
            Card.BorderSizePixel = 0
            Card.Parent = PlayerListScroll
            Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 15)
            local stroke = Instance.new("UIStroke", Card)
            stroke.Color = C.primary
            stroke.Transparency = 0.8

            local NameLabel = Instance.new("TextLabel")
            NameLabel.Size = UDim2.new(1, -115, 1, 0)
            NameLabel.Position = UDim2.new(0, 10, 0, 0)
            NameLabel.BackgroundTransparency = 1
            NameLabel.Text = (p.DisplayName ~= p.Name) and (p.DisplayName .. " (@" .. p.Name .. ")") or p.Name
            NameLabel.TextColor3 = C.text
            NameLabel.TextSize = 11
            NameLabel.Font = Enum.Font.GothamMedium
            NameLabel.TextXAlignment = Enum.TextXAlignment.Left
            NameLabel.TextTruncate = Enum.TextTruncate.AtEnd
            NameLabel.Parent = Card

            local TpBtn = Instance.new("TextButton")
            TpBtn.Size = UDim2.new(0, 42, 0, 26)
            TpBtn.Position = UDim2.new(1, -95, 0, 7)
            TpBtn.BackgroundColor3 = C.primary
            TpBtn.Text = "TP"
            TpBtn.TextColor3 = C.text
            TpBtn.TextSize = 10
            TpBtn.Font = Enum.Font.GothamBold
            TpBtn.Parent = Card
            Instance.new("UICorner", TpBtn).CornerRadius = UDim.new(0, 13)

            local CamBtn = Instance.new("TextButton")
            CamBtn.Size = UDim2.new(0, 45, 0, 26)
            CamBtn.Position = UDim2.new(1, -48, 0, 7)
            CamBtn.BackgroundColor3 = C.surface
            CamBtn.Text = "VER"
            CamBtn.TextColor3 = C.text
            CamBtn.TextSize = 9
            CamBtn.Font = Enum.Font.GothamBold
            CamBtn.Parent = Card
            Instance.new("UICorner", CamBtn).CornerRadius = UDim.new(0, 13)
            local camStroke = Instance.new("UIStroke", CamBtn)
            camStroke.Color = C.primary
            camStroke.Transparency = 0.5

            e.card, e.name, e.stroke = Card, NameLabel, stroke
            e.tp, e.cam, e.camStroke = TpBtn, CamBtn, camStroke
            entries[p.UserId] = e

            TpBtn.MouseButton1Click:Connect(function() tpToPlayer(p) end)
            CamBtn.MouseButton1Click:Connect(function()
                if spectating == p then stopSpectate(false) else startSpectate(p) end
            end)
            -- se o player observado renascer, a câmera acompanha o novo personagem
            table.insert(e.conns, p.CharacterAdded:Connect(function(c)
                if spectating ~= p then return end
                local h = c:WaitForChild("Humanoid", 5)
                local cam = Workspace.CurrentCamera
                if h and cam and spectating == p then cam.CameraSubject = h end
            end))

            applyStyle(e)
            resolveFriend(e)
            return e
        end

        local function onJoin(p)
            if addEntry(p) then
                sortList()
                applyFilter()
            end
        end

        local function removeEntry(p)
            local e = entries[p.UserId]
            if not e then return end
            entries[p.UserId] = nil
            for _, cn in ipairs(e.conns) do cn:Disconnect() end
            e.card:Destroy()
            lastKnown[p.UserId] = nil
            if spectating == p then stopSpectate(true) end
            applyFilter()
        end

        -- ================= EVENTOS =================
        Search:GetPropertyChangedSignal("Text"):Connect(applyFilter)
        Search.Focused:Connect(function() sStroke.Transparency = 0.2 end)
        Search.FocusLost:Connect(function() sStroke.Transparency = 0.7 end)

        track(ListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(relayout))

        if tabIsScroll then
            track(tab:GetPropertyChangedSignal("Visible"):Connect(function()
                if tab.Visible then tab.CanvasPosition = Vector2.new(0, 0) end
            end))
        end

        track(Players.PlayerAdded:Connect(onJoin))
        track(Players.PlayerRemoving:Connect(removeEntry))
        track(LP.CharacterAdded:Connect(function()
            if spectating then stopSpectate(true) end
        end))

        -- se a GUI for destruída enquanto observa alguém, devolve a câmera
        tab.Destroying:Connect(function()
            destroyed = true
            if spectating then
                spectating = nil
                local c = LP.Character
                local h = c and c:FindFirstChildOfClass("Humanoid")
                local cam = Workspace.CurrentCamera
                if h and cam then cam.CameraSubject = h end
            end
            for _, e in pairs(entries) do
                for _, cn in ipairs(e.conns) do cn:Disconnect() end
            end
        end)

        -- guarda a última posição vista de cada player (ajuda a alcançar quem está longe)
        task.spawn(function()
            while not destroyed do
                for _, pl in ipairs(Players:GetPlayers()) do
                    if pl ~= LP then
                        local r = rootOf(pl)
                        if r then lastKnown[pl.UserId] = r.Position end
                    end
                end
                task.wait(1)
            end
        end)

        -- ================= INÍCIO =================
        for _, p in ipairs(Players:GetPlayers()) do addEntry(p) end
        sortList()
        applyFilter()
        relayout()
    end)
    if not built then warn("[NERO/TP] erro ao montar a aba: " .. tostring(buildErr)) end
end

-- ==================== ABA 4: VISUAIS & FUN ====================
local RgTog, RgKnob, RgBtn = createToggle("Rainbow Char (RGB)", tabContainers[4], 144)
local TrTog, TrKnob, TrBtn = createToggle("Rastro Colorido (Trail)", tabContainers[4], 192)
local DiTog, DiKnob, DiBtn = createToggle("Disco Sky", tabContainers[4], 240)
local SpnTog, SpnKnob, SpnBtn = createToggle("Spinbot", tabContainers[4], 288)
local MgTog, MgKnob, MgBtn = createToggle("Moon Gravity", tabContainers[4], 336)

local hue = 0
table.insert(NERO.Connections, RS.RenderStepped:Connect(function()
    if NERO.Rainbow and LP.Character then
        hue = hue + 0.005; if hue >= 1 then hue = 0 end
        local color = Color3.fromHSV(hue, 1, 1)
        for _, v in pairs(LP.Character:GetDescendants()) do
            if v:IsA("BasePart") and v.Name ~= "HumanoidRootPart" then v.Color = color end
        end
    end
end))
RgBtn.MouseButton1Click:Connect(function() NERO.Rainbow = not NERO.Rainbow; updateToggle(RgTog, RgKnob, NERO.Rainbow) end)

local currentTrail, att0, att1
TrBtn.MouseButton1Click:Connect(function()
    NERO.Trail = not NERO.Trail; updateToggle(TrTog, TrKnob, NERO.Trail)
    if NERO.Trail and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LP.Character.HumanoidRootPart
        att0 = Instance.new("Attachment", hrp); att0.Position = Vector3.new(0, 1, 0)
        att1 = Instance.new("Attachment", hrp); att1.Position = Vector3.new(0, -1.2, 0)
        currentTrail = Instance.new("Trail", hrp); currentTrail.Attachment0 = att0; currentTrail.Attachment1 = att1
        currentTrail.Lifetime = 0.8; currentTrail.LightEmission = 0.5
        currentTrail.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)), ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 255, 0)), ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 0, 255))})
    else
        if currentTrail then currentTrail:Destroy() end
        if att0 then att0:Destroy() end
        if att1 then att1:Destroy() end
    end
end)

local discoHue = 0; local defaultAmbient = Lighting.Ambient
table.insert(NERO.Connections, RS.RenderStepped:Connect(function()
    if NERO.DiscoSky then
        discoHue = discoHue + 0.002; if discoHue > 1 then discoHue = 0 end
        Lighting.Ambient = Color3.fromHSV(discoHue, 1, 1)
    else Lighting.Ambient = defaultAmbient end
end))
DiBtn.MouseButton1Click:Connect(function() NERO.DiscoSky = not NERO.DiscoSky; updateToggle(DiTog, DiKnob, NERO.DiscoSky) end)

table.insert(NERO.Connections, RS.RenderStepped:Connect(function()
    if NERO.Spinbot and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        LP.Character.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(25), 0)
    end
end))
SpnBtn.MouseButton1Click:Connect(function() NERO.Spinbot = not NERO.Spinbot; updateToggle(SpnTog, SpnKnob, NERO.Spinbot) end)

local defaultGravity = workspace.Gravity
MgBtn.MouseButton1Click:Connect(function() 
    NERO.MoonGravity = not NERO.MoonGravity; updateToggle(MgTog, MgKnob, NERO.MoonGravity)
    if NERO.MoonGravity then workspace.Gravity = 45 else workspace.Gravity = defaultGravity end
end)

-- >>> GAVETA RETRÁTIL: QUALIDADE DE VIDEO <<<
local QBtn = Instance.new("TextButton")
QBtn.Size = UDim2.new(1, 0, 0, 44)
QBtn.Position = UDim2.new(0, 0, 0, 384)
QBtn.BackgroundColor3 = C.surface
QBtn.Text = "Qualidade de video  ▼"
QBtn.TextColor3 = C.primary
QBtn.TextSize = 12
QBtn.Font = Enum.Font.GothamBold
QBtn.Parent = tabContainers[4]
Instance.new("UICorner", QBtn).CornerRadius = UDim.new(0, 20)
local qstroke = Instance.new("UIStroke", QBtn)
qstroke.Color = C.primary
qstroke.Transparency = 0.5

local QDrawer = Instance.new("Frame")
QDrawer.Size = UDim2.new(1, 0, 0, 0)
QDrawer.Position = UDim2.new(0, 0, 0, 434)
QDrawer.BackgroundColor3 = C.surface
QDrawer.BackgroundTransparency = 0.3
QDrawer.ClipsDescendants = true
QDrawer.Visible = false
QDrawer.Parent = tabContainers[4]
Instance.new("UICorner", QDrawer).CornerRadius = UDim.new(0, 14)

local drawerOpen = false
QBtn.MouseButton1Click:Connect(function()
    drawerOpen = not drawerOpen
    QBtn.Text = drawerOpen and "Qualidade de video  ▲" or "Qualidade de video  ▼"
    if drawerOpen then
        QDrawer.Visible = true
        game:GetService("TweenService"):Create(QDrawer, TweenInfo.new(0.3, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size = UDim2.new(1, 0, 0, 120)}):Play()
    else
        local tween = game:GetService("TweenService"):Create(QDrawer, TweenInfo.new(0.3, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size = UDim2.new(1, 0, 0, 0)})
        tween:Play()
        tween.Completed:Connect(function()
            if not drawerOpen then QDrawer.Visible = false end
        end)
    end
end)

local function createPresetButton(text, pos, size, callback)
    local btn = Instance.new("TextButton")
    btn.Size = size
    btn.Position = pos
    btn.BackgroundColor3 = C.surface
    btn.Text = text
    btn.TextColor3 = C.text
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamMedium
    btn.Parent = QDrawer
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
    local s = Instance.new("UIStroke", btn)
    s.Color = C.primary
    s.Transparency = 0.8
    btn.MouseButton1Click:Connect(callback)
    return btn
end

createPresetButton("1080p (Alta)", UDim2.new(0, 8, 0, 8), UDim2.new(0.48, -10, 0, 30), function()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level10 end)
    Lighting.GlobalShadows = true
    Notify("Qualidade: 1080p (Máxima)")
end)

createPresetButton("720p (Média)", UDim2.new(0.5, 4, 0, 8), UDim2.new(0.48, -10, 0, 30), function()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level05 end)
    Lighting.GlobalShadows = true
    Notify("Qualidade: 720p (Equilibrada)")
end)

createPresetButton("480p (Economia)", UDim2.new(0, 8, 0, 44), UDim2.new(0.48, -10, 0, 30), function()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level03 end)
    Lighting.GlobalShadows = false
    Notify("Qualidade: 480p (Economia de Bateria)")
end)

createPresetButton("360p (Ultra Cool)", UDim2.new(0.5, 4, 0, 44), UDim2.new(0.48, -10, 0, 30), function()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    Lighting.GlobalShadows = false
    Lighting.FogEnd = 9e9
    Notify("Qualidade: 360p (Resfriamento Máximo)")
end)

local ResetBtn = Instance.new("TextButton")
ResetBtn.Size = UDim2.new(1, -16, 0, 28)
ResetBtn.Position = UDim2.new(0, 8, 0, 82)
ResetBtn.BackgroundColor3 = Color3.fromRGB(80, 20, 20)
ResetBtn.Text = "↺ Restaurar Padrão"
ResetBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
ResetBtn.TextSize = 10
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.Parent = QDrawer
Instance.new("UICorner", ResetBtn).CornerRadius = UDim.new(0, 8)

ResetBtn.MouseButton1Click:Connect(function()
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Automatic end)
    Lighting.GlobalShadows = true
    Notify("Gráficos Restaurados!")
end)

-- ==================== ABA 5: CRÉDITOS ====================
local CTBackground = Instance.new("Frame")
CTBackground.Size = UDim2.new(1, 0, 0, 160); CTBackground.Position = UDim2.new(0, 0, 0, 20)
CTBackground.BackgroundColor3 = Color3.fromRGB(20, 22, 25); CTBackground.Parent = tabContainers[5]
Instance.new("UICorner", CTBackground).CornerRadius = UDim.new(0, 20)
local ctStroke = Instance.new("UIStroke", CTBackground); ctStroke.Color = C.primary; ctStroke.Thickness = 2

local CTTitle = Instance.new("TextLabel")
CTTitle.Size = UDim2.new(1, 0, 0, 40); CTTitle.Position = UDim2.new(0, 0, 0, 10)
CTTitle.BackgroundTransparency = 1; CTTitle.Text = "👑 NERO FE v20.0 👑"
CTTitle.TextColor3 = C.premium; CTTitle.Font = Enum.Font.GothamBold; CTTitle.TextSize = 22; CTTitle.Parent = CTBackground

local CTSub = Instance.new("TextLabel")
CTSub.Size = UDim2.new(1, 0, 0, 30); CTSub.Position = UDim2.new(0, 0, 0, 50)
CTSub.BackgroundTransparency = 1; CTSub.Text = "OMNI PREMIUM EDITION"
CTSub.TextColor3 = Color3.fromRGB(200, 200, 200); CTSub.Font = Enum.Font.GothamMedium; CTSub.TextSize = 12; CTSub.Parent = CTBackground

local CTAuthor = Instance.new("TextLabel")
CTAuthor.Size = UDim2.new(1, 0, 0, 40); CTAuthor.Position = UDim2.new(0, 0, 0, 95)
CTAuthor.BackgroundTransparency = 1; CTAuthor.Text = "Criado e Idealizado por:\nDark & DemonFrota"
CTAuthor.TextColor3 = C.primary; CTAuthor.Font = Enum.Font.GothamBold; CTAuthor.TextSize = 16; CTAuthor.Parent = CTBackground

-- ==================== ABA 6: CONFIG ====================
local function createSlider(name, y, min, max, val, set)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 44); frame.Position = UDim2.new(0, 0, 0, y)
    frame.BackgroundColor3 = C.surface; frame.Parent = tabContainers[6]
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 20)
    local s = Instance.new("UIStroke", frame); s.Color = C.primary; s.Transparency = 0.7

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 150, 1, 0); label.Position = UDim2.new(0, 15, 0, 0)
    label.BackgroundTransparency = 1; label.Text = name .. ": " .. val
    label.TextColor3 = C.text; label.TextSize = 12; label.Font = Enum.Font.GothamMedium
    label.TextXAlignment = Enum.TextXAlignment.Left; label.Parent = frame

    local input = Instance.new("TextBox")
    input.Size = UDim2.new(0, 60, 0, 26); input.Position = UDim2.new(1, -75, 0, 9)
    input.BackgroundColor3 = C.bg; input.TextColor3 = C.primary; input.TextSize = 12
    input.Font = Enum.Font.GothamBold; input.Text = tostring(val); input.Parent = frame
    Instance.new("UICorner", input).CornerRadius = UDim.new(0, 13)
    input.FocusLost:Connect(function()
        local v = tonumber(input.Text)
        if v then v = math.clamp(v, min, max); input.Text = tostring(v); label.Text = name .. ": " .. v; set(v) end
    end)
end
createSlider("FOV Area", 0, 30, 500, NERO.FOV, function(v) NERO.FOV = v end)
createSlider("Velocidade", 48, 16, 500, NERO.SpeedVal, function(v) NERO.SpeedVal = v end)

 -- ==================== ABA 7: 🌌 OMNI ====================
local gName = (type(GameName) == "string" and GameName) or "Geral"

local OmniHeader = Instance.new("Frame")
OmniHeader.Size = UDim2.new(1, 0, 0, 40); OmniHeader.Position = UDim2.new(0, 0, 0, 0)
OmniHeader.BackgroundColor3 = Color3.fromRGB(20, 20, 25); OmniHeader.Parent = tabContainers[7]
Instance.new("UICorner", OmniHeader).CornerRadius = UDim.new(0, 12)
local OmniHeaderStroke = Instance.new("UIStroke", OmniHeader); OmniHeaderStroke.Color = C.premium; OmniHeaderStroke.Thickness = 1
 
local OmniHeaderText = Instance.new("TextLabel")
OmniHeaderText.Size = UDim2.new(1, 0, 1, 0); OmniHeaderText.BackgroundTransparency = 1
OmniHeaderText.Text = "⚡ ADAPTADOR ACTIVATED: " .. string.upper(gName)
OmniHeaderText.TextColor3 = C.premium; OmniHeaderText.Font = Enum.Font.GothamBold; OmniHeaderText.TextSize = 10; OmniHeaderText.Parent = OmniHeader
 
local Q_Tog, Q_Knob, Q_Btn = createPremiumToggle("Nexus Quantum Trigger", "Auto-interagir instantâneo com tudo em volta (Server-side)", tabContainers[7], 50)
local A_Tog, A_Knob, A_Btn = createPremiumToggle("Aether Vacuum Magnet", "Coleta drops, baús e itens soltos fisicamente no mapa", tabContainers[7], 106)
local C_Tog, C_Knob, C_Btn = createPremiumToggle("Chronos Click Overdrive", "Clika automaticamente em botões físicos (ClickDetectors)", tabContainers[7], 162)
local M_Tog, M_Knob, M_Btn = createPremiumToggle("Matrix Desync Shifter", "Modifica física e pacotes de rede para esquivar de ataques", tabContainers[7], 218)
 
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.QuantumTrigger then
        for _, prompt in pairs(workspace:GetDescendants()) do
            if prompt:IsA("ProximityPrompt") then
                pcall(function()
                    if LP:DistanceFromCharacter(prompt.Parent:GetPivot().Position) <= (prompt.MaxActivationDistance + 10) then fireproximityprompt(prompt) end
                end)
            end
        end
    end
end))
Q_Btn.MouseButton1Click:Connect(function() NERO.QuantumTrigger = not NERO.QuantumTrigger; updateToggle(Q_Tog, Q_Knob, NERO.QuantumTrigger, true); if NERO.QuantumTrigger then PremiumNotify("Quantum Trigger", "Varredura ativada!") end end)
 
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.AetherMagnet and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LP.Character.HumanoidRootPart
        for _, part in pairs(workspace:GetDescendants()) do
            if part:IsA("TouchTransmitter") and part.Parent and part.Parent:IsA("BasePart") then
                pcall(function()
                    if LP:DistanceFromCharacter(part.Parent.Position) < 120 then firetouchinterest(hrp, part.Parent, 0); task.wait(0.01); firetouchinterest(hrp, part.Parent, 1) end
                end)
            end
        end
    end
end))
-- ==================== BOTÃO AUTO / MANUAL / IN OFF ====================
-- Auto = o ímã antigo (loop acima). Manual = marcar objetos com 2 toques.
-- Marcação adaptada de obby ruiner, Copyright (C) 2025 hellohellohell012321
-- GNU GPL v3: https://hellohellohell0.com/LICENSE
-- Modificado em 23/12/2026: sem GUI flutuante, ligado ao botão Auto/Manual/In Off
task.spawn(function()
    local modo = "In Off" -- "In Off", "Auto" ou "Manual"
    local CINZA = Color3.fromRGB(150, 150, 150)
    local linha = A_Tog.Parent
    local marcadas, toques, empurrados = {}, {}, {}
    local ultimaHora, ultimaPos = 0, Vector2.zero
    local aberto = false

    -- botão com o nome no lugar da chave
    A_Knob.Visible = false
    A_Tog.Size = UDim2.new(0, 52, 0, 24)
    A_Tog.Position = UDim2.new(1, -61, 0, 13)
    local borda = Instance.new("UIStroke", A_Tog)
    borda.Color = C.premium; borda.Transparency = 0.5
    local nome = Instance.new("TextLabel", A_Tog)
    nome.Size = UDim2.new(1, 0, 1, 0)
    nome.BackgroundTransparency = 1
    nome.Font = Enum.Font.GothamBold
    nome.TextSize = 10
    nome.TextColor3 = CINZA
    nome.Text = modo

    -- descrição em 2 linhas, sem passar por baixo do botão
    for _, d in ipairs(linha:GetChildren()) do
        if d:IsA("TextLabel") and d.TextSize == 9 then
            d.Size = UDim2.new(0, 145, 0, 22)
            d.TextWrapped = true
        end
    end

    -- mensagem pequena abaixo do toggle
    local aviso = Instance.new("TextLabel")
    aviso.Size = UDim2.new(1, 0, 0, 14)
    aviso.Position = UDim2.new(0, 0, 0, linha.Position.Y.Offset + 53)
    aviso.BackgroundTransparency = 1
    aviso.Font = Enum.Font.Gotham
    aviso.TextSize = 10
    aviso.TextColor3 = C.premium
    aviso.Text = "Toque em algo 2 vezes"
    aviso.Visible = false
    aviso.Parent = linha.Parent

    -- empurra os toggles de baixo para a mensagem caber (e devolve depois)
    local function abrirEspaco(abrir)
        if abrir == aberto then return end
        aberto = abrir
        local lista = linha.Parent
        if abrir then
            for _, o in ipairs(lista:GetChildren()) do
                if o:IsA("GuiObject") and o ~= aviso and o.Position.Y.Offset > linha.Position.Y.Offset then
                    empurrados[o] = o.Position
                    o.Position = o.Position + UDim2.fromOffset(0, 16)
                end
            end
        else
            for o, pos in pairs(empurrados) do o.Position = pos end
            table.clear(empurrados)
        end
        lista.CanvasSize = lista.CanvasSize + UDim2.fromOffset(0, abrir and 16 or -16)
    end

    -- Acha a peça debaixo do dedo (ignora paredes invisíveis sem toque)
    local function pegarPeca(pos)
        local raio = workspace.CurrentCamera:ScreenPointToRay(pos.X, pos.Y)
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        local ignorados = {LP.Character}
        for _ = 1, 15 do
            params.FilterDescendantsInstances = ignorados
            local r = workspace:Raycast(raio.Origin, raio.Direction * 10000, params)
            if not r or r.Instance == workspace.Terrain then return nil end
            local p = r.Instance
            if p.Transparency < 1 or p:FindFirstChildOfClass("TouchTransmitter") then
                return p
            end
            table.insert(ignorados, p)
        end
    end

    local function marcar(pos)
        local p = pegarPeca(pos)
        if not p then return end
        if marcadas[p] then
            marcadas[p]:Destroy()
            marcadas[p] = nil
        else
            local caixa = Instance.new("SelectionBox")
            caixa.Adornee = p
            caixa.LineThickness = 0.08
            caixa.Color3 = p:FindFirstChildOfClass("TouchTransmitter")
                and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 60, 60)
            caixa.Parent = Gui
            marcadas[p] = caixa
        end
    end

    local function ehToque(input)
        return input.UserInputType == Enum.UserInputType.Touch
            or input.UserInputType == Enum.UserInputType.MouseButton1
    end

    -- 2 toques no mundo = marcar / desmarcar (arrastar a câmera não conta)
    table.insert(NERO.Connections, UIS.InputBegan:Connect(function(input, processado)
        if modo ~= "Manual" or processado or not ehToque(input) then return end
        toques[input] = {pos = Vector2.new(input.Position.X, input.Position.Y), hora = os.clock()}
    end))

    table.insert(NERO.Connections, UIS.InputEnded:Connect(function(input)
        local d = toques[input]
        if not d then return end
        toques[input] = nil
        local pos = Vector2.new(input.Position.X, input.Position.Y)
        local agora = os.clock()
        if agora - d.hora > 0.3 or (pos - d.pos).Magnitude > 15 then return end
        if agora - ultimaHora <= 0.5 and (pos - ultimaPos).Magnitude <= 40 then
            ultimaHora = 0
            marcar(pos)
        else
            ultimaHora, ultimaPos = agora, pos
        end
    end))

    -- Toca nas marcadas: começa antes da física e termina depois
    local function disparar(estado)
        if modo ~= "Manual" then return end
        local char = LP.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local pe = char:FindFirstChild("RightFoot") or char:FindFirstChild("Right Leg")
        for p in pairs(marcadas) do
            if p:IsDescendantOf(workspace) and p:FindFirstChildOfClass("TouchTransmitter") then
                pcall(firetouchinterest, root, p, estado)
                if pe then pcall(firetouchinterest, pe, p, estado) end
            end
        end
    end

    table.insert(NERO.Connections, RS.Stepped:Connect(function() disparar(0) end))
    table.insert(NERO.Connections, RS.Heartbeat:Connect(function() disparar(1) end))

    -- 1 toque = Auto, 2 = Manual, 3 = In Off (desliga tudo)
    local proximo = {["In Off"] = "Auto", Auto = "Manual", Manual = "In Off"}

    A_Btn.MouseButton1Click:Connect(function()
        modo = proximo[modo]
        local auto, manual = modo == "Auto", modo == "Manual"
        NERO.AetherMagnet = auto
        updateToggle(A_Tog, A_Knob, auto, true) -- cor do botão + "salvar tudo"
        nome.Text = modo
        nome.TextColor3 = auto and Color3.fromRGB(0, 0, 0) or manual and C.premium or CINZA
        aviso.Visible = manual
        abrirEspaco(manual)
        table.clear(toques)
        ultimaHora = 0
        for _, caixa in pairs(marcadas) do caixa.Visible = manual end
        if auto then PremiumNotify("Vacuum Magnet", "Coletor sincronizado.") end
    end)
end)
 
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.ChronosOverdrive then
        for _, clicker in pairs(workspace:GetDescendants()) do
            if clicker:IsA("ClickDetector") then
                pcall(function() if LP:DistanceFromCharacter(clicker.Parent:GetPivot().Position) <= clicker.MaxActivationDistance then fireclickdetector(clicker) end end)
            end
        end
    end
end))
C_Btn.MouseButton1Click:Connect(function() NERO.ChronosOverdrive = not NERO.ChronosOverdrive; updateToggle(C_Tog, C_Knob, NERO.ChronosOverdrive, true); if NERO.ChronosOverdrive then PremiumNotify("Click Overdrive", "Engatado.") end end)
 
local desyncFlip = false
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.MatrixDesync and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        desyncFlip = not desyncFlip
        pcall(function()
            local hrp = LP.Character.HumanoidRootPart
            if desyncFlip then hrp.Velocity = Vector3.new(0, -999, 0) else hrp.Velocity = Vector3.new(0, 999, 0) end
        end)
    end
end))
M_Btn.MouseButton1Click:Connect(function() NERO.MatrixDesync = not NERO.MatrixDesync; updateToggle(M_Tog, M_Knob, NERO.MatrixDesync, true); if NERO.MatrixDesync then PremiumNotify("Desync Matrix", "Hitbox dessincronizada.") end end)
 
local SpecName1, SpecDesc1, SpecName2, SpecDesc2 = "Horizon Velocity Glide", "Deslizar pelas paredes sem fricção", "Quantum Core Scanner", "Inspeciona canais ocultos"
if gName == "Blox Fruits" then
    SpecName1 = "Aura Chest Vortex"; SpecDesc1 = "Encontra o baú mais próximo e teleporta com segurança"
    SpecName2 = "Combat Instinct Predictor"; SpecDesc2 = "Desvia de skills detectando frames de ataque"
elseif gName == "Brookhaven RP" then
    SpecName1 = "Identity Matrix Erase"; SpecDesc1 = "Remove dados do avatar do servidor para bugar"
    SpecName2 = "Vortex Estate Hijacker"; SpecDesc2 = "Desativa sistemas de segurança de propriedades"
elseif gName == "Blade Ball" then
    SpecName1 = "Kinetic Parry Deflector"; SpecDesc1 = "Sincronizador quântico preventivo para bola"
    SpecName2 = "Temporal Phase Shift"; SpecDesc2 = "Modifica o ping aparente para estender o parry"
elseif gName == "BedWars" then
    SpecName1 = "Vortex Shop Bypass"; SpecDesc1 = "Abre a loja de qualquer lugar do mapa remotamente"
    SpecName2 = "Aura Bed Annihilator"; SpecDesc2 = "Quebra camas invisivelmente através de paredes"
end
 
local S1_Tog, S1_Knob, S1_Btn = createPremiumToggle(SpecName1, SpecDesc1, tabContainers[7], 274)
local S2_Tog, S2_Knob, S2_Btn = createPremiumToggle(SpecName2, SpecDesc2, tabContainers[7], 330)
 
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.GameSpecificMod1 then
        if gName == "Blox Fruits" then
            pcall(function() for _, v in pairs(workspace:GetChildren()) do if v.Name:find("Chest") and v:IsA("BasePart") then LP.Character.HumanoidRootPart.CFrame = v.CFrame + Vector3.new(0, 2, 0); break end end end)
        elseif gName == "Brookhaven RP" then
            pcall(function() if LP.Character then for _, v in pairs(LP.Character:GetDescendants()) do if v:IsA("StringValue") or v:IsA("ObjectValue") then v:Destroy() end end end end)
        else
            pcall(function() if LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid.PlatformStand = true; LP.Character.HumanoidRootPart.Velocity = LP.Character.HumanoidRootPart.CFrame.LookVector * 100 end end)
        end
    else
        if gName ~= "Blox Fruits" and gName ~= "Brookhaven RP" and LP.Character and LP.Character:FindFirstChild("Humanoid") then pcall(function() LP.Character.Humanoid.PlatformStand = false end) end
    end
end))
S1_Btn.MouseButton1Click:Connect(function() NERO.GameSpecificMod1 = not NERO.GameSpecificMod1; updateToggle(S1_Tog, S1_Knob, NERO.GameSpecificMod1, true); if NERO.GameSpecificMod1 then PremiumNotify(SpecName1, "Ativado!") end end)
 
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.GameSpecificMod2 then
        if gName == "Blox Fruits" then
            pcall(function() if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then LP.Character.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 0.2) end end)
        elseif gName == "BedWars" then
            pcall(function() for _, v in pairs(workspace:GetDescendants()) do if v.Name:lower():find("bed") and v:IsA("BasePart") then if LP:DistanceFromCharacter(v.Position) < 25 then v:Destroy() end end end end)
        end
    end
end))
S2_Btn.MouseButton1Click:Connect(function() NERO.GameSpecificMod2 = not NERO.GameSpecificMod2; updateToggle(S2_Tog, S2_Knob, NERO.GameSpecificMod2, true); if NERO.GameSpecificMod2 then PremiumNotify(SpecName2, "Carregado.") end end)

-- >>> NOVO BOTÃO: NUVENS DE CHAT PERSONALIZADAS (CLIENT-SIDE) <<<
local B_Tog, B_Knob, B_Btn = createPremiumToggle("Aether Bubble Matrix", "Personaliza o design dos balões de chat (Local / Client-side)", tabContainers[7], 386)

local function setCustomBubbleChat(enable)
    pcall(function()
        local TextChatService = game:GetService("TextChatService")
        local ChatService = game:GetService("Chat")

        if enable then
            if TextChatService and TextChatService:FindFirstChild("BubbleChatConfiguration") then
                local bConfig = TextChatService.BubbleChatConfiguration
                bConfig.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
                bConfig.TextColor3 = Color3.fromRGB(255, 117, 24)
                bConfig.Font = Enum.Font.GothamBold
                bConfig.CornerRadius = UDim.new(0, 8)
                bConfig.BackgroundTransparency = 0.1
            end
            
            if ChatService then
                ChatService:SetBubbleChatSettings({
                    BackgroundColor3 = Color3.fromRGB(18, 20, 28),
                    TextColor3 = Color3.fromRGB(255, 0, 128),
                    Font = Enum.Font.GothamBold,
                    TextSize = 15,
                    CornerRadius = 8,
                    Transparency = 0.1
                })
            end
        else
            if TextChatService and TextChatService:FindFirstChild("BubbleChatConfiguration") then
                local bConfig = TextChatService.BubbleChatConfiguration
                bConfig.BackgroundColor3 = Color3.fromRGB(250, 250, 250)
                bConfig.TextColor3 = Color3.fromRGB(57, 57, 57)
                bConfig.Font = Enum.Font.BuilderSansMedium
                bConfig.BackgroundTransparency = 0
            end

            if ChatService then
                ChatService:SetBubbleChatSettings({
                    BackgroundColor3 = Color3.fromRGB(255, 255, 255),
                    TextColor3 = Color3.fromRGB(57, 57, 57),
                    Font = Enum.Font.SourceSans,
                    TextSize = 14,
                    Transparency = 0
                })
            end
        end
    end)
end

B_Btn.MouseButton1Click:Connect(function()
    NERO.CustomBubbleChat = not NERO.CustomBubbleChat
    updateToggle(B_Tog, B_Knob, NERO.CustomBubbleChat, true)
    setCustomBubbleChat(NERO.CustomBubbleChat)
    if NERO.CustomBubbleChat then
        PremiumNotify("Bubble Customizer", "Balões de chat customizados (Visível apenas para você)!")
    else
        PremiumNotify("Bubble Customizer", "Design do chat restaurado.")
    end
end)




-- ==================== ABA 8: 🔥 CAOS ====================
local BhTog, BhKnob, BhBtn = createToggle("Buraco Negro (Itens Soltos)", tabContainers[8], 0)
local MdTog, MdKnob, MdBtn = createToggle("Toque de Midas (Tudo Ouro)", tabContainers[8], 48)
local FaTog, FaKnob, FaBtn = createToggle("Fling Spinbot (Ciclone)", tabContainers[8], 96)

table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.Blackhole and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("BasePart") and not v.Anchored and not v:IsDescendantOf(LP.Character) then
                if not Players:GetPlayerFromCharacter(v.Parent) then
                    pcall(function() v.CFrame = LP.Character.HumanoidRootPart.CFrame end)
                end
            end
        end
    end
end))
BhBtn.MouseButton1Click:Connect(function() NERO.Blackhole = not NERO.Blackhole; updateToggle(BhTog, BhKnob, NERO.Blackhole) end)

local midasConn
MdBtn.MouseButton1Click:Connect(function()
    NERO.Midas = not NERO.Midas
    updateToggle(MdTog, MdKnob, NERO.Midas)
    if NERO.Midas and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        midasConn = LP.Character.HumanoidRootPart.Touched:Connect(function(hit)
            if not hit:IsDescendantOf(LP.Character) and hit:IsA("BasePart") then
                hit.Material = Enum.Material.Neon; hit.Color = Color3.fromRGB(255, 215, 0)
            end
        end)
    else
        if midasConn then midasConn:Disconnect() end
    end
end)

local auraBody
FaBtn.MouseButton1Click:Connect(function()
    NERO.FlingAura = not NERO.FlingAura
    updateToggle(FaTog, FaKnob, NERO.FlingAura)
    if NERO.FlingAura and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        auraBody = Instance.new("BodyAngularVelocity")
        auraBody.MaxTorque = Vector3.new(0, math.huge, 0)
        auraBody.AngularVelocity = Vector3.new(0, 500000, 0)
        auraBody.Parent = LP.Character.HumanoidRootPart
    else
        if auraBody then auraBody:Destroy() end
    end
end)

-- ==================== ABA 9: 🧠 LÓGICA ====================
local TsTog, TsKnob, TsBtn = createToggle("Za Warudo (Congelar Mapa)", tabContainers[9], 0)
local HxTog, HxKnob, HxBtn = createToggle("Hitbox Expander Global", tabContainers[9], 48)
local UiTog, UiKnob, UiBtn = createToggle("Instinto Superior (Esquiva)", tabContainers[9], 96)

table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.TimeStop then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                p.Character.HumanoidRootPart.Anchored = true
            end
        end
    else
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                p.Character.HumanoidRootPart.Anchored = false
            end
        end
    end
end))
TsBtn.MouseButton1Click:Connect(function() NERO.TimeStop = not NERO.TimeStop; updateToggle(TsTog, TsKnob, NERO.TimeStop) end)

table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.Hitbox then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                p.Character.HumanoidRootPart.Size = Vector3.new(15, 15, 15)
                p.Character.HumanoidRootPart.Transparency = 0.6
                p.Character.HumanoidRootPart.BrickColor = BrickColor.new("Bright blue")
            end
        end
    end
end))
HxBtn.MouseButton1Click:Connect(function() NERO.Hitbox = not NERO.Hitbox; updateToggle(HxTog, HxKnob, NERO.Hitbox) end)

table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.UltraInstinct and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                local dist = (p.Character.HumanoidRootPart.Position - LP.Character.HumanoidRootPart.Position).Magnitude
                if dist > 0 and dist < 8 then
                    LP.Character.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 15)
                end
            end
        end
    end
end))
UiBtn.MouseButton1Click:Connect(function() NERO.UltraInstinct = not NERO.UltraInstinct; updateToggle(UiTog, UiKnob, NERO.UltraInstinct) end)

-- ==================== ABA 10: 🎭 ILUSÃO ====================
createTabButton("Clonar a si mesmo (Jutsu)", tabContainers[10], 0, function()
    if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        LP.Character.Archivable = true
        local clone = LP.Character:Clone()
        clone.Parent = workspace
        clone.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, -5)
        clone.Humanoid:MoveTo(clone.HumanoidRootPart.Position + (clone.HumanoidRootPart.CFrame.LookVector * 100))
        game.Debris:AddItem(clone, 6); Notify("Clone criado!")
    end
end)

local FlTog, FlKnob, FlBtn = createToggle("Fake Lag (Bugar Visão)", tabContainers[10], 48)
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.FakeLag and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        LP.Character.HumanoidRootPart.Anchored = true; task.wait(0.2)
        LP.Character.HumanoidRootPart.Anchored = false; task.wait(0.5)
    end
end))
FlBtn.MouseButton1Click:Connect(function() NERO.FakeLag = not NERO.FakeLag; updateToggle(FlTog, FlKnob, NERO.FakeLag) end)

createTabButton("Céu Apocalíptico", tabContainers[10], 96, function()
    Lighting.TimeOfDay = "00:00:00"; Lighting.FogColor = Color3.fromRGB(255, 0, 0)
    Lighting.FogEnd = 200; Lighting.Ambient = Color3.fromRGB(255, 50, 50)
    Notify("Clima alterado localmente!")
end)

local NERO_Truss = Instance.new("TrussPart")
NERO_Truss.Size = Vector3.new(2, 50, 2)
NERO_Truss.Transparency = 1
NERO_Truss.Anchored = true
NERO_Truss.CanCollide = true

local WcTog, WcKnob, WcBtn = createToggle("Escalar Paredes (Aranha)", tabContainers[10], 144)
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.WallClimb and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        local root = LP.Character.HumanoidRootPart
        local rayParams = RaycastParams.new()
        rayParams.FilterDescendantsInstances = {LP.Character, NERO_Truss}
        rayParams.FilterType = Enum.RaycastFilterType.Exclude

        local hit = workspace:Raycast(root.Position, root.CFrame.LookVector * 2.5, rayParams)

        if hit then
            NERO_Truss.Parent = workspace
            NERO_Truss.CFrame = CFrame.new(hit.Position)
        else
            NERO_Truss.Parent = nil
        end
    else
        NERO_Truss.Parent = nil
    end
end))
WcBtn.MouseButton1Click:Connect(function() 
    NERO.WallClimb = not NERO.WallClimb 
    updateToggle(WcTog, WcKnob, NERO.WallClimb)
    if NERO.WallClimb then 
        Notify("Escalar Paredes Ativado!") 
    else 
        Notify("Escalar Paredes Desativado!") 
    end
end)

-- ==================== ABA 11: 💣 EXTREMO (v4 - FLING ORIGINAL + ALVO) ====================
-- Isolada em função protegida: não cria locals no script mãe e, se der erro
-- aqui, o resto do script continua normal.
xpcall(function()
    local FAllTog, FAllKnob, FAllBtn = createToggle("Fling All (Física Replicada)", tabContainers[11], 0)
    local GWTog, GWKnob, GWBtn = createToggle("Glitch Avatar (Convulsão FE)", tabContainers[11], 48)

    -- ===== TEXTBOX DO ALVO (abaixo dos toggles) =====
    local TargetBox = Instance.new("TextBox")
    TargetBox.Name = "NERO_TargetBox"
    TargetBox.Position = UDim2.new(0, 10, 0, 96)
    TargetBox.Size = UDim2.new(1, -20, 0, 36)
    TargetBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    TargetBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    TargetBox.PlaceholderText = "Nome do player (vazio = todos)"
    TargetBox.PlaceholderColor3 = Color3.fromRGB(255, 255, 255)
    TargetBox.Text = ""
    TargetBox.Font = Enum.Font.GothamBold
    TargetBox.TextSize = 14
    TargetBox.ClearTextOnFocus = false
    TargetBox.Parent = tabContainers[11]
    Instance.new("UICorner", TargetBox).CornerRadius = UDim.new(0, 8)
    local tbStroke = Instance.new("UIStroke", TargetBox)
    tbStroke.Color = Color3.fromRGB(255, 140, 0)
    tbStroke.Thickness = 1.5

    -- ===== TEXTO BRANCO, SEM GRADIENT =====
    local WHITE = Color3.new(1, 1, 1)

    local function isText(o)
        return o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox")
    end

    local function branco(o)
        if isText(o) then
            o.TextColor3 = WHITE
            if o:IsA("TextBox") then o.PlaceholderColor3 = WHITE end
            for _, g in ipairs(o:GetChildren()) do
                if g:IsA("UIGradient") then g.Enabled = false end
            end
        elseif o:IsA("UIGradient") and o.Parent and isText(o.Parent) then
            o.Enabled = false
            o.Parent.TextColor3 = WHITE
        end
    end

    local function limpar()
        for _, o in ipairs(tabContainers[11]:GetDescendants()) do
            branco(o)
        end
    end

    limpar()
    tabContainers[11].DescendantAdded:Connect(function(o)
        task.defer(branco, o)
    end)
    task.delay(0.5, limpar)
    task.delay(2, limpar)

    -- ===== ALVO (começo do nome ou do display name) =====
    local lastTxt, lastP
    local function findTarget(txt)
        txt = string.lower(txt):gsub("%s+", "")
        if txt == "" then return nil end
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LP and (string.lower(p.Name):sub(1, #txt) == txt
                or string.lower(p.DisplayName):sub(1, #txt) == txt) then
                return p
            end
        end
        return nil
    end

    local function alvoAtual()
        local txt = TargetBox.Text
        if txt ~= lastTxt or not lastP or not lastP.Parent then
            lastTxt = txt
            lastP = findTarget(txt)
        end
        return lastP
    end

    -- ===== FLING (mecânica ORIGINAL) =====
    local flingAllConn
    FAllBtn.MouseButton1Click:Connect(function()
        NERO.FlingAll = not NERO.FlingAll
        updateToggle(FAllTog, FAllKnob, NERO.FlingAll)
        limpar()
        if NERO.FlingAll then
            local bav = Instance.new("BodyAngularVelocity")
            bav.Name = "NERO_Fling_Bav"
            bav.AngularVelocity = Vector3.new(0, 9999999, 0)
            bav.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then bav.Parent = LP.Character.HumanoidRootPart end

            flingAllConn = RS.Heartbeat:Connect(function()
                if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                    local hrp = LP.Character.HumanoidRootPart

                    if (TargetBox.Text:gsub("%s", "")) ~= "" then
                        -- só o alvo: gruda nele a cada frame
                        local t = alvoAtual()
                        if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart") then
                            hrp.CFrame = t.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 0.5)
                        end
                    else
                        -- vazio: todos (igual ao original)
                        for _, p in pairs(Players:GetPlayers()) do
                            if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                                hrp.CFrame = p.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 0.5)
                                task.wait(0.05)
                            end
                        end
                    end
                end
            end)
        else
            if flingAllConn then flingAllConn:Disconnect() end
            if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                local b = LP.Character.HumanoidRootPart:FindFirstChild("NERO_Fling_Bav")
                if b then b:Destroy() end
            end
        end
    end)

    -- ===== GLITCH AVATAR (original) =====
    local glitchConn
    GWBtn.MouseButton1Click:Connect(function()
        NERO.GlitchWalk = not NERO.GlitchWalk
        updateToggle(GWTog, GWKnob, NERO.GlitchWalk)
        limpar()
        if NERO.GlitchWalk then
            glitchConn = RS.Heartbeat:Connect(function()
                if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") and LP.Character:FindFirstChild("Humanoid") then
                    local hrp = LP.Character.HumanoidRootPart
                    LP.Character.Humanoid.PlatformStand = not LP.Character.Humanoid.PlatformStand
                    hrp.Velocity = Vector3.new(math.random(-50,50), math.random(0,50), math.random(-50,50))
                    hrp.CFrame = hrp.CFrame * CFrame.Angles(math.random(-2,2), math.random(-2,2), math.random(-2,2))
                end
            end)
        else
            if glitchConn then glitchConn:Disconnect() end
            if LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid.PlatformStand = false end
        end
    end)
end, function(err)
    warn("[NERO aba 11] erro: " .. tostring(err))
end)



-- ==================== ABA 12: 🗣️ SOCIAL (INTERAÇÃO DE SERVIDOR) ====================
local CSInput = Instance.new("TextBox")
CSInput.Size = UDim2.new(1, 0, 0, 44); CSInput.Position = UDim2.new(0, 0, 0, 0)
CSInput.BackgroundColor3 = C.surface; CSInput.TextColor3 = C.text
CSInput.TextSize = 12; CSInput.Font = Enum.Font.Gotham; CSInput.PlaceholderText = "Texto para Spammar..."
CSInput.Text = "Nero FE Dominando este servidor!"; CSInput.Parent = tabContainers[12]
Instance.new("UICorner", CSInput).CornerRadius = UDim.new(0, 20)
local csStroke = Instance.new("UIStroke", CSInput); csStroke.Color = C.primary; csStroke.Transparency = 0.7

local CSTog, CSKnob, CSBtn = createToggle("Ativar Chat Spammer", tabContainers[12], 48)

local spamConn
CSBtn.MouseButton1Click:Connect(function()
    NERO.ChatSpam = not NERO.ChatSpam
    updateToggle(CSTog, CSKnob, NERO.ChatSpam)
    if NERO.ChatSpam then
        spamConn = task.spawn(function()
            while NERO.ChatSpam do
                pcall(function()
                    local msg = CSInput.Text
                    if game:GetService("TextChatService").ChatVersion == Enum.ChatVersion.TextChatService then
                        game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(msg)
                    else
                        game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
                    end
                end)
                task.wait(1.5)
            end
        end)
    end
end)

createTabButton("Forçar Emote Dança (/e dance)", tabContainers[12], 96, function()
    pcall(function()
        if game:GetService("TextChatService").ChatVersion == Enum.ChatVersion.TextChatService then
            game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync("/e dance3")
        else
            game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer("/e dance3", "All")
        end
    end)
    Notify("Dança enviada ao chat global!")
end)

-- ==================== LÓGICAS NATIVAS ORIGINAIS (INTACTAS) ====================
local function applyHighlight(player)
    if player == LP then return end
    local function setup(char)
        if not NERO.ESP then return end
        local hl = char:FindFirstChild("NERO_ESP") or Instance.new("Highlight")
        hl.Name = "NERO_ESP"; hl.FillColor = C.primary; hl.FillTransparency = 0.4
        hl.OutlineColor = Color3.fromRGB(255, 255, 255); hl.OutlineTransparency = 0.1
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; hl.Adornee = char; hl.Parent = char
    end
    if player.Character then setup(player.Character) end
    table.insert(NERO.Connections, player.CharacterAdded:Connect(setup))
end

EBtn.MouseButton1Click:Connect(function()
    NERO.ESP = not NERO.ESP; updateToggle(ETog, EKnob, NERO.ESP)
    for _, p in pairs(Players:GetPlayers()) do
        if NERO.ESP then applyHighlight(p) else
            if p.Character and p.Character:FindFirstChild("NERO_ESP") then p.Character.NERO_ESP:Destroy() end
        end
    end
end)
table.insert(NERO.Connections, Players.PlayerAdded:Connect(applyHighlight))

table.insert(NERO.Connections, RS.RenderStepped:Connect(function()
    if not NERO.Aimbot then return end
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local closestTarget = nil; local closestDist = NERO.FOV

    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild("Head") and p.Character:FindFirstChild("Humanoid") and p.Character.Humanoid.Health > 0 then
            local sp, onScreen = Camera:WorldToScreenPoint(p.Character.Head.Position)
            if onScreen then
                local dist = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                if dist < closestDist then closestDist = dist; closestTarget = p.Character.Head end
            end
        end
    end
    if closestTarget then Camera.CFrame = CFrame.new(Camera.CFrame.Position, closestTarget.Position) end
end))
ABtn.MouseButton1Click:Connect(function() NERO.Aimbot = not NERO.Aimbot; updateToggle(ATog, AKnob, NERO.Aimbot) end)

table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if NERO.Imortal and LP.Character then
        local hum = LP.Character:FindFirstChildOfClass("Humanoid")
        if hum then
            if hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
            local state = hum:GetState()
            if state == Enum.HumanoidStateType.Dead or state == Enum.HumanoidStateType.FallingDown then hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
        end
    end
end))
ImBtn.MouseButton1Click:Connect(function() NERO.Imortal = not NERO.Imortal; updateToggle(ImTog, ImKnob, NERO.Imortal) end)

table.insert(NERO.Connections, RS.Stepped:Connect(function()
    if not NERO.Noclip or not LP.Character then return end
    for _, part in pairs(LP.Character:GetDescendants()) do if part:IsA("BasePart") and part.CanCollide then part.CanCollide = false end end
end))
NBtn.MouseButton1Click:Connect(function() NERO.Noclip = not NERO.Noclip; updateToggle(NTog, NKnob, NERO.Noclip) end)

table.insert(NERO.Connections, RS.RenderStepped:Connect(function()
    if LP.Character and LP.Character:FindFirstChild("Humanoid") and NERO.Speed then LP.Character.Humanoid.WalkSpeed = NERO.SpeedVal end
end))
SBtn.MouseButton1Click:Connect(function() 
    NERO.Speed = not NERO.Speed; updateToggle(SpTog, SpKnob, NERO.Speed)
    if not NERO.Speed and LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid.WalkSpeed = 16 end
end)

table.insert(NERO.Connections, UIS.JumpRequest:Connect(function()
    if NERO.Jump and LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping) end
end))
JpBtn.MouseButton1Click:Connect(function() NERO.Jump = not NERO.Jump; updateToggle(JpTog, JpKnob, NERO.Jump) end)

local invisibilityLoaded = false; local invisibilityConnection
InvBtn.MouseButton1Click:Connect(function()
    NERO.Invisible = not NERO.Invisible; updateToggle(InvTog, InvKnob, NERO.Invisible)
    if NERO.Invisible then
        if not invisibilityLoaded then
            invisibilityLoaded = true; invisibilityConnection = loadstring(game:HttpGet('https://pastebin.com/raw/3Rnd9rHf'))(); Notify("Sistema de Invisibilidade Ativado!")
        end
    else
        if invisibilityLoaded then
            invisibilityLoaded = false
            if invisibilityConnection then
                pcall(function()
                    if LP.Character then
                        for _, v in pairs(LP.Character:GetDescendants()) do if v:IsA("BasePart") or v:IsA("Decal") then if v.Name ~= "HumanoidRootPart" then v.Transparency = 0 end end end
                    end
                    for _, v in pairs(LP.Character:GetDescendants()) do if v:IsA("Highlight") and v.Name == "InvisibilityHighlight" then v:Destroy() end end
                end)
                invisibilityConnection = nil
            end
            Notify("Sistema de Invisibilidade Desativado!")
        end
    end
end)

local angle = 0
table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
    if (NERO.Backpack or NERO.Beijo or NERO.Tornado) then
        local target = findTarget()
        if target and target:FindFirstChild("Head") and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = LP.Character.HumanoidRootPart
            if NERO.Backpack then hrp.CFrame = target.Head.CFrame * CFrame.new(0, 3, 0)
            elseif NERO.Beijo then hrp.CFrame = target.Head.CFrame * CFrame.new(0, 0, -1.5)
            elseif NERO.Tornado then angle = angle + 10; hrp.CFrame = target.Head.CFrame * CFrame.Angles(0, math.rad(angle), 0) * CFrame.new(0, 0, -4) end
            hrp.Velocity = Vector3.new(0,0,0)
        end
    end
end))

BpBtn.MouseButton1Click:Connect(function() NERO.Backpack = not NERO.Backpack; updateToggle(BpTog, BpKnob, NERO.Backpack) end)
BjBtn.MouseButton1Click:Connect(function() NERO.Beijo = not NERO.Beijo; updateToggle(BjTog, BjKnob, NERO.Beijo) end)
ToBtn.MouseButton1Click:Connect(function() NERO.Tornado = not NERO.Tornado; updateToggle(ToTog, ToKnob, NERO.Tornado) end)

LauBtn.MouseButton1Click:Connect(function() 
    NERO.Launch = not NERO.Launch; updateToggle(LauTog, LauKnob, NERO.Launch) 
    if NERO.Launch then Notify("Fling ativado! Chegue perto e aperte 'E' no teclado.") end
end)

table.insert(NERO.Connections, UIS.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if NERO.Launch and input.KeyCode == Enum.KeyCode.E and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LP.Character.HumanoidRootPart
        local spin = Instance.new("BodyAngularVelocity")
        spin.Name = "NERO_Spin"; spin.Parent = hrp
        spin.MaxTorque = Vector3.new(math.huge, math.huge, math.huge); spin.AngularVelocity = Vector3.new(0, 10000, 0)
        task.wait(0.5)
        if spin then spin:Destroy() end
    end
end))

FBtn.MouseButton1Click:Connect(function() 
    NERO.Fly = not NERO.Fly; updateToggle(FTog, FKnob, NERO.Fly)
    if NERO.Fly then task.spawn(function() pcall(loadstring(game:HttpGet("https://pastebin.com/raw/hbp8FPaX"))()) end) end 
end)

-- Função de arrastar
local function makeSmoothDraggable(obj)
    local dragging, dragInput, dragStart, startPos
    obj.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging, dragStart, startPos = true, input.Position, obj.Position
            input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
        end
    end)
    obj.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then dragInput = input end
    end)
    table.insert(NERO.Connections, UIS.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            TS:Create(obj, TweenInfo.new(0.12, Enum.EasingStyle.OutQuad), {Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)}):Play()
        end
    end))
end

makeSmoothDraggable(Main)
makeSmoothDraggable(NFContainer)

-- MÓDULO BOTÃO VIRTUAL MOBILE (E)
local ScreenGui = targetParent:FindFirstChild("NERO_HTML")
if ScreenGui then
    local EContainer = Instance.new("Frame")
    EContainer.Name = "NERO_E_Button"
    EContainer.Size = UDim2.new(0, 50, 0, 50)
    EContainer.Position = UDim2.new(0.85, 0, 0.5, 0) 
    EContainer.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    EContainer.Visible = false
    EContainer.Active = true
    EContainer.Parent = ScreenGui
    Instance.new("UICorner", EContainer).CornerRadius = UDim.new(0, 25)

    local EStroke = Instance.new("UIStroke", EContainer)
    EStroke.Color = Color3.fromRGB(255, 85, 0)  -- Laranja mais forte
    EStroke.Thickness = 1.2  -- Borda mais fina
    EStroke.Transparency = 0  -- Sem transparência (cor mais forte)
    TS:Create(EStroke, TweenInfoPulse, {Transparency = 0.3}):Play()

    local EBtn = Instance.new("TextButton")
    EBtn.Size = UDim2.new(1, 0, 1, 0)
    EBtn.BackgroundTransparency = 1
    EBtn.Text = "E"
    EBtn.TextColor3 = Color3.fromRGB(255, 85, 0)  -- Laranja mais forte
    EBtn.TextSize = 20
    EBtn.Font = Enum.Font.GothamBold
    EBtn.Parent = EContainer

    task.spawn(function()
        while task.wait(0.2) do
            if NERO ~= nil and NERO.Launch ~= nil then
                EContainer.Visible = NERO.Launch
            end
        end
    end)

    EBtn.MouseButton1Click:Connect(function()
        if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = LP.Character.HumanoidRootPart
            local oldSpin = hrp:FindFirstChild("NERO_Spin")
            if oldSpin then oldSpin:Destroy() end

            local spin = Instance.new("BodyAngularVelocity")
            spin.Name = "NERO_Spin"
            spin.Parent = hrp
            spin.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            spin.AngularVelocity = Vector3.new(0, 10000, 0)
            task.wait(0.5)
            if spin then spin:Destroy() end
        end
    end)

    local dragging = false
    local dragInput, dragStart, startPos
    EBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = EContainer.Position
            input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
        end
    end)
    EBtn.InputChanged:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then dragInput = input end end)
    UIS.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            TS:Create(EContainer, TweenInfo.new(0.1, Enum.EasingStyle.OutQuad), {Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)}):Play()
        end
    end)
end

print("========================================")
print(" 👑 [NERO OMNI PREMIUM v20.0] LOADED! 👑 ")
print("      Ambiente Ativo: " .. GameName)
print("========================================")

local sound = Instance.new("Sound", game.Workspace)
sound.SoundId = "rbxassetid://6042053626"; sound.Volume = 1; sound:Play(); game.Debris:AddItem(sound, 3)

task.spawn(function()
    task.wait(0.5)
    Notify("🔥 NERO FE v20.0 Carregado 🔥")
    DispararConfetes(Gui)
    task.wait(1.5)
    PremiumNotify("OMNI ENGINE ACTIVATED", "Módulo Premium adaptado para: " .. GameName)
end)

-- ============================================================
-- 🔦 LANTERNA NERO - FUTURE LIGHTING
-- GUI ORIGINAL PRESERVADA
-- PAINEL DE POTÊNCIA (− / +) SEGUE A PALETA DO SCRIPT MÃE (ABA 14)
-- ============================================================

task.spawn(function()
    task.wait(0.1)

    -- ===== VARIAVEIS =====
    local lightEnabled = false
    local lightBrightness = 5
    local spotLight = nil
    local lightConnection = nil

    -- ===== FUTURE LIGHTING =====
    local Lighting = game:GetService("Lighting")

    pcall(function()
        Lighting.Technology = Enum.Technology.Future
    end)

    -- ===== TOGGLE NA POSIÇÃO 0 (ORIGINAL, NÃO MEXI) =====
    local LanternaTog, LanternaKnob, LanternaBtn =
        createToggle("LANTERNA", tabContainers[4], 0)

    -- ===== PAINEL DE POTÊNCIA (FUNDO PRETO) =====
    -- a cor laranja de antes agora é C.primary = cor principal da paleta atual
    local powerPanel = Instance.new("Frame")
    powerPanel.Size = UDim2.new(1, -20, 0, 38)
    powerPanel.Position = UDim2.new(0, 10, 0, 48)
    powerPanel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    powerPanel.BorderSizePixel = 0
    powerPanel.Parent = tabContainers[4]
    Instance.new("UICorner", powerPanel).CornerRadius = UDim.new(0, 8)

    -- BORDA DO PAINEL
    local panelStroke = Instance.new("UIStroke", powerPanel)
    panelStroke.Color = C.primary
    panelStroke.Thickness = 1
    panelStroke.Transparency = 0

    -- ===== BOTÃO - =====
    local btnMinus = Instance.new("TextButton")
    btnMinus.Size = UDim2.new(0, 32, 0, 26)
    btnMinus.Position = UDim2.new(0, 6, 0.5, -13)
    btnMinus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    btnMinus.BorderSizePixel = 0
    btnMinus.Text = "−"
    btnMinus.TextColor3 = C.primary
    btnMinus.TextSize = 18
    btnMinus.Font = Enum.Font.GothamSemibold
    btnMinus.AutoButtonColor = false
    btnMinus.Parent = powerPanel
    Instance.new("UICorner", btnMinus).CornerRadius = UDim.new(0, 6)

    local strokeMinus = Instance.new("UIStroke", btnMinus)
    strokeMinus.Color = C.primary
    strokeMinus.Thickness = 0.5
    strokeMinus.Transparency = 0

    btnMinus.MouseEnter:Connect(function()
        btnMinus.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    end)

    btnMinus.MouseLeave:Connect(function()
        btnMinus.BackgroundColor3 = powerPanel.BackgroundColor3
    end)

    -- ===== DISPLAY CENTRAL =====
    local displayText = Instance.new("TextLabel")
    displayText.Size = UDim2.new(0, 120, 0, 26)
    displayText.Position = UDim2.new(0.5, -60, 0.5, -13)
    displayText.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    displayText.BorderSizePixel = 0
    displayText.Text = "Potencia: 5%"
    displayText.TextColor3 = C.primary
    displayText.TextSize = 13
    displayText.Font = Enum.Font.GothamMedium
    displayText.Parent = powerPanel
    Instance.new("UICorner", displayText).CornerRadius = UDim.new(0, 6)

    local strokeDisplay = Instance.new("UIStroke", displayText)
    strokeDisplay.Color = C.primary
    strokeDisplay.Thickness = 0.5
    strokeDisplay.Transparency = 0

    -- ===== BOTÃO + =====
    local btnPlus = Instance.new("TextButton")
    btnPlus.Size = UDim2.new(0, 32, 0, 26)
    btnPlus.Position = UDim2.new(1, -38, 0.5, -13)
    btnPlus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    btnPlus.BorderSizePixel = 0
    btnPlus.Text = "+"
    btnPlus.TextColor3 = C.primary
    btnPlus.TextSize = 18
    btnPlus.Font = Enum.Font.GothamSemibold
    btnPlus.AutoButtonColor = false
    btnPlus.Parent = powerPanel
    Instance.new("UICorner", btnPlus).CornerRadius = UDim.new(0, 6)

    local strokePlus = Instance.new("UIStroke", btnPlus)
    strokePlus.Color = C.primary
    strokePlus.Thickness = 0.5
    strokePlus.Transparency = 0

    btnPlus.MouseEnter:Connect(function()
        btnPlus.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    end)

    btnPlus.MouseLeave:Connect(function()
        btnPlus.BackgroundColor3 = powerPanel.BackgroundColor3
    end)

    -- ===== SEGUIR A PALETA (ABA 14) =====
    -- repinta tudo que era laranja com a cor principal ATUAL da paleta
    local function pintarPainel()
        local cor = C.primary
        panelStroke.Color = cor
        btnMinus.TextColor3 = cor
        strokeMinus.Color = cor
        btnPlus.TextColor3 = cor
        strokePlus.Color = cor
        displayText.TextColor3 = cor
        strokeDisplay.Color = cor
    end

    -- vigia a paleta: quando a aba PALETAS troca C.primary, repinta o painel
    task.spawn(function()
        local ultima = C.primary
        while powerPanel.Parent do
            task.wait(0.25)
            if C.primary ~= ultima then
                ultima = C.primary
                task.wait(0.2) -- deixa a aba PALETAS terminar a troca dela
                pcall(pintarPainel)
            end
        end
    end)

    -- ===== ATUALIZAR POTÊNCIA =====
    local function updateDisplay()
        displayText.Text = "Potencia: " .. math.round(lightBrightness) .. "%"

        if spotLight then
            spotLight.Brightness = lightBrightness / 100 * 150
            spotLight.Range = 3000
        end
    end

    -- ===== BOTÕES DE POTÊNCIA =====
    btnMinus.MouseButton1Click:Connect(function()
        if lightBrightness > 0 then
            lightBrightness = math.max(0, lightBrightness - 1)
            updateDisplay()
        end
    end)

    btnPlus.MouseButton1Click:Connect(function()
        if lightBrightness < 100 then
            lightBrightness = math.min(100, lightBrightness + 1)
            updateDisplay()
        end
    end)

    -- ===== CRIAR LANTERNA FUTURE =====
    local function createNeroLight(char)
        local head = char:FindFirstChild("Head")
            or char:FindFirstChild("HumanoidRootPart")

        if not head then
            return
        end

        if spotLight then
            spotLight:Destroy()
            spotLight = nil
        end

        spotLight = Instance.new("SpotLight")
        spotLight.Name = "NeroLanterna"
        spotLight.Brightness = lightBrightness / 100 * 150
        spotLight.Range = 3000
        spotLight.Angle = 70
        spotLight.Color = Color3.fromRGB(255, 255, 240)
        spotLight.Face = Enum.NormalId.Front
        spotLight.Shadows = true
        spotLight.Parent = head
    end

    -- ===== LIGAR / DESLIGAR =====
    local function toggleLight()
        local char = LP.Character
        if not char then
            return
        end

        lightEnabled = not lightEnabled

        if lightEnabled then
            createNeroLight(char)

            if lightConnection then
                lightConnection:Disconnect()
                lightConnection = nil
            end

            lightConnection = RS.RenderStepped:Connect(function()
                if not lightEnabled then
                    return
                end

                local currentChar = LP.Character
                if not currentChar then
                    return
                end

                local newHead = currentChar:FindFirstChild("Head")
                    or currentChar:FindFirstChild("HumanoidRootPart")

                if newHead and spotLight and spotLight.Parent ~= newHead then
                    spotLight.Parent = newHead
                end
            end)
        else
            if spotLight then
                spotLight:Destroy()
                spotLight = nil
            end

            if lightConnection then
                lightConnection:Disconnect()
                lightConnection = nil
            end
        end

        updateToggle(LanternaTog, LanternaKnob, lightEnabled)
    end

    -- ===== TOGGLE ORIGINAL =====
    LanternaBtn.MouseButton1Click:Connect(toggleLight)

    -- ===== RENASCIMENTO =====
    LP.CharacterAdded:Connect(function(chr)
        repeat
            task.wait()
        until chr:FindFirstChild("Head")
            or chr:FindFirstChild("HumanoidRootPart")

        task.wait(0.3)

        if lightEnabled then
            createNeroLight(chr)
        end
    end)

    -- ===== INICIALIZAÇÃO =====
    updateDisplay()

    print("[LANTERNA NERO] FUTURE | Alcance: 3000 studs | Início: 5%")
end)
 -- ==================== MÓDULO: SONS E ANIMAÇÕES ONE UI + MÚSICA ====================
local isAnimating = false
local currentTweenMain = nil
local currentTweenBtn = nil

-- === MÚSICA DE FUNDO (DOORS) ===
local bgm = Instance.new("Sound")
bgm.SoundId = "rbxassetid://89120203935827"
bgm.Looped = false 
bgm.Volume = 1.0
bgm.Parent = game:GetService("SoundService")

-- === EFEITOS DE NOTIFICAÇÃO (SAMSUNG STYLE) ===
local function PlayUIEffect(isOpen)
    local sfx = Instance.new("Sound")
    sfx.SoundId = "rbxassetid://9113872276" 
    sfx.Pitch = isOpen and 1.1 or 0.85 
    sfx.Volume = 5 
    sfx.Parent = game:GetService("SoundService")
    sfx:Play()
    game.Debris:AddItem(sfx, 3) 
end

-- Função auxiliar para cancelar tweens ativos e evitar travamentos
local function cancelTweens()
    if currentTweenMain then currentTweenMain:Cancel() end
    if currentTweenBtn then currentTweenBtn:Cancel() end
end

-- Lógica de Fechar
CloseBtn.MouseButton1Click:Connect(function()
    cancelTweens()
    isAnimating = true
    
    PlayUIEffect(false)
    bgm:Pause()
    
    Main.Active = false
    currentTweenMain = TS:Create(Main, TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
    currentTweenMain:Play()
    
    currentTweenMain.Completed:Connect(function(playbackState)
        if playbackState == Enum.PlaybackState.Completed then
            Main.Visible = false
            NFContainer.Visible = true
            NFContainer.Size = UDim2.new(0, 0, 0, 0)
            
            currentTweenBtn = TS:Create(NFContainer, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 50, 0, 50)})
            currentTweenBtn:Play()
            currentTweenBtn.Completed:Connect(function()
                isAnimating = false
            end)
        else
            isAnimating = false
        end
    end)
end)

-- Lógica de Abrir
NFBtn.MouseButton1Click:Connect(function()
    cancelTweens()
    isAnimating = true
    
    PlayUIEffect(true)
    bgm:Resume()
    
    currentTweenBtn = TS:Create(NFContainer, TweenInfo.new(0.15, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
    currentTweenBtn:Play()
    
    currentTweenBtn.Completed:Connect(function(playbackState)
        if playbackState == Enum.PlaybackState.Completed then
            NFContainer.Visible = false
            Main.Visible = true
            Main.Size = UDim2.new(0, 0, 0, 0)
            
            currentTweenMain = TS:Create(Main, TweenInfo.new(0.45, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 360, 0, 300)})
            currentTweenMain:Play()
            currentTweenMain.Completed:Connect(function()
                Main.Active = true
                isAnimating = false
            end)
        else
            isAnimating = false
        end
    end)
end)

-- Atalho Tecla INSERT
UIS.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode.Insert and not isAnimating then
        if Main.Visible then
            for _, conn in pairs(getconnections(CloseBtn.MouseButton1Click)) do conn:Fire() end
        elseif NFContainer.Visible then
            for _, conn in pairs(getconnections(NFBtn.MouseButton1Click)) do conn:Fire() end
        end
    end
end)


    -- ==========================================================
-- 🎵 NERO MUSIC PLAYER v8.4 – BEAT SYNC + CATALOG ONLY
-- Aba de pesquisa = 100% catálogo Roblox (igual MiniFixHub)
-- Morph animation no ▲ (Player cresce, não abre janela flutuante)
-- ==========================================================
task.spawn(function()
    -- ⚠️ musicList SÓ pra autoplay interno. NUNCA aparece na UI.
    local musicList = {
        "94935794334796", "79755157966318", "82561126988856", "91007045451630",
        "70621522505799", "118507373399694", "127012181396114", "80583573418108",
        "76650356472656", "100048144167699", "91417201989636", "88523902860927",
        "100048144167699", "106077539420914", "95401969908951", "78317236576153",
        "110817176848617", "140667339171815", "140580823167015", "140504265985079",
        "9047104571", "9047105584", "9039770426", "9047106878", "9042666614",
        "9046862941", "9046865270", "9046863235", "9046864509", "14145626111",
        "120785124326826", "102688248318930", "90089940136467", "16190782181",
        "120912468681132", "126576350082922", "92634372837784"
    }

    local TweenService = game:GetService("TweenService")
    local RunService = game:GetService("RunService")
    local UserInputService = game:GetService("UserInputService")
    local MarketplaceService = game:GetService("MarketplaceService")
    local AssetService = game:GetService("AssetService")

    local MusicGui = Instance.new("ScreenGui")
    MusicGui.Name = "NERO_MusicPlayer"
    MusicGui.ResetOnSpawn = false
    MusicGui.Parent = targetParent or game:GetService("CoreGui")
    MusicGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    MusicGui.Enabled = false

    -- Player Card (150x110) — morph para 300 quando abre busca
    local COLLAPSED_H = 110
    local EXPANDED_H  = 300

    local Player = Instance.new("Frame")
    Player.Size = UDim2.new(0, 150, 0, COLLAPSED_H)
    Player.Position = UDim2.new(0.5, -75, 0.5, -55)
    Player.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    Player.BorderSizePixel = 0
    Player.ClipsDescendants = true
    Player.Parent = MusicGui

    Instance.new("UICorner", Player).CornerRadius = UDim.new(0, 12)
    local playerStroke = Instance.new("UIStroke", Player)
    playerStroke.Color = Color3.fromRGB(255, 100, 0)
    playerStroke.Thickness = 1

    -- ==========================================================
    -- DRAWER (agora: morph do próprio Player)
    -- ==========================================================
    local drawerContainer = Instance.new("CanvasGroup")
    drawerContainer.Size = UDim2.new(1, 0, 0, 190)
    -- Posicionado em Y=110 (exatamente onde o Player base termina) para não ter gap
    drawerContainer.Position = UDim2.new(0, 0, 0, 110)
    drawerContainer.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    drawerContainer.BorderSizePixel = 0
    drawerContainer.GroupTransparency = 1
    drawerContainer.Visible = false
    drawerContainer.Parent = Player
    drawerContainer.ClipsDescendants = true

    Instance.new("UICorner", drawerContainer).CornerRadius = UDim.new(0, 12)
    local drawerStroke = Instance.new("UIStroke", drawerContainer)
    drawerStroke.Color = Color3.fromRGB(255, 100, 0)
    drawerStroke.Thickness = 1

    local drawerPad = Instance.new("UIPadding", drawerContainer)
    drawerPad.PaddingTop = UDim.new(0, 6)
    drawerPad.PaddingBottom = UDim.new(0, 6)
    drawerPad.PaddingLeft = UDim.new(0, 6)
    drawerPad.PaddingRight = UDim.new(0, 6)

    -- Search Input
    local searchBox = Instance.new("TextBox")
    searchBox.Size = UDim2.new(1, 0, 0, 22)
    searchBox.Position = UDim2.new(0, 0, 0, 0)
    searchBox.BackgroundColor3 = Color3.fromRGB(13, 13, 14)
    searchBox.BorderSizePixel = 0
    searchBox.PlaceholderText = "Pesquisar..."
    searchBox.PlaceholderColor3 = Color3.fromRGB(102, 102, 112)
    searchBox.Text = ""
    searchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    searchBox.TextSize = 9
    searchBox.Font = Enum.Font.GothamBold
    searchBox.TextXAlignment = Enum.TextXAlignment.Left
    searchBox.ClearTextOnFocus = false
    searchBox.Parent = drawerContainer
    Instance.new("UICorner", searchBox).CornerRadius = UDim.new(0, 6)
    local searchStroke = Instance.new("UIStroke", searchBox)
    searchStroke.Color = Color3.fromRGB(255, 100, 0)
    searchStroke.Thickness = 1
    local searchPad = Instance.new("UIPadding", searchBox)
    searchPad.PaddingLeft = UDim.new(0, 6)

    -- Scroll da lista
    local songScroll = Instance.new("ScrollingFrame")
    songScroll.Size = UDim2.new(1, 0, 0, 134)
    songScroll.Position = UDim2.new(0, 0, 0, 26)
    songScroll.BackgroundTransparency = 1
    songScroll.BorderSizePixel = 0
    songScroll.ScrollBarThickness = 2
    songScroll.ScrollBarImageColor3 = Color3.fromRGB(255, 100, 0)
    songScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
    songScroll.Parent = drawerContainer

    local songLayout = Instance.new("UIListLayout", songScroll)
    songLayout.Padding = UDim.new(0, 3)
    songLayout.SortOrder = Enum.SortOrder.LayoutOrder

    -- Paginação
    local paginationRow = Instance.new("Frame")
    paginationRow.Size = UDim2.new(1, 0, 0, 16)
    paginationRow.Position = UDim2.new(0, 0, 0, 162)
    paginationRow.BackgroundTransparency = 1
    paginationRow.Parent = drawerContainer

    local pagPrev = Instance.new("TextButton")
    pagPrev.Size = UDim2.new(0, 22, 1, 0)
    pagPrev.Position = UDim2.new(0, 0, 0, 0)
    pagPrev.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    pagPrev.BorderSizePixel = 0
    pagPrev.Text = "<"
    pagPrev.TextColor3 = Color3.fromRGB(255, 255, 255)
    pagPrev.Font = Enum.Font.GothamBold
    pagPrev.TextSize = 10
    pagPrev.Parent = paginationRow
    Instance.new("UICorner", pagPrev).CornerRadius = UDim.new(0, 4)

    local pagLbl = Instance.new("TextLabel")
    pagLbl.Size = UDim2.new(1, -56, 1, 0)
    pagLbl.Position = UDim2.new(0, 28, 0, 0)
    pagLbl.BackgroundColor3 = Color3.fromRGB(13, 13, 14)
    pagLbl.BorderSizePixel = 0
    pagLbl.Text = "Página 1"
    pagLbl.TextColor3 = Color3.fromRGB(255, 100, 0)
    pagLbl.Font = Enum.Font.GothamBold
    pagLbl.TextSize = 8
    pagLbl.Parent = paginationRow
    Instance.new("UICorner", pagLbl).CornerRadius = UDim.new(0, 4)

    local pagNext = Instance.new("TextButton")
    pagNext.Size = UDim2.new(0, 22, 1, 0)
    pagNext.Position = UDim2.new(1, -22, 0, 0)
    pagNext.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    pagNext.BorderSizePixel = 0
    pagNext.Text = ">"
    pagNext.TextColor3 = Color3.fromRGB(255, 255, 255)
    pagNext.Font = Enum.Font.GothamBold
    pagNext.TextSize = 10
    pagNext.Parent = paginationRow
    Instance.new("UICorner", pagNext).CornerRadius = UDim.new(0, 4)

    -- Botão ◆
    local btnTop = Instance.new("TextButton")
    btnTop.Size = UDim2.new(0, 16, 0, 16)
    btnTop.Position = UDim2.new(1, -20, 0, 4)
    btnTop.BackgroundTransparency = 1
    btnTop.Text = "◆"
    btnTop.TextColor3 = Color3.fromRGB(255, 100, 0)
    btnTop.Font = Enum.Font.GothamBold
    btnTop.TextSize = 13
    btnTop.Parent = Player

    -- Botão ▲/▼
    local btnTopCenter = Instance.new("TextButton")
    btnTopCenter.Size = UDim2.new(0, 20, 0, 14)
    btnTopCenter.Position = UDim2.new(0.5, -10, 0, 3)
    btnTopCenter.BackgroundTransparency = 1
    btnTopCenter.Text = "▲"
    btnTopCenter.TextColor3 = Color3.fromRGB(255, 100, 0)
    btnTopCenter.Font = Enum.Font.GothamBold
    btnTopCenter.TextSize = 10
    btnTopCenter.Parent = Player

    -- Header / Capa / Anel (INTACTO)
    local headerSection = Instance.new("Frame")
    headerSection.Size = UDim2.new(1, -20, 0, 44)
    headerSection.Position = UDim2.new(0, 10, 0, 10)
    headerSection.BackgroundTransparency = 1
    headerSection.Parent = Player

    local coverBox = Instance.new("Frame")
    coverBox.Size = UDim2.new(0, 44, 0, 44)
    coverBox.BackgroundTransparency = 1
    coverBox.Parent = headerSection
    Instance.new("UICorner", coverBox).CornerRadius = UDim.new(0, 12)
    local coverStroke = Instance.new("UIStroke", coverBox)
    coverStroke.Color = Color3.fromRGB(255, 100, 0); coverStroke.Thickness = 1

    local anelGiratorio = Instance.new("Frame")
    anelGiratorio.AnchorPoint = Vector2.new(0.5, 0.5)
    anelGiratorio.Size = UDim2.new(0, 24, 0, 24)
    anelGiratorio.Position = UDim2.new(0.5, 0, 0.5, 0)
    anelGiratorio.BackgroundTransparency = 1
    anelGiratorio.Parent = coverBox

    local diskScale = Instance.new("UIScale")
    diskScale.Scale = 1
    diskScale.Parent = anelGiratorio
    Instance.new("UICorner", anelGiratorio).CornerRadius = UDim.new(1, 0)

    local anelStroke = Instance.new("UIStroke", anelGiratorio)
    anelStroke.Thickness = 2.5
    anelStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    anelStroke.Color = Color3.fromRGB(255, 255, 255)

    local ringGradient = Instance.new("UIGradient", anelStroke)
    ringGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0.00, Color3.fromRGB(179, 18, 0)),
        ColorSequenceKeypoint.new(0.25, Color3.fromRGB(255, 51, 0)),
        ColorSequenceKeypoint.new(0.50, Color3.fromRGB(255, 153, 0)),
        ColorSequenceKeypoint.new(0.61, Color3.fromRGB(255, 199, 102)),
        ColorSequenceKeypoint.new(0.80, Color3.fromRGB(255, 51, 0)),
        ColorSequenceKeypoint.new(1.00, Color3.fromRGB(179, 18, 0))
    })

    local trackDetails = Instance.new("Frame")
    trackDetails.Size = UDim2.new(1, -54, 1, 0)
    trackDetails.Position = UDim2.new(0, 54, 0, 0)
    trackDetails.BackgroundTransparency = 1
    trackDetails.Parent = headerSection

    local trackTitle = Instance.new("TextLabel")
    trackTitle.Size = UDim2.new(1, 0, 0, 14)
    trackTitle.Position = UDim2.new(0, 0, 0, 8)
    trackTitle.BackgroundTransparency = 1
    trackTitle.Text = "Carregando..."
    trackTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
    trackTitle.Font = Enum.Font.GothamBold
    trackTitle.TextSize = 11
    trackTitle.TextXAlignment = Enum.TextXAlignment.Left
    trackTitle.TextTruncate = Enum.TextTruncate.AtEnd
    trackTitle.Parent = trackDetails

    local trackArtist = Instance.new("TextLabel")
    trackArtist.Size = UDim2.new(1, 0, 0, 12)
    trackArtist.Position = UDim2.new(0, 0, 0, 24)
    trackArtist.BackgroundTransparency = 1
    trackArtist.Text = "NEO NERO"
    trackArtist.TextColor3 = Color3.fromRGB(160, 160, 170)
    trackArtist.Font = Enum.Font.GothamMedium
    trackArtist.TextSize = 8
    trackArtist.TextXAlignment = Enum.TextXAlignment.Left
    trackArtist.TextTruncate = Enum.TextTruncate.AtEnd
    trackArtist.Parent = trackDetails

    -- Progress
    local progressContainer = Instance.new("Frame")
    progressContainer.Size = UDim2.new(0, 130, 0, 16)
    progressContainer.Position = UDim2.new(0, 10, 0, 59)
    progressContainer.BackgroundTransparency = 1
    progressContainer.Parent = Player

    local progressTrack = Instance.new("Frame")
    progressTrack.Size = UDim2.new(1, 0, 0, 2)
    progressTrack.BackgroundColor3 = Color3.fromRGB(26, 26, 26)
    progressTrack.BorderSizePixel = 0
    progressTrack.Parent = progressContainer
    Instance.new("UICorner", progressTrack).CornerRadius = UDim.new(0, 12)

    local progressBar = Instance.new("Frame")
    progressBar.Size = UDim2.new(0, 0, 1, 0)
    progressBar.BackgroundColor3 = Color3.fromRGB(255, 100, 0)
    progressBar.BorderSizePixel = 0
    progressBar.Parent = progressTrack
    Instance.new("UICorner", progressBar).CornerRadius = UDim.new(0, 12)

    local timeDisplay = Instance.new("Frame")
    timeDisplay.Size = UDim2.new(1, 0, 0, 10)
    timeDisplay.Position = UDim2.new(0, 0, 0, 5)
    timeDisplay.BackgroundTransparency = 1
    timeDisplay.Parent = progressContainer

    local timeCurrent = Instance.new("TextLabel")
    timeCurrent.Size = UDim2.new(0.5, 0, 1, 0)
    timeCurrent.BackgroundTransparency = 1
    timeCurrent.Text = "0:00"
    timeCurrent.TextColor3 = Color3.fromRGB(160, 160, 170)
    timeCurrent.Font = Enum.Font.GothamBold
    timeCurrent.TextSize = 7
    timeCurrent.TextXAlignment = Enum.TextXAlignment.Left
    timeCurrent.Parent = timeDisplay

    local timeTotal = Instance.new("TextLabel")
    timeTotal.Size = UDim2.new(0.5, 0, 1, 0)
    timeTotal.Position = UDim2.new(0.5, 0, 0, 0)
    timeTotal.BackgroundTransparency = 1
    timeTotal.Text = "0:00"
    timeTotal.TextColor3 = Color3.fromRGB(160, 160, 170)
    timeTotal.Font = Enum.Font.GothamBold
    timeTotal.TextSize = 7
    timeTotal.TextXAlignment = Enum.TextXAlignment.Right
    timeTotal.Parent = timeDisplay

    -- Controls
    local controlsRow = Instance.new("Frame")
    controlsRow.Size = UDim2.new(0, 130, 0, 18)
    controlsRow.Position = UDim2.new(0, 10, 0, 82)
    controlsRow.BackgroundTransparency = 1
    controlsRow.Parent = Player

    local prevBtn = Instance.new("TextButton")
    prevBtn.Size = UDim2.new(0, 20, 1, 0); prevBtn.Position = UDim2.new(0, 6, 0, 0)
    prevBtn.BackgroundTransparency = 1; prevBtn.Text = "《《"
    prevBtn.TextColor3 = Color3.fromRGB(255, 100, 0)
    prevBtn.Font = Enum.Font.GothamBold; prevBtn.TextSize = 11
    prevBtn.Parent = controlsRow

    local playBtn = Instance.new("TextButton")
    playBtn.Size = UDim2.new(0, 20, 1, 0); playBtn.Position = UDim2.new(0.5, -10, 0, 0)
    playBtn.BackgroundTransparency = 1; playBtn.Text = "▶"
    playBtn.TextColor3 = Color3.fromRGB(255, 100, 0)
    playBtn.Font = Enum.Font.GothamBold; playBtn.TextSize = 13
    playBtn.Parent = controlsRow

    local nextBtn = Instance.new("TextButton")
    nextBtn.Size = UDim2.new(0, 20, 1, 0); nextBtn.Position = UDim2.new(1, -26, 0, 0)
    nextBtn.BackgroundTransparency = 1; nextBtn.Text = "》》"
    nextBtn.TextColor3 = Color3.fromRGB(255, 100, 0)
    nextBtn.Font = Enum.Font.GothamBold; nextBtn.TextSize = 11
    nextBtn.Parent = controlsRow

    -- ==========================================================
    -- PAINEL DE VOLUME FLUTUANTE (Mantido fora do Player para não ser cortado)
    -- ==========================================================
    local volumePanel = Instance.new("CanvasGroup")
    volumePanel.Size = UDim2.new(0, 44, 0, 110)
    volumePanel.Position = UDim2.new(0, 0, 0, 0) -- Posição base, atualizada pelo script
    volumePanel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    volumePanel.GroupTransparency = 1
    volumePanel.Visible = false
    volumePanel.Parent = MusicGui

    Instance.new("UICorner", volumePanel).CornerRadius = UDim.new(0, 12)
    local volStroke = Instance.new("UIStroke", volumePanel)
    volStroke.Color = Color3.fromRGB(255, 100, 0); volStroke.Thickness = 1

    local volSliderTrack = Instance.new("TextButton")
    volSliderTrack.Size = UDim2.new(0, 4, 0, 66)
    volSliderTrack.Position = UDim2.new(0.5, -2, 0, 14)
    volSliderTrack.BackgroundColor3 = Color3.fromRGB(26, 26, 26)
    volSliderTrack.Text = ""
    volSliderTrack.Parent = volumePanel
    Instance.new("UICorner", volSliderTrack).CornerRadius = UDim.new(0, 12)

    local volSliderFill = Instance.new("Frame")
    volSliderFill.Size = UDim2.new(1, 0, 0.7, 0)
    volSliderFill.Position = UDim2.new(0, 0, 0.3, 0)
    volSliderFill.BackgroundColor3 = Color3.fromRGB(255, 100, 0)
    volSliderFill.Parent = volSliderTrack
    Instance.new("UICorner", volSliderFill).CornerRadius = UDim.new(0, 12)

    local volPercentage = Instance.new("TextLabel")
    volPercentage.Size = UDim2.new(1, 0, 0, 12)
    volPercentage.Position = UDim2.new(0, 0, 1, -18)
    volPercentage.BackgroundTransparency = 1
    volPercentage.Text = "70%"
    volPercentage.TextColor3 = Color3.fromRGB(160, 160, 170)
    volPercentage.Font = Enum.Font.GothamBold
    volPercentage.TextSize = 9
    volPercentage.Parent = volumePanel

    -- Função que atualiza a posição do volume (para grudar no Player)
    local function updateVolumePosition()
        volumePanel.Position = UDim2.new(
            Player.Position.X.Scale, Player.Position.X.Offset + 158, 
            Player.Position.Y.Scale, Player.Position.Y.Offset
        )
    end
    updateVolumePosition()

    local hideTimer, currentFadeTween
    local function showVolume()
        if hideTimer then task.cancel(hideTimer) end
        if currentFadeTween then currentFadeTween:Cancel() end
        volumePanel.Visible = true
        currentFadeTween = TweenService:Create(volumePanel, TweenInfo.new(0.3, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), { GroupTransparency = 0 })
        currentFadeTween:Play()
        hideTimer = task.delay(1.8, function()
            if currentFadeTween then currentFadeTween:Cancel() end
            currentFadeTween = TweenService:Create(volumePanel, TweenInfo.new(0.3, Enum.EasingStyle.Sine, Enum.EasingDirection.In), { GroupTransparency = 1 })
            currentFadeTween:Play()
            task.wait(0.3)
            if volumePanel.GroupTransparency >= 0.9 then volumePanel.Visible = false end
        end)
    end

    local isDraggingVol = false
    volSliderTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            isDraggingVol = true; showVolume()
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            isDraggingVol = false
        end
    end)

    -- ⚡ AUMENTADO O VOLUME MÁXIMO PARA FICAR BEM ALTO (2.0)
    local globalVolume = 1.5 
    volSliderFill.Size = UDim2.new(1, 0, 0.75, 0)
    volSliderFill.Position = UDim2.new(0, 0, 0.25, 0)
    volPercentage.Text = "75%"

    UserInputService.InputChanged:Connect(function(input)
        if isDraggingVol and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local relativeY = math.clamp(input.Position.Y - volSliderTrack.AbsolutePosition.Y, 0, volSliderTrack.AbsoluteSize.Y)
            local percent = 1 - (relativeY / volSliderTrack.AbsoluteSize.Y)
            volSliderFill.Size = UDim2.new(1, 0, percent, 0)
            volSliderFill.Position = UDim2.new(0, 0, 1 - percent, 0)
            volPercentage.Text = math.floor(percent * 100) .. "%"
            
            -- ⚡ VOLUME MÁXIMO AUMENTADO AQUI (Percentual * 2.0)
            globalVolume = percent * 2.0 
            showVolume()
        end
    end)
    Player.MouseEnter:Connect(showVolume)
    Player.MouseMoved:Connect(showVolume)

    -- Player + Beat Sync (INTACTO)
    local currentSound = nil
    local currentIndex = 1
    local isPlaying = false
    local progressConnection = nil
    local currentRotation = 0
    local smoothedBeat = 0

    RunService.RenderStepped:Connect(function(dt)
        local rawLoudness = 0
        if isPlaying and currentSound and currentSound.IsPlaying then
            rawLoudness = currentSound.PlaybackLoudness
        end
        local targetAlpha = 0
        if rawLoudness > 120 then
            targetAlpha = math.clamp((rawLoudness - 120) / 400, 0, 1)
        end
        smoothedBeat = smoothedBeat + (targetAlpha - smoothedBeat) * math.clamp(dt * 12, 0, 1)
        local speed = 80 + (smoothedBeat * 200)
        currentRotation = (currentRotation + speed * dt) % 360
        ringGradient.Rotation = currentRotation
        anelStroke.Thickness = 2.5 + (smoothedBeat * 2)
        diskScale.Scale = 1 + (smoothedBeat * 0.25)
    end)

    local function formatTime(seconds)
        if not seconds or seconds ~= seconds or seconds <= 0 then return "0:00" end
        return string.format("%d:%02d", math.floor(seconds/60), math.floor(seconds%60))
    end

    local function UpdateProgress()
        if currentSound and currentSound.IsLoaded and currentSound.TimeLength > 0 then
            local p = math.clamp(currentSound.TimePosition / currentSound.TimeLength, 0, 1)
            progressBar.Size = UDim2.new(p, 0, 1, 0)
            timeCurrent.Text = formatTime(currentSound.TimePosition)
            timeTotal.Text = formatTime(currentSound.TimeLength)
        else
            progressBar.Size = UDim2.new(0, 0, 1, 0)
            timeCurrent.Text = "0:00"; timeTotal.Text = "0:00"
        end
        if currentSound then currentSound.Volume = globalVolume end
    end

    local function StartProgressUpdate()
        if progressConnection then progressConnection:Disconnect() end
        progressConnection = RunService.Heartbeat:Connect(function()
            if isPlaying and currentSound and currentSound.IsPlaying then
                UpdateProgress()
            end
        end)
    end
    local function StopProgressUpdate()
        if progressConnection then progressConnection:Disconnect(); progressConnection = nil end
    end

    local function PlaySong(index, overrideId, overrideTitle)
        if currentSound then currentSound:Stop(); currentSound:Destroy(); currentSound = nil end
        if #musicList == 0 and not overrideId then return end
        if overrideId then
            currentIndex = -1
        else
            if index < 1 then index = #musicList end
            if index > #musicList then index = 1 end
            currentIndex = index
        end
        local songId = overrideId or musicList[currentIndex]

        if overrideTitle and overrideTitle ~= "" then
            trackTitle.Text = overrideTitle
        else
            trackTitle.Text = "Buscando nome..."
            task.spawn(function()
                local ok, info = pcall(function() return MarketplaceService:GetProductInfo(tonumber(songId), Enum.InfoType.Asset) end)
                if ok and info and info.Name and info.Name ~= "" then
                    trackTitle.Text = info.Name
                else
                    trackTitle.Text = "Música #" .. songId
                end
            end)
        end

        currentSound = Instance.new("Sound")
        currentSound.SoundId = "rbxassetid://" .. songId
        currentSound.Volume = globalVolume
        currentSound.Looped = false
        currentSound.Parent = game:GetService("SoundService")

        local hasSkipped = false
        local function autoSkip(reason)
            if hasSkipped then return end
            hasSkipped = true
            warn("⚠️ [NERO] Áudio " .. tostring(songId) .. " indisponível (" .. tostring(reason) .. ")")
            if currentSound then currentSound:Stop(); currentSound:Destroy(); currentSound = nil end
            task.wait(0.3)
            if currentIndex ~= -1 then PlaySong(currentIndex + 1) end
        end

        local loadTimeout = task.delay(3.5, function()
            if currentSound and not currentSound.IsLoaded then autoSkip("Timeout") end
        end)

        currentSound.Loaded:Connect(function()
            if loadTimeout then task.cancel(loadTimeout) end
            if currentSound and currentSound.TimeLength <= 0 then autoSkip("Duração nula"); return end
            UpdateProgress()
        end)
        currentSound.Ended:Connect(function()
            if loadTimeout then task.cancel(loadTimeout) end
            progressBar.Size = UDim2.new(0, 0, 1, 0)
            if currentIndex ~= -1 then PlaySong(currentIndex + 1) end
        end)

        currentSound:Play()
        isPlaying = true
        StartProgressUpdate()
    end

    local function TogglePlay()
        if isPlaying then
            if currentSound then currentSound:Pause() end
            isPlaying = false
            StopProgressUpdate()
        else
            if currentSound then
                currentSound:Resume(); isPlaying = true; StartProgressUpdate()
            else
                PlaySong(currentIndex > 0 and currentIndex or 1)
            end
        end
    end

    -- ==========================================================
    -- 🔥 ABA DE PESQUISA = 100% CATÁLOGO ROBLOX (IGUAL MINIFIXHUB)
    -- ==========================================================
    local CurrentPages = nil
    local PageNum = 1

    -- MORPH: Player cresce/encolhe com animação suave
    local isExpanded = false
    local growTween, fadeTween

    local function toggleDrawer()
        if growTween then growTween:Cancel() end
        if fadeTween then fadeTween:Cancel() end
        isExpanded = not isExpanded
        btnTopCenter.Text = isExpanded and "▼" or "▲"

        if isExpanded then
            drawerContainer.Visible = true
            drawerContainer.GroupTransparency = 1
            -- Já começa em 110 (onde o header acaba)
            drawerContainer.Position = UDim2.new(0, 0, 0, 110) 

            growTween = TweenService:Create(Player, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
                Size = UDim2.new(0, 150, 0, EXPANDED_H)
            })
            growTween:Play()

            fadeTween = TweenService:Create(drawerContainer, TweenInfo.new(0.45, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                GroupTransparency = 0
            })
            fadeTween:Play()

            TweenService:Create(playerStroke, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, 0, true), {
                Thickness = 2.5
            }):Play()
        else
            fadeTween = TweenService:Create(drawerContainer, TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
                GroupTransparency = 1
            })
            fadeTween:Play()

            growTween = TweenService:Create(Player, TweenInfo.new(0.45, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                Size = UDim2.new(0, 150, 0, COLLAPSED_H)
            })
            growTween.Completed:Connect(function()
                if not isExpanded then drawerContainer.Visible = false end
            end)
            growTween:Play()
        end
    end
    btnTopCenter.MouseButton1Click:Connect(toggleDrawer)

    -- Limpa só frames/labels (mantém o UIListLayout)
    local function ClearList()
        for _, v in ipairs(songScroll:GetChildren()) do
            if v:IsA("Frame") or v:IsA("TextLabel") then v:Destroy() end
        end
    end

    -- Renderiza APENAS os resultados do catálogo (IDÊNTICO ao MiniFixHub)
    local function LoadCurrent()
        ClearList()

        if not CurrentPages then
            local empty = Instance.new("TextLabel")
            empty.Size = UDim2.new(1, 0, 0, 30)
            empty.BackgroundTransparency = 1
            empty.Text = "Pesquise algo..."
            empty.TextColor3 = Color3.fromRGB(102, 102, 112)
            empty.Font = Enum.Font.GothamBold
            empty.TextSize = 8
            empty.Parent = songScroll
            return
        end

        local data = CurrentPages:GetCurrentPage()
        for _, audio in ipairs(data) do
            local id = audio.AssetId or audio.assetId or audio.Id or audio.id
            if id then
                local Row = Instance.new("Frame")
                Row.Size = UDim2.new(1, 0, 0, 26)
                Row.BackgroundColor3 = Color3.fromRGB(8, 8, 10)
                Row.BorderSizePixel = 0
                Row.Parent = songScroll
                Instance.new("UICorner", Row).CornerRadius = UDim.new(0, 5)
                local rowStroke = Instance.new("UIStroke", Row)
                rowStroke.Color = Color3.fromRGB(20, 20, 24); rowStroke.Thickness = 1

                local rowPad = Instance.new("UIPadding", Row)
                rowPad.PaddingLeft = UDim.new(0, 4); rowPad.PaddingRight = UDim.new(0, 4)

                local B = Instance.new("TextButton")
                B.Size = UDim2.new(1, 0, 1, 0)
                B.BackgroundTransparency = 1
                B.Text = " " .. (audio.Title or ("Áudio " .. tostring(id)))
                B.TextColor3 = Color3.fromRGB(255, 255, 255)
                B.Font = Enum.Font.GothamBold
                B.TextSize = 8
                B.TextXAlignment = Enum.TextXAlignment.Left
                B.TextTruncate = Enum.TextTruncate.AtEnd
                B.Parent = Row

                B.MouseButton1Click:Connect(function()
                    PlaySong(nil, tostring(id), audio.Title)
                end)

                Row.MouseEnter:Connect(function()
                    Row.BackgroundColor3 = Color3.fromRGB(255, 100, 0, 0.15)
                    rowStroke.Color = Color3.fromRGB(255, 100, 0)
                end)
                Row.MouseLeave:Connect(function()
                    Row.BackgroundColor3 = Color3.fromRGB(8, 8, 10)
                    rowStroke.Color = Color3.fromRGB(20, 20, 24)
                end)
            end
        end

        songScroll.CanvasSize = UDim2.new(0, 0, 0, songLayout.AbsoluteContentSize.Y)
        pagLbl.Text = "Página " .. PageNum
    end

    -- Busca REAL no catálogo
    local function NewSearch(q)
        q = tostring(q or "")
        if q == "" then return end

        ClearList()
        local loadingLbl = Instance.new("TextLabel")
        loadingLbl.Size = UDim2.new(1, 0, 0, 30)
        loadingLbl.BackgroundTransparency = 1
        loadingLbl.Text = "Buscando..."
        loadingLbl.TextColor3 = Color3.fromRGB(255, 100, 0)
        loadingLbl.Font = Enum.Font.GothamBold
        loadingLbl.TextSize = 8
        loadingLbl.Parent = songScroll

        task.spawn(function()
            local ok, result = pcall(function()
                local p = Instance.new("AudioSearchParams")
                p.SearchKeyword = q
                return AssetService:SearchAudio(p)
            end)

            if loadingLbl and loadingLbl.Parent then loadingLbl:Destroy() end

            if ok and result then
                CurrentPages = result
                PageNum = 1
                LoadCurrent()
            else
                warn("⚠️ [NERO SEARCH] Falha:", result)
                CurrentPages = nil
                LoadCurrent()
            end
        end)
    end

    searchBox.FocusLost:Connect(function(enterPressed)
        if enterPressed then NewSearch(searchBox.Text) end
    end)

    pagNext.MouseButton1Click:Connect(function()
        if CurrentPages and not CurrentPages.IsFinished then
            task.spawn(function()
                local ok = pcall(function() CurrentPages:AdvanceToNextPageAsync() end)
                if ok then
                    PageNum = PageNum + 1
                    LoadCurrent()
                end
            end)
        end
    end)

    pagPrev.MouseButton1Click:Connect(function()
        if PageNum > 1 then
            NewSearch(searchBox.Text)
        end
    end)

    -- Estado inicial da lista
    ClearList()
    local placeholder = Instance.new("TextLabel")
    placeholder.Size = UDim2.new(1, 0, 0, 30)
    placeholder.BackgroundTransparency = 1
    placeholder.Text = "Pesquise algo..."
    placeholder.TextColor3 = Color3.fromRGB(102, 102, 112)
    placeholder.Font = Enum.Font.GothamBold
    placeholder.TextSize = 8
    placeholder.Parent = songScroll

    -- Controles originais
    playBtn.MouseButton1Click:Connect(TogglePlay)
    nextBtn.MouseButton1Click:Connect(function()
        if #musicList > 0 then
            progressBar.Size = UDim2.new(0, 0, 1, 0)
            PlaySong(currentIndex + 1)
        end
    end)
    prevBtn.MouseButton1Click:Connect(function()
        if #musicList > 0 then
            progressBar.Size = UDim2.new(0, 0, 1, 0)
            PlaySong(currentIndex - 1)
        end
    end)

    btnTop.MouseButton1Click:Connect(function()
        MusicGui.Enabled = false
        if Main and not Main.Visible and NFContainer then NFContainer.Visible = true end
    end)

    local function OpenMusicPlayer()
        MusicGui.Enabled = true
        if Main then Main.Visible = false end
        if NFContainer then NFContainer.Visible = false end
        if #musicList > 0 and not currentSound then
            currentIndex = math.random(1, #musicList)
            PlaySong(currentIndex)
        end
    end

    local NFBtn = NFContainer and NFContainer:FindFirstChild("TextButton")
    if NFBtn then
        local holdTimer = nil
        local isHeld = false
        NFBtn.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isHeld = true
                holdTimer = task.delay(1, function()
                    if isHeld and not MusicGui.Enabled then OpenMusicPlayer() end
                end)
            end
        end)
        NFBtn.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isHeld = false
                if holdTimer then task.cancel(holdTimer); holdTimer = nil end
            end
        end)
    end

    -- Drag
    local dragging = false
    local dragInput, dragStart, startPos
    Player.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            showVolume()
            dragging = true
            dragStart = input.Position
            startPos = Player.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    Player.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            Player.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            updateVolumePosition() -- Atualiza a posição da barra de volume ao arrastar
        end
    end)

    print("🎵 [NERO] v8.4 – Morph suave no ▲, Volume Restaurado e Alto (2.0)")
end)

-- [[ NERO HUB: Módulo de Câmera (Mobile / Bypass) - V3.1 ]] --
task.spawn(function()
    if not game:IsLoaded() then game.Loaded:Wait() end

    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local TweenService = game:GetService("TweenService")
    local CoreGui = game:GetService("CoreGui")
    local UserInputService = game:GetService("UserInputService")

    local player = Players.LocalPlayer
    local camera = workspace.CurrentCamera

    local neroBlack = Color3.fromRGB(10, 10, 10)
    local neroOrange = Color3.fromRGB(255, 100, 0)

    -- Interface Segura
    local neroGui = Instance.new("ScreenGui")
    neroGui.Name = "NeroCameraModuleV3"
    neroGui.ResetOnSpawn = false
    neroGui.IgnoreGuiInset = true
    neroGui.ZIndexBehavior = Enum.ZIndexBehavior.Global

    local function safeParent(gui)
        if gethui then
            local success, res = pcall(gethui)
            if success and res then gui.Parent = res; return end
        end
        local success = pcall(function() gui.Parent = CoreGui end)
        if success then return end
        pcall(function() gui.Parent = player:WaitForChild("PlayerGui") end)
    end
    safeParent(neroGui)

    -- BOTÃO INVISÍVEL (Hitbox gigante para celular: 40x40)
    local hitbox = Instance.new("TextButton")
    hitbox.Name = "TouchArea"
    hitbox.Size = UDim2.new(0, 40, 0, 40)
    hitbox.Position = UDim2.new(0.5, -20, 0, 0)
    hitbox.BackgroundTransparency = 1
    hitbox.Text = ""
    hitbox.Parent = neroGui

    -- GRUPO VISUAL (agora parentado direto no ScreenGui)
    local visualGroup = Instance.new("CanvasGroup")
    visualGroup.Size = UDim2.new(0, 20, 0, 20)
    visualGroup.Position = UDim2.new(0.5, 0, 0, 10)
    visualGroup.AnchorPoint = Vector2.new(0.5, 0.5)
    visualGroup.BackgroundColor3 = neroBlack
    visualGroup.GroupTransparency = 0.9
    visualGroup.Parent = neroGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = visualGroup

    local txt = Instance.new("TextLabel")
    txt.Size = UDim2.new(1, 0, 1, 0)
    txt.BackgroundTransparency = 1
    txt.Text = "¤"
    txt.TextColor3 = neroOrange
    txt.TextSize = 14
    txt.Font = Enum.Font.Code
    txt.Parent = visualGroup

    local stroke = Instance.new("UIStroke")
    stroke.Color = neroOrange
    stroke.Thickness = 1.5
    stroke.Parent = visualGroup

    -- Pulsação infinita da borda
    local pulseInfo = TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
    TweenService:Create(stroke, pulseInfo, {Thickness = 2.5, Transparency = 0.4}):Play()

    -- MIRA CENTRAL (Losango com ponto "¤")
    local crosshair = Instance.new("TextLabel")
    crosshair.Name = "Crosshair"
    crosshair.Size = UDim2.new(0, 30, 0, 30)
    crosshair.Position = UDim2.new(0.5, 0, 0.5, 0)
    crosshair.AnchorPoint = Vector2.new(0.5, 0.5)
    crosshair.BackgroundTransparency = 1
    crosshair.Visible = false
    crosshair.ZIndex = 900
    crosshair.Text = "¤"
    crosshair.TextColor3 = neroOrange
    crosshair.TextSize = 26
    crosshair.Font = Enum.Font.Code
    crosshair.TextStrokeTransparency = 0.3
    crosshair.Parent = neroGui

    -- Lógica de Animação
    local lastInteraction = 0
    local animFast = TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local animSlow = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

    local function triggerActiveAnim()
        lastInteraction = tick()
        TweenService:Create(visualGroup, animFast, {GroupTransparency = 0}):Play()
        
        task.delay(2.1, function()
            if tick() - lastInteraction >= 2.0 then
                TweenService:Create(visualGroup, animSlow, {GroupTransparency = 0.9}):Play()
            end
        end)
    end

    -- Sistema de Câmera
    local cameraFixed = false
    local thirdPersonBypass = false
    local crosshairActive = false

    local function setFixedCamera(state)
        cameraFixed = state
        if state then
            RunService:BindToRenderStep("NeroCamFixed", Enum.RenderPriority.Character.Value, function()
                local char = player.Character
                if char and char:FindFirstChild("HumanoidRootPart") then
                    local hrp = char.HumanoidRootPart
                    hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + camera.CFrame.LookVector * Vector3.new(1,0,1))
                end
            end)
        else
            RunService:UnbindFromRenderStep("NeroCamFixed")
        end
    end

    local function setCrosshair(state)
        crosshairActive = state
        crosshair.Visible = state
        
        if state then
            if UserInputService.TouchEnabled then
                pcall(function()
                    UserInputService:SetHapticFeedback(Enum.HapticFeedbackType.Light)
                end)
            end
            crosshair.Size = UDim2.new(0, 0, 0, 0)
            TweenService:Create(crosshair, TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out), 
                {Size = UDim2.new(0, 30, 0, 30)}):Play()
        end
    end

    -- FUNÇÃO DOS 3 TOQUES: Terceira Pessoa Customizada com Fix Anti-Invisibilidade
    local function setThirdPersonBypass(state)
        thirdPersonBypass = state
        if state then
            RunService:BindToRenderStep("NeroCamBypass", Enum.RenderPriority.Camera.Value + 1, function()
                local char = player.Character
                if char then
                    local hrp = char:FindFirstChild("HumanoidRootPart")
                    if hrp then
                        -- Mantém a câmera poscionada atrás de você (Offset: X=0, Y=2, Z=10)
                        camera.CFrame = CFrame.new(hrp.Position) * camera.CFrame.Rotation * CFrame.new(0, 2, 10)
                    end
                    
                    -- Força visibilidade do corpo mesmo em jogos que forçam 1ª pessoa
                    for _, part in ipairs(char:GetDescendants()) do
                        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                            part.LocalTransparencyModifier = 0
                        end
                    end
                end
            end)
        else
            RunService:UnbindFromRenderStep("NeroCamBypass")
        end
    end

    -- Lógica de Toques (1 Toque vs 2 Toques vs 3 Toques)
    local tapCount = 0
    local doubleTapTime = 0.35

    hitbox.Activated:Connect(function()
        triggerActiveAnim()
        tapCount = tapCount + 1
        
        if tapCount == 1 then
            task.delay(doubleTapTime, function()
                if tapCount == 1 then
                    tapCount = 0
                    setFixedCamera(not cameraFixed)
                elseif tapCount == 2 then
                    tapCount = 0
                    setCrosshair(not crosshairActive)
                elseif tapCount >= 3 then
                    tapCount = 0
                    setThirdPersonBypass(not thirdPersonBypass)
                end
            end)
        elseif tapCount >= 3 then
            tapCount = 0
            setThirdPersonBypass(not thirdPersonBypass)
        end
    end)
end)

-- ==========================================================
-- FLING SUPREMO (VERSÃO CORRIGIDA - FUNCIONA 100%)
-- ==========================================================
task.spawn(function()
    task.wait(3) -- Espera o NERO carregar completamente
    
    -- CRIA O TOGGLE NA ABA 8 (CAOS)
    local FsTog, FsKnob, FsBtn = createToggle("🔥 FLING SUPREMO", tabContainers[2], 336)
    
    -- ===== LÓGICA ORIGINAL DO TOUCH FLING (INTACTA) =====
    local hiddenfling = false
    local flingThread = nil
    
    local function fling()
        local lp = game.Players.LocalPlayer
        local c, hrp, vel, movel = nil, nil, nil, 0.1
        
        while hiddenfling do
            game:GetService("RunService").Heartbeat:Wait()
            c = lp.Character
            hrp = c and c:FindFirstChild("HumanoidRootPart")
            
            if hrp then
                vel = hrp.Velocity
                hrp.Velocity = vel * 10000 + Vector3.new(0, 10000, 0)
                game:GetService("RunService").RenderStepped:Wait()
                hrp.Velocity = vel
                game:GetService("RunService").Stepped:Wait()
                hrp.Velocity = vel + Vector3.new(0, movel, 0)
                movel = -movel
            end
        end
    end
    
    -- TOGGLE DO NERO
    FsBtn.MouseButton1Click:Connect(function()
        hiddenfling = not hiddenfling
        updateToggle(FsTog, FsKnob, hiddenfling)
        
        if hiddenfling then
            print("FLING ATIVADO!")  -- ← MANTIVE O PRINT
            flingThread = coroutine.create(fling)
            coroutine.resume(flingThread)
        else
            hiddenfling = false
            print("FLING DESATIVADO!")
        end
    end)
end)
-- ==========================================================
-- TOGGLE: INVISIBILIDADE TOTAL (SISTEMA COMPLETO)
-- ==========================================================
task.spawn(function()
    task.wait(3)

    -- CRIA O TOGGLE NA ABA 8 (CAOS)
    local IvTog, IvKnob, IvBtn = createToggle("👻 INVISIBILIDADE TOTAL", tabContainers[2], 384)

    -- ===== CÓDIGO ORIGINAL (INTACTO) =====
    local Player = game:GetService('Players').LocalPlayer
    local Char = Player.Character or Player.CharacterAdded:Wait()
    local UIS = game:GetService('UserInputService')
    local RunService = game:GetService('RunService')
    local Camera = workspace.CurrentCamera

    local isActive = false
    local prison = nil
    local fakeHitbox = nil
    local originalPosition = nil
    local movementConnection = nil

    local moveDirection = Vector3.new(0, 0, 0)
    local jumpPressed = false

    -- ===== CONTROLES VIRTUAIS (mantido intacto) =====
    local ControlsGui = Instance.new("ScreenGui")
    ControlsGui.Name = "NeroInvisControls"
    ControlsGui.Parent = game:GetService("CoreGui")
    ControlsGui.ResetOnSpawn = false
    ControlsGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    ControlsGui.Enabled = false

    local joystickArea = Instance.new("Frame")
    joystickArea.Size = UDim2.new(0.5, 0, 1, 0)
    joystickArea.Position = UDim2.new(0, 0, 0, 0)
    joystickArea.BackgroundTransparency = 1
    joystickArea.BorderSizePixel = 0
    joystickArea.ZIndex = 1
    joystickArea.Parent = ControlsGui

    local jumpButton = Instance.new("ImageButton")
    jumpButton.Size = UDim2.new(0, 100, 0, 100)
    jumpButton.Position = UDim2.new(0.85, 0, 0.85, 0)
    jumpButton.BackgroundColor3 = Color3.new(1, 1, 1)
    jumpButton.BackgroundTransparency = 1
    jumpButton.BorderSizePixel = 0
    jumpButton.Image = "rbxassetid://0"
    jumpButton.AutoButtonColor = false
    jumpButton.ZIndex = 2
    jumpButton.Parent = ControlsGui

    local joystickActive = false
    local joystickCenter = Vector2.new(0, 0)
    local maxJoystickRadius = 60

    joystickArea.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            joystickActive = true
            joystickCenter = Vector2.new(input.Position.X, input.Position.Y)
            moveDirection = Vector3.new(0, 0, 0)
        end
    end)

    joystickArea.InputChanged:Connect(function(input)
        if joystickActive and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
            local currentPos = Vector2.new(input.Position.X, input.Position.Y)
            local offset = currentPos - joystickCenter
            if offset.Magnitude > maxJoystickRadius then
                offset = offset.Unit * maxJoystickRadius
            end
            moveDirection = Vector3.new(offset.X / maxJoystickRadius, 0, -offset.Y / maxJoystickRadius)
        end
    end)

    joystickArea.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            joystickActive = false
            moveDirection = Vector3.new(0, 0, 0)
        end
    end)

    jumpButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            jumpPressed = true
        end
    end)

    jumpButton.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            jumpPressed = false
        end
    end)

    -- ===== FUNÇÕES DA PRISÃO E HITBOX (INTACTAS) =====
    local function createPrison()
        if prison then prison:Destroy() end
        
        prison = Instance.new("Model")
        prison.Name = "Prison"
        
        local prisonSize = Vector3.new(8, 8, 8)
        local prisonPosition = Vector3.new(0, 10000, 0)
        
        local walls = {
            {name = "Floor", size = Vector3.new(prisonSize.X, 1, prisonSize.Z), pos = Vector3.new(0, -prisonSize.Y/2, 0), color = Color3.fromRGB(150, 150, 150)},
            {name = "Ceiling", size = Vector3.new(prisonSize.X, 1, prisonSize.Z), pos = Vector3.new(0, prisonSize.Y/2, 0), color = Color3.fromRGB(150, 150, 150)},
            {name = "Wall1", size = Vector3.new(prisonSize.X, prisonSize.Y, 1), pos = Vector3.new(0, 0, -prisonSize.Z/2), color = Color3.fromRGB(120, 120, 120)},
            {name = "Wall2", size = Vector3.new(prisonSize.X, prisonSize.Y, 1), pos = Vector3.new(0, 0, prisonSize.Z/2), color = Color3.fromRGB(120, 120, 120)},
            {name = "Wall3", size = Vector3.new(1, prisonSize.Y, prisonSize.Z), pos = Vector3.new(-prisonSize.X/2, 0, 0), color = Color3.fromRGB(120, 120, 120)},
            {name = "Wall4", size = Vector3.new(1, prisonSize.Y, prisonSize.Z), pos = Vector3.new(prisonSize.X/2, 0, 0), color = Color3.fromRGB(120, 120, 120)},
        }
        
        for _, wallData in ipairs(walls) do
            local wall = Instance.new("Part")
            wall.Name = wallData.name
            wall.Anchored = true
            wall.CanCollide = true
            wall.Size = wallData.size
            wall.Position = prisonPosition + wallData.pos
            wall.Color = wallData.color
            wall.Material = Enum.Material.Metal
            wall.Parent = prison
        end
        
        prison.Parent = workspace
        return prison
    end

    local function createFakeHitbox()
        if fakeHitbox then fakeHitbox:Destroy() end
        
        fakeHitbox = Instance.new("Part")
        fakeHitbox.Name = "FakeHitbox"
        fakeHitbox.Anchored = true
        fakeHitbox.CanCollide = false
        fakeHitbox.Size = Vector3.new(4, 5, 4)
        fakeHitbox.Transparency = 1
        fakeHitbox.LocalTransparencyModifier = 0.5
        fakeHitbox.Color = Color3.fromRGB(100, 150, 255)
        fakeHitbox.Material = Enum.Material.ForceField
        fakeHitbox.Parent = workspace
        
        return fakeHitbox
    end

    local function controlFakeHitbox()
        if movementConnection then movementConnection:Disconnect() end
        
        local speed = 20
        local verticalSpeed = 0
        local gravity = 50
        local jumpPower = 30
        local isGrounded = false
        local hitboxHeight = fakeHitbox.Size.Y / 2
        local raycastDistance = 0.5

        movementConnection = RunService.RenderStepped:Connect(function(deltaTime)
            if fakeHitbox and isActive then
                local camForward = Camera.CFrame.LookVector
                camForward = Vector3.new(camForward.X, 0, camForward.Z).Unit
                local camRight = Camera.CFrame.RightVector
                camRight = Vector3.new(camRight.X, 0, camRight.Z).Unit

                local inputVector = Vector3.new(0, 0, 0)

                if UIS:IsKeyDown(Enum.KeyCode.W) then inputVector += Vector3.new(0, 0, -1) end
                if UIS:IsKeyDown(Enum.KeyCode.S) then inputVector += Vector3.new(0, 0, 1) end
                if UIS:IsKeyDown(Enum.KeyCode.A) then inputVector += Vector3.new(-1, 0, 0) end
                if UIS:IsKeyDown(Enum.KeyCode.D) then inputVector += Vector3.new(1, 0, 0) end

                if moveDirection.Magnitude > 0 then
                    inputVector += Vector3.new(moveDirection.X, 0, moveDirection.Z)
                end

                if inputVector.Magnitude > 1 then
                    inputVector = inputVector.Unit
                end

                local worldMove = (camRight * inputVector.X) + (camForward * inputVector.Z)
                worldMove = Vector3.new(worldMove.X, 0, worldMove.Z)

                local horizontalVelocity = worldMove * speed
                local newPos = fakeHitbox.Position + horizontalVelocity * deltaTime

                local rayOrigin = newPos
                local rayDirection = Vector3.new(0, -hitboxHeight - raycastDistance, 0)
                local raycastParams = RaycastParams.new()
                raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
                raycastParams.FilterDescendantsInstances = {fakeHitbox, Char, prison}
                
                local rayResult = workspace:Raycast(rayOrigin, rayDirection, raycastParams)
                
                if rayResult then
                    local distanceToGround = (rayOrigin.Y - rayResult.Position.Y) - hitboxHeight
                    if distanceToGround <= 0.1 and verticalSpeed <= 0 then
                        isGrounded = true
                        newPos = Vector3.new(newPos.X, rayResult.Position.Y + hitboxHeight, newPos.Z)
                        verticalSpeed = 0
                    else
                        isGrounded = false
                    end
                else
                    isGrounded = false
                end

                if (UIS:IsKeyDown(Enum.KeyCode.Space) or jumpPressed) and isGrounded then
                    verticalSpeed = jumpPower
                    isGrounded = false
                end

                verticalSpeed -= gravity * deltaTime
                newPos = newPos + Vector3.new(0, verticalSpeed * deltaTime, 0)

                rayOrigin = newPos
                rayResult = workspace:Raycast(rayOrigin, rayDirection, raycastParams)
                if rayResult and verticalSpeed <= 0 then
                    local distanceToGround = (rayOrigin.Y - rayResult.Position.Y) - hitboxHeight
                    if distanceToGround <= 0 then
                        newPos = Vector3.new(newPos.X, rayResult.Position.Y + hitboxHeight, newPos.Z)
                        verticalSpeed = 0
                        isGrounded = true
                    end
                end

                fakeHitbox.Position = newPos

                if Camera.CameraSubject ~= fakeHitbox then
                    Camera.CameraSubject = fakeHitbox
                end
            end
        end)
    end

    -- ===== ATIVAR/DESATIVAR =====
    local function activate()
        if isActive then return end
        
        isActive = true
        updateToggle(IvTog, IvKnob, true)
        
        if not Char or not Char:FindFirstChild("HumanoidRootPart") then
            Char = Player.Character
        end
        
        originalPosition = Char.HumanoidRootPart.Position
        
        prison = createPrison()
        fakeHitbox = createFakeHitbox()
        fakeHitbox.Position = originalPosition
        
        local humanoid = Char:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = 0
            humanoid.JumpPower = 0
            humanoid.AutoRotate = false
            humanoid.PlatformStand = true
        end
        
        Char:MoveTo(Vector3.new(0, 10000, 0))
        
        Camera.CameraSubject = fakeHitbox
        Camera.CameraType = Enum.CameraType.Custom
        
        ControlsGui.Enabled = true
        
        controlFakeHitbox()
    end

    local function deactivate()
        if not isActive then return end
        
        isActive = false
        updateToggle(IvTog, IvKnob, false)
        
        if Char and Char:FindFirstChild("Humanoid") then
            local humanoid = Char.Humanoid
            humanoid.WalkSpeed = 16
            humanoid.JumpPower = 50
            humanoid.AutoRotate = true
            humanoid.PlatformStand = false
        end
        
        Camera.CameraSubject = Char
        Camera.CameraType = Enum.CameraType.Custom
        
        if fakeHitbox and Char and Char:FindFirstChild("HumanoidRootPart") then
            Char:MoveTo(fakeHitbox.Position)
        end
        
        if movementConnection then
            movementConnection:Disconnect()
            movementConnection = nil
        end
        
        if prison then prison:Destroy() prison = nil end
        if fakeHitbox then fakeHitbox:Destroy() fakeHitbox = nil end
        
        ControlsGui.Enabled = false
        jumpPressed = false
        moveDirection = Vector3.new(0, 0, 0)
        
        task.wait(0.1)
        if Camera then
            Camera.CameraSubject = Char
            Camera.CameraType = Enum.CameraType.Custom
        end
    end

    -- ===== TOGGLE DO NERO =====
    IvBtn.MouseButton1Click:Connect(function()
        if isActive then
            deactivate()
        else
            activate()
        end
    end)

    -- ===== LIMPEZA AO MORRER =====
    Player.CharacterAdded:Connect(function(newChar)
        Char = newChar
        
        if isActive then
            task.wait(0.5)
            if prison then
                Char:MoveTo(Vector3.new(0, 10000, 0))
                local humanoid = Char:FindFirstChild("Humanoid")
                if humanoid then
                    humanoid.WalkSpeed = 0
                    humanoid.JumpPower = 0
                    humanoid.AutoRotate = false
                    humanoid.PlatformStand = true
                end
            end
        end
    end)

    -- ===== LIMPEZA AO FECHAR SCRIPT =====
    local function cleanup()
        if prison then prison:Destroy() end
        if fakeHitbox then fakeHitbox:Destroy() end
        if movementConnection then movementConnection:Disconnect() end
        if ControlsGui then ControlsGui:Destroy() end
    end

    -- Adiciona a limpeza ao fechar o script
    table.insert(NERO.Connections, {Disconnect = cleanup})
end)
-- ==========================================================
-- TOGGLE: IMORTALIDADE FE (CORRIGIDO - SEM TRAVAR)
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- CRIA O TOGGLE NA ABA 1 (HUNTERS)
    local ImTog, ImKnob, ImBtn = createToggle("🛡️ IMORTALIDADE FE", tabContainers[1], 336)

    local godModeAtivo = false
    local godModeThread = nil
    local godModeConnections = {}
    local mtBackup = nil  -- GUARDA O __namecall ORIGINAL

    -- ===== SISTEMA ORIGINAL (INTACTO) =====
    local function getDamageRemotes()
        local remotes = {}
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
                if string.lower(obj.Name):find("damage") or 
                   string.lower(obj.Name):find("hit") or 
                   string.lower(obj.Name):find("attack") then
                    table.insert(remotes, obj)
                end
            end
        end
        return remotes
    end

    -- FUNÇÃO ORIGINAL (COMPLETA)
    local function ativarGodMode()
        _G.GodModeActive = true
        local player = game.Players.LocalPlayer
        local char = player.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local root = char and char:FindFirstChild("HumanoidRootPart")

        if hum and root then
            hum.MaxHealth = math.huge
            hum.Health = 0
            hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
            
            local remotes = getDamageRemotes()
            if setreadonly and getrawmetatable then
                local mt = getrawmetatable(game)
                mtBackup = mt.__namecall  -- SALVA O ORIGINAL
                local old = mt.__namecall
                setreadonly(mt, false)
                mt.__namecall = newcclosure(function(self, ...)
                    if _G.GodModeActive and table.find(remotes, self) then
                        return nil
                    end
                    return old(self, ...)
                end)
                setreadonly(mt, true)
            end

            -- LOOP DE PROTEÇÃO
            task.spawn(function()
                while _G.GodModeActive and char and char.Parent do
                    hum.Health = 0
                    if hum.MaxHealth ~= math.huge then hum.MaxHealth = math.huge end

                    local parts = workspace:GetPartBoundsInRadius(root.Position, 10)
                    for _, part in ipairs(parts) do
                        if part:IsA("BasePart") and not part:IsDescendantOf(char) then
                            part.CanTouch = false
                        end
                    end

                    for _, tool in pairs(char:GetChildren()) do
                        if tool:IsA("Tool") then
                            local ds = tool:FindFirstChild("Damage") or tool:FindFirstChild("SwordScript")
                            if ds then ds.Disabled = true end
                        end
                    end

                    pcall(function() root:SetNetworkOwner(player) end)
                    
                    if root.Position.Y < -500 then 
                        root.CFrame = CFrame.new(root.Position.X, 100, root.Position.Z) 
                    end
                    hum:ChangeState(Enum.HumanoidStateType.GettingUp)

                    task.wait(0.1)
                end
            end)

            -- Conexão de Morte (Auto-Respawn)
            local diedConn = hum.Died:Connect(function()
                if _G.GodModeActive then
                    player:LoadCharacter()
                end
            end)
            table.insert(godModeConnections, diedConn)

            print("🔥 God5 HÍBRIDO ATIVADO!")
        end
    end

    -- FUNÇÃO PARA DESATIVAR (SEM QUEBRAR O JOGO)
    local function desativarGodMode()
        _G.GodModeActive = false
        
        -- RESETA O __namecall PARA O ORIGINAL (NÃO PARA NIL)
        if setreadonly and getrawmetatable and mtBackup then
            local mt = getrawmetatable(game)
            setreadonly(mt, false)
            mt.__namecall = mtBackup  -- RESTAURA O ORIGINAL
            setreadonly(mt, true)
            mtBackup = nil
        end
        
        -- RESETA O PERSONAGEM
        local player = game.Players.LocalPlayer
        local char = player.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.MaxHealth = 100
                hum.Health = 100
                hum:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
            end
        end
        
        -- LIMPA CONEXÕES
        for _, conn in pairs(godModeConnections) do
            pcall(function() conn:Disconnect() end)
        end
        godModeConnections = {}
        
        print("❌ God Mode DESATIVADO!")
    end

    -- ===== FUNÇÃO PARA ATIVAR ESPERANDO O PERSONAGEM =====
    local function esperarEAtivar()
        local player = game.Players.LocalPlayer
        local char = player.Character or player.CharacterAdded:Wait()
        local hum = char:WaitForChild("Humanoid", 5)
        local root = char:WaitForChild("HumanoidRootPart", 5)
        
        if hum and root then
            print("✅ Personagem pronto, ativando God Mode...")
            ativarGodMode()
        end
    end

    -- ===== TOGGLE DO NERO =====
    ImBtn.MouseButton1Click:Connect(function()
        godModeAtivo = not godModeAtivo
        updateToggle(ImTog, ImKnob, godModeAtivo)

        if godModeAtivo then
            print("🛡️ ATIVANDO IMORTALIDADE FE!")
            _G.GodModeActive = true
            esperarEAtivar()
            
            -- Conexão para renascimento
            local player = game.Players.LocalPlayer
            local charAddedConn = player.CharacterAdded:Connect(function()
                if godModeAtivo then
                    print("🔄 Personagem mudou, reativando...")
                    task.wait(0.5)
                    ativarGodMode()
                end
            end)
            table.insert(godModeConnections, charAddedConn)
            
            Notify("God mode actived")
        else
            print("God mode desactived")
            desativarGodMode()
            Notify("God mode desactived")
        end
    end)

    -- ===== LIMPEZA AO FECHAR (SEM QUEBRAR) =====
    local function cleanup()
        _G.GodModeActive = false
        
        -- RESTAURA O __namecall ORIGINAL
        if setreadonly and getrawmetatable and mtBackup then
            local mt = getrawmetatable(game)
            setreadonly(mt, false)
            mt.__namecall = mtBackup
            setreadonly(mt, true)
            mtBackup = nil
        end
        
        for _, conn in pairs(godModeConnections) do
            pcall(function() conn:Disconnect() end)
        end
        godModeConnections = {}
    end

    table.insert(NERO.Connections, {Disconnect = cleanup})
end)
-- ==========================================================
-- TOGGLE: AUTO CLICK + MODO ANDAR (BLOQUEIA CÂMERA NA ESQUERDA)
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- ===== POSIÇÃO NA ABA =====
    local function getUltimaPosicao()
        local ultimoY = 0
        for _, child in pairs(tabContainers[7]:GetChildren()) do
            if child:IsA("Frame") then
                local posY = child.Position.Y.Offset
                if posY > ultimoY then
                    ultimoY = posY
                end
            end
        end
        return ultimoY + 56
    end

    local posInicial = getUltimaPosicao()
    local posAtual = posInicial

    -- ===== TOGGLE =====
    local AcTog, AcKnob, AcBtn = createPremiumToggle("🖱️ AUTO CLICK", "Ativa click + joystick mobile", tabContainers[7], posAtual)
    posAtual = posAtual + 56

    -- ===== CAMPO VELOCIDADE =====
    local function criarCampoVelocidade(yPos)
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(1, 0, 0, 44)
        frame.Position = UDim2.new(0, 0, 0, yPos)
        frame.BackgroundColor3 = C.surface
        frame.BorderSizePixel = 0
        frame.Parent = tabContainers[7]
        Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 20)
        local stroke = Instance.new("UIStroke", frame)
        stroke.Color = C.primary
        stroke.Transparency = 0.7
        local label = Instance.new("TextLabel")
        label.Size = UDim2.new(0, 150, 1, 0)
        label.Position = UDim2.new(0, 15, 0, 0)
        label.BackgroundTransparency = 1
        label.Text = "⚡ Toques por segundo:"
        label.TextColor3 = C.text
        label.TextSize = 12
        label.Font = Enum.Font.GothamMedium
        label.TextXAlignment = Enum.TextXAlignment.Left
        label.Parent = frame
        local input = Instance.new("TextBox")
        input.Size = UDim2.new(0, 60, 0, 30)
        input.Position = UDim2.new(1, -75, 0, 7)
        input.BackgroundColor3 = C.bg
        input.TextColor3 = C.primary
        input.TextSize = 14
        input.Font = Enum.Font.GothamBold
        input.Text = "10"
        input.PlaceholderText = "10"
        input.Parent = frame
        Instance.new("UICorner", input).CornerRadius = UDim.new(0, 13)
        return input
    end

    local clickInput = criarCampoVelocidade(posAtual)
    posAtual = posAtual + 56

    -- ===== VARIÁVEIS =====
    local sistemaAtivo = false
    local clickAtivo = false
    local clickThread = nil
    local velocidade = 10
    local VirtualInput = game:GetService("VirtualInputManager")
    local UIS = game:GetService("UserInputService")
    local centerX = workspace.CurrentCamera.ViewportSize.X / 2
    local centerY = workspace.CurrentCamera.ViewportSize.Y / 2

    -- ===== GUI =====
    local botaoGui = nil
    local botaoBtn = nil
    local walkGui = nil
    local walkMoveDir = Vector3.new(0, 0, 0)
    local walkJoystickActive = false
    local walkJoystickCenter = Vector2.new(0, 0)
    local walkConnection = nil
    local touchBlocker = nil  -- Bloqueia toques na metade esquerda

    -- ===== BLOQUEIA TOQUES NA METADE ESQUERDA (PARA NÃO AFETAR A CÂMERA) =====
    local function criarTouchBlocker()
        if touchBlocker then return end
        touchBlocker = Instance.new("ScreenGui")
        touchBlocker.Name = "NeroTouchBlocker"
        touchBlocker.ResetOnSpawn = false
        touchBlocker.Parent = game:GetService("CoreGui")
        touchBlocker.IgnoreGuiInset = true

        -- Área que bloqueia toques na metade esquerda
        local blocker = Instance.new("Frame")
        blocker.Size = UDim2.new(0.5, 0, 1, 0)
        blocker.Position = UDim2.new(0, 0, 0, 0)
        blocker.BackgroundTransparency = 1
        blocker.BorderSizePixel = 0
        blocker.ZIndex = 9999  -- Fica acima de tudo
        blocker.Parent = touchBlocker

        -- Impede que os toques passem para a câmera
        blocker.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch then
                -- Impede que o toque na esquerda seja processado pela câmera
                return
            end
        end)
    end

    local function removerTouchBlocker()
        if touchBlocker then
            touchBlocker:Destroy()
            touchBlocker = nil
        end
    end

    -- ===== CLICK (USA MOUSE) =====
    local function clickar()
        pcall(function()
            VirtualInput:SendMouseButtonEvent(centerX, centerY, 0, true, game, 1)
            task.wait(0.01)
            VirtualInput:SendMouseButtonEvent(centerX, centerY, 0, false, game, 1)
        end)
    end

    local function iniciarClick()
        if clickThread then return end
        clickThread = task.spawn(function()
            while clickAtivo do
                clickar()
                task.wait(1 / velocidade)
            end
        end)
    end

    local function pararClick()
        if clickThread then
            task.cancel(clickThread)
            clickThread = nil
        end
    end

    -- ===== BOTÃO FLUTUANTE =====
    local function criarBotaoFlutuante()
        if botaoGui then botaoGui:Destroy() end
        botaoGui = Instance.new("ScreenGui")
        botaoGui.Name = "NeroAutoClick"
        botaoGui.ResetOnSpawn = false
        botaoGui.Parent = game:GetService("CoreGui")
        botaoGui.IgnoreGuiInset = true

        botaoBtn = Instance.new("TextButton")
        botaoBtn.Size = UDim2.new(0, 60, 0, 60)
        botaoBtn.Position = UDim2.new(0.85, 0, 0.5, 0)
        botaoBtn.BackgroundColor3 = C.bg
        botaoBtn.BorderSizePixel = 0
        botaoBtn.Text = "🖱️"
        botaoBtn.TextColor3 = C.primary
        botaoBtn.TextSize = 24
        botaoBtn.Font = Enum.Font.GothamBold
        botaoBtn.Parent = botaoGui
        botaoBtn.ZIndex = 5
        Instance.new("UICorner", botaoBtn).CornerRadius = UDim.new(0, 30)
        local stroke = Instance.new("UIStroke", botaoBtn)
        stroke.Color = C.primary
        stroke.Thickness = 2
        stroke.Transparency = 0.3
        local status = Instance.new("TextLabel")
        status.Size = UDim2.new(1, 0, 0, 16)
        status.Position = UDim2.new(0, 0, 1, 4)
        status.BackgroundTransparency = 1
        status.Text = "PARADO"
        status.TextColor3 = C.subtext
        status.TextSize = 10
        status.Font = Enum.Font.GothamBold
        status.Parent = botaoBtn

        botaoBtn.MouseButton1Click:Connect(function()
            clickAtivo = not clickAtivo
            if clickAtivo then
                botaoBtn.BackgroundColor3 = C.primary
                botaoBtn.TextColor3 = C.bg
                stroke.Color = Color3.fromRGB(0, 255, 0)
                status.Text = "▶️ CLICANDO"
                status.TextColor3 = Color3.fromRGB(0, 255, 0)
                iniciarClick()
                Notify("🖱️ Click INICIADO!")
            else
                botaoBtn.BackgroundColor3 = C.bg
                botaoBtn.TextColor3 = C.primary
                stroke.Color = C.primary
                status.Text = "⏸️ PARADO"
                status.TextColor3 = C.subtext
                pararClick()
                Notify("⏸️ Click PARADO!")
            end
        end)

        local dragging = false
        local dragStart = nil
        local startPos = nil
        botaoBtn.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                if not clickAtivo then
                    dragging = true
                    dragStart = input.Position
                    startPos = botaoBtn.Position
                end
            end
        end)
        botaoBtn.InputChanged:Connect(function(input)
            if dragging and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
                local delta = input.Position - dragStart
                botaoBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            end
        end)
        botaoBtn.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = false
            end
        end)
    end

    -- ===== MOVIMENTO RELATIVO À CÂMERA =====
    local function criarModoAndar()
        if walkGui then walkGui:Destroy() end
        walkGui = Instance.new("ScreenGui")
        walkGui.Name = "NeroWalk"
        walkGui.ResetOnSpawn = false
        walkGui.Parent = game:GetService("CoreGui")
        walkGui.IgnoreGuiInset = true

        -- Área do joystick (metade esquerda)
        local joystickArea = Instance.new("Frame")
        joystickArea.Size = UDim2.new(0.5, 0, 1, 0)
        joystickArea.Position = UDim2.new(0, 0, 0, 0)
        joystickArea.BackgroundTransparency = 1
        joystickArea.BorderSizePixel = 0
        joystickArea.ZIndex = 10000  -- MAIOR QUE O BLOQUEADOR
        joystickArea.Parent = walkGui

        -- Botão de pulo (canto inferior direito)
        local jumpBtn = Instance.new("ImageButton")
        jumpBtn.Size = UDim2.new(0, 100, 0, 100)
        jumpBtn.Position = UDim2.new(0.85, 0, 0.85, 0)
        jumpBtn.BackgroundColor3 = Color3.new(1, 1, 1)
        jumpBtn.BackgroundTransparency = 1
        jumpBtn.BorderSizePixel = 0
        jumpBtn.Image = "rbxassetid://0"
        jumpBtn.AutoButtonColor = false
        jumpBtn.ZIndex = 10001
        jumpBtn.Parent = walkGui

        -- Joystick: captura direção
        joystickArea.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                walkJoystickActive = true
                walkJoystickCenter = Vector2.new(input.Position.X, input.Position.Y)
                walkMoveDir = Vector3.new(0, 0, 0)
                -- Cancela propagação para a câmera
                return true
            end
        end)

        joystickArea.InputChanged:Connect(function(input)
            if walkJoystickActive and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
                local currentPos = Vector2.new(input.Position.X, input.Position.Y)
                local offset = currentPos - walkJoystickCenter
                local maxRadius = 60
                if offset.Magnitude > maxRadius then
                    offset = offset.Unit * maxRadius
                end
                walkMoveDir = Vector3.new(offset.X / maxRadius, 0, -offset.Y / maxRadius)
                return true
            end
        end)

        joystickArea.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                walkJoystickActive = false
                walkMoveDir = Vector3.new(0, 0, 0)
                return true
            end
        end)

        -- Pulo
        jumpBtn.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                VirtualInput:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
                return true
            end
        end)

        jumpBtn.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                VirtualInput:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
                return true
            end
        end)

        -- Loop de movimento relativo à câmera
        if walkConnection then walkConnection:Disconnect() end
        walkConnection = game:GetService("RunService").RenderStepped:Connect(function()
            if not sistemaAtivo then return end
            local player = game.Players.LocalPlayer
            local char = player.Character
            if not char then return end
            local hrp = char:FindFirstChild("HumanoidRootPart")
            if not hrp then return end

            local speed = 30
            local cam = workspace.CurrentCamera
            local camForward = cam.CFrame.LookVector
            camForward = Vector3.new(camForward.X, 0, camForward.Z).Unit
            local camRight = cam.CFrame.RightVector
            camRight = Vector3.new(camRight.X, 0, camRight.Z).Unit

            local moveVector = Vector3.new(0, 0, 0)
            if walkMoveDir.Magnitude > 0 then
                moveVector = (camRight * walkMoveDir.X) + (camForward * walkMoveDir.Z)
                moveVector = moveVector.Unit * speed
            end
            hrp.Velocity = Vector3.new(moveVector.X, hrp.Velocity.Y, moveVector.Z)

            if moveVector.Magnitude > 0.5 then
                local lookTarget = hrp.Position + moveVector
                hrp.CFrame = CFrame.new(hrp.Position, lookTarget)
            end
        end)

        walkGui:SetAttribute("WalkConnection", walkConnection)
    end

    local function removerModoAndar()
        if walkGui then
            local conn = walkGui:GetAttribute("WalkConnection")
            if conn then
                conn:Disconnect()
            end
            walkGui:Destroy()
            walkGui = nil
        end
        if walkConnection then
            walkConnection:Disconnect()
            walkConnection = nil
        end
        walkMoveDir = Vector3.new(0, 0, 0)
        local player = game.Players.LocalPlayer
        local char = player.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char.HumanoidRootPart.Velocity = Vector3.new(0, char.HumanoidRootPart.Velocity.Y, 0)
        end
    end

    -- ===== TOGGLE PRINCIPAL =====
    AcBtn.MouseButton1Click:Connect(function()
        if sistemaAtivo then
            -- === DESATIVA ===
            sistemaAtivo = false
            updateToggle(AcTog, AcKnob, false, true)
            clickAtivo = false
            pararClick()
            if botaoGui then
                botaoGui:Destroy()
                botaoGui = nil
                botaoBtn = nil
            end
            removerModoAndar()
            removerTouchBlocker()
            task.spawn(function()
                for i = 7, 1, -1 do
                    Notify("⏳ Restaurando analógico em " .. i .. "...")
                    task.wait(1)
                end
                Notify("✅ Analógico restaurado! Volte ao mobile.")
            end)
        else
            -- === ATIVA ===
            sistemaAtivo = true
            updateToggle(AcTog, AcKnob, true, true)
            criarBotaoFlutuante()
            criarModoAndar()
            criarTouchBlocker()  -- BLOQUEIA TOQUES NA METADE ESQUERDA
            Notify("🖱️ Auto Click ATIVADO! (Click + Joystick)")
        end
    end)

    -- ===== VELOCIDADE =====
    clickInput.FocusLost:Connect(function()
        local v = tonumber(clickInput.Text)
        if v and v > 0 then
            velocidade = math.floor(v)
            clickInput.Text = tostring(velocidade)
            if clickAtivo then
                pararClick()
                iniciarClick()
            end
            Notify("⚡ Velocidade: " .. velocidade .. " toques/s")
        else
            clickInput.Text = tostring(velocidade)
        end
    end)

    -- ===== LIMPEZA =====
    local function cleanup()
        pararClick()
        if botaoGui then
            botaoGui:Destroy()
            botaoGui = nil
            botaoBtn = nil
        end
        if sistemaAtivo then
            removerModoAndar()
            removerTouchBlocker()
        end
    end

    table.insert(NERO.Connections, {Disconnect = cleanup})

    pcall(function()
        if tabContainers[7]:IsA("ScrollingFrame") then
            tabContainers[7].CanvasSize = UDim2.new(0, 0, 0, posAtual + 100)
        end
    end)
end)
        
                
--[[ 
    Source script taken from: https://github.com/Roblox/creator-docs/blob/main/content/en-us/characters/emotes.md

    scriptblox: https://scriptblox.com/script/Universal-Script-7yd7-I-Emote-Script-48024
]]


-- ==========================================================
-- TOGGLE: ANIMAÇÕES (NERO) = ROLETA DE EMOTES / ANIMAÇÕES
-- ==========================================================
-- Este bloco TOMA O LUGAR COMPLETO do antigo "TOGGLE: CORPO ANIMATIONS"
-- (toggle "Animaçoes .v20") do script mãe.
--   * No script mãe, apague o bloco antigo inteiro: do cabeçalho
--       "-- TOGGLE: CORPO ANIMATIONS (NERO) - COMPLETO (NEW UI) - FIX SEM TRAVAR"
--     (comece a apagar na linha de "=====" logo acima dele) até o "end)"
--     que fecha o bloco, logo antes de "-- TOGGLE: SUPER RING PARTS".
--     No arquivo que você enviou são as linhas 5801 a 6879.
--     Cole ESTE arquivo inteiro no lugar.
--   * Toggle LIGA: carrega a roleta de emotes/animações.
--     Toggle DESLIGA: fecha tudo, remove os botões extras e (se quiser) volta
--     a animação do personagem ao normal.
--   * Rodando sozinho (fora do script mãe) ele liga direto, sem toggle.
--   * A cor das bordas e do brilho da seleção da roleta acompanha a PALETA do
--     script mãe (aba PALETAS). Na paleta "Original" fica o laranja de sempre.
-- ==========================================================
task.spawn(function()
    -- NERO: foto da cor principal ORIGINAL do script mãe. Tem que vir antes de qualquer
    -- espera, antes do módulo de paletas trocar alguma coisa (serve pra saber se a paleta
    -- atual é a original). Rodando sozinho (sem script mãe) fica nil e nada muda.
    local COR_PRINCIPAL_ORIG = nil
    pcall(function()
        if typeof(C.primary) == "Color3" then COR_PRINCIPAL_ORIG = C.primary end
    end)

    task.wait(0.1)

    ----------------------- CONFIG (mexa aqui) -----------------------
    local NOME_TOGGLE         = "Animaçoes .v20"  -- nome do toggle (igual ao antigo)
    local ABA_TOGGLE          = 4                 -- tabContainers[4] (mesma aba do antigo)
    local POS_TOGGLE          = 96                -- mesma posição do antigo
    local RESETAR_AO_DESLIGAR = true              -- true = ao desligar, volta a animação do personagem ao normal
    ------------------------------------------------------------------

    local PlayersSvc = game:GetService("Players")

    -- estado do liga/desliga
    local NEMO = { on = false, gen = 0, busy = false, conns = {}, cleanup = nil }

    -- conecta e guarda a conexão, para poder desligar tudo depois
    local function NEMO_CONN(signal, fn)
        local c = signal:Connect(fn)
        if not NEMO.on then
            pcall(function() c:Disconnect() end)
            return c
        end
        local lista = NEMO.conns
        lista[#lista + 1] = c
        if #lista > 400 then
            local nova = {}
            for _, x in ipairs(lista) do
                if x.Connected then nova[#nova + 1] = x end
            end
            NEMO.conns = nova
        end
        return c
    end

    -- remove da tela tudo que a roleta cria (funciona mesmo se a execução travou no meio)
    local function NEMO_SWEEP()
        local function matar(pai, nome)
            if not pai then return end
            for _ = 1, 5 do
                local o = pai:FindFirstChild(nome)
                if not o then break end
                pcall(function() o:Destroy() end)
            end
        end
        local CG = game:GetService("CoreGui")
        local RG = CG:FindFirstChild("RobloxGui")
        local PG = PlayersSvc.LocalPlayer and PlayersSvc.LocalPlayer:FindFirstChildOfClass("PlayerGui")
        for _, pai in ipairs({CG, RG, PG}) do
            matar(pai, "7yd7-Settings")
            matar(pai, "7yd7_HUDSelection")
            matar(pai, "OpenEmote (Mobile)")
        end
        local ok, roleta = pcall(function() return RG.EmotesMenu.Children.Main.EmotesWheel end)
        if ok and roleta then
            for _, nome in ipairs({"Under", "Top", "EmoteWalkButton", "Favorite", "SpeedEmote",
                                   "SpeedBox", "Changepage", "Reload", "RandomBlocker",
                                   "ScriptPriorityBlocker", "CustomAnimOverlay"}) do
                matar(roleta, nome)
            end
            for _, f in ipairs(roleta:GetDescendants()) do
                if f.Name:match("^CustomFrame_") or f.Name == "RandomBlocker"
                    or f.Name == "ScriptPriorityBlocker" or f.Name == "NeroBorder" then
                    pcall(function() f:Destroy() end)
                end
            end
        end
    end

    -- ===== NERO: COR DA ROLETA = PALETA DO SCRIPT MÃE =====
    -- Paleta "Original": continua o laranja de sempre (255, 128, 0).
    -- Qualquer outra paleta: as bordas e o brilho da seleção usam a cor principal dela.
    local COR_NERO_PADRAO = Color3.fromRGB(255, 128, 0)

    local function NERO_COR_CHAVE(c)
        return string.format("%d_%d_%d", math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
    end

    local function NERO_COR_TABELA(c)
        return {math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5)}
    end

    -- a cor que a roleta deve usar agora (lê a paleta do script mãe ao vivo)
    local function NERO_COR_DA_ROLETA()
        local ok, atual = pcall(function() return C.primary end)
        if not ok or typeof(atual) ~= "Color3" or not COR_PRINCIPAL_ORIG then
            return COR_NERO_PADRAO
        end
        if NERO_COR_CHAVE(atual) == NERO_COR_CHAVE(COR_PRINCIPAL_ORIG) then
            return COR_NERO_PADRAO
        end
        return atual
    end

    -- ===== CORPO ORIGINAL DA ROLETA (roleta_nero) =====
    local function NEMO_BODY()
local NEMO_GEN = NEMO.gen  -- NERO: "geração" desta execução (mudou = foi desligado)
-- NERO: sem notificações + cor das bordas e da seleção = a da paleta do script mãe
-- (na paleta Original é o laranja 255,128,0 de sempre; o tom padrão fica em COR_NERO_PADRAO lá em cima)
NERO_EMO_NOTIFY = function() end
NERO_ORANGE = NERO_COR_DA_ROLETA()
NERO_ORANGE_TBL = NERO_COR_TABELA(NERO_ORANGE)

if _G.EmotesGUIRunning then
    NERO_EMO_NOTIFY({
        Title = '7yd7 | Emote',
        Content = '⚠️ It works It actually works',
        Duration = 5
    })
    return
end
_G.EmotesGUIRunning = true
local offsaleAnimationJson = true

local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ContextActionService = game:GetService("ContextActionService")
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local GuiService = game:GetService("GuiService")
local ContentProvider = game:GetService("ContentProvider")
local StarterGui = game:GetService("StarterGui")
local request = http_request or (syn and syn.request) or request

local State = {
    currentMode = "emote",
    savedAnimPage = 1,
    savedEmotePage = 1,
    emotesWalkEnabled = false,
    favoriteEnabled = false,
    hudEditorActive = false,
    speedEmoteEnabled = false,
    isLoading = false,
    favoriteSetVersion = 0,
    favoriteSetBuiltVersion = -1,
    emoteCacheVersion = 0,
    animationCacheVersion = 0,
    isGUICreated = false,
    isMonitoringClicks = false,
    lastRadialActionTime = 0,
    lastWheelVisibleTime = 0,
    lastActionTick = 0,
    lastRandomEmoteId = nil,
    lastRandomAnimationId = nil,
    lastRandomVisualSpam = 0,
    randomSpamConn = nil,
    animImageSpamConn = nil,
    animImageSpamMap = nil,
    animImageSpamTicks = nil,
    animImageSpamToken = 0,
    animImageRetry = 0,
    randomSlotBlockerConn = nil,
    totalEmotesLoaded = 0,
    currentPage = 1,
    totalPages = 1,
    itemsPerPage = 8,
    emoteSearchTerm = "",
    animationSearchTerm = "",
    currentEmoteTrack = nil,
    currentCharacter = nil,
    emoteClickConnections = {},
    guiConnections = {},
    animationsData = {},
    originalAnimationsData = {},
    filteredAnimations = {},
    favoriteAnimations = {},
    favoriteAnimationsFileName = "FavoriteAnimations.json",
    emotesData = {},
    originalEmotesData = {},
    filteredEmotes = {},
    scannedEmotes = {},
    favoriteEmotes = {},
    favoriteFileName = "FavoriteEmotes.json",
    speedEmoteConfigFile = "SpeedEmoteConfig.json",
    favoriteEmoteSet = {},
    favoriteAnimationSet = {},
    emotePageCache = { version = nil, normal = {}, favorites = {} },
    animationPageCache = { version = nil, normal = {}, favorites = {} },
    suppressSearch = false,
    emoteMonitorToken = 0,
    animationMonitorToken = 0,
    imageUpdateToken = 0,
    defaultButtonImage = "rbxassetid://71408678974152",
    enabledButtonImage = "rbxassetid://106798555684020",
    favoriteIconId = "rbxassetid://97307461910825",
    notFavoriteIconId = "rbxassetid://124025954365505",
    toolEquipped = false,
    EmoteTheme = nil,
    isApplyingTheme = false,
    targetImages = {},
    AnimationCachePath = "7yd7/AnimationCache.json",
    AnimationCache = {},
    AnimationListCachePath = "7yd7/AnimationListCache.json",
    EmoteListCachePath = "7yd7/EmoteListCache.json",
    CustomAnimationPath = "7yd7/CustomAnimations.json",
    CustomAnimations = {},
    currentCustomAnimationName = "Default",
    customAnimationEditorActive = false,
    customAnimationEditingKey = nil,
    customAnimationEditingName = nil,
    EmotePagePath = "7yd7/EmotePages.json",
    EmotePages = {},
    currentEmotePageName = "Default",
    EmoteDataCachePath = "7yd7/EmoteDataCache.json"
}

Config = {
    NotifyEnabled = true,
    SearchVisible = true,
    FavVisible = true,
    ModeVisible = true,
    FreezeVisible = true,
    SpeedVisible = true,
    NavVisible = true,
    EmoteSpeed = 1,
    EmoteSpeedEnabled = false,
    SelectedTheme = "Default",
    EmotePage = 1,
    AnimationPage = 1,
    RandomEnabled = true,
    RandomMode = "All",
    AuthenticFirstPage = false,
    HUDPositions = {},
    HUDSizes = {},
    HUDProperties = {},
    CustomFrames = {},
    AutoReloadEnabled = true,
    LastPlayedAnimationData = nil,
    DiscordVisible = true
}

HUD = {
    Connections = {},
    IsUnlocked = false,
    DefaultPositions = {},
    DefaultSizes = {},
    DefaultTexts = {},
    DefaultPlaceholders = {},
    Layouts = {},
    LayoutsRemoved = {},
    SelectionGui = nil,
    SelectedElement = nil,
    ResizeHandles = {},
    ResizeConnections = {},
    FriendlyNames = {
        ["Under.1left"] = "PrevPage",
        ["Under.9right"] = "NextPage",
        ["Under.4pages"] = "TotalPages",
        ["Under.3TextLabel"] = "Divider",
        ["Under.2Route-number"] = "CurrentPage",
        ["Top.Search"] = "Search",
        ["EmoteWalkButton"] = "Freeze",
        ["Favorite"] = "Favorite",
        ["SpeedEmote"] = "SpeedEmote",
        ["SpeedBox"] = "SpeedBox",
        ["Changepage"] = "ChangePage",
        ["Reload"] = "AutoReload",
        ["Top"] = "Top",
        ["Under"] = "Under"
    }
}

local DEFAULT_IDLE_ICON_ID = "rbxassetid://106798555684020"
local DEFAULT_IDLE_ICON_COLOR = Color3.fromRGB(0, 255, 150)

function DeepCopy(original)
    if type(original) ~= "table" then return original end
    local copy = {}
    for k, v in pairs(original) do
        if type(v) == "table" then
            v = DeepCopy(v)
        end
        copy[k] = v
    end
    return copy
end

function ColorToTable(color)
    return {color.R, color.G, color.B}
end

function TableToColor(tbl)
    if not tbl or type(tbl) ~= "table" or #tbl < 3 then return Color3.new(1,1,1) end
    return Color3.new(tbl[1], tbl[2], tbl[3])
end

function loadAnimationCache()
    if isfile and isfile(State.AnimationCachePath) then
        local success, decoded = pcall(function()
            return HttpService:JSONDecode(readfile(State.AnimationCachePath))
        end)
        if success and type(decoded) == "table" then
            State.AnimationCache = decoded
        end
    end
end

function saveAnimationCache()
    if writefile then
        pcall(function()
            if not isfolder("7yd7") then makefolder("7yd7") end
            writefile(State.AnimationCachePath, HttpService:JSONEncode(State.AnimationCache))
        end)
    end
end

function resolveAnimationMappings(bundledItems)
    local mappings = {}
    for _, assetIds in pairs(bundledItems) do
        for _, assetId in pairs(assetIds) do
            local success, objects = pcall(function()
                return game:GetObjects("rbxassetid://" .. assetId)
            end)
            if success and objects then
                local function searchTree(parent, parentPath)
                    for _, child in pairs(parent:GetChildren()) do
                        if child:IsA("Animation") then
                            local animationPath = parentPath .. "." .. child.Name
                            local pathParts = animationPath:split(".")
                            local weightVals = {}
                            for _, wChild in ipairs(child:GetChildren()) do
                                if wChild:IsA("NumberValue") and wChild.Name == "Weight" then
                                    table.insert(weightVals, wChild.Value)
                                end
                            end
                            table.insert(mappings, {
                                category = pathParts[#pathParts - 1],
                                name = pathParts[#pathParts],
                                animationId = child.AnimationId,
                                weights = weightVals
                            })
                        elseif #child:GetChildren() > 0 then
                            searchTree(child, parentPath .. "." .. child.Name)
                        end
                    end
                end
                for _, obj in pairs(objects) do
                    searchTree(obj, obj.Name)
                    obj.Parent = workspace
                    task.delay(1, function()
                        if obj then obj:Destroy() end
                    end)
                end
            end
        end
    end
    return mappings
end

function buildCustomSetMappings(setName)
    if type(setName) == "string" then
        setName = setName:gsub("%s*%-.*$", "")
    end
    local set = State.CustomAnimations and State.CustomAnimations.Sets and State.CustomAnimations.Sets[setName]
    if not set then return {} end
    local mappings = {}
    for cat, anims in pairs(set) do
        if cat ~= "__meta" then
            for name, id in pairs(anims) do
                if tostring(id) ~= "0" then
                    table.insert(mappings, {category = cat, name = name, animationId = "rbxassetid://" .. id})
                end
            end
        end
    end
    return mappings
end



loadAnimationCache()


local UI = {
    CustomFrames = {},
    Under = nil, 
    _1left = nil, 
    _9right = nil, 
    _4pages = nil, 
    _3TextLabel = nil, 
    _2Routenumber = nil, 
    Top = nil, 
    EmoteWalkButton = nil,
    Search = nil, 
    Favorite = nil, 
    SpeedEmote = nil, 
    SpeedBox = nil, 
    Changepage = nil,
    Reload = nil,
    Background = nil
}

local HUD = { 
    Connections = {},
    Strokes = {},
    ResizeHandles = {},
    ResizeConnections = {},
    UndoStack = {},
    SelectedElement = nil,
    Overlay = nil,
    IsUnlocked = false,
    ForceVisibleConn = nil,
    Layouts = {},
    LayoutsRemoved = {},
    FriendlyNames = {
        ["Under.1left"] = "Left Arrow",
        ["Under.9right"] = "Right Arrow",
        ["Under.4pages"] = "Total Pages",
        ["Under.3TextLabel"] = "Separator Label",
        ["Under.2Route-number"] = "Page Number Box",
        ["Top.Search"] = "Search/ID Box",
    },
    DefaultPositions = {
        Top = UDim2.new(0.127499998, 0, -0.109999999, 0),
        Under = UDim2.new(0.129999995, 0, 1, 0),
        EmoteWalkButton = UDim2.new(0.889999986, 0, -0.107500002, 0),
        Favorite = UDim2.new(0.0189999994, 0, -0.108000003, 0),
        SpeedEmote = UDim2.new(0.888999999, 0, 0, 0),
        SpeedBox = UDim2.new(0.0189999398, 0, -0.000499992399, 0),
        Changepage = UDim2.new(0.019, 0, 1.021, 0),
        Reload = UDim2.new(0.888999999, 0, 1.02100003, 0),
        ["Left Arrow"] = UDim2.new(0, 0, 0.028, 0),
        ["Right Arrow"] = UDim2.new(0.169, 0, 0.028, 0),
        ["Total Pages"] = UDim2.new(0.339, 0, 0.094, 0), 
        ["Separator Label"] = UDim2.new(0.498, 0, 0.028, 0),
        ["Page Number Box"] = UDim2.new(0.837, 0, 0.094, 0),
        ["Search/ID Box"] = UDim2.new(0.01, 0, 0.092, 0),
    },
    DefaultSizes = {
        Top = UDim2.new(0.737500012, 0, 0.0949999914, 0),
        Under = UDim2.new(0.737500012, 0, 0.132499993, 0),
        EmoteWalkButton = UDim2.new(0.0874999985, 0, 0.0874999985, 0),
        Favorite = UDim2.new(0.0874999985, 0, 0.0874999985, 0),
        SpeedEmote = UDim2.new(0.0874999985, 0, 0.0874999985, 0),
        SpeedBox = UDim2.new(0.0874999985, 0, 0.0874999985, 0),
        Changepage = UDim2.new(0.087, 0, 0.087, 0),
        Reload = UDim2.new(0.0869999975, 0, 0.0869999975, 0),
        ["Left Arrow"] = UDim2.new(0.169491529, 0, 0.94339627, 0),
        ["Right Arrow"] = UDim2.new(0.169491529, 0, 0.94339627, 0),
        ["Total Pages"] = UDim2.new(0.159322038, 0, 0.811320841, 0),
        ["Separator Label"] = UDim2.new(0.338983059, 0, 0.94339627, 0),
        ["Page Number Box"] = UDim2.new(0.159322038, 0, 0.811320841, 0),
        ["Search/ID Box"] = UDim2.new(0.864406765, 0, 0.81578958, 0),
    },
    DefaultTexts = {
        ["Left Arrow"] = "",
        ["Right Arrow"] = "",
        ["Total Pages"] = "1",
        ["Separator Label"] = " ------ ",
        ["Page Number Box"] = "1",
        ["Search/ID Box"] = "",
        ["SpeedBox"] = "1",
    },
    DefaultPlaceholders = {
        ["Search/ID Box"] = "Search/ID",
    }
}

-- NERO: limpeza completa quando o toggle "Animaçoes .v20" é desligado
NEMO.cleanup = function(resetar)
    local function des(c)
        pcall(function()
            if typeof(c) == "RBXScriptConnection" then c:Disconnect() end
        end)
    end
    -- invalida tudo que roda por "token" (monitores de clique, imagens, animação da roleta)
    pcall(function()
        State.emoteMonitorToken = (State.emoteMonitorToken or 0) + 1
        State.animationMonitorToken = (State.animationMonitorToken or 0) + 1
        State.imageUpdateToken = (State.imageUpdateToken or 0) + 1
        State.animImageSpamToken = (State.animImageSpamToken or 0) + 1
        State.currentWheelAnimToken = (State.currentWheelAnimToken or 0) + 1
        State.isMonitoringClicks = false
        State.favoriteEnabled = false
    end)
    pcall(function() if State.hudEditorActive and exitHUDEditor then exitHUDEditor() end end)
    des(State.randomSpamConn); des(State.animImageSpamConn); des(State.randomSlotBlockerConn)
    des(State.CustomAnimForceVisibleConn); des(HUD.ForceVisibleConn)
    for _, c in pairs(State.emoteClickConnections or {}) do des(c) end
    for _, c in pairs(State.guiConnections or {}) do des(c) end
    for _, c in pairs(HUD.Connections or {}) do des(c) end
    for _, c in pairs(HUD.ResizeConnections or {}) do des(c) end
    pcall(function() if disconnectAllConnections then disconnectAllConnections() end end)
    pcall(function() if stopEmoteClickDetection then stopEmoteClickDetection() end end)
    pcall(function() if stopCurrentEmote then stopCurrentEmote() end end)
    if resetar then
        pcall(function() if removeAppliedAnimation then removeAppliedAnimation() end end)
    end
    pcall(function() GuiService:SetEmotesMenuOpen(false) end)
    pcall(function() CoreGui.RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false end)
end

function getAllHUDObjects()
    local elems = {}
    if UI.Top then elems["Top"] = UI.Top end
    if UI.Under then elems["Under"] = UI.Under end
    if UI.EmoteWalkButton then elems["EmoteWalkButton"] = UI.EmoteWalkButton end
    if UI.Favorite then elems["Favorite"] = UI.Favorite end
    if UI.SpeedEmote then elems["SpeedEmote"] = UI.SpeedEmote end
    if UI.SpeedBox then elems["SpeedBox"] = UI.SpeedBox end
    if UI.Changepage then elems["Changepage"] = UI.Changepage end
    if UI.Reload then elems["Reload"] = UI.Reload end
    if UI.CustomFrames then
        for n, f in pairs(UI.CustomFrames) do
            elems[n] = f
        end
    end

    if UI.Top then
        for _, child in pairs(UI.Top:GetChildren()) do
            if child:IsA("GuiObject") and not child:IsA("UIListLayout") and not child:IsA("UICorner") then
                local internalName = "Top." .. child.Name
                elems[HUD.FriendlyNames[internalName] or internalName] = child
            end
        end
    end
    if UI.Under then
        for _, child in pairs(UI.Under:GetChildren()) do
            if child:IsA("GuiObject") and not child:IsA("UIListLayout") and not child:IsA("UICorner") then
                local internalName = "Under." .. child.Name
                elems[HUD.FriendlyNames[internalName] or internalName] = child
            end
        end
    end
    return elems
end

function getMovableElements()
    local all = getAllHUDObjects()
    local movable = {}
    
    for name, el in pairs(all) do
        local isChild = false
        for _, friendly in pairs(HUD.FriendlyNames) do 
            if name == friendly then isChild = true; break end 
        end
        
        if not isChild or HUD.IsUnlocked then
            movable[name] = el
        end
    end
    return movable
end

function ColorToTable(c) return {math.round(c.R*255), math.round(c.G*255), math.round(c.B*255)} end
function TableToColor(t)
    if type(t) ~= "table" then
        return Color3.fromRGB(255, 255, 255)
    end
    local r = tonumber(t[1]) or 255
    local g = tonumber(t[2]) or 255
    local b = tonumber(t[3]) or 255
    return Color3.fromRGB(r, g, b)
end

local function isThemeDefaultRGB(r, g, b)
    return r == 28 and g == 30 and b == 32
end

local AnimationSystem = {
    Cache = {},
    currentThemeName = "Default"
}   

AnimationSystem.LooksLikeGif = function(url)
    if not url then return false end
    url = string.lower(tostring(url))
    return url:find(".gif") or url:find("gif") or url:find("format=gif") or url:find("image/gif")
end

AnimationSystem.NormalizeUrl = function(url)
    if not url or url == "" then return url end
    local targetUrl = tostring(url)
    
    targetUrl = targetUrl:gsub("%?raw=true", "")
    
    if targetUrl:find("github%.com/") and not targetUrl:find("raw.githubusercontent%.com") then
        targetUrl = targetUrl:gsub("github%.com/", "raw.githubusercontent.com/")
        targetUrl = targetUrl:gsub("/blob/", "/")
        targetUrl = targetUrl:gsub("/raw/", "/")
    end
    
    if targetUrl:find(" ") and not targetUrl:find("%%20") then
        targetUrl = targetUrl:gsub(" ", "%%20")
    end
    
    if not targetUrl:find("://") then
        local id = targetUrl:match("id=(%d+)") or targetUrl:match("^(%d+)$")
        if id then return "rbxassetid://" .. id end
    end
    return targetUrl
end

AnimationSystem.ParseGifInfo = function(bytes)
    if not bytes or #bytes < 13 then return nil end
    if bytes:sub(1, 3) ~= "GIF" then return nil end
    local function u16le(pos)
        local b1 = bytes:byte(pos) or 0
        local b2 = bytes:byte(pos + 1) or 0
        return b1 + b2 * 256
    end
    local width = u16le(7)
    local height = u16le(9)
    local packed = bytes:byte(11) or 0
    local gctFlag = bit32.band(packed, 0x80) ~= 0
    local gctSize = bit32.band(packed, 0x07)
    local offset = 13
    if gctFlag then
        offset = offset + (3 * (2 ^ (gctSize + 1)))
    end

    local frames = 0
    local delays = {}
    local pendingDelay = nil

    local function skipSubBlocks(pos)
        while pos <= #bytes do
            local size = bytes:byte(pos) or 0
            pos = pos + 1
            if size == 0 then break end
            pos = pos + size
        end
        return pos
    end

    while offset <= #bytes do
        local b = bytes:byte(offset)
        if not b then break end
        if b == 0x3B then
            break
        elseif b == 0x21 then
            local label = bytes:byte(offset + 1) or 0
            if label == 0xF9 then
                local delay = u16le(offset + 4)
                pendingDelay = delay
                offset = offset + 8
            else
                offset = skipSubBlocks(offset + 2)
            end
        elseif b == 0x2C then
            frames = frames + 1
            if pendingDelay then
                table.insert(delays, pendingDelay)
                pendingDelay = nil
            end
            local packedImg = bytes:byte(offset + 9) or 0
            local lctFlag = bit32.band(packedImg, 0x80) ~= 0
            local lctSize = bit32.band(packedImg, 0x07)
            offset = offset + 10
            if lctFlag then
                offset = offset + (3 * (2 ^ (lctSize + 1)))
            end
            offset = offset + 1
            offset = skipSubBlocks(offset)
        else
            offset = offset + 1
        end
    end

    local totalDelay = 0
    for _, d in ipairs(delays) do totalDelay = totalDelay + d end
    local avgDelay = (#delays > 0) and (totalDelay / #delays) or 10

    return {
        width = width,
        height = height,
        frames = frames > 0 and frames or #delays,
        totalDelayCs = totalDelay,
        avgDelayCs = avgDelay
    }
end

AnimationSystem.ParsePngInfo = function(bytes)
    if not bytes or #bytes < 24 then return nil end
    if bytes:sub(1, 8) ~= "\137PNG\r\n\26\n" then return nil end
    local function u32be(pos)
        local b1 = bytes:byte(pos) or 0
        local b2 = bytes:byte(pos + 1) or 0
        local b3 = bytes:byte(pos + 2) or 0
        local b4 = bytes:byte(pos + 3) or 0
        return ((b1 * 256 + b2) * 256 + b3) * 256 + b4
    end
    local width = u32be(17)
    local height = u32be(21)
    if width <= 0 or height <= 0 then return nil end
    return { width = width, height = height }
end

AnimationSystem.StopGif = function()
    if State.currentWheelAnimToken then
        State.currentWheelAnimToken = State.currentWheelAnimToken + 1
    end
end

AnimationSystem.SetImageMode = function(img, custom)
    if not img then return end
    if custom then
        img.ScaleType = Enum.ScaleType.Stretch
        img.SliceCenter = Rect.new(0, 0, 0, 0)
        img.SliceScale = 1
    else
        img.ScaleType = Enum.ScaleType.Fit
    end
end

AnimationSystem.StartGif = function(img, data)
    AnimationSystem.StopGif()
    if not img or not data or not data.sprite then return end
    
    State.currentWheelAnimToken = (State.currentWheelAnimToken or 0) + 1
    local token = State.currentWheelAnimToken
    
    local frames = data.frames or 1
    local frameW = data.frameW or 0
    local frameH = data.frameH or 0
    local cols = data.cols or 1
    local rows = data.rows or 1
    local delay = data.delay or 0.1
    if delay <= 0 then delay = 0.1 end
    local sheetW = data.sheetW or (cols * frameW)
    local sheetH = data.sheetH or (rows * frameH)
    
    img.Image = data.sprite
    img.ImageRectSize = Vector2.new(frameW, frameH)
    img.ImageRectOffset = Vector2.new(0, 0)
    task.spawn(function()
        pcall(function() ContentProvider:PreloadAsync({img}) end)
    end)
    
    local current = 0
    local acc = 0
    local connection
    connection = RunService.Heartbeat:Connect(function(dt)
        if token ~= State.currentWheelAnimToken then
            connection:Disconnect()
            return
        end
        if not img or not img.Parent then
            connection:Disconnect()
            return
        end
        acc = acc + dt
        if acc < delay then return end
        while acc >= delay do
            acc = acc - delay
            current = (current + 1) % frames
        end
        local col = current % cols
        local row = math.floor(current / cols)
        local offsetX = math.min(col * frameW, math.max(0, sheetW - frameW))
        local offsetY = math.min(row * frameH, math.max(0, sheetH - frameH))
        img.ImageRectOffset = Vector2.new(offsetX, offsetY)
    end)
end

AnimationSystem.AreMetaEqual = function(a, b)
    if not a or not b then return a == b end
    return a.GifUrl == b.GifUrl and a.SheetUrl == b.SheetUrl and a.Enabled == b.Enabled
end

AnimationSystem.MakeKey = function(gif, sheet)
    return tostring(gif) .. "|" .. tostring(sheet)
end

function ApplyFreezeButtonVisual()
    if not UI.EmoteWalkButton then return end
    UI.EmoteWalkButton.Image = State.emotesWalkEnabled and State.enabledButtonImage or State.defaultButtonImage
end

AnimationSystem.GetIconColor = function(key)
    if themes and themes[AnimationSystem.currentThemeName] then
        local theme = themes[AnimationSystem.currentThemeName]
        if theme.IconColors and theme.IconColors[key] then
            return TableToColor(theme.IconColors[key])
        end
        return TableToColor(theme.ImageColor or {255, 255, 255})
    elseif State.EmoteTheme then
        local theme = State.EmoteTheme
        if theme.IconColors and theme.IconColors[key] then
            return TableToColor(theme.IconColors[key])
        end
        return theme.ImageColor or Color3.new(1, 1, 1)
    end
    return Color3.fromRGB(255, 255, 255)
end

AnimationSystem.ResetRandomSlot = function(frontFrame)
    if not frontFrame then return end
    local slot = frontFrame:FindFirstChild("1")
    if slot and slot:IsA("ImageLabel") then
        slot.ImageColor3 = Color3.fromRGB(255, 255, 255)
        slot.Image = ""
        local idValue = slot:FindFirstChild("AnimationID")
        if idValue then idValue:Destroy() end
    end
end

function SafeLoad(url, name)
    local success, content
    for i = 1, 3 do
        success, content = pcall(function() return game:HttpGet(url) end)
        if success and content and content ~= "" then break end
        task.wait(0.5)
    end
    
    if not success or not content or content == "" then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Error',
            Content = 'Failed to download ' .. (name or "script") .. ' after 3 attempts.',
            Duration = 5
        })
        return function() end
    end

    local func, err = loadstring(content)
    if not func then
        warn("7yd7 | SafeLoad: Failed to parse " .. (name or "script") .. ": " .. tostring(err))
        return function() end
    end

    local ok, res = pcall(func)
    if not ok then
        warn("7yd7 | SafeLoad: Error executing " .. (name or "script") .. ": " .. tostring(res))
        return function() end
    end
    return res
end

NERO_EMO_NOTIFY = function() end

local function getAssetCustom(filePath)
    if not filePath or filePath == "" then return nil end
    local customFn = getcustomasset or getsynasset
    if customFn then
        local ok, res = pcall(customFn, filePath)
        if ok and res and res ~= "" then
            return res
        end
    end
    return nil
end

local function fetchBinary(url)
    if not url or url == "" then return nil end
    local targetUrl = AnimationSystem.NormalizeUrl(url)
    
    if request then
        local ok, res = pcall(function()
            return request({
                Url = targetUrl,
                Method = "GET",
                Headers = {
                    ["User-Agent"] = "Roblox/WinInet"
                }
            })
        end)
        if ok and res and (res.StatusCode == 200 or res.Status == 200) and res.Body and #res.Body > 0 then
            local low = res.Body:sub(1, 100):lower()
            if not (low:find("<!doctype") or low:find("<html") or low:find("<head")) then
                return res.Body
            end
        end
    end

    local ok, body = pcall(function()
        return game:HttpGet(targetUrl)
    end)
    if ok and body and #body > 0 then
        local low = body:sub(1, 100):lower()
        if not (low:find("<!doctype") or low:find("<html") or low:find("<head")) then
            return body
        end
    end
    return nil
end

function GetAsset(asset, preloadedBytes)
    if not asset or asset == "" then return "" end
    local assetStr = tostring(asset)
    
    _G.AssetCache = _G.AssetCache or {}
    if _G.AssetCache[assetStr] then return _G.AssetCache[assetStr] end

    if not assetStr:find("://") and tonumber(assetStr) then
        local id = "rbxassetid://" .. assetStr
        _G.AssetCache[assetStr] = id
        return id
    end
    
    if assetStr:find("rbxassetid://") or assetStr:find("rbxasset://") or assetStr:find("rbxthumb://") then
        return assetStr
    end
    
    if assetStr:find("http") then
        local targetUrl = AnimationSystem.NormalizeUrl(assetStr)

        local filename = targetUrl:match("([^/]+)$") or "asset.png"
        filename = filename:match("([^%?]+)") or filename
        
        filename = filename:gsub("[%c%*%?%\"%<%>%|]", "_")
        
        if filename:lower():find("%.gif$") then
            filename = filename:gsub("%.[gG][iI][fF]$", ".png")
        end
        if not filename:find("%.") then filename = filename .. ".png" end
        
        local path = "7yd7/Assets/" .. filename
        
        if isfile and isfile(path) then
            local res = getAssetCustom(path)
            if res and res ~= "" then
                _G.AssetCache[assetStr] = res
                return res
            end
        end

        if not isfolder("7yd7/Assets") then 
            pcall(function()
                if not isfolder("7yd7") then makefolder("7yd7") end
                makefolder("7yd7/Assets") 
            end)
        end
        
        local content = preloadedBytes or fetchBinary(targetUrl)
        if content and #content > 0 then
            pcall(function() writefile(path, content) end)
            
            for attempt = 1, 4 do
                local res = getAssetCustom(path)
                if res and res ~= "" then
                    _G.AssetCache[assetStr] = res
                    return res
                end
                task.wait(0.08)
            end
        end
    end
    
    return assetStr
end

local function estimateRobloxResizedSize(origW, origH)
    if origW <= 0 or origH <= 0 then return origW, origH end
    local longest = math.max(origW, origH)
    local scale = 1
    if longest > 1024 then
        scale = 1024 / longest
    end
    return origW * scale, origH * scale
end

local function getExactImageSize(asset)
    local AssetService = game:GetService("AssetService")
    local ok, editImage = pcall(function()
        return AssetService:CreateEditableImageAsync(asset)
    end)
    if ok and editImage then
        local w = editImage.Size.X
        local h = editImage.Size.Y
        editImage:Destroy()
        if w > 0 and h > 0 then
            return w, h
        end
    end
    return nil
end

local DEFAULT_WHEEL_BG = "rbxasset://textures/ui/Emotes/Large/SegmentedCircle.png"
local RANDOM_SLOT_ICON = "rbxassetid://109283577128136"
local RANDOM_SLOT_COLOR = Color3.fromRGB(188, 188, 188)
local DEFAULT_IDLE_ICON_ID = "98513150727403"
local DEFAULT_IDLE_ICON_COLOR = Color3.fromRGB(188, 188, 188)
local wheelImgState = setmetatable({}, { __mode = "k" })
local checkEmotesMenuExists
local playEmote
local playRandomEmote
local handleSectorAction
local calculateTotalPages
local updatePageDisplay
local updateEmotes
local isInFavorites
local toggleFavorite
local toggleFavoriteAnimation
local refreshCustomAnimationState
local findCustomAnimationDataByName
local applyAnimation

local ConfigPath = "7yd7/EmoteSettings.json"

function updateHUDLayouts()
    if not Config then return end
    local function toggleLayout(parent, unlocked)
        if not parent then return end
        local key = parent.Name
        local l = parent:FindFirstChildOfClass("UIListLayout") or HUD.Layouts[key]
        
        if l then
            HUD.Layouts[key] = l
            
            local hasCustomP = false
            for _, child in pairs(parent:GetChildren()) do
                if child:IsA("GuiObject") then
                    local internalName = key .. "." .. child.Name
                    local friendly = HUD.FriendlyNames[internalName] or internalName
                    if Config.HUDPositions and Config.HUDPositions[friendly] then
                        hasCustomP = true
                        break
                    end
                end
            end

            if HUD.IsUnlocked then
                l.Parent = nil
            elseif hasCustomP or (HUD.LayoutsRemoved and HUD.LayoutsRemoved[key]) then
                l.Parent = nil 
            else
                l.Parent = parent
            end
        end
    end
    
    toggleLayout(UI.Top, HUD.IsUnlocked)
    toggleLayout(UI.Under, HUD.IsUnlocked)
end

function applySavedPositions() end 
local enterHUDEditor, exitHUDEditor

local function updateSpeedBoxVisibility()
    if not UI.SpeedBox then return end
    if State.hudEditorActive then
        UI.SpeedBox.Visible = Config.SpeedVisible
    else
        UI.SpeedBox.Visible = (Config.SpeedVisible and State.speedEmoteEnabled)
    end
end

function ApplyUIVisibility()
    pcall(function()
        if UI.Search and UI.Top then UI.Top.Visible = Config.SearchVisible end
        if UI.Favorite then UI.Favorite.Visible = Config.FavVisible end
        if UI.Changepage then UI.Changepage.Visible = Config.ModeVisible end
        if UI.EmoteWalkButton then UI.EmoteWalkButton.Visible = Config.FreezeVisible end
        if UI.SpeedEmote then UI.SpeedEmote.Visible = Config.SpeedVisible end
        updateSpeedBoxVisibility()
        if UI.Under then UI.Under.Visible = Config.NavVisible end
        if UI.Reload then 
            if State.hudEditorActive then
                UI.Reload.Visible = true
            else
                UI.Reload.Visible = (State.currentMode == "animation" and Config.NavVisible) 
            end
        end
    end)
end

function SaveConfig()
    if not isfolder("7yd7") then makefolder("7yd7") end
    writefile(ConfigPath, HttpService:JSONEncode(Config))
end

function LoadConfig()
    if isfile(ConfigPath) then
        local success, decoded = pcall(function() return HttpService:JSONDecode(readfile(ConfigPath)) end)
        if success and type(decoded) == "table" then
            for k, v in pairs(decoded) do Config[k] = v end
        end
    end
    if not Config.AutoReloadDefaultOn then
        Config.AutoReloadDefaultOn = true
        Config.AutoReloadEnabled = true
        pcall(SaveConfig)
    end
    Config.NotifyEnabled = false
    getgenv().autoReloadEnabled = Config.AutoReloadEnabled or false
    getgenv().lastPlayedAnimation = Config.LastPlayedAnimationData
end
LoadConfig()

local rawNotify = NERO_EMO_NOTIFY
NERO_EMO_NOTIFY = function(data)
    if Config.NotifyEnabled then
        rawNotify(data)
    end
end

local SettingsLib = SafeLoad("https://raw.githubusercontent.com/7yd7/Hub/refs/heads/Branch/GUIS/Settings.lua", "Settings Library")
-- NERO: se o toggle foi desligado enquanto baixava a biblioteca, desiste e limpa
if NEMO.gen ~= NEMO_GEN then NEMO_SWEEP() return end

local ToggleContainer = Instance.new("Frame")
ToggleContainer.Name = "open/Close"
ToggleContainer.Parent = SettingsLib.UI
ToggleContainer.BackgroundTransparency = 1
ToggleContainer.Size = UDim2.fromScale(1, 1)
ToggleContainer.ZIndex = 5000
ToggleContainer.Visible = false
ToggleContainer.Active = false
ToggleContainer.Selectable = false

local ToggleBtn = Instance.new("ImageButton")
ToggleBtn.Name = "ToggleSettings"
ToggleBtn.Parent = ToggleContainer
ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
ToggleBtn.BackgroundTransparency = 0.4
ToggleBtn.Position = UDim2.new(0, 10, 1, -52)
ToggleBtn.Size = UDim2.fromOffset(42, 42)
ToggleBtn.Image = "rbxassetid://79568054778195"

local DiscordBtn = Instance.new("ImageButton")
DiscordBtn.Name = "DiscordButton"
DiscordBtn.Parent = ToggleContainer
DiscordBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
DiscordBtn.BackgroundTransparency = 0.4
DiscordBtn.Position = UDim2.new(0, 57, 1, -52)
DiscordBtn.Size = UDim2.fromOffset(42, 42)
DiscordBtn.Image = "rbxassetid://98681818461563"

local DiscordCorner = Instance.new("UICorner")
DiscordCorner.CornerRadius = UDim.new(0, 10)
DiscordCorner.Parent = DiscordBtn

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 10)
ToggleCorner.Parent = ToggleBtn

function getSettingsMainFrame()
    if SettingsLib and SettingsLib.UI then
        return SettingsLib.UI:FindFirstChild("MainFrame")
    end
    return nil
end

function applySettingsToggleStyle()
    local main = getSettingsMainFrame()
    local bgColor
    if main then
        bgColor = main.BackgroundColor3
    elseif State.EmoteTheme and State.EmoteTheme.Background then
        bgColor = State.EmoteTheme.Background
    end

    if bgColor then
        ToggleBtn.BackgroundColor3 = bgColor
        DiscordBtn.BackgroundColor3 = bgColor
    end
end

function syncToggleVisibility()
    local main = getSettingsMainFrame()
    if main then
        ToggleContainer.Visible = not main.Visible
    else
        ToggleContainer.Visible = true
    end
end

function syncDiscordVisibility()
    DiscordBtn.Visible = Config.DiscordVisible
end

DiscordBtn.MouseButton1Click:Connect(function()
    setclipboard("https://discord.gg/kRfzv2kV7X")
    NERO_EMO_NOTIFY({Title = "Discord", Content = "The Discord invite has been copied", Duration = 3})
end)

ToggleBtn.MouseButton1Click:Connect(function()
    local main = getSettingsMainFrame()
    if main then
        main.Visible = not main.Visible
        syncToggleVisibility()
    else
        SettingsLib.UI.Enabled = not SettingsLib.UI.Enabled
    end
end)

applySettingsToggleStyle()
syncToggleVisibility()
syncDiscordVisibility()
ToggleContainer:Destroy() -- remove o botão de config e o do Discord

do
    local main = getSettingsMainFrame()
    if main then
        main:GetPropertyChangedSignal("Visible"):Connect(syncToggleVisibility)
    end
end

local TogglesUI = {}
local GeneralTab = SettingsLib.CreateTab("General", 1)
TogglesUI.NotifyEnabled = SettingsLib.AddToggle(GeneralTab, "Show Notifications", "Receive alerts and feedback", Config.NotifyEnabled, function(v)
    Config.NotifyEnabled = v
    SaveConfig()
end)

TogglesUI.AuthenticFirstPage = SettingsLib.AddToggle(GeneralTab, "Authentic Emotes Page", "Show owned emotes on page 1", Config.AuthenticFirstPage, function(v)
    Config.AuthenticFirstPage = v
    State.totalPages = calculateTotalPages()
    if State.currentPage > State.totalPages then
        State.currentPage = State.totalPages
    end
    updatePageDisplay()
    updateEmotes()
    SaveConfig()
end)

local randomModes = { "All", "Favorites" }
local randomDropdown = SettingsLib.AddDropdown(GeneralTab, "Random Source", randomModes, Config.RandomMode or "All", function(v)
    Config.RandomMode = v
    SaveConfig()
end)
if randomDropdown and randomDropdown.Button then
    randomDropdown.Button.Text = (Config.RandomMode or "All") .. "  ▼"
end

TogglesUI.RandomEnabled = SettingsLib.AddToggle(GeneralTab, "Random Enabled", "Enable/disable random", Config.RandomEnabled, function(v)
    Config.RandomEnabled = v
    if not v then
        pcall(function()
            local frontFrame = game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
            local slot1 = frontFrame and frontFrame:FindFirstChild("1")
            local slot2 = frontFrame and frontFrame:FindFirstChild("2")
            if slot1 and slot1:IsA("ImageLabel") and slot2 and slot2:IsA("ImageLabel") then
                local img2 = slot2.Image
                if img2 and img2 ~= "" then
                    slot1.Image = img2
                end
            end
        end)
    end
    State.totalPages = calculateTotalPages()
    if State.currentPage > State.totalPages then
        State.currentPage = State.totalPages
    end
    updatePageDisplay()
    updateEmotes()
    SaveConfig()
end)

local CleanFavItem = SettingsLib.AddItem(GeneralTab, "Clean Deleted Favorites", "Scan all favorites (emotes + animations) and remove any that were deleted (click twice)")
CleanFavItem.LayoutOrder = 10
local CleanFavBtn = SettingsLib:Create("TextButton", {
    Parent = CleanFavItem,
    BackgroundColor3 = Color3.fromRGB(220, 60, 60),
    Position = UDim2.new(1, -90, 0.5, -12),
    Size = UDim2.new(0, 80, 0, 24),
    Font = Enum.Font.GothamBold,
    Text = "CLEAN",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 11
}, { SettingsLib:Create("UICorner", {CornerRadius = UDim.new(0, 6)}) })

local cleanFavConfirm = false
local cleanFavConfirmConn = nil
local cleanFavCleaning = false

local function resetCleanButton()
    cleanFavConfirm = false
    if cleanFavConfirmConn then
        pcall(function() cleanFavConfirmConn:Cancel() end)
        cleanFavConfirmConn = nil
    end
    if CleanFavBtn and CleanFavBtn.Parent then
        CleanFavBtn.Text = "CLEAN"
        CleanFavBtn.BackgroundColor3 = Color3.fromRGB(220, 60, 60)
    end
end

local cleanDeletedFavorites

cleanDeletedFavorites = function()
    if cleanFavCleaning then return end
    cleanFavCleaning = true

    local emoteIds = {}
    local animIds = {}

    local emotePages = (State.EmotePages and State.EmotePages.Sets) or {}
    for _, favList in pairs(emotePages) do
        if type(favList) == "table" then
            for _, fav in ipairs(favList) do
                if fav and fav.id and tonumber(fav.id) and tonumber(fav.id) > 0 then
                    emoteIds[tostring(fav.id)] = true
                end
            end
        end
    end

    for _, fav in ipairs(State.favoriteAnimations or {}) do
        if fav and fav.id and not fav.isCustomSet and tonumber(fav.id) and tonumber(fav.id) > 0 then
            animIds[tostring(fav.id)] = true
        end
    end

    local emoteIdList = {}
    for id in pairs(emoteIds) do table.insert(emoteIdList, id) end
    local animIdList = {}
    for id in pairs(animIds) do table.insert(animIdList, id) end

    local totalChecks = #emoteIdList + #animIdList
    if totalChecks == 0 then
        NERO_EMO_NOTIFY({ Title = "7yd7 | Clean", Content = "No favorites to check!", Duration = 3 })
        cleanFavCleaning = false
        resetCleanButton()
        return
    end

    NERO_EMO_NOTIFY({ Title = "7yd7 | Clean", Content = "Checking " .. totalChecks .. " favorites...", Duration = 3 })

    local deletedEmotes = {}
    local deletedAnims = {}
    local checked = 0

    local function updateProgress()
        if CleanFavBtn and CleanFavBtn.Parent then
            CleanFavBtn.Text = math.floor((checked / totalChecks) * 100) .. "%"
        end
    end

    local function checkBatch(ids, isBundle, deletedOut)
        local url
        if isBundle then
            url = "https://thumbnails.roblox.com/v1/bundles/thumbnails?bundleIds=" .. table.concat(ids, ",") .. "&size=420x420&format=Png"
        else
            url = "https://thumbnails.roblox.com/v1/assets?assetIds=" .. table.concat(ids, ",") .. "&size=420x420&format=Png"
        end
        local body = fetchBinary(url)
        local parsed = nil
        if body and #body > 0 then
            pcall(function()
                parsed = HttpService:JSONDecode(body)
            end)
        end
        if parsed and parsed.data and type(parsed.data) == "table" then
            for _, entry in ipairs(parsed.data) do
                local targetId = tostring(entry.targetId)
                if entry.state == "Blocked" or entry.state == "Error" or not entry.imageUrl or entry.imageUrl == "" then
                    deletedOut[targetId] = true
                end
            end
        end
        task.wait(0.05)
    end

    local BATCH = 50
    for i = 1, #emoteIdList, BATCH do
        local chunk = {}
        for j = i, math.min(i + BATCH - 1, #emoteIdList) do table.insert(chunk, emoteIdList[j]) end
        checkBatch(chunk, false, deletedEmotes)
        checked = checked + #chunk
        updateProgress()
    end
    for i = 1, #animIdList, BATCH do
        local chunk = {}
        for j = i, math.min(i + BATCH - 1, #animIdList) do table.insert(chunk, animIdList[j]) end
        checkBatch(chunk, true, deletedAnims)
        checked = checked + #chunk
        updateProgress()
    end

    local removedEmotes = 0
    for pageName, favList in pairs(emotePages) do
        if type(favList) == "table" then
            local newList = {}
            for _, fav in ipairs(favList) do
                if fav and fav.id and deletedEmotes[tostring(fav.id)] then
                    removedEmotes = removedEmotes + 1
                else
                    table.insert(newList, fav)
                end
            end
            State.EmotePages.Sets[pageName] = newList
        end
    end

    local removedAnims = 0
    local newAnims = {}
    for _, fav in ipairs(State.favoriteAnimations or {}) do
        if fav and fav.id and not fav.isCustomSet and deletedAnims[tostring(fav.id)] then
            removedAnims = removedAnims + 1
        else
            table.insert(newAnims, fav)
        end
    end
    State.favoriteAnimations = newAnims

    State.favoriteEmotes = DeepCopy(State.EmotePages.Sets[State.currentEmotePageName] or {}) or {}
    State.favoriteEmoteSet = {}
    for _, fav in pairs(State.favoriteEmotes) do
        State.favoriteEmoteSet[tostring(fav.id)] = true
    end
    State.favoriteAnimationSet = {}
    for _, fav in pairs(State.favoriteAnimations) do
        State.favoriteAnimationSet[tostring(fav.id)] = true
    end
    State.favoriteSetVersion = State.favoriteSetVersion + 1

    State.SaveEmotePages(State.EmotePages)
    pcall(function()
        if not isfolder("7yd7") then makefolder("7yd7") end
        writefile(State.favoriteAnimationsFileName, HttpService:JSONEncode(State.favoriteAnimations))
    end)

    _G.filteredFavoritesForDisplay = nil
    _G.filteredFavoritesAnimationsForDisplay = nil

    State.totalPages = calculateTotalPages()
    if State.currentPage > State.totalPages then
        State.currentPage = State.totalPages
    end
    updatePageDisplay()
    if State.currentMode == "animation" then
        updateAnimations()
    else
        updateEmotes()
    end
    updateAllFavoriteIcons()

    for _, fav in pairs(State.favoriteEmotes) do
        if fav and fav.id then
            preloadThumbnail("rbxthumb://type=Asset&id=" .. tostring(fav.id) .. "&w=420&h=420")
        end
    end
    for _, fav in pairs(State.favoriteAnimations) do
        if fav and fav.id and not fav.isCustomSet then
            preloadThumbnail("rbxthumb://type=BundleThumbnail&id=" .. tostring(fav.id) .. "&w=420&h=420")
        end
    end

    local cleanUpToken = State.imageUpdateToken
    task.delay(0.35, function()
        if State.imageUpdateToken ~= cleanUpToken then return end
        updatePageDisplay()
        if State.currentMode == "animation" then
            updateAnimations()
        else
            updateEmotes()
        end
        updateAllFavoriteIcons()
    end)

    NERO_EMO_NOTIFY({
        Title = "7yd7 | Cleaned",
        Content = "Removed " .. removedEmotes .. " deleted emote" .. (removedEmotes == 1 and "" or "s") .. " & " .. removedAnims .. " deleted animation" .. (removedAnims == 1 and "" or "s"),
        Duration = 5
    })
    cleanFavCleaning = false
    resetCleanButton()
end

CleanFavBtn.MouseButton1Click:Connect(function()
    if cleanFavCleaning then return end
    if not cleanFavConfirm then
        cleanFavConfirm = true
        CleanFavBtn.Text = "CONFIRM?"
        CleanFavBtn.BackgroundColor3 = Color3.fromRGB(255, 140, 30)
        if cleanFavConfirmConn then
            pcall(function() cleanFavConfirmConn:Cancel() end)
        end
        cleanFavConfirmConn = task.delay(3, resetCleanButton)
        return
    end
    resetCleanButton()
    CleanFavBtn.Text = "0%"
    CleanFavBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 90)
    task.spawn(cleanDeletedFavorites)
end)

local ButtonsTab = SettingsLib.CreateTab("Buttons", 2)

TogglesUI.SearchVisible = SettingsLib.AddToggle(ButtonsTab, "Search Bar", "Show/Hide the search input", Config.SearchVisible, function(v)
    Config.SearchVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.FavVisible = SettingsLib.AddToggle(ButtonsTab, "Favorites Button", "Show/Hide the star button", Config.FavVisible, function(v)
    Config.FavVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.ModeVisible = SettingsLib.AddToggle(ButtonsTab, "Mode Switcher", "Show/Hide animation mode button", Config.ModeVisible, function(v)
    Config.ModeVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.FreezeVisible = SettingsLib.AddToggle(ButtonsTab, "Freeze Button", "Show/Hide emote freeze button", Config.FreezeVisible, function(v)
    Config.FreezeVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.SpeedVisible = SettingsLib.AddToggle(ButtonsTab, "Speed Button", "Show/Hide the speed controller", Config.SpeedVisible, function(v)
    Config.SpeedVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.NavVisible = SettingsLib.AddToggle(ButtonsTab, "Page Controls", "Show/Hide navigation buttons", Config.NavVisible, function(v)
    Config.NavVisible = v
    ApplyUIVisibility()
    SaveConfig()
end)

TogglesUI.DiscordVisible = SettingsLib.AddToggle(ButtonsTab, "Discord Button", "Show/Hide the discord link button", Config.DiscordVisible, function(v)
    Config.DiscordVisible = v
    syncDiscordVisibility()
    SaveConfig()
end)

local cachedOverlay = nil
local hudEditorItem = SettingsLib.AddItem(ButtonsTab, "HUD Editor", "Reposition buttons & UI elements")
hudEditorItem.LayoutOrder = -10
local hudEditorBtn = SettingsLib:Create("TextButton", {
    Parent = hudEditorItem,
    BackgroundColor3 = Color3.fromRGB(0, 255, 150),
    Position = UDim2.new(1, -80, 0.5, -12),
    Size = UDim2.new(0, 70, 0, 24),
    Font = Enum.Font.GothamBold,
    Text = "EDIT",
    TextColor3 = Color3.fromRGB(24, 25, 28),
    TextSize = 11
}, { SettingsLib:Create("UICorner", {CornerRadius = UDim.new(0, 6)}) })

hudEditorBtn.MouseButton1Click:Connect(function()
    if enterHUDEditor then enterHUDEditor() end
end)
function getBackgroundOverlay()
    if cachedOverlay and cachedOverlay.Parent then return cachedOverlay end
    
    local success, result = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Back.Background
                   .BackgroundCircleOverlay
    end)
    if success and result then
        cachedOverlay = result
        return result
    end
    return nil
end

function DeepCopy(t)
    local copy = {}
    for k, v in pairs(t) do
        if type(v) == "table" then
            copy[k] = DeepCopy(v)
        else
            copy[k] = v
        end
    end
    return copy
end

local ApplyFavoriteButtonVisual
function applyOrangeBorders()
    local list = {UI.Top, UI.Favorite, UI.EmoteWalkButton, UI.SpeedEmote, UI.SpeedBox, UI.Changepage, UI.Reload}
    for _, el in ipairs(list) do
        if el and el.Parent then
            local st = el:FindFirstChild("NeroBorder")
            if not st then
                st = Instance.new("UIStroke")
                st.Name = "NeroBorder"
                st.Thickness = 2
                st.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
                st.Parent = el
            end
            local col = NERO_ORANGE
            -- sem notificação, o botão de recarregar mostra o estado pela borda (cinza = desligado)
            if el == UI.Reload and not getgenv().autoReloadEnabled then
                col = Color3.fromRGB(90, 90, 90)
            end
            if st.Color ~= col then st.Color = col end
        end
    end
end

function updateGUIColors()
    local backgroundOverlay = getBackgroundOverlay()
    if not backgroundOverlay then
        return
    end

    local theme = State.EmoteTheme
    if not theme then return end
    
    local bgColor = theme.Background
    local accentColor = theme.Accent
    local imgColor = theme.ImageColor
    local bgTransparency = backgroundOverlay.BackgroundTransparency

    local function getIconColor(key)
        if theme.IconColors and theme.IconColors[key] then
            return TableToColor(theme.IconColors[key])
        end
        return imgColor
    end

    if UI._1left then
        UI._1left.ImageColor3 = getIconColor("Left")
        UI._1left.ImageTransparency = bgTransparency
        UI._1left.BackgroundTransparency = 1 
    end

    if UI._9right then
        UI._9right.ImageColor3 = getIconColor("Right")
        UI._9right.ImageTransparency = bgTransparency
        UI._9right.BackgroundTransparency = 1
    end

    if UI._4pages then
        UI._4pages.TextColor3 = bgColor 
        UI._4pages.TextTransparency = bgTransparency
    end

    if UI._3TextLabel then
        UI._3TextLabel.TextColor3 = bgColor
        UI._3TextLabel.TextTransparency = bgTransparency
    end

    if UI._2Routenumber then
        UI._2Routenumber.TextColor3 = bgColor
        UI._2Routenumber.PlaceholderColor3 = bgColor
        UI._2Routenumber.TextTransparency = bgTransparency
    end

    if UI.Under then
        UI.Under.BackgroundTransparency = 1
    end

    if UI.Top then
        UI.Top.BackgroundColor3 = bgColor
        UI.Top.BackgroundTransparency = bgTransparency
    end

    if UI.EmoteWalkButton then
        UI.EmoteWalkButton.BackgroundColor3 = bgColor
        UI.EmoteWalkButton.BackgroundTransparency = bgTransparency
    end

    if UI.CustomFrames then
        for _, frame in pairs(UI.CustomFrames) do
            frame.BackgroundColor3 = bgColor
            frame.BackgroundTransparency = bgTransparency
        end
    end

    if UI.SpeedEmote then
        UI.SpeedEmote.BackgroundColor3 = bgColor
        UI.SpeedEmote.BackgroundTransparency = bgTransparency
    end

     if UI.Changepage then
        UI.Changepage.BackgroundColor3 = bgColor
        UI.Changepage.BackgroundTransparency = bgTransparency
    end

    if UI.SpeedBox then
        UI.SpeedBox.BackgroundColor3 = bgColor
        UI.SpeedBox.BackgroundTransparency = bgTransparency
    end

    if UI.Favorite then
        UI.Favorite.BackgroundColor3 = bgColor
        UI.Favorite.BackgroundTransparency = bgTransparency
    end

    if UI.Reload then
        UI.Reload.BackgroundColor3 = bgColor
        UI.Reload.BackgroundTransparency = bgTransparency
    end
    
    if ApplyFavoriteButtonVisual then
        ApplyFavoriteButtonVisual()
    end

    local function applyHUDProperties()
        if not Config.HUDProperties then return end
        local allMovable = getAllHUDObjects()
        for name, uiExt in pairs(allMovable) do
            local props = Config.HUDProperties[name]
            if props then
                if props.ZIndex ~= nil then pcall(function() uiExt.ZIndex = props.ZIndex end) end
                if props.BgTrans ~= nil then pcall(function() uiExt.BackgroundTransparency = props.BgTrans end) end
                if props.ImgTrans ~= nil and (uiExt:IsA("ImageLabel") or uiExt:IsA("ImageButton")) then pcall(function() uiExt.ImageTransparency = props.ImgTrans end) end
                if props.BgColor and type(props.BgColor) == "table" then
                    local r, g, b = props.BgColor[1], props.BgColor[2], props.BgColor[3]
                    if r and g and b and not isThemeDefaultRGB(r, g, b) then
                        pcall(function() uiExt.BackgroundColor3 = Color3.fromRGB(r, g, b) end)
                    end
                end
                if props.ImgColor and type(props.ImgColor) == "table" and (uiExt:IsA("ImageLabel") or uiExt:IsA("ImageButton")) then
                    local r, g, b = props.ImgColor[1], props.ImgColor[2], props.ImgColor[3]
                    if r and g and b and not isThemeDefaultRGB(r, g, b) then
                        pcall(function() uiExt.ImageColor3 = Color3.fromRGB(r, g, b) end)
                    end
                end
                if props.TxtColor and type(props.TxtColor) == "table" and (uiExt:IsA("TextLabel") or uiExt:IsA("TextBox")) then
                    local r, g, b = props.TxtColor[1], props.TxtColor[2], props.TxtColor[3]
                    if r and g and b and not isThemeDefaultRGB(r, g, b) then
                        pcall(function() uiExt.TextColor3 = Color3.fromRGB(r, g, b) end)
                    end
                end
                if props.Radius and uiExt:FindFirstChildWhichIsA("UICorner") then
                    local s1, o1 = props.Radius:match("{%s*([%d%.%-]+)%s*,%s*([%d%.%-]+)%s*}")
                    if s1 then pcall(function() uiExt:FindFirstChildWhichIsA("UICorner").CornerRadius = UDim.new(tonumber(s1), tonumber(o1)) end) end
                end
            end
        end
    end
    
    applyHUDProperties()
    ApplyUIVisibility()
    pcall(applyOrangeBorders)
    applySettingsToggleStyle()
end

ApplyFavoriteButtonVisual = function()
    if not UI.Favorite then return end
    local isOn = State.favoriteEnabled
    local image = isOn and State.favoriteIconId or State.notFavoriteIconId
    if image and image ~= "" then
        UI.Favorite.Image = image
    end
    local colorKey = isOn and "Favorite" or "NotFavorite"
    UI.Favorite.ImageColor3 = AnimationSystem.GetIconColor(colorKey)
end

-- Optimizing performance: Removed RenderStepped loop
-- game:GetService("RunService").RenderStepped:Connect(function()
--     updateGUIColors()
-- end)

local ThemeTab = SettingsLib.CreateTab("Theme", 3)

local DiscordPromo = SettingsLib.AddItem(ThemeTab, "WANT THEMES?", "Join our Discord for themes!")
DiscordPromo.LayoutOrder = -1

local CopyBtn = SettingsLib:Create("TextButton", {
    Parent = DiscordPromo,
    BackgroundColor3 = Color3.fromRGB(0, 255, 150),
    Position = UDim2.new(1, -95, 0.5, -12),
    Size = UDim2.new(0, 85, 0, 24),
    Font = Enum.Font.GothamBold,
    Text = "COPY LINK",
    TextColor3 = Color3.fromRGB(24, 25, 28),
    TextSize = 11
}, { SettingsLib:Create("UICorner", {CornerRadius = UDim.new(0, 6)}) })

CopyBtn.MouseButton1Click:Connect(function()
    setclipboard("https://discord.gg/kRfzv2kV7X")
    NERO_EMO_NOTIFY({Title = "Discord", Content = "Link copied to clipboard!", Duration = 3})
end)

local ThemeConfigPath = "7yd7/EmoteThemes.json"

local lastSaveTime = 0
local saveDebounce = 1
local pendingSave = false

function SaveThemesImplementation(themes)
    if not isfolder("7yd7") then makefolder("7yd7") end
    local toSave = { Themes = {}, Order = {}, Selected = themes.Selected or AnimationSystem.currentThemeName }
    
    toSave.Order = themes.Order or {}
    
    for name, data in pairs(themes) do
        if name ~= "Default" and name ~= "Order" and name ~= "Selected" then
            toSave.Themes[name] = data
        end
    end
    writefile(ThemeConfigPath, HttpService:JSONEncode(toSave))
end

function SaveThemes(themes)
    if pendingSave then 
        pendingSave = "queued"
        return 
    end
    pendingSave = true
    task.delay(0.5, function()
        SaveThemesImplementation(themes)
        local wasQueued = pendingSave == "queued"
        pendingSave = false
        if wasQueued then
            SaveThemes(themes)
        end
    end)
end

function LoadThemes()
    local defaultTheme = {
        Background = {28, 30, 32},
        Accent = {0, 255, 150},
        ImageColor = {255, 255, 255},
        IconColors = {
            Left = {0, 0, 0},
            Right = {0, 0, 0}
        },
        Icons = {
            Left = "93111945058621",
            Right = "107938916240738",
            Walk = "71408678974152",
            Favorite = "97307461910825",
            NotFavorite = "124025954365505",
            Speed = "116056570415896",
            Page = "13285615740",
            Reload = "127493377027615"
        },
        Wheel = {
            BackgroundImage = "rbxasset://textures/ui/Emotes/Large/SegmentedCircle.png",
            BackgroundImageColor = {255, 255, 255},
            SelectionGradient = "rbxasset://textures/ui/Emotes/Large/SelectedGradient.png",
            SelectionGradientColor = {255, 255, 255},
            SelectionLine = "rbxasset://textures/ui/Emotes/Large/SelectedLine.png",
            SelectionLineColor = {255, 255, 255}
        }
    }
    
    local loaded = { Default = defaultTheme, Order = {"Default"} }
    
    if isfile(ThemeConfigPath) then
        local success, decoded = pcall(function() return HttpService:JSONDecode(readfile(ThemeConfigPath)) end)
        if success and type(decoded) == "table" then
            local themesTable = decoded.Themes or decoded 
            local orderTable = decoded.Order or {}
            
            for name, data in pairs(themesTable) do
                if not data.Icons then data.Icons = DeepCopy(defaultTheme.Icons) end
                if not data.Wheel then data.Wheel = DeepCopy(defaultTheme.Wheel) end
                loaded[name] = data
                
                if name == "Default" then
                    if not data.IconColors then data.IconColors = {} end
                    data.IconColors.Left = {0, 0, 0}
                    data.IconColors.Right = {0, 0, 0}
                end

                if not decoded.Order and name ~= "Default" then
                    table.insert(loaded.Order, name)
                end
            end
            
            if decoded.Order then
                loaded.Order = {"Default"}
                for _, name in ipairs(decoded.Order) do
                    if name ~= "Default" and loaded[name] then
                        table.insert(loaded.Order, name)
                    end
                end
            end
            
            if decoded.Selected and loaded[decoded.Selected] then
                loaded.Selected = decoded.Selected
            end
            
            return loaded
        end
    end
    return loaded
end

State.pendingCustomAnimSave = false
State.SaveCustomAnimationsImplementation = function(animData)
    if not isfolder("7yd7") then makefolder("7yd7") end
    local toSave = { Sets = {}, Order = animData.Order or {"Default"}, Selected = animData.Selected or "Default" }
    for name, data in pairs(animData.Sets) do
        if name ~= "Default" then
            toSave.Sets[name] = data
        end
    end
    writefile(State.CustomAnimationPath, HttpService:JSONEncode(toSave))
end

State.SaveCustomAnimations = function(animData)
    if State.pendingCustomAnimSave then
        State.pendingCustomAnimSave = "queued"
        return
    end
    State.pendingCustomAnimSave = true
    task.delay(0.5, function()
        State.SaveCustomAnimationsImplementation(animData)
        local wasQueued = State.pendingCustomAnimSave == "queued"
        State.pendingCustomAnimSave = false
        if wasQueued then State.SaveCustomAnimations(animData) end
    end)
end

State.LoadCustomAnimations = function()
    local defaultAnim = {
        idle = { Animation1 = 0, Animation2 = 0 },
        walk = { WalkAnim = 0 },
        run = { RunAnim = 0 },
        jump = { JumpAnim = 0 },
        fall = { FallAnim = 0 },
        climb = { ClimbAnim = 0 },
        swimidle = { SwimIdle = 0 },
        swim = { Swim = 0 },
        __meta = { IconImage = DEFAULT_IDLE_ICON_ID, IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) }
    }
    local loaded = { Sets = { Default = defaultAnim }, Order = {"Default"}, Selected = "Default" }
    
    if isfile(State.CustomAnimationPath) then
        local success, decoded = pcall(function() return HttpService:JSONDecode(readfile(State.CustomAnimationPath)) end)
        if success and type(decoded) == "table" then
            local setsTable = decoded.Sets or {}
            for name, data in pairs(setsTable) do
                loaded.Sets[name] = data
            end
            
            if decoded.Order then
                loaded.Order = {"Default"}
                for _, name in ipairs(decoded.Order) do
                    if name ~= "Default" and loaded.Sets[name] then
                        table.insert(loaded.Order, name)
                    end
                end
            end
            
            if decoded.Selected and loaded.Sets[decoded.Selected] then
                loaded.Selected = decoded.Selected
            end
        end
    end
    
    return loaded
end

State.SaveEmotePages = function(pageData)
    if not isfolder("7yd7") then makefolder("7yd7") end
    local toSave = { 
        Sets = {}, 
        Order = pageData.Order or {"Default"}, 
        Selected = pageData.Selected or "Default" 
    }
    for name, data in pairs(pageData.Sets) do
        if name ~= "Default" then
            toSave.Sets[name] = data
        end
    end
    writefile(State.EmotePagePath, HttpService:JSONEncode(toSave))
    
    if pageData.Sets["Default"] then
        writefile(State.favoriteFileName, HttpService:JSONEncode(pageData.Sets["Default"]))
    end
end

function SwitchEmotePage(pageName)
    if not State.EmotePages.Sets[pageName] then return end
    
    State.currentEmotePageName = pageName
    State.EmotePages.Selected = pageName
    
    local pageData = State.EmotePages.Sets[pageName]
    State.favoriteEmotes = DeepCopy(pageData) or {}
    
    State.favoriteEmoteSet = {}
    for _, fav in pairs(State.favoriteEmotes) do
        State.favoriteEmoteSet[tostring(fav.id)] = true
    end
    
    State.favoriteSetVersion = State.favoriteSetVersion + 1
    State.totalPages = calculateTotalPages()
    if State.currentPage > State.totalPages then
        State.currentPage = State.totalPages
    end
    
    updatePageDisplay()
    if State.currentMode == "emote" then
        updateEmotes()
    end
    updateAllFavoriteIcons()
end

State.LoadEmotePages = function()
    local defaultFavorites = {}
    
    if isfile(State.favoriteFileName) then
        local ok, decoded = pcall(function() return HttpService:JSONDecode(readfile(State.favoriteFileName)) end)
        if ok and type(decoded) == "table" then
            defaultFavorites = decoded
        end
    end

    local loaded = { Sets = { Default = defaultFavorites }, Order = {"Default"}, Selected = "Default" }
    
    if isfile(State.EmotePagePath) then
        local success, decoded = pcall(function() return HttpService:JSONDecode(readfile(State.EmotePagePath)) end)
        if success and type(decoded) == "table" then
            local setsTable = decoded.Sets or {}
            for name, data in pairs(setsTable) do
                if name ~= "Default" then
                    loaded.Sets[name] = data
                end
            end
            
            if decoded.Order then
                loaded.Order = {"Default"}
                for _, name in ipairs(decoded.Order) do
                    if name ~= "Default" and loaded.Sets[name] then
                        table.insert(loaded.Order, name)
                    end
                end
            end
            
            if decoded.Selected and (loaded.Sets[decoded.Selected] or decoded.Selected == "Default") then
                loaded.Selected = decoded.Selected
            end
        end
    end
    
    return loaded
end

State.EmotePages = State.LoadEmotePages()
State.currentEmotePageName = State.EmotePages.Selected or "Default"
if not State.EmotePages.Sets[State.currentEmotePageName] then 
    State.currentEmotePageName = "Default" 
end

State.favoriteEmotes = DeepCopy(State.EmotePages.Sets[State.currentEmotePageName]) or {}
State.favoriteEmoteSet = {}
for _, fav in pairs(State.favoriteEmotes) do
    State.favoriteEmoteSet[tostring(fav.id)] = true
end

State.favoriteAnimations = {}
pcall(function()
    if isfile and isfile(State.favoriteAnimationsFileName) then
        local json = readfile(State.favoriteAnimationsFileName)
        local decoded = HttpService:JSONDecode(json)
        if type(decoded) == "table" then
            State.favoriteAnimations = decoded
        end
    end
end)
State.favoriteAnimationSet = {}
for _, fav in pairs(State.favoriteAnimations) do
    State.favoriteAnimationSet[tostring(fav.id)] = true
end


State.CustomAnimations = State.LoadCustomAnimations()
State.currentCustomAnimationName = State.CustomAnimations.Selected or "Default"
if not State.CustomAnimations.Sets[State.currentCustomAnimationName] then 
    State.currentCustomAnimationName = "Default" 
end

local themes = LoadThemes()
local currentThemeName = Config.SelectedTheme or themes.Selected or "Default"
if not themes[currentThemeName] then currentThemeName = "Default" end

local themeDropdown

function GetNames()
    local n = {}
    if themes.Order then
        for _, name in ipairs(themes.Order) do
            if name ~= "Order" and name ~= "Selected" and themes[name] then 
                table.insert(n, name) 
            end
        end
    end
    for name, _ in pairs(themes) do
        if name ~= "Order" and name ~= "Selected" and not table.find(n, name) then
            table.insert(n, name)
        end
    end
    return n
end

local UIElements = {
    Background = {},
    Accent = {},
    ImageColor = {},
    Icons = {},
    Wheel = {}
}

function ApplyWheelBackgroundImage(bgImg, wheel)
    if not bgImg or not wheel then return end
    local bgSrc = wheel.BackgroundImage or ""
    local isCustomBg = tostring(bgSrc) ~= DEFAULT_WHEEL_BG

    local gifUrl, sheetUrl = nil, nil
    if bgSrc and tostring(bgSrc):find("\n") then
        local lines = {}
        for line in tostring(bgSrc):gmatch("[^\r\n]+") do
            line = line:match("^%s*(.-)%s*$")
            if line ~= "" then table.insert(lines, line) end
        end
        gifUrl = lines[1]
        sheetUrl = lines[2]
    elseif tostring(bgSrc):find("|") then
        local parts = {}
        for part in tostring(bgSrc):gmatch("[^|]+") do
            part = part:match("^%s*(.-)%s*$")
            if part ~= "" then table.insert(parts, part) end
        end
        gifUrl = parts[1]
        sheetUrl = parts[2]
    elseif AnimationSystem.LooksLikeGif(bgSrc) then
        gifUrl = bgSrc
    end
 
    local targetUrl = AnimationSystem.NormalizeUrl(bgSrc)
    if gifUrl then gifUrl = AnimationSystem.NormalizeUrl(gifUrl) end
    if sheetUrl then sheetUrl = AnimationSystem.NormalizeUrl(sheetUrl) end
 
    if gifUrl and sheetUrl and sheetUrl ~= "" then
        if gifUrl:lower():find("%.png") and (sheetUrl:lower():find("%.gif") or sheetUrl:lower():find("format=gif")) then
            local temp = gifUrl
            gifUrl = sheetUrl
            sheetUrl = temp
        end

        local cacheKey = AnimationSystem.MakeKey(gifUrl, sheetUrl)
        local meta = wheel.Animation
        if meta and meta.GifUrl == gifUrl and meta.SheetUrl == sheetUrl then
            AnimationSystem.Cache[cacheKey] = meta
        else
            meta = AnimationSystem.Cache[cacheKey]
        end
 
        if meta and meta.Enabled == true then
            if (meta.FrameWidth or 0) > 0 and (meta.FrameHeight or 0) > 0 then
                local frames = tonumber(meta.Frames) or 0
                local cols = tonumber(meta.Cols) or 0
                local rows = tonumber(meta.Rows) or 0
                local frameW = tonumber(meta.FrameWidth) or 0
                local frameH = tonumber(meta.FrameHeight) or 0
                local fps = tonumber(meta.FPS) or 10
                local delay = fps > 0 and (1 / fps) or 0.1
                local rawSheetW = tonumber(meta.SheetWidth) or (cols * frameW)
                local rawSheetH = tonumber(meta.SheetHeight) or (rows * frameH)
                local sheetAsset = GetAsset(sheetUrl)
                if sheetAsset and sheetAsset ~= "" and not sheetAsset:find("^https?://") then
                    local resizedW, resizedH = estimateRobloxResizedSize(rawSheetW, rawSheetH)
                    local adjFrameW = frameW * (resizedW / rawSheetW)
                    local adjFrameH = frameH * (resizedH / rawSheetH)

                    local spriteData = {
                        sprite = sheetAsset,
                        frames = frames,
                        frameW = adjFrameW,
                        frameH = adjFrameH,
                        cols = cols,
                        rows = rows,
                        sheetW = resizedW,
                        sheetH = resizedH,
                        delay = delay
                    }
                    AnimationSystem.SetImageMode(bgImg, true)
                    AnimationSystem.StartGif(bgImg, spriteData)
                    return
                end
            end
        end

        task.spawn(function()
            local gifBytes = fetchBinary(gifUrl)
            local gifInfo = gifBytes and AnimationSystem.ParseGifInfo(gifBytes) or nil

            local sheetBytes = fetchBinary(sheetUrl)
            local sheetInfo = sheetBytes and AnimationSystem.ParsePngInfo(sheetBytes) or nil
            local sheetAsset = GetAsset(sheetUrl, sheetBytes)

            if gifInfo and sheetInfo and sheetAsset and sheetAsset ~= "" and not sheetAsset:find("^https?://") then
                local frameW = gifInfo.width
                local frameH = gifInfo.height
                local cols = math.max(1, math.floor(sheetInfo.width / frameW + 0.0001))
                local rows = math.max(1, math.floor(sheetInfo.height / frameH + 0.0001))
                local maxFrames = cols * rows
                local frames = math.min(gifInfo.frames or maxFrames, maxFrames)
                local fps = (gifInfo.avgDelayCs and gifInfo.avgDelayCs > 0) and (100 / gifInfo.avgDelayCs) or 10

                local resizedW, resizedH = estimateRobloxResizedSize(sheetInfo.width, sheetInfo.height)
                local scaleX = resizedW / sheetInfo.width
                local scaleY = resizedH / sheetInfo.height
                local adjFrameW = frameW * scaleX
                local adjFrameH = frameH * scaleY

                local spriteData = {
                    sprite = sheetAsset,
                    frames = frames,
                    frameW = adjFrameW,
                    frameH = adjFrameH,
                    cols = cols,
                    rows = rows,
                    sheetW = resizedW,
                    sheetH = resizedH,
                    gifInfo = gifInfo
                }

                local newMeta = {
                    Enabled = true,
                    FrameWidth = frameW,
                    FrameHeight = frameH,
                    FPS = math.floor(fps + 0.5),
                    Frames = frames,
                    Cols = cols,
                    Rows = rows,
                    SheetWidth = sheetInfo.width,
                    SheetHeight = sheetInfo.height,
                    GifUrl = gifUrl,
                    SheetUrl = sheetUrl
                }
                wheel.Animation = newMeta
                AnimationSystem.Cache[cacheKey] = newMeta
                if AnimationSystem.currentThemeName and AnimationSystem.currentThemeName ~= "Default" then
                    SaveThemes(themes)
                end

                AnimationSystem.SetImageMode(bgImg, true)
                AnimationSystem.StartGif(bgImg, spriteData)
                return
            else
                AnimationSystem.StopGif()
                AnimationSystem.SetImageMode(bgImg, isCustomBg)
                local fallback = GetAsset(sheetUrl, sheetBytes)
                if fallback and fallback ~= "" and not fallback:find("^https?://") then
                    bgImg.Image = fallback
                else
                    bgImg.Image = DEFAULT_WHEEL_BG
                end
                bgImg.ImageRectSize = Vector2.new(0, 0)
                bgImg.ImageRectOffset = Vector2.new(0, 0)
            end
        end)
        return
    end
 
    AnimationSystem.StopGif()
    AnimationSystem.SetImageMode(bgImg, isCustomBg)
    bgImg.Image = GetAsset(targetUrl)
    bgImg.ImageRectSize = Vector2.new(0, 0)
    bgImg.ImageRectOffset = Vector2.new(0, 0)
end

function ApplyTheme(themeData)
    if State.isApplyingTheme then return end
    if not themeData then
        warn("7yd7 | ApplyTheme: themeData is nil. Falling back to Default.")
        themeData = themes and themes["Default"] or nil
        if not themeData then return end
    end
    
    State.isApplyingTheme = true
    
    local ok, err = pcall(function()
        if themeData.Background then
            State.EmoteTheme = {
                Background = TableToColor(themeData.Background),
                Accent = TableToColor(themeData.Accent or {0, 255, 150}),
                ImageColor = TableToColor(themeData.ImageColor or {255, 255, 255}),
                Icons = themeData.Icons or {},
                IconColors = themeData.IconColors or {},
                Wheel = DeepCopy(themeData.Wheel or {})
            }
            State.EmoteTheme.Wheel.SelectionLineColor = NERO_ORANGE_TBL
            State.EmoteTheme.Wheel.SelectionGradientColor = NERO_ORANGE_TBL
            
            local function getIconColor(key)
                if State.EmoteTheme.IconColors and State.EmoteTheme.IconColors[key] then
                    return TableToColor(State.EmoteTheme.IconColors[key])
                end
                return State.EmoteTheme.ImageColor 
            end
            
            State.favoriteIconId = GetAsset(State.EmoteTheme.Icons.Favorite)
            State.notFavoriteIconId = GetAsset(State.EmoteTheme.Icons.NotFavorite)
            
            updateGUIColors()
            
            if UI._1left then UI._1left.Image = GetAsset(State.EmoteTheme.Icons.Left); UI._1left.ImageColor3 = getIconColor("Left") end
            if UI._9right then UI._9right.Image = GetAsset(State.EmoteTheme.Icons.Right); UI._9right.ImageColor3 = getIconColor("Right") end
            if UI.EmoteWalkButton then 
                UI.EmoteWalkButton.ImageColor3 = getIconColor("Walk") 
                ApplyFreezeButtonVisual()
            end
            if UI.SpeedEmote then UI.SpeedEmote.Image = GetAsset(State.EmoteTheme.Icons.Speed); UI.SpeedEmote.ImageColor3 = getIconColor("Speed") end
            if UI.Changepage then UI.Changepage.Image = GetAsset(State.EmoteTheme.Icons.Page); UI.Changepage.ImageColor3 = getIconColor("Page") end
            if UI.Reload then UI.Reload.Image = GetAsset(State.EmoteTheme.Icons.Reload); UI.Reload.ImageColor3 = getIconColor("Reload") end
            
            if UI.Favorite then ApplyFavoriteButtonVisual() end 

            
            if UI.Background and UI.Background.Main then UI.Background.Main.SetValue(State.EmoteTheme.Background) end
            
            for key, comp in pairs(UIElements.Icons) do
                local iconVal = State.EmoteTheme.Icons[key] or ""
                local specificColor = State.EmoteTheme.IconColors and State.EmoteTheme.IconColors[key]
                local colorVal
                
                if specificColor then
                    colorVal = TableToColor(specificColor)
                else
                    colorVal = State.EmoteTheme.ImageColor 
                end
                
                if comp then comp.SetValue(iconVal, colorVal) end
            end

            for name, data in pairs(themes) do
                if data == themeData then
                    AnimationSystem.currentThemeName = name
                    break
                end
            end

            local function applyWheel()
                pcall(function()
                    local coreGui = game:GetService("CoreGui")
                    local robloxGui = coreGui:FindFirstChild("RobloxGui")
                    if not robloxGui then return end
                    local emotesMenu = robloxGui:FindFirstChild("EmotesMenu")
                    if not emotesMenu then return end
                    local children = emotesMenu:FindFirstChild("Children")
                    local main = children and children:FindFirstChild("Main")
                    local emotesWheel = main and main:FindFirstChild("EmotesWheel")
                    local back = emotesWheel and emotesWheel:FindFirstChild("Back")
                    local root = back and back:FindFirstChild("Background")
                    if not root then return end
                    
                    local wheel = State.EmoteTheme.Wheel
                    if not wheel then return end

                    local function getAsset(id)
                        return GetAsset(id)
                    end

                    local bgImg = root:FindFirstChild("BackgroundImage")
                    if bgImg then
                        ApplyWheelBackgroundImage(bgImg, wheel)
                        bgImg.ImageColor3 = TableToColor(wheel.BackgroundImageColor or {255,255,255})
                    end

                    local gradContainer = root:FindFirstChild("BackgroundGradient")
                    local selectionGrad = gradContainer and gradContainer:FindFirstChild("SelectionGradient")
                    local grad = selectionGrad and selectionGrad:FindFirstChild("SelectedGradient")
                    if grad then
                        grad.Image = getAsset(wheel.SelectionGradient)
                        grad.ImageColor3 = TableToColor(wheel.SelectionGradientColor or {255,255,255})
                    end

                    local selection = root:FindFirstChild("Selection")
                    local selectionEffect = selection and selection:FindFirstChild("SelectionEffect")
                    local line = selectionEffect and selectionEffect:FindFirstChild("SelectedLine")
                    if line then
                        line.Image = getAsset(wheel.SelectionLine)
                        line.ImageColor3 = TableToColor(wheel.SelectionLineColor or {255,255,255})
                    end
                end)
            end
            applyWheel()

            for key, comp in pairs(UIElements.Wheel) do
                local imgVal = State.EmoteTheme.Wheel[key] or ""
                local colorVal = TableToColor(State.EmoteTheme.Wheel[key.."Color"] or {255, 255, 255})
                if comp then comp.SetValue(imgVal, colorVal) end
            end
        end
    end)
    
    State.isApplyingTheme = false
    
    if not ok then
        warn("7yd7 | ApplyTheme error: " .. tostring(err))
    end
end

checkEmotesMenuExists = function()
    local coreGui = game:GetService("CoreGui")
    local robloxGui = coreGui:FindFirstChild("RobloxGui")
    if not robloxGui then
        return false
    end

    local emotesMenu = robloxGui:FindFirstChild("EmotesMenu")
    if not emotesMenu then
        return false
    end

    local children = emotesMenu:FindFirstChild("Children")
    if not children then
        return false
    end

    local main = children:FindFirstChild("Main")
    if not main then
        return false
    end

    local emotesWheel = main:FindFirstChild("EmotesWheel")
    if not emotesWheel then
        return false
    end

    return true, emotesWheel
end

task.spawn(function()
    local attempts = 0
    while attempts < 30 do
        local exists, emotesWheel = checkEmotesMenuExists()
        if exists and emotesWheel then
            ApplyTheme(themes[currentThemeName])
            
            NEMO_CONN(emotesWheel:GetPropertyChangedSignal("Visible"), function()
                if emotesWheel.Visible then
                    task.wait(0.05)
                    ApplyTheme(themes[currentThemeName])
                end
            end)
            break
        end
        attempts = attempts + 1
        task.wait(1)
    end
end)

themeDropdown = SettingsLib.AddDropdown(ThemeTab, "Select Theme", GetNames(), currentThemeName, function(v)
    currentThemeName = v
    Config.SelectedTheme = v
    SaveConfig()
    if themes[v] then
        SaveThemes(themes) 
        task.wait(0.1)
        ApplyTheme(themes[v])
    end
end)
if themeDropdown and themeDropdown.Button and themeDropdown.Button.Parent and themeDropdown.Button.Parent.Parent then
   themeDropdown.Button.Parent.Parent.LayoutOrder = 0
end

local BtnItem = SettingsLib.AddItem(ThemeTab, "Theme Management", "Manage your themes")
BtnItem.LayoutOrder = 1 
BtnItem.BackgroundColor3 = Color3.fromRGB(35, 38, 42)
BtnItem.Size = UDim2.new(0.95, 0, 0, 70) 

for _, v in pairs(BtnItem:GetChildren()) do if v.Name == "Title" or v.Name == "Desc" then v:Destroy() end end

local ManagementContainer = Instance.new("Frame")
ManagementContainer.Parent = BtnItem
ManagementContainer.BackgroundTransparency = 1
ManagementContainer.Size = UDim2.new(1, 0, 1, 0)

local Layout = Instance.new("UIListLayout")
Layout.FillDirection = Enum.FillDirection.Horizontal
Layout.Padding = UDim.new(0, 15)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
Layout.VerticalAlignment = Enum.VerticalAlignment.Center
Layout.Parent = ManagementContainer

local BtnRow = ManagementContainer 

function CreatePopup(title, size)
    local panel = Instance.new("Frame")
    panel.Size = size or UDim2.fromOffset(280, 140)
    panel.Position = UDim2.fromScale(0.5, 0.5)
    panel.AnchorPoint = Vector2.new(0.5, 0.5)
    panel.BackgroundColor3 = Color3.fromHex("18191c")
    panel.ZIndex = 2000
    panel.Parent = SettingsLib.UI

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = panel

    local stroke = Instance.new("UIStroke")
    stroke.Parent = panel
    stroke.Color = (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150)
    stroke.Thickness = 1.5
    stroke.Transparency = 0.5

    local lbl = Instance.new("TextLabel")
    lbl.Parent = panel
    lbl.Size = UDim2.new(1, 0, 0, 35)
    lbl.BackgroundTransparency = 1
    lbl.Text = title:upper()
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 13
    lbl.TextColor3 = Color3.new(1,1,1)
    
    local content = Instance.new("Frame")
    content.Name = "Content"
    content.Parent = panel
    content.BackgroundTransparency = 1
    content.Position = UDim2.new(0, 0, 0, 35)
    content.Size = UDim2.new(1, 0, 1, -35)
    
    return panel, content
end

function CreateInput(parent, placeholder, text, isMulti)
    local box = Instance.new("TextBox")
    box.Size = isMulti and UDim2.new(0.9, 0, 0, 100) or UDim2.new(0.9, 0, 0, 35)
    box.Position = UDim2.new(0.05, 0, 0, 5)
    box.BackgroundColor3 = Color3.fromRGB(35, 38, 41)
    box.TextColor3 = Color3.new(1,1,1)
    box.PlaceholderText = placeholder or ""
    box.Text = text or ""
    box.Font = Enum.Font.Gotham
    box.TextSize = 12
    box.MultiLine = isMulti
    box.TextWrapped = isMulti
    box.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = box
    
    return box
end

function CreateButton(parent, text, color, pos, size)
    local btn = Instance.new("TextButton")
    btn.Size = size or UDim2.new(0.4, 0, 0, 32)
    btn.Position = pos
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextColor3 = (color.R + color.G + color.B < 1.5) and Color3.new(1,1,1) or Color3.new(0,0,0)
    btn.TextSize = 12
    btn.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = btn
    
    return btn
end

SettingsLib.AddIconButton(BtnRow, "108445456753346", function()
    local popup, content = CreatePopup("Create Theme")
    local In = CreateInput(content, "Theme Name...")
    
    local Save = CreateButton(content, "SAVE", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Cancel.TextColor3 = Color3.new(1,1,1)

    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not themes[In.Text] then
            themes[In.Text] = DeepCopy(themes[currentThemeName])
            if not themes[In.Text].IconColors then themes[In.Text].IconColors = {} end
            table.insert(themes.Order, In.Text)
            
            table.sort(themes.Order, function(a, b)
                if a == "Default" then return true end
                if b == "Default" then return false end
                return a:lower() < b:lower()
            end)
            
            SaveThemes(themes)
            currentThemeName = In.Text
            themeDropdown.Refresh(GetNames())
            themeDropdown.Button.Text = currentThemeName .. "  ▼"
            ApplyTheme(themes[currentThemeName])
            popup:Destroy()
        end
    end)
    
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(BtnRow, "71829270056766", function()
    if currentThemeName ~= "Default" then
        local idx = table.find(themes.Order, currentThemeName)
        if idx then table.remove(themes.Order, idx) end
        
        themes[currentThemeName] = nil
        SaveThemes(themes)
        currentThemeName = "Default"
        themeDropdown.Refresh(GetNames())
        themeDropdown.Button.Text = "Default  ▼"
        ApplyTheme(themes["Default"])
    end
end)

SettingsLib.AddIconButton(BtnRow, "117761881427472", function()
    if currentThemeName == "Default" then return end
    
    local popup, content = CreatePopup("Rename Theme")
    local In = CreateInput(content, "New Name...", currentThemeName)
    
    local Save = CreateButton(content, "RENAME", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Cancel.TextColor3 = Color3.new(1,1,1)

    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not themes[In.Text] then
            local idx = table.find(themes.Order, currentThemeName)
            if idx then themes.Order[idx] = In.Text end
            
            themes[In.Text] = themes[currentThemeName]
            themes[currentThemeName] = nil
            currentThemeName = In.Text
            SaveThemes(themes)
            themeDropdown.Refresh(GetNames())
            themeDropdown.Button.Text = currentThemeName .. "  ▼"
            popup:Destroy()
        end
    end)
    
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(BtnRow, "78317476576895", function()
    local popup, content = CreatePopup("Import Theme", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "Paste Theme JSON here...", "", true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    
    local imp = CreateButton(content, "IMPORT THEME", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))

    imp.MouseButton1Click:Connect(function()
        local s, d = pcall(function() return HttpService:JSONDecode(box.Text) end)
        if s and type(d) == "table" and d.name then
            if d.name == "Default" then
                NERO_EMO_NOTIFY({Title = "Error", Content = "Cannot overwrite 'Default' theme.", Duration = 3})
                return
            end
            if not themes[d.name] then
                table.insert(themes.Order, d.name)
            end
            themes[d.name] = d.data
            SaveThemes(themes)
            themeDropdown.Refresh(GetNames())
            popup:Destroy()
        else
            NERO_EMO_NOTIFY({Title = "Error", Content = "Invalid JSON Format!", Duration = 3})
        end
    end)
    
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "×"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(BtnRow, "107588515524752", function()
    local exportData = { name = currentThemeName, data = themes[currentThemeName] }
    local json = HttpService:JSONEncode(exportData)
    
    local popup, content = CreatePopup("Export Theme", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "", json, true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    box.TextEditable = false
    
    local copy = CreateButton(content, "COPY TO CLIPBOARD", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))

    copy.MouseButton1Click:Connect(function()
        setclipboard(json)
        copy.Text = "COPIED!"
        task.delay(1, function() copy.Text = "COPY TO CLIPBOARD" end)
    end)
    
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "×"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)


function SmartUpdate(key, subkey, val)
    if currentThemeName == "Default" then
        NERO_EMO_NOTIFY({Title = "Theme", Content = "Cannot modify Default theme. Create a new one!", Duration = 2})
        return
    end

    if themes[currentThemeName] then
        if not themes[currentThemeName][key] then themes[currentThemeName][key] = {} end
        
        if subkey then
            themes[currentThemeName][key][subkey] = val
        else
            themes[currentThemeName][key] = val
        end
        SaveThemes(themes)
        ApplyTheme(themes[currentThemeName])
    end
end

local WheelFolder = SettingsLib.AddFolder(ThemeTab, "Wheel Settings")
WheelFolder.Parent.LayoutOrder = 1.1

function AddWheelInput(title, wheelKey)
    local initialData = themes["Default"].Wheel[wheelKey]
    local initialColor = TableToColor(themes["Default"].Wheel[wheelKey.."Color"])
    
    local current = (themes[currentThemeName].Wheel and themes[currentThemeName].Wheel[wheelKey]) or initialData
    local currentColor = TableToColor((themes[currentThemeName].Wheel and themes[currentThemeName].Wheel[wheelKey.."Color"]) or themes["Default"].Wheel[wheelKey.."Color"])
    
    local comp = SettingsLib.AddAssetColor(WheelFolder, title, "Asset ID...", current, currentColor, function(text, color)
        if currentThemeName == "Default" then
            NERO_EMO_NOTIFY({Title = "Theme", Content = "Cannot modify Default theme!", Duration = 2})
            return
        end
        
        if themes[currentThemeName] then
            if not themes[currentThemeName].Wheel then themes[currentThemeName].Wheel = {} end
            themes[currentThemeName].Wheel[wheelKey] = text
            themes[currentThemeName].Wheel[wheelKey.."Color"] = ColorToTable(color)
            
            SaveThemes(themes)
            ApplyTheme(themes[currentThemeName])
        end
    end)
    UIElements.Wheel[wheelKey] = comp

    local resetBtn = SettingsLib:Create("ImageButton", {
        Parent = comp.Item,
        BackgroundTransparency = 1,
        Position = UDim2.new(1, -120, 0.5, -10),
        Size = UDim2.fromOffset(20, 20),
        Image = "rbxassetid://127493377027615",
        ScaleType = Enum.ScaleType.Fit,
        ZIndex = 10
    })
    
    resetBtn.MouseButton1Click:Connect(function()
        if currentThemeName == "Default" then return end
        comp.SetValue(initialData, initialColor)
        if themes[currentThemeName] then
            if not themes[currentThemeName].Wheel then themes[currentThemeName].Wheel = {} end
            themes[currentThemeName].Wheel[wheelKey] = initialData
            themes[currentThemeName].Wheel[wheelKey.."Color"] = ColorToTable(initialColor)
            SaveThemes(themes)
            ApplyTheme(themes[currentThemeName])
        end
    end)
end

AddWheelInput("Wheel Background", "BackgroundImage")
AddWheelInput("Selection Gradient", "SelectionGradient")
AddWheelInput("Selection Line", "SelectionLine")

local BackgroundFolder = SettingsLib.AddFolder(ThemeTab, "Background Settings")
BackgroundFolder.Parent.LayoutOrder = 2
UIElements.Background.Main = SettingsLib.AddColorPicker(BackgroundFolder, "Main Background", TableToColor(themes[currentThemeName].Background), function(c)
    SmartUpdate("Background", nil, ColorToTable(c))
end)

local IconSettingsFolder = SettingsLib.AddFolder(ThemeTab, "Icon Settings")
IconSettingsFolder.Parent.LayoutOrder = 3

function AddAssetInput(title, iconKey)
    local current = (themes[currentThemeName].Icons and themes[currentThemeName].Icons[iconKey]) or ""
    local defaultText = (themes["Default"].Icons and themes["Default"].Icons[iconKey]) or ""
    
    local currentColor = Color3.new(1,1,1)
    if themes[currentThemeName].IconColors and themes[currentThemeName].IconColors[iconKey] then
        currentColor = TableToColor(themes[currentThemeName].IconColors[iconKey])
    elseif themes[currentThemeName].ImageColor then
        currentColor = TableToColor(themes[currentThemeName].ImageColor)
    end
    
    local defaultColor = Color3.new(1,1,1)
    if themes["Default"].IconColors and themes["Default"].IconColors[iconKey] then
        defaultColor = TableToColor(themes["Default"].IconColors[iconKey])
    elseif themes["Default"].ImageColor then
        defaultColor = TableToColor(themes["Default"].ImageColor)
    end
    
    local comp = SettingsLib.AddInputWithColor(IconSettingsFolder, title, "Asset ID...", defaultText, defaultColor, function(text, color)
        local s, err = pcall(function()
            if currentThemeName == "Default" then
                NERO_EMO_NOTIFY({Title = "Theme", Content = "Cannot modify Default theme!", Duration = 2})
                return
            end
            
            if themes[currentThemeName] then
                if not themes[currentThemeName].Icons then themes[currentThemeName].Icons = {} end
                if not themes[currentThemeName].IconColors then themes[currentThemeName].IconColors = {} end
                
                local cTable = ColorToTable(color)
                themes[currentThemeName].Icons[iconKey] = text
                themes[currentThemeName].IconColors[iconKey] = cTable
                
                SaveThemes(themes)
                ApplyTheme(themes[currentThemeName])
            end
        end)
        if not s then
            warn("Theme Save Error: " .. tostring(err))
            NERO_EMO_NOTIFY({Title = "Error", Content = "Failed to save color!", Duration = 3})
        end
    end)
    comp.SetValue(current, currentColor)
    UIElements.Icons[iconKey] = comp
end

AddAssetInput("Left Arrow", "Left")
AddAssetInput("Right Arrow", "Right")
AddAssetInput("Walk Icon", "Walk")
AddAssetInput("Speed Icon", "Speed")
AddAssetInput("Page Icon", "Page")
AddAssetInput("Reload Icon", "Reload")
AddAssetInput("Favorite (Star)", "Favorite")
AddAssetInput("Not Favorite", "NotFavorite")

State.exitCustomAnimationEditor = function()
    if not State.customAnimationEditorActive then return end
    State.customAnimationEditorActive = false
    State.customAnimationEditingKey = nil
    State.customAnimationEditingName = nil

    for _, conn in pairs(State.CustomAnimEditorConnections or {}) do
        pcall(function() conn:Disconnect() end)
    end
    State.CustomAnimEditorConnections = {}

    if State.CustomAnimOverlay and State.CustomAnimOverlay.Parent then 
        State.CustomAnimOverlay:Destroy() 
    end
    State.CustomAnimOverlay = nil

    if State.CustomAnimForceVisibleConn then 
        State.CustomAnimForceVisibleConn:Disconnect()
        State.CustomAnimForceVisibleConn = nil 
    end

    if UI.Search then UI.Search.TextEditable = true; UI.Search.Active = true end
    if UI.SpeedBox then UI.SpeedBox.TextEditable = true; UI.SpeedBox.Active = true end
    if UI._2Routenumber then UI._2Routenumber.TextEditable = true; UI._2Routenumber.Active = true end
    
    pcall(function() game:GetService("GuiService"):SetEmotesMenuOpen(false) end)
    pcall(function() game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false end)

    local main = getSettingsMainFrame()
    if main then main.Visible = true end
    if syncToggleVisibility then syncToggleVisibility() end

    if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end

    if State.currentMode ~= "animation" then
        State.currentMode = "animation"
        State.suppressSearch = true
        if UI.Search then UI.Search.Text = State.animationSearchTerm end
        State.suppressSearch = false
        if State.animationSearchTerm ~= "" and searchAnimations then
            searchAnimations(State.animationSearchTerm)
        end
        State.currentPage = State.savedAnimPage
        State.totalPages = calculateTotalPages()
        updatePageDisplay()
        updateEmotes()
        if updateScriptPriorityOverlay then updateScriptPriorityOverlay() end
        State.animationMonitorToken = State.animationMonitorToken + 1
        local token = State.animationMonitorToken
        State.isMonitoringClicks = true
        if monitorAnimations then
            task.spawn(function() monitorAnimations(token) end)
        end
    end
end

State.enterCustomAnimationEditor = function(category, animName)
    if State.customAnimationEditorActive then return end
    if State.currentCustomAnimationName == "Default" then
        NERO_EMO_NOTIFY({ Title = "7yd7 | Error", Content = "Cannot edit Default Animation set. Create a new one!", Duration = 3 })
        return
    end

    State.customAnimationEditorActive = true
    State.customAnimationEditingKey = category
    State.customAnimationEditingName = animName
    
    if State.currentMode ~= "animation" then
        State.currentMode = "animation"
        State.suppressSearch = true
        if UI.Search then UI.Search.Text = State.animationSearchTerm end
        State.suppressSearch = false
        State.currentPage = State.savedAnimPage
        State.totalPages = calculateTotalPages()
        updatePageDisplay()
        updateEmotes()
        if updateScriptPriorityOverlay then updateScriptPriorityOverlay() end
        State.animationMonitorToken = State.animationMonitorToken + 1
        local token = State.animationMonitorToken
        State.isMonitoringClicks = true
        if monitorAnimations then
            task.spawn(function()
                monitorAnimations(token)
            end)
        end
        
        local beforeVersion = State.animationCacheVersion
        task.spawn(function()
            if fetchAllAnimations then
                fetchAllAnimations()
            else
                return
            end
            if State.currentMode ~= "animation" then return end
            if State.animationCacheVersion ~= beforeVersion then
                State.suppressSearch = true
                if UI.Search then UI.Search.Text = State.animationSearchTerm end
                State.suppressSearch = false
                if State.animationSearchTerm ~= "" and searchAnimations then
                    searchAnimations(State.animationSearchTerm)
                end
                State.currentPage = State.savedAnimPage
                State.totalPages = calculateTotalPages()
                updatePageDisplay()
                updateEmotes()
                if updateScriptPriorityOverlay then updateScriptPriorityOverlay() end
            end
        end)
    end

    GuiService:SetEmotesMenuOpen(false)
    task.wait(0.15)

    local exists, emotesWheel = checkEmotesMenuExists()
    if not exists then State.customAnimationEditorActive = false; return end
    emotesWheel.Visible = true

    State.CustomAnimForceVisibleConn = NEMO_CONN(RunService.Heartbeat, function()
        if not State.customAnimationEditorActive then return end
        pcall(function()
            local _, ew = checkEmotesMenuExists()
            if ew then ew.Visible = true end
        end)
    end)

    local main = getSettingsMainFrame()
    if main then main.Visible = false end
    if syncToggleVisibility then syncToggleVisibility() end

    local overlay = Instance.new("Frame")
    overlay.Name = "CustomAnimOverlay"
    overlay.Parent = SettingsLib.UI
    overlay.BackgroundTransparency = 1
    overlay.Size = UDim2.fromScale(1, 1)
    overlay.ZIndex = 6000
    overlay.Active = false
    State.CustomAnimOverlay = overlay

    local bc = Instance.new("Frame")
    bc.Parent = overlay
    bc.BackgroundTransparency = 1
    bc.AnchorPoint = Vector2.new(1, 0)
    bc.Position = UDim2.new(1, -10, 0, 10)
    bc.Size = UDim2.fromOffset(42, 42)
    bc.ZIndex = 6000

    local backBtn = Instance.new("ImageButton")
    backBtn.Name = "CustomAnimBackBtn"
    backBtn.Size = UDim2.fromOffset(42, 42)
    backBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    backBtn.BackgroundTransparency = 0.4
    backBtn.Image = "rbxassetid://79024388644722"
    backBtn.ZIndex = 6001
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = backBtn
    
    backBtn.Parent = bc
    
    State.CustomAnimEditorConnections = State.CustomAnimEditorConnections or {}
    table.insert(State.CustomAnimEditorConnections, backBtn.MouseButton1Click:Connect(function()
        State.exitCustomAnimationEditor()
    end))

    if UI._2Routenumber then UI._2Routenumber.TextEditable = false; UI._2Routenumber.Active = false; pcall(function() UI._2Routenumber:ReleaseFocus() end) end

    NERO_EMO_NOTIFY({ Title = "7yd7 | Animation Editor", Content = "🖱️ Select an animation from the wheel to set for " .. animName, Duration = 5 })
end

State.CustomAnimTab = SettingsLib.CreateTab("Animation", 4)
State.CustomAnimDropdown = SettingsLib.AddDropdown(State.CustomAnimTab, "Select Animation", State.CustomAnimations.Order, State.currentCustomAnimationName, function(v)
    State.currentCustomAnimationName = v
    State.CustomAnimations.Selected = v
    State.SaveCustomAnimations(State.CustomAnimations)
    if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
    if State.ApplyCustomAnimIconUI then State.ApplyCustomAnimIconUI() end
    if refreshCustomAnimationState then refreshCustomAnimationState(false) end
end)
if State.CustomAnimDropdown and State.CustomAnimDropdown.Button and State.CustomAnimDropdown.Button.Parent and State.CustomAnimDropdown.Button.Parent.Parent then
   State.CustomAnimDropdown.Button.Parent.Parent.LayoutOrder = 0
end

local CustomAnimBtnItem = SettingsLib.AddItem(State.CustomAnimTab, "Animation Management", "Manage your animations")
CustomAnimBtnItem.LayoutOrder = 1 
CustomAnimBtnItem.BackgroundColor3 = Color3.fromRGB(35, 38, 42)
CustomAnimBtnItem.Size = UDim2.new(0.95, 0, 0, 70) 
for _, v in pairs(CustomAnimBtnItem:GetChildren()) do if v.Name == "Title" or v.Name == "Desc" then v:Destroy() end end

local CustomAnimMgtContainer = Instance.new("Frame")
CustomAnimMgtContainer.Parent = CustomAnimBtnItem
CustomAnimMgtContainer.BackgroundTransparency = 1
CustomAnimMgtContainer.Size = UDim2.new(1, 0, 1, 0)

local CustomAnimLayout = Instance.new("UIListLayout")
CustomAnimLayout.FillDirection = Enum.FillDirection.Horizontal
CustomAnimLayout.Padding = UDim.new(0, 15)
CustomAnimLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
CustomAnimLayout.VerticalAlignment = Enum.VerticalAlignment.Center
CustomAnimLayout.Parent = CustomAnimMgtContainer

function NormalizeCustomAnimationData(animData)
    local defaultAnim = {
        idle = { Animation1 = 0, Animation2 = 0 },
        walk = { WalkAnim = 0 },
        run = { RunAnim = 0 },
        jump = { JumpAnim = 0 },
        fall = { FallAnim = 0 },
        swimidle = { SwimIdle = 0 },
        swim = { Swim = 0 },
        __meta = { IconImage = DEFAULT_IDLE_ICON_ID, IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) }
    }
    
    local result = { Sets = { Default = DeepCopy(defaultAnim) }, Order = {"Default"}, Selected = "Default" }
    if type(animData) ~= "table" then return result end
    
    local setsTable = animData.Sets or animData
    if type(setsTable) == "table" then
        for name, data in pairs(setsTable) do
            if type(data) == "table" then
                if name == "Default" then
                    result.Sets.Default = data
                else
                    result.Sets[name] = data
                end
                data.__meta = data.__meta or {}
                if data.__meta.IconImage == nil then data.__meta.IconImage = DEFAULT_IDLE_ICON_ID end
                if data.__meta.IconColor == nil then data.__meta.IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) end
            end
        end
    end
    
    local order = animData.Order
    if type(order) == "table" then
        for _, name in ipairs(order) do
            if name ~= "Default" and result.Sets[name] then
                table.insert(result.Order, name)
            end
        end
    else
        for name, _ in pairs(result.Sets) do
            if name ~= "Default" then table.insert(result.Order, name) end
        end
    end
    
    local selected = animData.Selected
    if type(selected) == "string" and result.Sets[selected] then
        result.Selected = selected
    end
    
    return result
end

function MakeUniqueSetName(baseSets, desiredName)
    if not baseSets[desiredName] then return desiredName end
    local i = 2
    local candidate = desiredName .. " (Imported)"
    if not baseSets[candidate] then return candidate end
    while true do
        candidate = desiredName .. " (Imported " .. i .. ")"
        if not baseSets[candidate] then return candidate end
        i = i + 1
    end
end

SettingsLib.AddIconButton(CustomAnimMgtContainer, "108445456753346", function()
    local popup, content = CreatePopup("Create Animation")
    local In = CreateInput(content, "Animation Name...")
    
    local Save = CreateButton(content, "SAVE", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Cancel.TextColor3 = Color3.new(1,1,1)

    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not State.CustomAnimations.Sets[In.Text] then
            local defaultAnim = {
                idle = { Animation1 = 0, Animation2 = 0 },
                walk = { WalkAnim = 0 },
                run = { RunAnim = 0 },
                jump = { JumpAnim = 0 },
                fall = { FallAnim = 0 },
                swimidle = { SwimIdle = 0 },
                swim = { Swim = 0 },
                __meta = { IconImage = DEFAULT_IDLE_ICON_ID, IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) }
            }
            State.CustomAnimations.Sets[In.Text] = defaultAnim
            table.insert(State.CustomAnimations.Order, In.Text)
            
            table.sort(State.CustomAnimations.Order, function(a, b)
                if a == "Default" then return true end
                if b == "Default" then return false end
                return a:lower() < b:lower()
            end)
            
            State.currentCustomAnimationName = In.Text
            State.CustomAnimations.Selected = In.Text
            State.SaveCustomAnimations(State.CustomAnimations)
            if State.CustomAnimDropdown then
                State.CustomAnimDropdown.Refresh(State.CustomAnimations.Order)
                State.CustomAnimDropdown.Button.Text = State.currentCustomAnimationName .. "  ▼"
            end
            if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
            if State.ApplyCustomAnimIconUI then State.ApplyCustomAnimIconUI() end
            if refreshCustomAnimationState then refreshCustomAnimationState(false) end
            popup:Destroy()
        end
    end)
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(CustomAnimMgtContainer, "71829270056766", function()
    if State.currentCustomAnimationName ~= "Default" then
        local idx = table.find(State.CustomAnimations.Order, State.currentCustomAnimationName)
        if idx then table.remove(State.CustomAnimations.Order, idx) end
        
        State.CustomAnimations.Sets[State.currentCustomAnimationName] = nil
        State.currentCustomAnimationName = "Default"
        State.CustomAnimations.Selected = "Default"
        State.SaveCustomAnimations(State.CustomAnimations)
        if State.CustomAnimDropdown then
            State.CustomAnimDropdown.Refresh(State.CustomAnimations.Order)
            State.CustomAnimDropdown.Button.Text = "Default  ▼"
        end
        if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
        if State.ApplyCustomAnimIconUI then State.ApplyCustomAnimIconUI() end
        if refreshCustomAnimationState then refreshCustomAnimationState(false) end
    end
end)

SettingsLib.AddIconButton(CustomAnimMgtContainer, "117761881427472", function()
    if State.currentCustomAnimationName == "Default" then return end
    
    local popup, content = CreatePopup("Rename Animation")
    local In = CreateInput(content, "New Name...", State.currentCustomAnimationName)
    
    local Save = CreateButton(content, "RENAME", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Cancel.TextColor3 = Color3.new(1,1,1)

    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not State.CustomAnimations.Sets[In.Text] then
            local idx = table.find(State.CustomAnimations.Order, State.currentCustomAnimationName)
            if idx then State.CustomAnimations.Order[idx] = In.Text end
            
            State.CustomAnimations.Sets[In.Text] = State.CustomAnimations.Sets[State.currentCustomAnimationName]
            State.CustomAnimations.Sets[State.currentCustomAnimationName] = nil
            State.currentCustomAnimationName = In.Text
            State.CustomAnimations.Selected = In.Text
            State.SaveCustomAnimations(State.CustomAnimations)
            if State.CustomAnimDropdown then
                State.CustomAnimDropdown.Refresh(State.CustomAnimations.Order)
                State.CustomAnimDropdown.Button.Text = State.currentCustomAnimationName .. "  ▼"
            end
            if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
            if State.ApplyCustomAnimIconUI then State.ApplyCustomAnimIconUI() end
            if refreshCustomAnimationState then refreshCustomAnimationState(false) end
            popup:Destroy()
        end
    end)
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(CustomAnimMgtContainer, "107588515524752", function()
    local currentSet = State.CustomAnimations.Sets[State.currentCustomAnimationName]
    local data = {
        Type = "CustomAnimationSet",
        Name = State.currentCustomAnimationName,
        Data = currentSet
    }
    local json = HttpService:JSONEncode(data)
    
    local popup, content = CreatePopup("Export Animations", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "", json, true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    box.TextEditable = false
    
    local copy = CreateButton(content, "COPY TO CLIPBOARD", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))
    copy.MouseButton1Click:Connect(function()
        setclipboard(json)
        copy.Text = "COPIED!"
        task.delay(1, function() copy.Text = "COPY TO CLIPBOARD" end)
    end)
    
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "X"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(CustomAnimMgtContainer, "78317476576895", function()
    local popup, content = CreatePopup("Import Animations", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "Paste Animation JSON here...", "", true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    
    local imp = CreateButton(content, "IMPORT DATA", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))
    imp.MouseButton1Click:Connect(function()
        local s, d = pcall(function() return HttpService:JSONDecode(box.Text) end)
        if s and type(d) == "table" then
            if d.Type and d.Type ~= "CustomAnimationSet" then
                NERO_EMO_NOTIFY({ Title = "Error", Content = "Backup type mismatch!", Duration = 3 })
                return
            end
            if type(d.Data) ~= "table" then
                NERO_EMO_NOTIFY({ Title = "Error", Content = "Invalid JSON", Duration = 3 })
                return
            end
            State.CustomAnimations = NormalizeCustomAnimationData(State.CustomAnimations)
            local sourceName = d.Name or "Imported"
            local targetName = MakeUniqueSetName(State.CustomAnimations.Sets, sourceName)
            local imported = d.Data
            imported.__meta = imported.__meta or {}
            if imported.__meta.IconImage == nil then imported.__meta.IconImage = DEFAULT_IDLE_ICON_ID end
            if imported.__meta.IconColor == nil then imported.__meta.IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) end
            State.CustomAnimations.Sets[targetName] = imported
            table.insert(State.CustomAnimations.Order, targetName)
            State.currentCustomAnimationName = targetName
            State.CustomAnimations.Selected = targetName
            
            State.SaveCustomAnimations(State.CustomAnimations)
            if State.CustomAnimDropdown then
                State.CustomAnimDropdown.Refresh(State.CustomAnimations.Order)
                State.CustomAnimDropdown.Button.Text = State.currentCustomAnimationName .. "  ▼"
            end
            if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
            if State.ApplyCustomAnimIconUI then State.ApplyCustomAnimIconUI() end
            if refreshCustomAnimationState then refreshCustomAnimationState(false) end
            popup:Destroy()
            NERO_EMO_NOTIFY({ Title = "7yd7 | Animation", Content = "✅ Imported custom animations", Duration = 3 })
        else
            NERO_EMO_NOTIFY({ Title = "Error", Content = "Invalid JSON", Duration = 3 })
        end
    end)
    
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "x"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

function GetCurrentCustomAnimMeta()
    local set = State.CustomAnimations.Sets[State.currentCustomAnimationName]
    if not set then return nil end
    set.__meta = set.__meta or {}
    if set.__meta.IconImage == nil then set.__meta.IconImage = DEFAULT_IDLE_ICON_ID end
    if set.__meta.IconColor == nil then set.__meta.IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR) end
    return set.__meta
end

State.ApplyCustomAnimIconUI = function()
    if not State.CustomAnimIconControl or not State.CustomAnimIconControl.SetValue then return end
    local meta = GetCurrentCustomAnimMeta()
    if not meta then return end
    State.CustomAnimIconControl.SetValue(meta.IconImage or DEFAULT_IDLE_ICON_ID, TableToColor(meta.IconColor or ColorToTable(DEFAULT_IDLE_ICON_COLOR)))
end

do
    local meta = GetCurrentCustomAnimMeta() or {}
    local currentImage = meta.IconImage or DEFAULT_IDLE_ICON_ID
    local currentColor = TableToColor(meta.IconColor or ColorToTable(DEFAULT_IDLE_ICON_COLOR))
    State.CustomAnimIconControl = SettingsLib.AddAssetColor(State.CustomAnimTab, "Icon", "Asset ID or URL...", currentImage, currentColor, function(text, color)
        local set = State.CustomAnimations.Sets[State.currentCustomAnimationName]
        if not set then return end
        set.__meta = set.__meta or {}
        set.__meta.IconImage = text
        set.__meta.IconColor = ColorToTable(color)
        State.SaveCustomAnimations(State.CustomAnimations)
        if refreshCustomAnimationState then refreshCustomAnimationState(false) end
    end)
    if State.CustomAnimIconControl and State.CustomAnimIconControl.Item then
        State.CustomAnimIconControl.Item.LayoutOrder = 1.5
    end
    
    local resetBtn = SettingsLib:Create("ImageButton", {
        Parent = State.CustomAnimIconControl.Item,
        BackgroundTransparency = 1,
        Position = UDim2.new(1, -120, 0.5, -10),
        Size = UDim2.fromOffset(20, 20),
        Image = "rbxassetid://127493377027615",
        ScaleType = Enum.ScaleType.Fit,
        ZIndex = 10
    })
    resetBtn.MouseButton1Click:Connect(function()
        local set = State.CustomAnimations.Sets[State.currentCustomAnimationName]
        if not set then return end
        set.__meta = set.__meta or {}
        set.__meta.IconImage = DEFAULT_IDLE_ICON_ID
        set.__meta.IconColor = ColorToTable(DEFAULT_IDLE_ICON_COLOR)
        State.SaveCustomAnimations(State.CustomAnimations)
        if State.CustomAnimIconControl and State.CustomAnimIconControl.SetValue then
            State.CustomAnimIconControl.SetValue(DEFAULT_IDLE_ICON_ID, DEFAULT_IDLE_ICON_COLOR)
        end
        if refreshCustomAnimationState then refreshCustomAnimationState(false) end
    end)
end

State.CustomAnimUIElems = {}
function CreateAnimSetUI(folder, cat, name)
    local item = SettingsLib.AddItem(folder, cat .. " - " .. name, "Current ID: 0")
    
    local resetBtn = SettingsLib:Create("ImageButton", {
        Parent = item,
        BackgroundTransparency = 1,
        Position = UDim2.new(1, -70, 0.5, -10),
        Size = UDim2.fromOffset(20, 20),
        Image = "rbxassetid://127493377027615",
        ScaleType = Enum.ScaleType.Fit,
        ZIndex = 10
    })
    
    local editBtn = SettingsLib:Create("ImageButton", {
        Parent = item,
        BackgroundTransparency = 1,
        Position = UDim2.new(1, -40, 0.5, -10),
        Size = UDim2.fromOffset(20, 20),
        Image = "rbxassetid://117761881427472",
        ScaleType = Enum.ScaleType.Fit,
        ZIndex = 10
    })
    
    resetBtn.MouseButton1Click:Connect(function()
        if State.currentCustomAnimationName == "Default" then return end
        if State.CustomAnimations.Sets[State.currentCustomAnimationName] then
            if not State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] then
                State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] = {}
            end
            State.CustomAnimations.Sets[State.currentCustomAnimationName][cat][name] = 0
            State.SaveCustomAnimations(State.CustomAnimations)
            if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
            if refreshCustomAnimationState then refreshCustomAnimationState(true) end
        end
    end)
    
    editBtn.MouseButton1Click:Connect(function()
        State.enterCustomAnimationEditor(cat, name)
    end)
    
    table.insert(State.CustomAnimUIElems, { item = item, cat = cat, name = name })
end

State.CustomAnimFolders = {}
State.CustomAnimFolders.Idle = SettingsLib.AddFolder(State.CustomAnimTab, "Idle Animations")
State.CustomAnimFolders.Idle.Parent.LayoutOrder = 2
CreateAnimSetUI(State.CustomAnimFolders.Idle, "idle", "Animation1")
CreateAnimSetUI(State.CustomAnimFolders.Idle, "idle", "Animation2")

State.CustomAnimFolders.Movement = SettingsLib.AddFolder(State.CustomAnimTab, "Movement Animations")
State.CustomAnimFolders.Movement.Parent.LayoutOrder = 3
CreateAnimSetUI(State.CustomAnimFolders.Movement, "walk", "WalkAnim")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "run", "RunAnim")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "jump", "JumpAnim")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "fall", "FallAnim")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "climb", "ClimbAnim")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "swimidle", "SwimIdle")
CreateAnimSetUI(State.CustomAnimFolders.Movement, "swim", "Swim")

State.RefreshCustomAnimUI = function()
    local set = State.CustomAnimations.Sets[State.currentCustomAnimationName]
    if not set then return end
    
    for _, elem in pairs(State.CustomAnimUIElems) do
        local desc = elem.item:FindFirstChild("Desc")
        if desc then
            local val = set[elem.cat] and set[elem.cat][elem.name] or 0
            desc.Text = "Current ID: " .. tostring(val)
        end
    end
end
State.RefreshCustomAnimUI()

State.PageTab = SettingsLib.CreateTab("Page", 5)

function GetEmotePageNames()
    return State.EmotePages.Order
end

SettingsLib.AddItem(State.PageTab, "Page Profiles", "Pages allow you to save different favorite sets. Switch pages to quickly change your favorite wheel loadout.")

SettingsLib.AddItem(State.PageTab, "Emote Profiles", "Manage your favorite emote profiles")

State.PageDropdown = SettingsLib.AddDropdown(State.PageTab, "Select Emote Page", GetEmotePageNames(), State.currentEmotePageName, function(v)
    SwitchEmotePage(v)
    State.SaveEmotePages(State.EmotePages)
end)

local EmotePageMgtItem = SettingsLib.AddItem(State.PageTab, "Emote Page Management", " ")
EmotePageMgtItem.BackgroundColor3 = Color3.fromRGB(35, 38, 42)
EmotePageMgtItem.Size = UDim2.new(0.95, 0, 0, 70)
for _, v in pairs(EmotePageMgtItem:GetChildren()) do if v.Name == "Title" or v.Name == "Desc" then v:Destroy() end end

local EmotePageMgtContainer = Instance.new("Frame")
EmotePageMgtContainer.Parent = EmotePageMgtItem
EmotePageMgtContainer.BackgroundTransparency = 1
EmotePageMgtContainer.Size = UDim2.new(1, 0, 1, 0)

local EmotePageLayout = Instance.new("UIListLayout")
EmotePageLayout.FillDirection = Enum.FillDirection.Horizontal
EmotePageLayout.Padding = UDim.new(0, 15)
EmotePageLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
EmotePageLayout.VerticalAlignment = Enum.VerticalAlignment.Center
EmotePageLayout.Parent = EmotePageMgtContainer

SettingsLib.AddIconButton(EmotePageMgtContainer, "108445456753346", function()
    local popup, content = CreatePopup("Create Emote Page")
    local In = CreateInput(content, "Page Name...")
    local Save = CreateButton(content, "SAVE", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not State.EmotePages.Sets[In.Text] then
            State.EmotePages.Sets[In.Text] = {}
            table.insert(State.EmotePages.Order, In.Text)
            table.sort(State.EmotePages.Order, function(a, b)
                if a == "Default" then return true end
                if b == "Default" then return false end
                return a:lower() < b:lower()
            end)
            State.SaveEmotePages(State.EmotePages)
            if State.PageDropdown then State.PageDropdown.Refresh(GetEmotePageNames()) end
            SwitchEmotePage(In.Text)
            if State.PageDropdown then State.PageDropdown.Button.Text = State.currentEmotePageName .. "  ▼" end
            popup:Destroy()
        end
    end)
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(EmotePageMgtContainer, "71829270056766", function()
    if State.currentEmotePageName ~= "Default" then
        local idx = table.find(State.EmotePages.Order, State.currentEmotePageName)
        if idx then table.remove(State.EmotePages.Order, idx) end
        State.EmotePages.Sets[State.currentEmotePageName] = nil
        State.currentEmotePageName = "Default"
        State.EmotePages.Selected = "Default"
        State.SaveEmotePages(State.EmotePages)
        if State.PageDropdown then
            State.PageDropdown.Refresh(GetEmotePageNames())
            State.PageDropdown.Button.Text = "Default  ▼"
        end
        SwitchEmotePage("Default")
    end
end)

SettingsLib.AddIconButton(EmotePageMgtContainer, "117761881427472", function()
    if State.currentEmotePageName == "Default" then return end
    local popup, content = CreatePopup("Rename Emote Page")
    local In = CreateInput(content, "New Name...", State.currentEmotePageName)
    local Save = CreateButton(content, "RENAME", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.6, 0))
    local Cancel = CreateButton(content, "CANCEL", Color3.fromRGB(50, 50, 50), UDim2.new(0.55, 0, 0.6, 0))
    Save.MouseButton1Click:Connect(function()
        if In.Text ~= "" and not State.EmotePages.Sets[In.Text] then
            local idx = table.find(State.EmotePages.Order, State.currentEmotePageName)
            if idx then State.EmotePages.Order[idx] = In.Text end
            State.EmotePages.Sets[In.Text] = State.EmotePages.Sets[State.currentEmotePageName]
            State.EmotePages.Sets[State.currentEmotePageName] = nil
            State.currentEmotePageName = In.Text
            State.EmotePages.Selected = In.Text
            State.SaveEmotePages(State.EmotePages)
            if State.PageDropdown then
                State.PageDropdown.Refresh(GetEmotePageNames())
                State.PageDropdown.Button.Text = State.currentEmotePageName .. "  ▼"
            end
            popup:Destroy()
        end
    end)
    Cancel.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(EmotePageMgtContainer, "107588515524752", function() 
    local currentSet = State.EmotePages.Sets[State.currentEmotePageName]
    local data = { Type = "EmotePageSet", Name = State.currentEmotePageName, Data = currentSet }
    local json = HttpService:JSONEncode(data)
    local popup, content = CreatePopup("Export Emote Page", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "", json, true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    box.TextEditable = false
    local copy = CreateButton(content, "COPY TO CLIPBOARD", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))
    copy.MouseButton1Click:Connect(function()
        setclipboard(json)
        copy.Text = "COPIED!"
        task.delay(1, function() copy.Text = "COPY TO CLIPBOARD" end)
    end)
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "×"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddIconButton(EmotePageMgtContainer, "78317476576895", function() 
    local popup, content = CreatePopup("Import Emote Page", UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "Paste Page JSON here...", "", true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    local imp = CreateButton(content, "IMPORT DATA", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))
    imp.MouseButton1Click:Connect(function()
        local s, d = pcall(function() return HttpService:JSONDecode(box.Text) end)
        if s and type(d) == "table" and d.Type == "EmotePageSet" and type(d.Data) == "table" then
            local targetName = MakeUniqueSetName(State.EmotePages.Sets, d.Name or "Imported")
            State.EmotePages.Sets[targetName] = d.Data
            table.insert(State.EmotePages.Order, targetName)
            State.currentEmotePageName = targetName
            State.EmotePages.Selected = targetName
            State.SaveEmotePages(State.EmotePages)
            if State.PageDropdown then
                State.PageDropdown.Refresh(GetEmotePageNames())
                State.PageDropdown.Button.Text = State.currentEmotePageName .. "  ▼"
            end
            SwitchEmotePage(targetName)
            popup:Destroy()
            NERO_EMO_NOTIFY({ Title = "7yd7 | Page", Content = "✅ Imported Emote page", Duration = 3 })
        else
            NERO_EMO_NOTIFY({ Title = "Error", Content = "Invalid Emote Page JSON", Duration = 3 })
        end
    end)
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "×"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end)

SettingsLib.AddItem(State.PageTab, "Animation Profiles", "Manage your favorite animation profiles")


local BackupTab = SettingsLib.CreateTab("Backup", 6)

local BackupDesc = SettingsLib.AddItem(BackupTab, "What's included in a backup?", " ")
BackupDesc.LayoutOrder = 1
BackupDesc.Size = UDim2.new(0.95, 0, 0, 110)
for _, v in pairs(BackupDesc:GetChildren()) do if v.Name == "Title" or v.Name == "Desc" then v:Destroy() end end
BackupDesc.BackgroundTransparency = 0
BackupDesc.BackgroundColor3 = Color3.fromRGB(35, 38, 42)

local BackupTitle = Instance.new("TextLabel")
BackupTitle.Parent = BackupDesc
BackupTitle.BackgroundTransparency = 1
BackupTitle.Position = UDim2.new(0, 12, 0, 6)
BackupTitle.Size = UDim2.new(1, -24, 0, 18)
BackupTitle.Font = Enum.Font.GothamBold
BackupTitle.Text = "What's included in a backup?"
BackupTitle.TextColor3 = Color3.fromRGB(200, 200, 200)
BackupTitle.TextSize = 12
BackupTitle.TextXAlignment = Enum.TextXAlignment.Left

local DescList = Instance.new("Frame")
DescList.Parent = BackupDesc
DescList.BackgroundTransparency = 1
DescList.Position = UDim2.new(0, 12, 0, 28)
DescList.Size = UDim2.new(1, -24, 1, -28)

local LayoutDesc = Instance.new("UIListLayout")
LayoutDesc.Parent = DescList
LayoutDesc.Padding = UDim.new(0, 4)

function MakeDescLine(text)
    local lbl = Instance.new("TextLabel")
    lbl.Parent = DescList
    lbl.BackgroundTransparency = 1
    lbl.Size = UDim2.new(1, 0, 0, 15)
    lbl.AutomaticSize = Enum.AutomaticSize.Y
    lbl.TextWrapped = true
    lbl.Font = Enum.Font.Gotham
    lbl.Text = text
    lbl.TextColor3 = Color3.fromRGB(150, 150, 150)
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.RichText = true
end

MakeDescLine("<b>• Theme:</b> Saves custom themes")
MakeDescLine("<b>• Settings:</b> Saves HUD layout & values")
MakeDescLine("<b>• Favorite:</b> Saves favorite emotes/anims")
MakeDescLine("<b>• All:</b> Includes everything above")

local ExportItem = SettingsLib.AddItem(BackupTab, "Export Settings", "Save current settings to a file for sharing or later import.")
ExportItem.LayoutOrder = 2

local ExportBtnContainer = Instance.new("Frame")
ExportBtnContainer.Parent = ExportItem
ExportBtnContainer.BackgroundTransparency = 1
ExportBtnContainer.Size = UDim2.new(1, -24, 0, 60)

local expDesc = ExportItem:FindFirstChild("Desc")
if expDesc then
    expDesc.Size = UDim2.new(1, -24, 0, 0)
    local function updateExpPos()
        ExportBtnContainer.Position = UDim2.new(0, 12, 0, expDesc.Position.Y.Offset + expDesc.AbsoluteSize.Y + 12)
    end
    expDesc:GetPropertyChangedSignal("AbsoluteSize"):Connect(updateExpPos)
    updateExpPos()
else
    ExportBtnContainer.Position = UDim2.new(0, 12, 0, 32)
end

local ExportLayout = Instance.new("UIGridLayout")
ExportLayout.CellSize = UDim2.new(0.48, 0, 0, 26)
ExportLayout.CellPadding = UDim2.new(0.04, 0, 0, 8)
ExportLayout.SortOrder = Enum.SortOrder.LayoutOrder
ExportLayout.Parent = ExportBtnContainer

function CreateExportBtn(text, color, order)
    local btn = Instance.new("TextButton")
    btn.LayoutOrder = order
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextColor3 = Color3.new(1,1,1)
    btn.TextSize = 11
    btn.Parent = ExportBtnContainer
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = btn
    
    return btn
end

local btnColors = {
    dark = Color3.fromRGB(45, 48, 52),
    blue = Color3.fromRGB(88, 101, 242)
}

local BtnExportAll = CreateExportBtn("Export All Settings", btnColors.dark, 1)
local BtnExportThemes = CreateExportBtn("Export Themes", btnColors.blue, 2)
local BtnExportSettings = CreateExportBtn("Export Settings", btnColors.blue, 3)
local BtnExportFavorites = CreateExportBtn("Export Favorites", btnColors.blue, 4)

function GetFavoritesData()
    local favAnimsStr = "{}"
    if isfile and isfile(State.favoriteAnimationsFileName) then
        favAnimsStr = readfile(State.favoriteAnimationsFileName)
    end
    return {
        EmotePages = State.EmotePages,
        Animations = HttpService:JSONDecode(favAnimsStr) or {}
    }
end

BtnExportAll.MouseButton1Click:Connect(function()
    local data = {
        Type = "All",
        Themes = LoadThemes(),
        Settings = Config,
        Favorites = GetFavoritesData()
    }
    setclipboard(HttpService:JSONEncode(data))
    BtnExportAll.Text = "Copied!"
    task.delay(1, function() BtnExportAll.Text = "Export All Settings" end)
end)

BtnExportThemes.MouseButton1Click:Connect(function()
    local data = {
        Type = "Themes",
        Themes = LoadThemes()
    }
    setclipboard(HttpService:JSONEncode(data))
    BtnExportThemes.Text = "Copied!"
    task.delay(1, function() BtnExportThemes.Text = "Export Themes" end)
end)

BtnExportSettings.MouseButton1Click:Connect(function()
    local data = {
        Type = "Settings",
        Settings = Config
    }
    setclipboard(HttpService:JSONEncode(data))
    BtnExportSettings.Text = "Copied!"
    task.delay(1, function() BtnExportSettings.Text = "Export Settings" end)
end)

BtnExportFavorites.MouseButton1Click:Connect(function()
    local data = {
        Type = "Favorites",
        Favorites = GetFavoritesData()
    }
    setclipboard(HttpService:JSONEncode(data))
    BtnExportFavorites.Text = "Copied!"
    task.delay(1, function() BtnExportFavorites.Text = "Export Favorites" end)
end)


local ImportItem = SettingsLib.AddItem(BackupTab, "Import Settings", "Select a backup file to restore your configuration and overwrite current settings.")
ImportItem.LayoutOrder = 3

local ImportBtnContainer = Instance.new("Frame")
ImportBtnContainer.Parent = ImportItem
ImportBtnContainer.BackgroundTransparency = 1
ImportBtnContainer.Size = UDim2.new(1, -24, 0, 60)

local impDesc = ImportItem:FindFirstChild("Desc")
if impDesc then
    impDesc.Size = UDim2.new(1, -24, 0, 0)
    local function updateImpPos()
        ImportBtnContainer.Position = UDim2.new(0, 12, 0, impDesc.Position.Y.Offset + impDesc.AbsoluteSize.Y + 12)
    end
    impDesc:GetPropertyChangedSignal("AbsoluteSize"):Connect(updateImpPos)
    updateImpPos()
else
    ImportBtnContainer.Position = UDim2.new(0, 12, 0, 32)
end

local ImportLayout = Instance.new("UIGridLayout")
ImportLayout.CellSize = UDim2.new(0.48, 0, 0, 26)
ImportLayout.CellPadding = UDim2.new(0.04, 0, 0, 8)
ImportLayout.SortOrder = Enum.SortOrder.LayoutOrder
ImportLayout.Parent = ImportBtnContainer

function CreateImportBtn(text, color, order)
    local btn = Instance.new("TextButton")
    btn.LayoutOrder = order
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextColor3 = Color3.new(1,1,1)
    btn.TextSize = 11
    btn.Parent = ImportBtnContainer
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = btn
    
    return btn
end

local BtnImportAll = CreateImportBtn("Import All Settings", btnColors.dark, 1)
local BtnImportThemes = CreateImportBtn("Import Themes", btnColors.blue, 2)
local BtnImportSettings = CreateImportBtn("Import Settings", btnColors.blue, 3)
local BtnImportFavorites = CreateImportBtn("Import Favorites", btnColors.blue, 4)

function HandleImportPrompt(typeStr)
    local popup, content = CreatePopup("Import " .. typeStr, UDim2.fromOffset(320, 240))
    local box = CreateInput(content, "Paste Backup JSON here...", "", true)
    box.Size = UDim2.new(0.9, 0, 0, 130)
    
    local imp = CreateButton(content, "IMPORT DATA", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))

    imp.MouseButton1Click:Connect(function()
        local s, d = pcall(function() return HttpService:JSONDecode(box.Text) end)
        if s and type(d) == "table" and d.Type then
            if typeStr ~= "All" and d.Type ~= "All" and typeStr ~= d.Type then
                 NERO_EMO_NOTIFY({Title = "Error", Content = "Backup type mismatch!", Duration = 3})
                 return
            end
            
            if d.Themes and (typeStr == "All" or typeStr == "Themes") then
                themes = d.Themes
                currentThemeName = themes.Selected or Config.SelectedTheme or "Default"
                SaveThemesImplementation(themes)
                themeDropdown.Refresh(GetNames())
                if themeDropdown and themeDropdown.Button then
                    themeDropdown.Button.Text = currentThemeName .. "  ▼"
                end
                local themeToApply = themes[currentThemeName] or themes["Default"]
                if themeToApply then
                    State.isApplyingTheme = false
                    ApplyTheme(themeToApply)
                else
                    warn("7yd7 | Missing Default theme during import fallback")
                end
            end
            if d.Settings and (typeStr == "All" or typeStr == "Settings") then
                for k, v in pairs(d.Settings) do Config[k] = v end
                SaveConfig()
                ApplyUIVisibility()
                if applySavedPositions then applySavedPositions() end
                if State.RefreshSettingsUI then State.RefreshSettingsUI() end
            end
            if (d.Favorites or d.EmotePages) and (typeStr == "All" or typeStr == "Favorites") then
                local emotesData = d.EmotePages
                if not emotesData and type(d.Favorites) == "table" then
                    emotesData = d.Favorites.EmotePages or d.Favorites.Emotes
                end
                if emotesData then
                    if emotesData.Sets then
                        State.EmotePages = emotesData
                    else
                        State.EmotePages.Sets.Default = emotesData
                    end
                    State.SaveEmotePages(State.EmotePages)
                    local targetPage = State.EmotePages.Selected
                    if not State.EmotePages.Sets[targetPage] then targetPage = "Default" end
                    SwitchEmotePage(targetPage)
                end
                
                if d.Favorites and d.Favorites.Animations then
                     State.favoriteAnimations = d.Favorites.Animations
                     writefile(State.favoriteAnimationsFileName, HttpService:JSONEncode(d.Favorites.Animations))
                     State.favoriteSetVersion = State.favoriteSetVersion + 1
                end
                if State.RefreshUI then State.RefreshUI() end
            end
            
            NERO_EMO_NOTIFY({Title = "Success", Content = "Data imported successfully!", Duration = 3})
            popup:Destroy()
        else
            NERO_EMO_NOTIFY({Title = "Error", Content = "Invalid Backup JSON Format!", Duration = 3})
        end
    end)
    
    local close = Instance.new("TextButton")
    close.Size = UDim2.fromOffset(24, 24)
    close.Position = UDim2.new(1, -30, 0, 5)
    close.Text = "×"
    close.Font = Enum.Font.GothamBold
    close.TextSize = 20
    close.BackgroundTransparency = 1
    close.TextColor3 = Color3.new(1,1,1)
    close.Parent = popup
    close.MouseButton1Click:Connect(function() popup:Destroy() end)
end

BtnImportAll.MouseButton1Click:Connect(function() HandleImportPrompt("All") end)
BtnImportThemes.MouseButton1Click:Connect(function() HandleImportPrompt("Themes") end)
BtnImportSettings.MouseButton1Click:Connect(function() HandleImportPrompt("Settings") end)
BtnImportFavorites.MouseButton1Click:Connect(function() HandleImportPrompt("Favorites") end)

NERO_EMO_NOTIFY({
    Title = '7yd7 | Emote',
    Content = '⚠️ Script loading...',
    Duration = 5
})

local Players = game:GetService("Players")
local player = Players.LocalPlayer
if not player then
    player = Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
end
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

getgenv().OwnedAuthenticEmotes = getgenv().OwnedAuthenticEmotes or {}
function gatherAuthenticEmotes(char)
    if not char then return end
    local hum = char:WaitForChild("Humanoid", 5)
    if not hum then return end
    local desc = hum:WaitForChild("HumanoidDescription", 5)
    if not desc then return end
    local allEmotes = desc:GetEmotes()
    local owned = {}
    
    for _, e in ipairs(desc:GetEquippedEmotes()) do
        local id = allEmotes[e.Name] and allEmotes[e.Name][1]
        if id then
            local idNum = tonumber((tostring(id):gsub("rbxassetid://", "")))
            if idNum then
                table.insert(owned, {
                    name = e.Name,
                    id = idNum
                })
            end
        end
    end
    if #owned > 0 then
        getgenv().OwnedAuthenticEmotes = owned
    end
end

task.spawn(function() gatherAuthenticEmotes(character) end)
NEMO_CONN(player.CharacterAdded, gatherAuthenticEmotes)

local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

NEMO_CONN(RunService.Heartbeat, function()
    local success, menu = pcall(function() return CoreGui.RobloxGui.EmotesMenu.Children end)
    if not (success and menu) then return end
    
    pcall(function()
        local wheelVisible = menu.Main.EmotesWheel.Visible
        if wheelVisible then
            State.lastWheelVisibleTime = tick()
        end
        ToggleContainer.Visible = wheelVisible
    end)

    local errorMsg = menu:FindFirstChild("ErrorMessage")

    if errorMsg and errorMsg.Visible then
        if player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.RigType == Enum.HumanoidRigType.R6 then
            errorMsg.ErrorText.Text = "Only r15 does not work r6"
        elseif tick() - State.lastRadialActionTime < 2 then
            errorMsg.Visible = false
        end
    end
end)


function ErrorMessage(text, duration)

    if State.currentTimer then
        task.cancel(State.currentTimer)
        State.currentTimer = nil
    end
    
    local errorMessage = CoreGui.RobloxGui.EmotesMenu.Children.ErrorMessage
    local errorText = errorMessage.ErrorText
    
    errorText.Text = text
    
    errorMessage.Visible = true
    
    State.currentTimer = task.delay(duration, function()
        errorMessage.Visible = false
        State.currentTimer = nil
    end)
end

function stopEmotes()
    for _, track in ipairs(humanoid:GetPlayingAnimationTracks()) do
        track:Stop()
    end
end

function getCharacterAndHumanoid()
    local character = player.Character
    if not character then
        return nil, nil
    end
    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid then
        return nil, nil
    end
    return character, humanoid
end

function urlToId(animationId)
    animationId = string.gsub(animationId, "http://www%.roblox%.com/asset/%?id=", "")
    animationId = string.gsub(animationId, "rbxassetid://", "")
    return animationId
end

function resolveEmoteToAnimationId(emoteId)
    local fallbackId = tonumber(emoteId)
    if not emoteId or emoteId == "" then return fallbackId end

    local objects
    local ok = false
    local idStr = tostring(emoteId)
    for _, url in ipairs({
        "rbxassetid://" .. idStr,
        "http://www.roblox.com/asset/?id=" .. idStr
    }) do
        ok, objects = pcall(function()
            return game:GetObjects(url)
        end)
        if ok and type(objects) == "table" and #objects > 0 then
            break
        end
    end
    if ok and type(objects) == "table" then
        local function findAnimId(obj)
            if obj:IsA("Animation") then
                local animId = tonumber(urlToId(obj.AnimationId))
                if animId and animId > 0 then
                    return animId
                end
            end
            for _, child in ipairs(obj:GetChildren()) do
                local found = findAnimId(child)
                if found then return found end
            end
            return nil
        end

        local rootObj = objects[1]
        if rootObj and rootObj.Parent == nil then
            pcall(function() rootObj.Parent = workspace end)
        end
        if rootObj then
            local foundRoot = findAnimId(rootObj)
            if foundRoot then
                pcall(function() rootObj:Destroy() end)
                return foundRoot
            end
        end
        for _, obj in ipairs(objects) do
            local found = findAnimId(obj)
            pcall(function() obj:Destroy() end)
            if found then
                return found
            end
        end
    end
    return fallbackId
end

function saveFavoritesAnimations()
    if writefile then
        local jsonData = HttpService:JSONEncode(State.favoriteAnimations)
        writefile(State.favoriteAnimationsFileName, jsonData)
    end
end

function loadFavoritesAnimations()
    if readfile and isfile and isfile(State.favoriteAnimationsFileName) then
        local success, result = pcall(function()
            local fileContent = readfile(State.favoriteAnimationsFileName)
            return HttpService:JSONDecode(fileContent)
        end)
        if success and type(result) == "table" then
            local filtered = {}
            for _, fav in pairs(result) do
                local idNum = fav and tonumber(fav.id)
                if fav and idNum and (idNum > 0 or idNum < -1000) then
                    if fav.isCustomSet == nil and idNum < 0 then
                        fav.isCustomSet = true
                    end
                    if IsCustomSetData(fav) and not fav.customSetName and type(fav.name) == "string" then
                        local baseName = fav.name:gsub("%s*%-.*$", "")
                        fav.customSetName = baseName
                    end
                    table.insert(filtered, fav)
                end
            end
            State.favoriteAnimations = filtered
            State.favoriteSetVersion = State.favoriteSetVersion + 1
        end
    end
end

function disconnectAllConnections()
    for _, connection in pairs(State.guiConnections) do
        if connection then
            connection:Disconnect()
        end
    end
    State.guiConnections = {}
    if ContextActionService then
        ContextActionService:UnbindAction("7yd7_EmoteWheelHotkeys")
    end
end

function loadSpeedEmoteConfig()
    State.speedEmoteEnabled = Config.EmoteSpeedEnabled
    if UI.SpeedBox then
        UI.SpeedBox.Text = tostring(Config.EmoteSpeed)
        updateSpeedBoxVisibility()
    end
end

function extractAssetId(imageUrl)
    local assetId = string.match(imageUrl, "Asset&id=(%d+)")
    return assetId
end

local isRandomSlotEnabled
local isRandomSlotActive

function isEmoteSearchActive()
    return State.currentMode == "emote" and State.emoteSearchTerm and State.emoteSearchTerm ~= ""
end

function isAnimationSearchActive()
    return State.currentMode == "animation" and State.animationSearchTerm and State.animationSearchTerm ~= ""
end

function isSearchActive()
    return isEmoteSearchActive() or isAnimationSearchActive()
end

function shouldRandomSlotBeShown()
    if Config.RandomEnabled ~= true then return false end
    if State.currentMode == "emote" then
        return not isEmoteSearchActive()
    elseif State.currentMode == "animation" then
        return not isAnimationSearchActive()
    end
    return false
end

function getFirstPageSize()
    if shouldRandomSlotBeShown() then
        return math.max(State.itemsPerPage - 1, 1)
    end
    return State.itemsPerPage
end

isRandomSlotEnabled = function()
    return Config.RandomEnabled == true
end

function calcPagesForList(count, isFirstList)
    if count <= 0 then return 0 end
    if isFirstList then
        local first = getFirstPageSize()
        if count <= first then return 1 end
        return 1 + math.ceil((count - first) / State.itemsPerPage)
    end
    return math.ceil(count / State.itemsPerPage)
end

function getCategoryStats()
    local stats = {}
    local randomCaptured = false
    local shouldShowRandom = shouldRandomSlotBeShown()

    local authenticEmotes = (Config.AuthenticFirstPage and State.currentMode == "emote") and (getgenv().OwnedAuthenticEmotes or {}) or {}
    if #authenticEmotes > 0 then
        local pages = calcPagesForList(#authenticEmotes, false)
        table.insert(stats, { name = "Authentic", list = authenticEmotes, pages = pages, hasRandom = false })
    end

    local favoritesToUse = (State.currentMode == "animation") and (_G.filteredFavoritesAnimationsForDisplay or State.favoriteAnimations) or (_G.filteredFavoritesForDisplay or State.favoriteEmotes)
    if #favoritesToUse > 0 then
        local hasRandom = not randomCaptured and shouldShowRandom
        if hasRandom then randomCaptured = true end
        local pages = calcPagesForList(#favoritesToUse, hasRandom)
        table.insert(stats, { name = "Favorites", list = favoritesToUse, pages = pages, hasRandom = hasRandom })
    end

    local normalList = {}
    if State.currentMode == "animation" then
        normalList = State.animationPageCache.normal or {}
    else
        normalList = State.emotePageCache.normal or {}
    end

    if #normalList > 0 then
        local hasRandom = not randomCaptured and shouldShowRandom
        if hasRandom then randomCaptured = true end
        local pages = calcPagesForList(#normalList, hasRandom)
        table.insert(stats, { name = "Normal", list = normalList, pages = pages, hasRandom = hasRandom })
    end

    return stats
end

isRandomSlotActive = function()
    if not shouldRandomSlotBeShown() then return false end
    local categories = getCategoryStats()
    local totalPages = 0
    for _, cat in ipairs(categories) do
        if cat.hasRandom then
            return State.currentPage == totalPages + 1
        end
        totalPages = totalPages + cat.pages
    end
    return false
end

function getPageSize(pageNumber, isFirstList)
    if isFirstList and pageNumber == 1 then
        return getFirstPageSize()
    end
    return State.itemsPerPage
end

function getListSlice(list, pageNumber, isFirstList)
    local pageSize = getPageSize(pageNumber, isFirstList)
    local startIndex
    if isFirstList and pageNumber == 1 then
        startIndex = 1
    elseif isFirstList then
        startIndex = getFirstPageSize() + (pageNumber - 2) * State.itemsPerPage + 1
    else
        startIndex = (pageNumber - 1) * State.itemsPerPage + 1
    end
    local endIndex = math.min(startIndex + pageSize - 1, #list)
    local items = {}
    for i = startIndex, endIndex do
        if list[i] then table.insert(items, list[i]) end
    end
    return items
end

function getRandomSourceList()
    if Config.RandomEnabled == false then
        return {}
    end
    if State.favoriteEnabled then
        if State.currentMode == "animation" then
            return State.filteredAnimations
        end
        return State.filteredEmotes
    end
    if Config.RandomMode == "Favorites" then
        if State.currentMode == "animation" then
            return _G.filteredFavoritesAnimationsForDisplay or State.favoriteAnimations
        end
        return _G.filteredFavoritesForDisplay or State.favoriteEmotes
    end
    if State.currentMode == "animation" then
        return State.filteredAnimations
    end
    return State.filteredEmotes
end

function pickRandomItem()
    local list = getRandomSourceList() or {}
    if #list == 0 then return nil end
    return list[math.random(1, #list)]
end

function pickRandomItemForMode()
    local list = getRandomSourceList() or {}
    if #list == 0 then return nil end
    if State.currentMode == "animation" then
        local filtered = {}
        for _, item in ipairs(list) do
            if item.bundledItems then
                table.insert(filtered, item)
            end
        end
        if #filtered == 0 then return nil end
        return filtered[math.random(1, #filtered)]
    end
    return list[math.random(1, #list)]
end
function updateRandomSlotBlocker(frontFrame, enable)
    if not frontFrame then return end
    local slot = frontFrame:FindFirstChild("1")
    if not slot or not slot:IsA("ImageLabel") then return end

    local blocker = slot:FindFirstChild("RandomBlocker")
    if enable then
        if not blocker then
            blocker = Instance.new("ImageButton")
            blocker.Name = "RandomBlocker"
            blocker.BackgroundTransparency = 1
            blocker.Size = UDim2.new(1, 0, 1, 0)
            blocker.Position = UDim2.new(0, 0, 0, 0)
            blocker.AutoButtonColor = false
            blocker.ZIndex = slot.ZIndex + 10
            blocker.Parent = slot
        else
            blocker.ZIndex = slot.ZIndex + 10
        end
        blocker.Active = true
    else
        if blocker then blocker:Destroy() end
        if State.randomSlotBlockerConn then
            State.randomSlotBlockerConn:Disconnect()
            State.randomSlotBlockerConn = nil
        end
    end
end

function clearCustomHitboxes()
    if State.randomSlotBlockerConn then
        State.randomSlotBlockerConn:Disconnect()
        State.randomSlotBlockerConn = nil
    end
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    if not success or not frontFrame then return end
    local slot1 = frontFrame:FindFirstChild("1")
    if slot1 then
        local blocker = slot1:FindFirstChild("RandomBlocker")
        if blocker then blocker:Destroy() end
    end
    for _, child in pairs(frontFrame:GetChildren()) do
        if child:IsA("ImageLabel") then
            child.Active = false
        end
    end
    frontFrame.Active = true   
end

function applyEmotesButtonsActiveState()
end

function setEmotesButtonsActiveForFavorites()
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    if not success or not frontFrame then return end
    for _, child in pairs(frontFrame:GetChildren()) do
        if child:IsA("ImageLabel") then
            child.Active = true
        end
    end
    frontFrame.Active = true
end

function updateScriptPriorityOverlay()
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    if not success or not frontFrame then return end

    local enable = (State.favoriteEnabled or State.currentMode == "animation" or State.customAnimationEditorActive)
    local blocker = frontFrame:FindFirstChild("ScriptPriorityBlocker")
    if enable then
        if not blocker then
            blocker = Instance.new("ImageButton")
            blocker.Name = "ScriptPriorityBlocker"
            blocker.BackgroundTransparency = 1
            blocker.Size = UDim2.new(1, 0, 1, 0)
            blocker.Position = UDim2.new(0, 0, 0, 0)
            blocker.AutoButtonColor = false
            blocker.ZIndex = 9999
            blocker.Parent = frontFrame
            
            blocker.InputBegan:Connect(function(input)
                if State.hudEditorActive then return end
                if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
                
                local okWheel, emotesWheel = pcall(function()
                    return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel
                end)
                if not (okWheel and emotesWheel) then return end
                if not emotesWheel.Visible then return end

                local actualPos = Vector2.new(input.Position.X, input.Position.Y)
                local absPos = emotesWheel.AbsolutePosition
                local absSize = emotesWheel.AbsoluteSize

                local inXBounds = (actualPos.X >= absPos.X) and (actualPos.X <= absPos.X + absSize.X)
                local inYBounds = (actualPos.Y >= absPos.Y) and (actualPos.Y <= absPos.Y + absSize.Y)
                if not (inXBounds and inYBounds) then return end

                local center = absPos + (absSize / 2)
                local dx = actualPos.X - center.X
                local dy = actualPos.Y - center.Y

                local distance = math.sqrt(dx*dx + dy*dy)
                local radius = math.min(absSize.X, absSize.Y) * 0.5
                if distance > radius then return end
                local dynamicDeadzone = radius * 0.2
                if distance < dynamicDeadzone then return end

                local sectorAngle = 360 / 8
                local angle = math.deg(math.atan2(dy, dx))
                local correctedAngle = (angle + 90 + (sectorAngle / 2)) % 360
                local index = math.floor(correctedAngle / sectorAngle) + 1
                if not (State.customAnimationEditorActive or State.favoriteEnabled or State.currentMode == "animation" or (index == 1 and isRandomSlotActive())) then return end

                handleSectorAction(index)
            end)
        end
        blocker.Active = true
    else
        if blocker then blocker:Destroy() end
    end
end

function applyRandomSlotVisual(frontFrame)
    if not frontFrame then return end
    local slot = frontFrame:FindFirstChild("1")
    if slot and slot:IsA("ImageLabel") then
        if not isRandomSlotEnabled() then
            AnimationSystem.ResetRandomSlot(frontFrame)
            return
        end
        if slot.Image ~= RANDOM_SLOT_ICON then
            slot.Image = RANDOM_SLOT_ICON
        end
        if slot.ImageColor3 ~= RANDOM_SLOT_COLOR then
            slot.ImageColor3 = RANDOM_SLOT_COLOR
        end
        if State.currentMode == "emote" then
            updateRandomSlotBlocker(frontFrame, true)
        else
            updateRandomSlotBlocker(frontFrame, false)
        end
        local idValue = slot:FindFirstChild("AnimationID")
        if idValue then idValue:Destroy() end
        local favoriteIcon = slot:FindFirstChild("FavoriteIcon")
        if favoriteIcon then favoriteIcon:Destroy() end
    end
end

function resetRandomSlotColor(frontFrame)
    if not frontFrame then return end
    local slot = frontFrame:FindFirstChild("1")
    if slot and slot:IsA("ImageLabel") then
        if slot.ImageColor3 == RANDOM_SLOT_COLOR then
            slot.ImageColor3 = Color3.new(1, 1, 1)
        end
        if slot.Image == RANDOM_SLOT_ICON then
            slot.Image = ""
        end
    end
    updateRandomSlotBlocker(frontFrame, false)
    if State.randomSpamConn then
        State.randomSpamConn:Disconnect()
        State.randomSpamConn = nil
    end
end

function applySearchSlot1Image()
    pcall(function()
        local frontFrame = game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
        local slot1 = frontFrame and frontFrame:FindFirstChild("1")
        local slot2 = frontFrame and frontFrame:FindFirstChild("2")
        if slot1 and slot1:IsA("ImageLabel") and slot2 and slot2:IsA("ImageLabel") then
            local img2 = slot2.Image
            if img2 and img2 ~= "" then
                slot1.Image = img2
            end
        end
    end)
end

function bumpImageUpdateToken()
    State.imageUpdateToken = State.imageUpdateToken + 1
end

local ContentProvider = game:GetService("ContentProvider")
function preloadThumbnail(url)
    if not url or url == "" then return end
    task.spawn(function()
        pcall(function()
            ContentProvider:PreloadAsync({Instance.new("ImageLabel", {Image = url})})
        end)
    end)
end

function enforceImages()
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    if not success or not frontFrame then return end
    
    local token = State.imageUpdateToken
    for slotName, targetImg in pairs(State.targetImages) do
        local slot = frontFrame:FindFirstChild(slotName)
        if slot and slot:IsA("ImageLabel") then
            if slot.Image ~= targetImg then
                slot.Image = targetImg
            end
            if slotName == "1" and isRandomSlotActive() then
                if slot.ImageColor3 ~= RANDOM_SLOT_COLOR then
                    slot.ImageColor3 = RANDOM_SLOT_COLOR
                end
            end
        end
    end
end

function spamRandomSlotVisual(frontFrame, token)
    if not frontFrame then return end
    State.targetImages["1"] = RANDOM_SLOT_ICON
    enforceImages()
end

function spamAnimationImages(frontFrame, imageMap, token)
    if not frontFrame then return end
    for k, v in pairs(imageMap or {}) do
        State.targetImages[k] = v
    end
    enforceImages()
end


function getEmoteName(assetId)
    local success, productInfo = pcall(function()
        return game:GetService("MarketplaceService"):GetProductInfo(tonumber(assetId))
    end)
    
    if success and productInfo then
        return productInfo.Name
    else
        return "Emote_" .. tostring(assetId)
    end
end

isInFavorites = function(assetId)
    if not assetId then return false end
    if State.favoriteSetBuiltVersion ~= State.favoriteSetVersion then
        State.favoriteEmoteSet = {}
        for _, favorite in pairs(State.favoriteEmotes) do
            if favorite.id then
                State.favoriteEmoteSet[tostring(favorite.id)] = true
            end
        end
        State.favoriteAnimationSet = {}
        for _, favorite in pairs(State.favoriteAnimations) do
            if favorite.id then
                State.favoriteAnimationSet[tostring(favorite.id)] = true
            end
        end
        State.favoriteSetBuiltVersion = State.favoriteSetVersion
    end
    if State.currentMode == "animation" then
        return State.favoriteAnimationSet[tostring(assetId)] == true
    end
    return State.favoriteEmoteSet[tostring(assetId)] == true
end

function rebuildEmoteNormalCache()
    if State.emotePageCache.version == State.emoteCacheVersion and State.emotePageCache.favVersion == State.favoriteSetVersion then
        return
    end
    if State.favoriteSetBuiltVersion ~= State.favoriteSetVersion then
        State.favoriteEmoteSet = {}
        for _, favorite in pairs(State.favoriteEmotes) do
            State.favoriteEmoteSet[tostring(favorite.id)] = true
        end
        State.favoriteAnimationSet = {}
        for _, favorite in pairs(State.favoriteAnimations) do
            State.favoriteAnimationSet[tostring(favorite.id)] = true
        end
        State.favoriteSetBuiltVersion = State.favoriteSetVersion
    end
    local normal = {}
    for _, emote in ipairs(State.filteredEmotes) do
        if not State.favoriteEmoteSet[tostring(emote.id)] then
            table.insert(normal, emote)
        end
    end
    State.emotePageCache.normal = normal
    State.emotePageCache.version = State.emoteCacheVersion
    State.emotePageCache.favVersion = State.favoriteSetVersion
end

function rebuildAnimationNormalCache()
    if State.animationPageCache.version == State.animationCacheVersion and State.animationPageCache.favVersion == State.favoriteSetVersion then
        return
    end
    if State.favoriteSetBuiltVersion ~= State.favoriteSetVersion then
        State.favoriteEmoteSet = {}
        for _, favorite in pairs(State.favoriteEmotes) do
            State.favoriteEmoteSet[tostring(favorite.id)] = true
        end
        State.favoriteAnimationSet = {}
        for _, favorite in pairs(State.favoriteAnimations) do
            State.favoriteAnimationSet[tostring(favorite.id)] = true
        end
        State.favoriteSetBuiltVersion = State.favoriteSetVersion
    end
    local normal = {}
    for _, animation in ipairs(State.filteredAnimations) do
        if not State.favoriteAnimationSet[tostring(animation.id)] then
            table.insert(normal, animation)
        end
    end
    State.animationPageCache.normal = normal
    State.animationPageCache.version = State.animationCacheVersion
    State.animationPageCache.favVersion = State.favoriteSetVersion
end

function getCustomSetIcon(setName)
    local set = State.CustomAnimations and State.CustomAnimations.Sets and State.CustomAnimations.Sets[setName]
    local meta = set and set.__meta or {}
    local iconImage = meta.IconImage or DEFAULT_IDLE_ICON_ID
    local iconColor = TableToColor(meta.IconColor or ColorToTable(DEFAULT_IDLE_ICON_COLOR))
    return iconImage, iconColor
end

function IsCustomSetData(data)
    if not data then return false end
    if data.isCustomSet then return true end
    local idNum = tonumber(data.id)
    return idNum and idNum < 0 or false
end

function GetCustomSetName(data)
    if not data then return nil end
    local name = data.customSetName or data.name
    if type(name) == "string" then
        name = name:gsub("%s*%-.*$", "")
    end
    return name
end

function updateAnimationImages(currentPageAnimations, randomActive)
    local token = State.imageUpdateToken
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    
    if not success or not frontFrame then
        return
    end

    if randomActive then
        applyRandomSlotVisual(frontFrame)
        State.targetImages = {["1"] = RANDOM_SLOT_ICON}
        spamRandomSlotVisual(frontFrame, token)
    else
        State.targetImages = {}
        resetRandomSlotColor(frontFrame)
    end

    local startSlot = randomActive and 2 or 1
    local imageMap = {}
    local newTargetImages = {}
    if randomActive then
        newTargetImages["1"] = RANDOM_SLOT_ICON
    end

    for i = 1, 12 do
        if i >= startSlot then
            local listIndex = randomActive and (i - 1) or i
            local animationData = currentPageAnimations[listIndex]
            if animationData and animationData.id then
                local idStr = tostring(animationData.id)
                local image
                if IsCustomSetData(animationData) then
                    local customImage = getCustomSetIcon(GetCustomSetName(animationData) or animationData.name)
                    image = GetAsset(customImage)
                else
                    image = "rbxthumb://type=BundleThumbnail&id=" .. idStr .. "&w=420&h=420"
                end
                newTargetImages[tostring(i)] = image
                imageMap[tostring(i)] = image
            else
                newTargetImages[tostring(i)] = ""
                imageMap[tostring(i)] = ""
            end
        end
    end
    
    State.targetImages = newTargetImages

    for slotName, image in pairs(imageMap) do
        local child = frontFrame:FindFirstChild(slotName)
        if child and child:IsA("ImageLabel") then
            preloadThumbnail(image)
            child.Image = image
            
            local listIndex = randomActive and (tonumber(slotName) - 1) or tonumber(slotName)
            local animationData = currentPageAnimations[listIndex]
            if animationData and animationData.id then
                local idValue = child:FindFirstChild("AnimationID") or Instance.new("IntValue")
                idValue.Name = "AnimationID"
                idValue.Value = tonumber(animationData.id) or 0
                idValue.Parent = child
                
                if IsCustomSetData(animationData) then
                    local _, customColor = getCustomSetIcon(GetCustomSetName(animationData) or animationData.name)
                    child.ImageColor3 = customColor
                else
                    child.ImageColor3 = Color3.new(1, 1, 1)
                end
            elseif not randomActive and child.ImageColor3 == RANDOM_SLOT_COLOR then
                child.ImageColor3 = Color3.new(1, 1, 1)
            end
        end
    end
    
    applyEmotesButtonsActiveState()
end


function updateFavoriteIcon(imageLabel, assetId, isFavorite)
    local favoriteIcon = imageLabel:FindFirstChild("FavoriteIcon")
    
    if not favoriteIcon then
        favoriteIcon = Instance.new("ImageLabel")
        favoriteIcon.Name = "FavoriteIcon"
        favoriteIcon.Size = UDim2.new(0.3, 0, 0.3, 0) 
        favoriteIcon.Position = UDim2.new(0.7, 0, 0, 0)
        favoriteIcon.AnchorPoint = Vector2.new(0, 0)
        favoriteIcon.BackgroundTransparency = 1
        favoriteIcon.ZIndex = imageLabel.ZIndex + 5
        favoriteIcon.ScaleType = Enum.ScaleType.Fit
        favoriteIcon.Parent = imageLabel
    end
    
    if isFavorite then
        favoriteIcon.Image = State.favoriteIconId
    else
        favoriteIcon.Image = State.notFavoriteIconId 
    end
end

function updateAllFavoriteIcons()
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    
    if success and frontFrame then
        if not State.favoriteEnabled then
            for _, child in pairs(frontFrame:GetChildren()) do
                if child:IsA("ImageLabel") then
                    local favoriteIcon = child:FindFirstChild("FavoriteIcon")
                    if favoriteIcon then favoriteIcon:Destroy() end
                end
            end
            return
        end
        local randomActive = isRandomSlotActive()
        for _, child in pairs(frontFrame:GetChildren()) do
            if child:IsA("ImageLabel") and child.Image ~= "" and (not randomActive or child.Name ~= "1") then
                local assetId
                if State.currentMode == "animation" then
                    local idValue = child:FindFirstChild("AnimationID")
                    if idValue then
                        assetId = idValue.Value
                    end
                else
                    assetId = extractAssetId(child.Image)
                end
                
                if assetId then
                    local isFavorite = isInFavorites(assetId)
                    updateFavoriteIcon(child, assetId, isFavorite)
                end
            end
        end
        applyEmotesButtonsActiveState()
    end
end

function updateAnimations()
    local character, humanoid = getCharacterAndHumanoid()
    if not character or not humanoid then
        return
    end

    local humanoidDescription = humanoid.HumanoidDescription
    if not humanoidDescription then
        if not State.pendingAnimRetry then
            State.pendingAnimRetry = true
            task.delay(0.2, function()
                State.pendingAnimRetry = false
                if State.currentMode == "animation" then
                    updateAnimations()
                end
            end)
        end
        return
    end

    bumpImageUpdateToken()
    rebuildAnimationNormalCache()

    local currentPageAnimations = {}
    local animationTable = {}
    local equippedAnimations = {}

    local categories = getCategoryStats()
    local accumulatedPages = 0
    local currentCat = nil
    
    for _, cat in ipairs(categories) do
        if State.currentPage <= accumulatedPages + cat.pages then
            local adjustedPage = State.currentPage - accumulatedPages
            currentPageAnimations = getListSlice(cat.list, adjustedPage, cat.hasRandom)
            currentCat = cat
            break
        end
        accumulatedPages = accumulatedPages + cat.pages
    end

    local randomActive = isRandomSlotActive()
    if randomActive then
        local randomFallback = currentPageAnimations[1] or (State.filteredAnimations and State.filteredAnimations[1])
        if randomFallback then
            animationTable["Random Animation"] = {randomFallback.id}
            table.insert(equippedAnimations, "Random Animation")
        end
    end

    State.animImageRetry = 0
    for _, animation in pairs(currentPageAnimations) do
        local animationName = animation.name
        local animationId = animation.id
        animationTable[animationName] = {animationId}
        table.insert(equippedAnimations, animationName)
    end

    humanoidDescription:SetEmotes(animationTable)
    humanoidDescription:SetEquippedEmotes(equippedAnimations)
    
    updateAnimationImages(currentPageAnimations, randomActive)
    if State.favoriteEnabled then
        setEmotesButtonsActiveForFavorites()
    end

    task.delay(0.2, function()
        if State.favoriteEnabled then
            setEmotesButtonsActiveForFavorites()
        end
        if State.favoriteEnabled then
            updateAllFavoriteIcons()
        end
    end)
end

updateEmotes = function()
    local character, humanoid = getCharacterAndHumanoid()
    if not character or not humanoid then
        return
    end

    if State.currentMode == "animation" then
        updateAnimations()
        return
    end
    
    bumpImageUpdateToken()
    local token = State.imageUpdateToken
    
    if State.animImageSpamConn then
        State.animImageSpamConn:Disconnect()
        State.animImageSpamConn = nil
        State.animImageSpamMap = nil
        State.animImageSpamTicks = nil
        State.animImageSpamToken = State.animImageSpamToken + 1
    end

    local humanoidDescription = humanoid.HumanoidDescription
    if not humanoidDescription then
        return
    end

    local currentPageEmotes = {}
    local emoteTable = {}
    local equippedEmotes = {}

    rebuildEmoteNormalCache()
    local categories = getCategoryStats()
    local accumulatedPages = 0
    local currentCat = nil
    
    for _, cat in ipairs(categories) do
        if State.currentPage <= accumulatedPages + cat.pages then
            local adjustedPage = State.currentPage - accumulatedPages
            currentPageEmotes = getListSlice(cat.list, adjustedPage, cat.hasRandom)
            currentCat = cat
            break
        end
        accumulatedPages = accumulatedPages + cat.pages
    end

    local randomActive = isRandomSlotActive()
    if randomActive then
        local randomFallback = currentPageEmotes[1] or (State.filteredEmotes and State.filteredEmotes[1])
        if randomFallback then
            emoteTable["Random Emote"] = {randomFallback.id}
            table.insert(equippedEmotes, "Random Emote")
        end
    end

    for _, emote in pairs(currentPageEmotes) do
        local emoteName = emote.name
        local emoteId = emote.id
        emoteTable[emoteName] = {emoteId}
        table.insert(equippedEmotes, emoteName)
    end

    humanoidDescription:SetEmotes(emoteTable)
    humanoidDescription:SetEquippedEmotes(equippedEmotes)
    
    local newTargetImages = {}
    if randomActive then
        newTargetImages["1"] = RANDOM_SLOT_ICON
    end

    local startSlot = randomActive and 2 or 1
    for i = 1, 12 do
        if i >= startSlot then
            local listIndex = randomActive and (i - 1) or i
            local emoteData = currentPageEmotes[listIndex]
            if emoteData and emoteData.id then
                local idStr = tostring(emoteData.id)
                newTargetImages[tostring(i)] = "rbxthumb://type=Asset&id=" .. idStr .. "&w=420&h=420"
            else
                newTargetImages[tostring(i)] = ""
            end
        end
    end
    
    State.targetImages = newTargetImages

    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    
    if success and frontFrame then
        for slotName, image in pairs(newTargetImages) do
            local child = frontFrame:FindFirstChild(slotName)
            if child and child:IsA("ImageLabel") then
                child.Image = image
                if slotName == "1" and randomActive then
                    child.ImageColor3 = RANDOM_SLOT_COLOR
                else
                    child.ImageColor3 = Color3.new(1, 1, 1)
                end
            end
        end
        
        if State.favoriteEnabled then
            setEmotesButtonsActiveForFavorites()
        end
        if randomActive then
            applyRandomSlotVisual(frontFrame)
            spamRandomSlotVisual(frontFrame, token)
        else
            resetRandomSlotColor(frontFrame)
        end
    end

    task.delay(0.2, function()
        if State.favoriteEnabled then
            setEmotesButtonsActiveForFavorites()
        end
        if State.favoriteEnabled then
            updateAllFavoriteIcons()
        end
    end)
end

calculateTotalPages = function()
    rebuildEmoteNormalCache()
    rebuildAnimationNormalCache()

    local categories = getCategoryStats()
    local total = 0
    for _, cat in ipairs(categories) do
        total = total + cat.pages
    end
    return math.max(total, 1)
end

function isGivenAnimation(animationHolder, animationId)
    for _, animation in animationHolder:GetChildren() do
        if animation:IsA("Animation") and urlToId(animation.AnimationId) == animationId then
            return true
        end
    end
    return false
end

local function isToolAnimation(animationTrack)
    local animation = animationTrack and animationTrack.Animation
    if not animation then return false end
    local current = animation.Parent
    while current do
        if current:IsA("Tool") then
            return true
        end
        current = current.Parent
    end
    return false
end

local function findAnimationInDescendants(folder, animationId)
    if not folder then return false end
    for _, obj in ipairs(folder:GetDescendants()) do
        if obj:IsA("Animation") and urlToId(obj.AnimationId) == animationId then
            return true
        end
    end
    return false
end

local toolAnimationIds = {}

local function refreshToolAnimationIds()
    local newSet = {}
    local function addFrom(container)
        if not container then return end
        for _, tool in ipairs(container:GetChildren()) do
            if tool:IsA("Tool") then
                for _, obj in ipairs(tool:GetDescendants()) do
                    if obj:IsA("Animation") then
                        local animId = urlToId(obj.AnimationId)
                        if animId ~= "" and animId ~= "0" then
                            newSet[animId] = true
                        end
                    end
                end
            end
        end
    end
    addFrom(player.Character)
    addFrom(player.Backpack)
    toolAnimationIds = newSet
end

function isDancing(character, animationTrack)
    if not character or not character.Animate or not animationTrack or not animationTrack.Animation then
        return false
    end
    if isToolAnimation(animationTrack) then
        return false
    end
    local animationId = urlToId(animationTrack.Animation.AnimationId)
    if toolAnimationIds[animationId] then
        return false
    end
    if findAnimationInDescendants(character.Animate:FindFirstChild("Tools"), animationId) then
        return false
    end
    for _, animationHolder in character.Animate:GetChildren() do
        if animationHolder:IsA("StringValue") then
            local sharesAnimationId = isGivenAnimation(animationHolder, animationId)
            if sharesAnimationId then
                return false
            end
        end
    end
    return true
end

function createGUIElements()
    local exists, emotesWheel = checkEmotesMenuExists()
    if not exists then
        return false
    end

    if UI.CustomFrames then
        for _, frame in pairs(UI.CustomFrames) do
            if frame and frame.Parent then frame:Destroy() end
        end
    end
    UI.CustomFrames = {}

    if emotesWheel:FindFirstChild("Under") then
        emotesWheel.Under:Destroy()
    end
    if emotesWheel:FindFirstChild("Top") then
        emotesWheel.Top:Destroy()
    end
    if emotesWheel:FindFirstChild("EmoteWalkButton") then
        emotesWheel.EmoteWalkButton:Destroy()
    end
    if emotesWheel:FindFirstChild("Favorite") then
        emotesWheel.Favorite:Destroy()
    end
    if emotesWheel:FindFirstChild("SpeedEmote") then
        emotesWheel.SpeedEmote:Destroy()
    end
    if emotesWheel:FindFirstChild("Changepage") then
        emotesWheel.Changepage:Destroy()
    end
    if emotesWheel:FindFirstChild("SpeedBox") then
        emotesWheel.SpeedBox:Destroy()
    end
    if emotesWheel:FindFirstChild("Reload") then
        emotesWheel.Reload:Destroy()
    end

    UI.Under = Instance.new("Frame")
    local UIListLayout = Instance.new("UIListLayout")
    UI._1left = Instance.new("ImageButton")
    UI._9right = Instance.new("ImageButton")
    UI._4pages = Instance.new("TextLabel")
    UI._3TextLabel = Instance.new("TextLabel")
    UI._2Routenumber = Instance.new("TextBox")
    UI.EmoteWalkButton = Instance.new("ImageButton")
    local UICorner_Left = Instance.new("UICorner")
    UICorner_Left.CornerRadius = UDim.new(0, 10)
    UICorner_Left.Parent = UI._1left
    
    local UICorner_Right = Instance.new("UICorner")
    UICorner_Right.CornerRadius = UDim.new(0, 10)
    UICorner_Right.Parent = UI._9right

    local UICorner1 = Instance.new("UICorner")
    UI.Top = Instance.new("Frame")
    local UIListLayout_2 = Instance.new("UIListLayout")
    local UICorner = Instance.new("UICorner")
    UI.Search = Instance.new("TextBox")
    UI.Favorite = Instance.new("ImageButton")
    local UICorner2 = Instance.new("UICorner")
    UI.SpeedBox = Instance.new("TextBox")
    local UICorner_4 = Instance.new("UICorner")
    UI.SpeedEmote = Instance.new("ImageButton")
    local UICorner_2 = Instance.new("UICorner")
    UI.Changepage = Instance.new("ImageButton")
    local UICorner_5 = Instance.new("UICorner")
    UI.Reload = Instance.new("ImageButton")
    local UICorner_6 = Instance.new("UICorner")

    UI.Under.Name = "Under"
    UI.Under.Parent = emotesWheel
    UI.Under.BackgroundTransparency = 1.000
    UI.Under.BorderSizePixel = 0
    UI.Under.Position = UDim2.new(0.129999995, 0, 1, 0)
    UI.Under.Size = UDim2.new(0.737500012, 0, 0.132499993, 0)

    UIListLayout.Parent = UI.Under
    UIListLayout.FillDirection = Enum.FillDirection.Horizontal
    UIListLayout.VerticalAlignment = Enum.VerticalAlignment.Center

    UI._1left.Name = "1left"
    UI._1left.Parent = UI.Under
    UI._1left.BackgroundTransparency = 1.000
    UI._1left.BorderSizePixel = 0
    UI._1left.Size = UDim2.new(0.169491529, 0, 0.94339627, 0)
    UI._1left.Image = "rbxassetid://93111945058621"
    UI._1left.ImageColor3 = Color3.fromRGB(0, 0, 0)
    UI._1left.ImageTransparency = 0.400

    UI._9right.Name = "9right"
    UI._9right.Parent = UI.Under
    UI._9right.BackgroundTransparency = 1.000
    UI._9right.BorderSizePixel = 0
    UI._9right.Size = UDim2.new(0.169491529, 0, 0.94339627, 0)
    UI._9right.Image = "rbxassetid://107938916240738"
    UI._9right.ImageColor3 = Color3.fromRGB(0, 0, 0)
    UI._9right.ImageTransparency = 0.400

    UI._4pages.Name = "4pages"
    UI._4pages.Parent = UI.Under
    UI._4pages.BackgroundTransparency = 1.000
    UI._4pages.BorderSizePixel = 0
    UI._4pages.Size = UDim2.new(0.159322038, 0, 0.811320841, 0)
    UI._4pages.Font = Enum.Font.SourceSansBold
    UI._4pages.Text = "1"
    UI._4pages.TextColor3 = Color3.fromRGB(0, 0, 0)
    UI._4pages.TextScaled = true
    UI._4pages.TextSize = 14.000
    UI._4pages.TextTransparency = 0.400
    UI._4pages.TextWrapped = true

    UI._3TextLabel.Name = "3TextLabel"
    UI._3TextLabel.Parent = UI.Under
    UI._3TextLabel.BackgroundTransparency = 1.000
    UI._3TextLabel.BorderSizePixel = 0
    UI._3TextLabel.Size = UDim2.new(0.338983059, 0, 0.94339627, 0)
    UI._3TextLabel.Font = Enum.Font.SourceSansBold
    UI._3TextLabel.Text = " ------ "
    UI._3TextLabel.TextColor3 = Color3.fromRGB(0, 0, 0)
    UI._3TextLabel.TextScaled = true
    UI._3TextLabel.TextSize = 14.000
    UI._3TextLabel.TextTransparency = 0.400
    UI._3TextLabel.TextWrapped = true

    UI._2Routenumber.Name = "2Route-number"
    UI._2Routenumber.Parent = UI.Under
    UI._2Routenumber.Active = true
    UI._2Routenumber.BackgroundTransparency = 1.000
    UI._2Routenumber.BorderSizePixel = 0
    UI._2Routenumber.Size = UDim2.new(0.159322038, 0, 0.811320841, 0)
    UI._2Routenumber.Font = Enum.Font.SourceSansBold
    UI._2Routenumber.PlaceholderColor3 = Color3.fromRGB(0, 0, 0)
    UI._2Routenumber.Text = "1"
    UI._2Routenumber.TextColor3 = Color3.fromRGB(0, 0, 0)
    UI._2Routenumber.TextScaled = true
    UI._2Routenumber.TextSize = 14.000
    UI._2Routenumber.TextTransparency = 0.400
    UI._2Routenumber.TextWrapped = true

    UI.Top.Name = "Top"
    UI.Top.Parent = emotesWheel
    UI.Top.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.Top.BackgroundTransparency = 0.400
    UI.Top.BorderSizePixel = 0
    UI.Top.Position = UDim2.new(0.127499998, 0, -0.109999999, 0)
    UI.Top.Size = UDim2.new(0.737500012, 0, 0.0949999914, 0)

    UIListLayout_2.Parent = UI.Top
    UIListLayout_2.FillDirection = Enum.FillDirection.Horizontal
    UIListLayout_2.HorizontalAlignment = Enum.HorizontalAlignment.Center
    UIListLayout_2.SortOrder = Enum.SortOrder.LayoutOrder
    UIListLayout_2.VerticalAlignment = Enum.VerticalAlignment.Center

    UICorner.CornerRadius = UDim.new(0, 20)
    UICorner.Parent = UI.Top

    UI.Search.Name = "Search"
    UI.Search.Parent = UI.Top
    UI.Search.BackgroundTransparency = 1.000
    UI.Search.Size = UDim2.new(0.864406765, 0, 0.81578958, 0)
    UI.Search.Font = Enum.Font.SourceSansBold
    UI.Search.PlaceholderText = "Search/ID"
    UI.Search.Text = ""
    UI.Search.TextColor3 = Color3.fromRGB(255, 255, 255)
    UI.Search.TextScaled = true
    UI.Search.TextSize = 14.000
    UI.Search.TextWrapped = true

    UI.EmoteWalkButton.Name = "EmoteWalkButton"
    UI.EmoteWalkButton.Parent = emotesWheel
    UI.EmoteWalkButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.EmoteWalkButton.BackgroundTransparency = 0.400
    UI.EmoteWalkButton.BorderSizePixel = 0
    UI.EmoteWalkButton.Position = UDim2.new(0.889999986, 0, -0.107500002, 0)
    UI.EmoteWalkButton.Size = UDim2.new(0.0874999985, 0, 0.0874999985, 0)
    UI.EmoteWalkButton.Image = State.defaultButtonImage

    UICorner1.CornerRadius = UDim.new(0, 10)
    UICorner1.Parent = UI.EmoteWalkButton

    UI.Favorite.Name = "Favorite"
    UI.Favorite.Parent = emotesWheel
    UI.Favorite.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.Favorite.BackgroundTransparency = 0.400
    UI.Favorite.BorderSizePixel = 0
    UI.Favorite.Position = UDim2.new(0.0189999994, 0, -0.108000003, 0)
    UI.Favorite.Size = UDim2.new(0.0874999985, 0, 0.0874999985, 0)
    UI.Favorite.Image = "rbxassetid://124025954365505"

    UICorner2.CornerRadius = UDim.new(0, 10)
    UICorner2.Parent = UI.Favorite

    UI.SpeedBox.Name = "SpeedBox"
    UI.SpeedBox.Parent = emotesWheel
    UI.SpeedBox.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.SpeedBox.BackgroundTransparency = 0.400
    UI.SpeedBox.BorderSizePixel = 0
    UI.SpeedBox.Position = UDim2.new(0.0189999398, 0, -0.000499992399, 0)
    UI.SpeedBox.Size = UDim2.new(0.0874999985, 0, 0.0874999985, 0)
    UI.SpeedBox.Visible = false
    UI.SpeedBox.Font = Enum.Font.SourceSansBold
    UI.SpeedBox.PlaceholderColor3 = Color3.fromRGB(178, 178, 178)
    UI.SpeedBox.Text = "1"
    UI.SpeedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    UI.SpeedBox.TextScaled = true
    UI.SpeedBox.TextWrapped = true
    UI.SpeedBox:GetPropertyChangedSignal("Text"):Connect(function()
       UI.SpeedBox.Text = UI.SpeedBox.Text:gsub("[^%d.]", "")
    end)
    UI.SpeedBox.ZIndex = 2

    UICorner_4.CornerRadius = UDim.new(0, 10)
    UICorner_4.Parent = UI.SpeedBox

    UI.SpeedEmote.Name = "SpeedEmote"
    UI.SpeedEmote.Parent = emotesWheel
    UI.SpeedEmote.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.SpeedEmote.BackgroundTransparency = 0.400
    UI.SpeedEmote.BorderSizePixel = 0
    UI.SpeedEmote.Position = UDim2.new(0.888999999, 0, -0, 0)
    UI.SpeedEmote.Size = UDim2.new(0.0874999985, 0, 0.0874999985, 0)
    UI.SpeedEmote.Image = "rbxassetid://116056570415896"
    UI.SpeedEmote.ZIndex = 2

    UICorner_2.CornerRadius = UDim.new(0, 10)
    UICorner_2.Parent = UI.SpeedEmote

UI.Changepage.Name = "Changepage"
UI.Changepage.Parent = emotesWheel
UI.Changepage.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
UI.Changepage.BackgroundTransparency = 0.400
UI.Changepage.BorderColor3 = Color3.fromRGB(0, 0, 0)
UI.Changepage.BorderSizePixel = 0
UI.Changepage.Position = UDim2.new(0.019, 0,1.021, 0)
UI.Changepage.Size = UDim2.new(0.087, 0,0.087, 0)
UI.Changepage.ZIndex = 3
UI.Changepage.Image = "rbxassetid://13285615740"

UICorner_5.CornerRadius = UDim.new(0, 10)
UICorner_5.Parent = UI.Changepage

    UI.Reload.Name = "Reload"
    UI.Reload.Parent = emotesWheel
    UI.Reload.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    UI.Reload.BackgroundTransparency = 0.400
    UI.Reload.BorderSizePixel = 0
    UI.Reload.Position = UDim2.new(0.888999999, 0, 1.02100003, 0)
    UI.Reload.Size = UDim2.new(0.0869999975, 0, 0.0869999975, 0)
    UI.Reload.ZIndex = 3
    UI.Reload.Image = "rbxassetid://127493377027615"

    UICorner_6.CornerRadius = UDim.new(0, 10)
    UICorner_6.Parent = UI.Reload

    local function spawnCustomFrame(name, zIndex)
        local cf = Instance.new("Frame")
        cf.Name = name
        cf.Parent = emotesWheel
        cf.BackgroundColor3 = Color3.fromRGB(0,0,0)
        cf.BackgroundTransparency = 0.4
        cf.ZIndex = zIndex or 3
        cf.BorderSizePixel = 0
        cf.Active = true
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 10)
        corner.Parent = cf

        if not UI.CustomFrames then UI.CustomFrames = {} end
        UI.CustomFrames[name] = cf

        return cf
    end

    local function recordDefaults()
        local allMovable = getMovableElements()
        for name, el in pairs(allMovable) do
             HUD.DefaultPositions[name] = el.Position
             HUD.DefaultSizes[name] = el.Size
             if el:IsA("TextLabel") or el:IsA("TextBox") then
                 HUD.DefaultTexts[name] = el.Text
                 if el:IsA("TextBox") then
                     HUD.DefaultPlaceholders[name] = el.PlaceholderText
                 end
             end
        end
    end
    
    if Config.CustomFrames then
        for name, data in pairs(Config.CustomFrames) do
            spawnCustomFrame(name, data.ZIndex or 3)
        end
    end
    
    recordDefaults()
    loadSpeedEmoteConfig()

    connectEvents()
    State.isGUICreated = true
    
    ApplyTheme(themes[currentThemeName] or themes.Default)
    
    updateGUIColors()
    
    ApplyUIVisibility()
    
    if ApplyFreezeButtonVisual then ApplyFreezeButtonVisual() end
    if applySavedPositions then applySavedPositions() end
    if updateHUDLayouts then updateHUDLayouts() end
    
    return true
end

updatePageDisplay = function()
    if UI._4pages and UI._2Routenumber then
        UI._4pages.Text = tostring(State.totalPages)
        UI._2Routenumber.Text = tostring(State.currentPage)
    end
end


toggleFavorite = function(emoteId, emoteName)
    local found = false
    local index = 0

    for i, fav in pairs(State.favoriteEmotes) do
        if tostring(fav.id) == tostring(emoteId) then
            found = true
            index = i
            break
        end
    end

    if found then
        table.remove(State.favoriteEmotes, index)
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = '🗑️ Removed "' .. emoteName .. '" from favorites',
            Duration = 3
        })
    else
        table.insert(State.favoriteEmotes, {
            id = emoteId,
            name = emoteName .. " - ⭐"
        })
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = '✅ Added "' .. emoteName .. '" to favorites',
            Duration = 3
        })
    end

    State.EmotePages.Sets[State.currentEmotePageName] = DeepCopy(State.favoriteEmotes)
    State.SaveEmotePages(State.EmotePages)

    State.favoriteSetVersion = State.favoriteSetVersion + 1
    State.totalPages = calculateTotalPages()
    updatePageDisplay()
    updateEmotes()
    updateAllFavoriteIcons()
end


toggleFavoriteAnimation = function(animationData)
    local found = false
    local index = 0

    for i, fav in pairs(State.favoriteAnimations) do
        if fav.id == animationData.id then
            found = true
            index = i
            break
        end
    end

    if found then
        table.remove(State.favoriteAnimations, index)
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = '🗑️ Removed "' .. animationData.name .. '" from favorites',
            Duration = 3
        })
    else
        table.insert(State.favoriteAnimations, {
            id = animationData.id,
            name = animationData.name .. " - ⭐",
            bundledItems = animationData.bundledItems,
            isCustomSet = IsCustomSetData(animationData),
            customSetName = IsCustomSetData(animationData) and (type(animationData.name) == "string" and animationData.name:gsub("%s*%-.*$", "") or animationData.name) or nil
        })
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = '✅ Added "' .. animationData.name .. '" to favorites',
            Duration = 3
        })
    end

    State.favoriteSetVersion = State.favoriteSetVersion + 1
    
    pcall(function()
        if not isfolder("7yd7") then makefolder("7yd7") end
        writefile(State.favoriteAnimationsFileName, HttpService:JSONEncode(State.favoriteAnimations))
    end)

    State.totalPages = calculateTotalPages()
    updatePageDisplay()
    updateAnimations()
    updateAllFavoriteIcons()
end



function setupEmoteClickDetection()
    if State.isMonitoringClicks then
        return
    end
    
    State.emoteMonitorToken = State.emoteMonitorToken + 1
    local token = State.emoteMonitorToken

    local function monitorEmotes()
        while State.favoriteEnabled and State.currentMode == "emote" and State.emoteMonitorToken == token do
            local success, frontFrame = pcall(function()
                return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
            end)

            if success and frontFrame then
                for _, connection in pairs(State.emoteClickConnections) do
                    if connection then
                        connection:Disconnect()
                    end
                end
                State.emoteClickConnections = {}

                local randomActive = isRandomSlotActive()
                for _, child in pairs(frontFrame:GetChildren()) do
                    if child:IsA("ImageLabel") and child.Image ~= "" and (not randomActive or child.Name ~= "1") then
                        local imageUrl = child.Image
                        local assetId = extractAssetId(imageUrl)
                        if assetId then
                            local isFavorite = isInFavorites(assetId)
                            updateFavoriteIcon(child, assetId, isFavorite)
                        end
                    end
                end

                applyEmotesButtonsActiveState()
            end

            task.wait(0.1)
        end
    end

    if State.favoriteEnabled then
        State.isMonitoringClicks = true
        task.spawn(monitorEmotes)
    end
end

State.DefaultAnimSnapshots = State.DefaultAnimSnapshots or setmetatable({}, {__mode = "k"})

-- guarda as animações originais do personagem antes da 1ª troca (para poder remover depois)
function captureDefaultAnimSnapshot(animate)
    if not animate or State.DefaultAnimSnapshots[animate] then return end
    local snap = {}
    for _, folder in ipairs(animate:GetChildren()) do
        local items = {}
        for _, obj in ipairs(folder:GetChildren()) do
            if obj:IsA("Animation") then
                local weights = {}
                for _, w in ipairs(obj:GetChildren()) do
                    if w:IsA("NumberValue") and w.Name == "Weight" then
                        table.insert(weights, w.Value)
                    end
                end
                table.insert(items, {name = obj.Name, id = obj.AnimationId, weights = weights})
            end
        end
        if #items > 0 then snap[folder.Name] = items end
    end
    State.DefaultAnimSnapshots[animate] = snap
end

-- tocar na animação que já está ativa: tira a animação e esquece (não volta ao morrer)
function removeAppliedAnimation()
    local char = game.Players.LocalPlayer.Character
    local animate = char and char:FindFirstChild("Animate")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    getgenv().lastPlayedAnimation = nil
    Config.LastPlayedAnimationData = nil
    task.spawn(SaveConfig)
    local snap = animate and State.DefaultAnimSnapshots[animate]
    if animate and snap then
        for folderName, items in pairs(snap) do
            local folder = animate:FindFirstChild(folderName)
            if folder then
                for _, obj in ipairs(folder:GetChildren()) do
                    if obj:IsA("Animation") then obj:Destroy() end
                end
                for _, it in ipairs(items) do
                    local a = Instance.new("Animation")
                    a.Name = it.name
                    a.AnimationId = it.id
                    for _, wv in ipairs(it.weights) do
                        local nv = Instance.new("NumberValue")
                        nv.Name = "Weight"
                        nv.Value = wv
                        nv.Parent = a
                    end
                    a.Parent = folder
                end
            end
        end
        State.appliedAnimate = nil
        if hum and hum.MoveDirection.Magnitude == 0 then
            animate.Disabled = true
            animate.Disabled = false
        end
    end
end

function applyOrRemoveAnimation(itemData)
    local char = game.Players.LocalPlayer.Character
    local animate = char and char:FindFirstChild("Animate")
    local last = getgenv().lastPlayedAnimation
    if last and itemData and tostring(last.id) == tostring(itemData.id)
        and animate and State.appliedAnimate == animate then
        removeAppliedAnimation()
    else
        applyAnimation(itemData)
    end
end

-- depois de respawnar, garante a animação mesmo se o jogo trocar o Animate
function persistAnimationLoop(char)
    task.spawn(function()
        task.wait(2)
        for _ = 1, 10 do
            if not char or not char.Parent then return end
            if not (getgenv().autoReloadEnabled and getgenv().lastPlayedAnimation) then return end
            local animate = char:FindFirstChild("Animate")
            if animate and State.appliedAnimate ~= animate then
                pcall(applyAnimation, getgenv().lastPlayedAnimation)
            end
            task.wait(1)
        end
    end)
end

applyAnimation = function(animationData)
    local player = game.Players.LocalPlayer
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:FindFirstChild("Humanoid")
    local animate = character:FindFirstChild("Animate")
    
    if not animate or not humanoid then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Animation Error',
            Content = '❌ Animate or Humanoid not found',
            Duration = 3
        })
        return
    end
    
    local bundleId = animationData.id
    local bundledItems = animationData.bundledItems

    getgenv().lastPlayedAnimation = animationData
    Config.LastPlayedAnimationData = animationData
    task.spawn(SaveConfig)
    
        if not bundledItems and not animationData.isCustomSet then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Animation Error', 
            Content = '??? No bundled items found',
            Duration = 3
        })
        return
    end
    
    if animationData.isCustomSet and not bundledItems then
        bundledItems = {"Custom-Animation"}
    end
    
    for _, track in pairs(humanoid:GetPlayingAnimationTracks()) do
        track:Stop()
    end
    
    local cacheKey = tostring(bundleId)
    local mappings = State.AnimationCache[cacheKey]
    
    if mappings and #mappings > 0 and mappings._version ~= 2 then
        mappings = nil
    end
    
        if animationData.isCustomSet then
            mappings = buildCustomSetMappings(GetCustomSetName(animationData) or animationData.name)
            if #mappings > 0 then
                mappings._version = 2
                State.AnimationCache[cacheKey] = mappings
                task.spawn(saveAnimationCache)
            end
    elseif not mappings then
        mappings = resolveAnimationMappings(bundledItems)
        if #mappings > 0 then
            mappings._version = 2
            State.AnimationCache[cacheKey] = mappings
            task.spawn(saveAnimationCache)
        end
    end
    
    if #mappings == 0 then return end
    captureDefaultAnimSnapshot(animate)
    
    local sorted = {}
    for _, m in ipairs(mappings) do
        if m.category:lower() == "idle" then
            table.insert(sorted, 1, m)
        else
            table.insert(sorted, m)
        end
    end
    
    local function applyAnimationToObject(animObj, animId, weights)
        if not animObj or not animObj:IsA("Animation") then return end

        animObj.AnimationId = animId

        if weights ~= nil then
            for _, child in ipairs(animObj:GetChildren()) do
                if child:IsA("NumberValue") and child.Name == "Weight" then
                    child:Destroy()
                end
            end
            for _, wVal in ipairs(weights) do
                local w = Instance.new("NumberValue")
                w.Name = "Weight"
                w.Value = wVal
                w.Parent = animObj
            end
        end
    end

    local mappingMap = {}
    for _, m in ipairs(sorted) do
        local cat = m.category:lower()
        if not mappingMap[cat] then
            mappingMap[cat] = { folderName = m.category, items = {} }
        end
        mappingMap[cat].items[m.name:lower()] = m
    end

    for cat, data in pairs(mappingMap) do
        local categoryFolder = animate:FindFirstChild(data.folderName)
        if not categoryFolder then
            continue
        end

        local items = data.items

        local sourceByName = {}
        for name, m in pairs(items) do
            sourceByName[name] = m
        end

        for _, animObj in ipairs(categoryFolder:GetChildren()) do
            if animObj:IsA("Animation") then
                local lowerName = animObj.Name:lower()
                local m = sourceByName[lowerName]
                if m then
                    sourceByName[lowerName] = nil
                    applyAnimationToObject(animObj, m.animationId, m.weights)
                    if animObj.Name ~= m.name then
                        animObj.Name = m.name
                    end
                else
                    animObj:Destroy()
                end
            end
        end

        for name, m in pairs(sourceByName) do
            local animObj = Instance.new("Animation")
            animObj.Name = m.name
            applyAnimationToObject(animObj, m.animationId, m.weights)
            animObj.Parent = categoryFolder
        end
    end
    
    if humanoid.MoveDirection.Magnitude == 0 then
        animate.Disabled = true
        animate.Disabled = false
    end
    State.appliedAnimate = animate
end

function playAnimationPreview(animationData)
    local _, humanoid = getCharacterAndHumanoid()
    if not humanoid then return false end
    local animator = humanoid:FindFirstChild("Animator")
    if not animator then return false end

    local bundledItems = animationData and animationData.bundledItems
    if not bundledItems then return false end
    
    local bundleId = animationData.id
    local cacheKey = tostring(bundleId)
    local mappings = State.AnimationCache[cacheKey]
    
    if not mappings then
        mappings = resolveAnimationMappings(bundledItems)
        if #mappings > 0 then
            State.AnimationCache[cacheKey] = mappings
            task.spawn(saveAnimationCache)
        end
    end
    
    if #mappings == 0 then return false end
    
    local m = mappings[1]
    local animation = Instance.new("Animation")
    animation.AnimationId = m.animationId
    local ok, track = pcall(function()
        return animator:LoadAnimation(animation)
    end)
    if ok and track then
        track.Priority = Enum.AnimationPriority.Action
        track.Looped = true
        if State.speedEmoteEnabled or State.emotesWalkEnabled then
            track:Play()
        end
        State.currentEmoteTrack = track
        if State.speedEmoteEnabled then
            local speedVal = tonumber(UI.SpeedBox.Text) or Config.EmoteSpeed or 1
            track:AdjustSpeed(speedVal)
        end
        return true
    end

    return false
end

handleSectorAction = function(index)
    if tick() - State.lastActionTick < 0.25 then return end
    State.lastActionTick = tick()

    if State.customAnimationEditorActive and (not State.customAnimationEditingKey or not State.customAnimationEditingName or not (State.CustomAnimOverlay and State.CustomAnimOverlay.Parent)) then
        if State.exitCustomAnimationEditor then
            State.exitCustomAnimationEditor()
        else
            State.customAnimationEditorActive = false
        end
    end

    local randomActive = isRandomSlotActive()
    if index == 1 and randomActive then
        local itemData = pickRandomItemForMode()
        if not itemData then
            NERO_EMO_NOTIFY({
                Title = '7yd7 | Random',
                Content = '? No valid random item found',
                Duration = 3
            })
            return
        end
        State.lastRadialActionTime = tick()

        if State.customAnimationEditorActive then
            local animIdToSave = itemData.id
            local cat = State.customAnimationEditingKey
            local name = State.customAnimationEditingName
            if State.CustomAnimations.Sets[State.currentCustomAnimationName] and cat and name then
                if State.currentMode == "emote" or (State.currentMode == "animation" and not itemData.bundledItems) then
                    local resolved = resolveEmoteToAnimationId(itemData.id)
                    if resolved then animIdToSave = resolved end
                end
                if not State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] then
                    State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] = {}
                end
                State.CustomAnimations.Sets[State.currentCustomAnimationName][cat][name] = animIdToSave
                State.SaveCustomAnimations(State.CustomAnimations)
                NERO_EMO_NOTIFY({ Title = "7yd7 | Saved", Content = "✅ Saved " .. name, Duration = 3 })
                if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
                if refreshCustomAnimationState then refreshCustomAnimationState(true) end
                State.exitCustomAnimationEditor()
            end
            return
        end

        if State.favoriteEnabled then
            if State.currentMode == "animation" then
                if not isInFavorites(itemData.id) then
                    toggleFavoriteAnimation(itemData)
                end
            else
                if not isInFavorites(itemData.id) then
                    toggleFavorite(itemData.id, itemData.name)
                end
            end
            return
        end

        if State.currentMode == "animation" then
            if stopCurrentEmote then stopCurrentEmote() end
            applyOrRemoveAnimation(itemData)
            State.lastRandomAnimationId = itemData.id
            if not State.favoriteEnabled then
                pcall(function()
                    game:GetService("GuiService"):SetEmotesMenuOpen(false)
                end)
                pcall(function()
                    game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false
                end)
            end
        else
            local _, hum = getCharacterAndHumanoid()
            if hum then
                pcall(function()
                    game:GetService("GuiService"):SetEmotesMenuOpen(false)
                end)
                pcall(function()
                    game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false
                end)
                playRandomEmote(hum, itemData.id)
                State.lastRandomEmoteId = itemData.id
            end
        end
        return
    end

    if State.currentMode == "animation" then
        rebuildAnimationNormalCache()
    else
        rebuildEmoteNormalCache()
    end

    local function getEmoteAtIndex(idx)
        local categories = getCategoryStats()
        local accumulatedPages = 0
        
        for _, cat in ipairs(categories) do
            if State.currentPage <= accumulatedPages + cat.pages then
                local adjustedPage = State.currentPage - accumulatedPages
                local pageItems = getListSlice(cat.list, adjustedPage, cat.hasRandom)
                return pageItems[idx]
            end
            accumulatedPages = accumulatedPages + cat.pages
        end
        return nil
    end

    local slotOffset = randomActive and 1 or 0
    local itemData = getEmoteAtIndex(index - slotOffset)
    if not itemData then return end

    State.lastRadialActionTime = tick()

    if State.customAnimationEditorActive then
        local animIdToSave = itemData.id
        local cat = State.customAnimationEditingKey
        local name = State.customAnimationEditingName

        if State.currentMode == "emote" or (State.currentMode == "animation" and not itemData.bundledItems) then
            local resolved = resolveEmoteToAnimationId(itemData.id)
            if resolved then animIdToSave = resolved end
        end

        if State.currentMode == "animation" and itemData.bundledItems then
            local resolved = resolveAnimationMappings(itemData.bundledItems)
            if resolved and #resolved > 0 then
                local match
                for _, m in ipairs(resolved) do
                    if m.category:lower() == cat:lower() and m.name:lower() == name:lower() then
                        match = m
                        break
                    end
                end
                if not match then
                    for _, m in ipairs(resolved) do
                        if m.category:lower() == cat:lower() then
                            match = m
                            break
                        end
                    end
                end
                if match then
                    local extractedId = tonumber(urlToId(match.animationId))
                    if extractedId then
                        animIdToSave = extractedId
                    end
                end
                
                if animIdToSave == itemData.id and resolved[1] then
                    animIdToSave = tonumber(urlToId(resolved[1].animationId)) or itemData.id
                end
            end
        end

        if State.CustomAnimations.Sets[State.currentCustomAnimationName] and cat and name then
            if not State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] then
                State.CustomAnimations.Sets[State.currentCustomAnimationName][cat] = {}
            end
            State.CustomAnimations.Sets[State.currentCustomAnimationName][cat][name] = animIdToSave
            State.SaveCustomAnimations(State.CustomAnimations)
            NERO_EMO_NOTIFY({ Title = "7yd7 | Saved", Content = "✅ Saved " .. name, Duration = 3 })
            
            if State.RefreshCustomAnimUI then State.RefreshCustomAnimUI() end
            if refreshCustomAnimationState then refreshCustomAnimationState(true) end
            State.exitCustomAnimationEditor()
        end
        return
    end

    if State.favoriteEnabled then
        if State.currentMode == "animation" then
            toggleFavoriteAnimation(itemData)
        else
            toggleFavorite(itemData.id, itemData.name)
        end
    else
        if State.currentMode == "animation" then
            applyOrRemoveAnimation(itemData)
            pcall(function()
                game:GetService("GuiService"):SetEmotesMenuOpen(false)
            end)
            pcall(function()
                game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false
            end)
        else
            local _, hum = getCharacterAndHumanoid()
            if hum then
                if playRandomEmote then
                    playRandomEmote(hum, itemData.id)
                elseif playEmote then
                    playEmote(hum, itemData.id)
                end
            end
        end
    end

end

function clearAnimationSlotImages()
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    if not success or not frontFrame then
        return
    end

    for i = 1, State.itemsPerPage do
        local child = frontFrame:FindFirstChild(tostring(i))
        if child and child:IsA("ImageLabel") then
            local idValue = child:FindFirstChild("AnimationID")
            if idValue then
                idValue:Destroy()
            end
            if child.Image and child.Image:find("rbxthumb://type=BundleThumbnail") then
                child.Image = ""
            end
        end
    end
end


function monitorAnimations(token)
    while State.currentMode == "animation" and State.animationMonitorToken == token do
        local success, frontFrame = pcall(function()
            return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
        end)
        
        if success and frontFrame then
            for _, connection in pairs(State.emoteClickConnections) do
                if connection then
                    connection:Disconnect()
                end
            end
            State.emoteClickConnections = {}
            
            local favoritesToUse = _G.filteredFavoritesAnimationsForDisplay or State.favoriteAnimations
            local hasFavorites = #favoritesToUse > 0
            local favoritePagesCount = hasFavorites and calcPagesForList(#favoritesToUse, true) or 0
            local isInFavoritesPages = State.currentPage <= favoritePagesCount
            
            local currentPageAnimations = {}
            
            if isInFavoritesPages and hasFavorites then
                currentPageAnimations = getListSlice(favoritesToUse, State.currentPage, true)
            else
                local normalAnimations = {}
                for _, animation in pairs(State.filteredAnimations) do
                    if not isInFavorites(animation.id) then
                        table.insert(normalAnimations, animation)
                    end
                end
                
                local adjustedPage = State.currentPage - favoritePagesCount
                local isFirstNormalList = (favoritePagesCount == 0)
                currentPageAnimations = getListSlice(normalAnimations, adjustedPage, isFirstNormalList)
            end
            
            local randomActive = isRandomSlotActive()
            local buttonIndex = 1
            for _, child in pairs(frontFrame:GetChildren()) do
                if child:IsA("ImageLabel") and (not randomActive or child.Name ~= "1") then
                    if buttonIndex <= #currentPageAnimations then
                        local animationData = currentPageAnimations[buttonIndex]
                        
                        if State.favoriteEnabled then
                            local isFavorite = isInFavorites(animationData.id)
                            updateFavoriteIcon(child, animationData.id, isFavorite)
                        else
                            local favoriteIcon = child:FindFirstChild("FavoriteIcon")
                            if favoriteIcon then
                                favoriteIcon:Destroy()
                            end
                        end
                        buttonIndex = buttonIndex + 1
                    else
                        local favoriteIcon = child:FindFirstChild("FavoriteIcon")
                        if favoriteIcon then
                            favoriteIcon:Destroy()
                        end
                    end
                end
            end

        end
        
        task.wait(0.1)
    end
end

function stopEmoteClickDetection()
    State.isMonitoringClicks = false
    State.emoteMonitorToken = State.emoteMonitorToken + 1
    State.animationMonitorToken = State.animationMonitorToken + 1
    
    for _, connection in pairs(State.emoteClickConnections) do
        if connection then
            connection:Disconnect()
        end
    end
    State.emoteClickConnections = {}
    
    local success, frontFrame = pcall(function()
        return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
    end)
    
    if success and frontFrame then
        for _, child in pairs(frontFrame:GetChildren()) do
            if child:IsA("ImageLabel") then
                local clickDetector = child:FindFirstChild("ClickDetector")
                if clickDetector then
                    clickDetector:Destroy()
                end
                
                local favoriteIcon = child:FindFirstChild("FavoriteIcon")
                if favoriteIcon then
                    favoriteIcon:Destroy()
                end
            end
        end
        applyEmotesButtonsActiveState()
    end
end


function fetchAllEmotes()
    if State.isLoading then
        return
    end
    State.isLoading = true

    local function applyData(data, total)
        State.emotesData = data
        State.totalEmotesLoaded = total
        State.originalEmotesData = State.emotesData
        State.filteredEmotes = State.emotesData
        State.emoteCacheVersion = State.emoteCacheVersion + 1
        State.totalPages = calculateTotalPages()
        State.currentPage = 1
        updatePageDisplay()
        updateEmotes()
        State.isLoading = false
    end

    local function fetchFromUrl()
        local success, result = pcall(function()
            local jsonContent = game:HttpGet("https://raw.githubusercontent.com/7yd7/sniper-Emote/refs/heads/test/EmoteSniper.json")
            if jsonContent and jsonContent ~= "" then
                local data = HttpService:JSONDecode(jsonContent)
                return data.data or {}
            else
                return nil
            end
        end)

        if success and result then
            local emoteData = {}
            local total = 0
            for _, item in pairs(result) do
                local id = tonumber(item.id)
                if id and id > 0 then
                    table.insert(emoteData, {id = id, name = item.name or ("Emote_" .. id)})
                    total = total + 1
                end
            end
            if #emoteData > 0 then
                pcall(function()
                    if not isfolder("7yd7") then makefolder("7yd7") end
                    writefile(State.EmoteDataCachePath, HttpService:JSONEncode(emoteData))
                end)
                return emoteData, total
            end
        end
        return nil, nil
    end

    local cacheData = nil
    pcall(function()
        if isfile and isfile(State.EmoteDataCachePath) then
            local json = readfile(State.EmoteDataCachePath)
            local decoded = HttpService:JSONDecode(json)
            if type(decoded) == "table" and #decoded > 0 then
                cacheData = decoded
            end
        end
    end)

    if cacheData then
        applyData(cacheData, #cacheData)
    else
        State.emotesData = {{id = 3360686498, name = "Stadium"},{id = 3360692915, name = "Tilt"},{id = 3576968026, name = "Shrug"},{id = 3360689775, name = "Salute"}}
        State.totalEmotesLoaded = #State.emotesData
        State.originalEmotesData = State.emotesData
        State.filteredEmotes = State.emotesData
        State.emoteCacheVersion = State.emoteCacheVersion + 1
        State.totalPages = calculateTotalPages()
        State.currentPage = 1
        updatePageDisplay()
        updateEmotes()
        State.isLoading = false
    end

    task.spawn(function()
        while NEMO.on and NEMO.gen == NEMO_GEN do
            local emoteData, total = fetchFromUrl()
            if emoteData then
                applyData(emoteData, total)
                NERO_EMO_NOTIFY({Title = '7yd7 | Emote', Content = "📦 Emotes loaded", Duration = 3})
                return
            end
            task.wait(3)
        end
    end)
end

function fetchAllAnimations()
    if State.isLoading then
        return
    end
    State.isLoading = true
    State.animationsData = {}

    local function processCustomSets()
        if State.CustomAnimations and State.CustomAnimations.Order then
            for idx, customSetName in ipairs(State.CustomAnimations.Order) do
                if customSetName ~= "Default" and State.CustomAnimations.Sets[customSetName] then
                    local fakeId = -1000 - idx
                    local customSetData = State.CustomAnimations.Sets[customSetName]
                    local mappings = {}
                    for cat, anims in pairs(customSetData) do
                        if cat ~= "__meta" then
                            for name, id in pairs(anims) do
                                if tostring(id) ~= "0" then
                                    table.insert(mappings, {category = cat, name = name, animationId = "rbxassetid://" .. id})
                                end
                            end
                        end
                    end
                    mappings._version = 2
                    State.AnimationCache[tostring(fakeId)] = mappings

                    local customAnimationData = {
                        id = fakeId,
                        name = customSetName,
                        bundledItems = {"Custom-Animation"},
                        isCustomSet = true
                    }
                    table.insert(State.animationsData, 1, customAnimationData)
                end
            end
        end
    end

    local function finalize()
        State.originalAnimationsData = State.animationsData
        State.filteredAnimations = State.animationsData
        State.animationCacheVersion = State.animationCacheVersion + 1
        State.isLoading = false
    end

    processCustomSets()
    finalize()

    task.spawn(function()
        local success, result = pcall(function()
            local jsonContent = game:HttpGet("https://raw.githubusercontent.com/7yd7/sniper-Emote/refs/heads/test/AnimationSniper.json")
            if jsonContent and jsonContent ~= "" then
                local data = HttpService:JSONDecode(jsonContent)
                return data.data or {}
            end
            return nil
        end)

        local offsaleSuccess, offsaleResult
        if offsaleAnimationJson then
            offsaleSuccess, offsaleResult = pcall(function()
                local jsonContent = game:HttpGet("https://raw.githubusercontent.com/7yd7/sniper-Emote/refs/heads/test/AnimationSniperoffsale.json")
                if jsonContent and jsonContent ~= "" then
                    local data = HttpService:JSONDecode(jsonContent)
                    return data.data or {}
                end
                return nil
            end)
        end

        if success or offsaleSuccess then
            local animationsData = {}
            local seenIds = {}

            if success and result then
                for _, item in pairs(result) do
                    local id = tonumber(item.id)
                    if id and id > 0 then
                        seenIds[id] = true
                        table.insert(animationsData, {
                            id = id,
                            name = item.name or ("Animation_" .. id),
                            bundledItems = item.bundledItems
                        })
                    end
                end
            end

            if offsaleSuccess and offsaleResult then
                for _, item in pairs(offsaleResult) do
                    local id = tonumber(item.id)
                    if id and id > 0 and not seenIds[id] then
                        seenIds[id] = true
                        table.insert(animationsData, {
                            id = id,
                            name = item.name or ("Animation_Offsale_" .. id),
                            bundledItems = item.bundledItems
                        })
                    end
                end
            end

            local prevMode = State.currentMode
            State.animationsData = animationsData
            processCustomSets()
            finalize()
            State.totalPages = calculateTotalPages()
            if State.currentPage > State.totalPages then
                State.currentPage = State.totalPages
            end
            if prevMode == "animation" then
                if State.animationSearchTerm ~= "" and searchAnimations then
                    searchAnimations(State.animationSearchTerm)
                else
                    updatePageDisplay()
                    updateAnimations()
                end
            end
        end
    end)
end

local function smartSearchMatch(name, searchTerm)
    if not searchTerm or searchTerm == "" then return true end
    name = name:lower()
    searchTerm = searchTerm:lower()
    
    for word in searchTerm:gmatch("%S+") do
        if not name:find(word, 1, true) then
            return false
        end
    end
    return true
end

function searchEmotes(searchTerm)
    if State.isLoading then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Emote',
            Content = '⚠️ Loading please wait...',
            Duration = 5
        })
        return
    end

    searchTerm = searchTerm:lower()

    if searchTerm == "" then
        State.filteredEmotes = State.originalEmotesData
        State.emoteCacheVersion = State.emoteCacheVersion + 1
        if _G.originalFavoritesBackup then
            _G.originalFavoritesBackup = nil
        end
        _G.filteredFavoritesForDisplay = nil
    else
        local isIdSearch = searchTerm:match("^%d+$")
        
        local newFilteredList = {}
        
        if isIdSearch then
            for _, emote in pairs(State.originalEmotesData) do
                if tostring(emote.id) == searchTerm then
                    table.insert(newFilteredList, emote)
                end
            end
        else
            for _, emote in pairs(State.originalEmotesData) do
                if smartSearchMatch(emote.name, searchTerm) then
                    table.insert(newFilteredList, emote)
                end
            end
        end
        
        State.filteredEmotes = newFilteredList
        State.emoteCacheVersion = State.emoteCacheVersion + 1

        if not isIdSearch then
            if not _G.originalFavoritesBackup then
                _G.originalFavoritesBackup = {}
                for i, favorite in pairs(State.favoriteEmotes) do
                    _G.originalFavoritesBackup[i] = {
                        id = favorite.id,
                        name = favorite.name
                    }
                end
            end

            _G.filteredFavoritesForDisplay = {}
            for _, favorite in pairs(State.favoriteEmotes) do
                if smartSearchMatch(favorite.name, searchTerm) then
                    table.insert(_G.filteredFavoritesForDisplay, favorite)
                end
            end
        end
        applySearchSlot1Image()
    end

    State.totalPages = calculateTotalPages()
    State.currentPage = 1
    updatePageDisplay()
    updateEmotes()
end

function searchAnimations(searchTerm)
    if State.isLoading then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Animation',
            Content = '⚠️ Loading please wait...',
            Duration = 5
        })
        return
    end

    searchTerm = searchTerm:lower()

    if searchTerm == "" then
        State.filteredAnimations = State.originalAnimationsData
        State.animationCacheVersion = State.animationCacheVersion + 1
        if _G.originalAnimationFavoritesBackup then
            _G.originalAnimationFavoritesBackup = nil
        end
        _G.filteredFavoritesAnimationsForDisplay = nil
    else
        local isIdSearch = searchTerm:match("^%d+$")
        
        local newFilteredList = {}
        
        if isIdSearch then
            for _, animation in pairs(State.originalAnimationsData) do
                if tostring(animation.id) == searchTerm then
                    table.insert(newFilteredList, animation)
                end
            end
        else
            for _, animation in pairs(State.originalAnimationsData) do
                if smartSearchMatch(animation.name, searchTerm) then
                    table.insert(newFilteredList, animation)
                end
            end
        end
        
        State.filteredAnimations = newFilteredList
        State.animationCacheVersion = State.animationCacheVersion + 1

        if not isIdSearch then
            if not _G.originalAnimationFavoritesBackup then
                _G.originalAnimationFavoritesBackup = {}
                for i, favorite in pairs(State.favoriteAnimations) do
                    _G.originalAnimationFavoritesBackup[i] = {
                        id = favorite.id,
                        name = favorite.name,
                        bundledItems = favorite.bundledItems
                    }
                end
            end

            _G.filteredFavoritesAnimationsForDisplay = {}
            for _, favorite in pairs(State.favoriteAnimations) do
                if smartSearchMatch(favorite.name, searchTerm) then
                    table.insert(_G.filteredFavoritesAnimationsForDisplay, favorite)
                end
            end
        end
        applySearchSlot1Image()
    end

    State.totalPages = calculateTotalPages()
    State.currentPage = 1
    updatePageDisplay()
    updateAnimations()
end

findCustomAnimationDataByName = function(setName)
    if not setName or setName == "Default" then
        return nil
    end

    for _, animationData in ipairs(State.originalAnimationsData or {}) do
        if animationData.isCustomSet and animationData.name == setName then
            return animationData
        end
    end

    for _, animationData in ipairs(State.animationsData or {}) do
        if animationData.isCustomSet and animationData.name == setName then
            return animationData
        end
    end

    return nil
end

refreshCustomAnimationState = function(applySelectedSet)
    local activeSearch = State.animationSearchTerm or ""
    local previousPage = State.currentPage

    fetchAllAnimations()

    if activeSearch ~= "" then
        searchAnimations(activeSearch)
    else
        State.filteredAnimations = State.originalAnimationsData
        State.animationCacheVersion = State.animationCacheVersion + 1
        State.totalPages = calculateTotalPages()
        local maxPage = math.max(State.totalPages, 1)
        if previousPage < 1 then
            State.currentPage = 1
        elseif previousPage > maxPage then
            State.currentPage = maxPage
        else
            State.currentPage = previousPage
        end
        updatePageDisplay()
        if State.currentMode == "animation" then
            updateAnimations()
        end
    end

    if applySelectedSet and State.currentCustomAnimationName ~= "Default" then
        local selectedAnimationData = findCustomAnimationDataByName(State.currentCustomAnimationName)
        if selectedAnimationData then
            pcall(function()
                applyAnimation(selectedAnimationData)
            end)
        end
    end
end

function goToPage(pageNumber)
    bumpImageUpdateToken()
    if pageNumber < 1 then
        State.currentPage = 1
    elseif pageNumber > State.totalPages then
        State.currentPage = State.totalPages
    else
        State.currentPage = pageNumber
    end
    updatePageDisplay()
    updateEmotes()
end

function previousPage()
    bumpImageUpdateToken()
    if State.currentPage <= 1 then
        State.currentPage = State.totalPages
    else
        State.currentPage = State.currentPage - 1
    end
    updatePageDisplay()
    updateEmotes()
end

function nextPage()
    bumpImageUpdateToken()
    if State.currentPage >= State.totalPages then
        State.currentPage = 1
    else
        State.currentPage = State.currentPage + 1
    end
    updatePageDisplay()
    updateEmotes()
end

function stopCurrentEmote()
    if State.currentEmoteTrack then
        State.currentEmoteTrack:Stop()
        State.currentEmoteTrack = nil
    end
end

playEmote = function(humanoid, emoteId)
    stopCurrentEmote()
    stopEmotes()

    local animation = Instance.new("Animation")
    animation.AnimationId = "rbxassetid://" .. emoteId

    local success, animTrack = pcall(function()
        return humanoid.Animator:LoadAnimation(animation)
    end)

    if success and animTrack then
        State.currentEmoteTrack = animTrack
        State.currentEmoteTrack.Priority = Enum.AnimationPriority.Action
        State.currentEmoteTrack.Looped = true
        task.wait(0.1)
        if State.speedEmoteEnabled or State.emotesWalkEnabled then
            State.currentEmoteTrack:Play()

            if State.speedEmoteEnabled then
                local speedValue = tonumber(UI.SpeedBox.Text) or 1
                State.currentEmoteTrack:AdjustSpeed(speedValue)
            end
        end
    end
end

playRandomEmote = function(humanoid, emoteId)
    stopCurrentEmote()
    stopEmotes()

    local ok, track = pcall(function()
        return humanoid:PlayEmoteAndGetAnimTrackById(emoteId)
    end)
    if ok and track and typeof(track) == "Instance" and track:IsA("AnimationTrack") then
        State.currentEmoteTrack = track
        if State.speedEmoteEnabled then
            local speedVal = tonumber(UI.SpeedBox.Text) or Config.EmoteSpeed or 1
            track:AdjustSpeed(speedVal)
        end
    end
end

function onCharacterAdded(character)
    State.currentCharacter = character
    stopCurrentEmote()

    local humanoid = character:WaitForChild("Humanoid")
    local animator = humanoid:WaitForChild("Animator")

    if getgenv().autoReloadEnabled and getgenv().lastPlayedAnimation then
        task.spawn(function()
            local player = game.Players.LocalPlayer
            if not player:HasAppearanceLoaded() then
                player.CharacterAppearanceLoaded:Wait()
            end
            local animate = character:WaitForChild("Animate")
            character:WaitForChild("HumanoidRootPart")
            applyAnimation(getgenv().lastPlayedAnimation)
            NERO_EMO_NOTIFY({
                Title = '7yd7 | Auto Reload Animation',
                Content = '🔄 The last animation was automatically \n reapplied',
                Duration = 3
            })
            
            local lastAnim = getgenv().lastPlayedAnimation
            local cacheKey = tostring(lastAnim.id)
            local changed = false
            for i = 1, 7 do
                task.wait(0.01)
                if not character or not character.Parent or not humanoid then break end
                local mappings = State.AnimationCache[cacheKey]
                if not mappings and lastAnim.isCustomSet then
                    mappings = buildCustomSetMappings(GetCustomSetName and GetCustomSetName(lastAnim) or lastAnim.name)
                end
                if mappings and animate and animate.Parent then
                    for _, m in ipairs(mappings) do
                        local categoryFolder = animate:FindFirstChild(m.category)
                        if categoryFolder then
                            for _, animObj in ipairs(categoryFolder:GetChildren()) do
                                if animObj:IsA("Animation") and animObj.Name:lower() == m.name:lower() then
                                    if animObj.AnimationId ~= m.animationId then
                                        animObj.AnimationId = m.animationId
                                        if m.weights ~= nil then
                                            for _, child in ipairs(animObj:GetChildren()) do
                                                if child:IsA("NumberValue") and child.Name == "Weight" then
                                                    child:Destroy()
                                                end
                                            end
                                            for _, wVal in ipairs(m.weights) do
                                                local w = Instance.new("NumberValue")
                                                w.Name = "Weight"
                                                w.Value = wVal
                                                w.Parent = animObj
                                            end
                                        end
                                        changed = true
                                    end
                                end
                            end
                        end
                    end
                end
            end
            if changed and humanoid.MoveDirection.Magnitude == 0 then
                animate.Disabled = true
                animate.Disabled = false
            end
        end)
    end

    if getgenv().autoReloadEnabled and getgenv().lastPlayedAnimation then
        persistAnimationLoop(character)
    end

    local function isAnyEmoteEnhanceActive()
        return State.emotesWalkEnabled or State.speedEmoteEnabled
    end

    local function handleFrozenToolEquip()
        State.toolEquipped = true
        refreshToolAnimationIds()
    end

    local function handleFrozenToolUnequip()
        State.toolEquipped = false
        refreshToolAnimationIds()
    end

    if character:FindFirstChildOfClass("Tool") then
        State.toolEquipped = true
    end
    refreshToolAnimationIds()

    NEMO_CONN(character.ChildAdded, function(child)
        if child:IsA("Tool") then
            handleFrozenToolEquip()
        end
    end)

    NEMO_CONN(character.ChildRemoved, function(child)
        if child:IsA("Tool") and not character:FindFirstChildOfClass("Tool") then
            handleFrozenToolUnequip()
        end
    end)

    NEMO_CONN(animator.AnimationPlayed, function(animationTrack)
        if isDancing(character, animationTrack) then
            local playedEmoteId = urlToId(animationTrack.Animation.AnimationId)
            if playedEmoteId == "" or playedEmoteId == "0" then return end

            if State.toolEquipped then
                return
            end

            if State.emotesWalkEnabled then
                if State.currentEmoteTrack then
                    local currentEmoteId = urlToId(State.currentEmoteTrack.Animation.AnimationId)
                    if currentEmoteId == playedEmoteId then
                        return
                    else
                        stopCurrentEmote()
                    end
                end

                playEmote(humanoid, playedEmoteId)

                if currentEmoteTrack then
                    NEMO_CONN(currentEmoteTrack.Ended, function()
                        if currentEmoteTrack == animationTrack then
                            currentEmoteTrack = nil
                        end
                    end)
                end
            end

            if State.speedEmoteEnabled and not State.emotesWalkEnabled then
                if State.currentEmoteTrack then
                    local currentEmoteId = urlToId(State.currentEmoteTrack.Animation.AnimationId)
                    if currentEmoteId == playedEmoteId then
                        return
                    else
                        stopCurrentEmote()
                    end
                end

                playEmote(humanoid, playedEmoteId)

                if currentEmoteTrack then
                    NEMO_CONN(currentEmoteTrack.Ended, function()
                        if currentEmoteTrack == animationTrack then
                            currentEmoteTrack = nil
                        end
                    end)
                end
            end
        end
    end)

    NEMO_CONN(humanoid.Died, function()
    if State.hudEditorActive and exitHUDEditor then exitHUDEditor() end
    State.emotesWalkEnabled = false
    State.speedEmoteEnabled = false
    State.favoriteEnabled = false
    State.toolEquipped = false
    State.currentEmoteTrack = nil

    stopEmotes()
        stopCurrentEmote()
    end)
end

function toggleEmoteWalk()
    State.emotesWalkEnabled = not State.emotesWalkEnabled
    ApplyFreezeButtonVisual()

    if State.emotesWalkEnabled then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Emote Freeze',
            Content = "🔒 Emote freeze ON",
            Duration = 5
        })

        task.wait(0.1)
        stopCurrentEmote()
        if State.currentEmoteTrack and State.currentEmoteTrack.IsPlaying then
            State.currentEmoteTrack:AdjustSpeed(1)
        end
    else
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Emote Freeze',
            Content = '🔓 Emote freeze OFF',
            Duration = 5
        })
        task.wait(0.1)
        stopCurrentEmote()

        if State.currentEmoteTrack and State.currentEmoteTrack.IsPlaying and State.speedEmoteEnabled then
            local speedValue = tonumber(UI.SpeedBox.Text) or 1
            State.currentEmoteTrack:AdjustSpeed(speedValue)
        elseif State.currentEmoteTrack and State.currentEmoteTrack.IsPlaying then
            State.currentEmoteTrack:AdjustSpeed(1)
        end
    end
end

function toggleSpeedEmote()
    State.speedEmoteEnabled = not State.speedEmoteEnabled
    updateSpeedBoxVisibility()

    if State.speedEmoteEnabled then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Speed Emote',
            Content = "⚡ Speed Emote ON",
            Duration = 5
        })
        task.wait(0.1)
        stopCurrentEmote()
    else
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Speed Emote',
            Content = '⚡ Speed Emote OFF',
            Duration = 5
        })
        task.wait(0.1)
        stopCurrentEmote()
    end

    Config.EmoteSpeedEnabled = State.speedEmoteEnabled
    Config.EmoteSpeed = tonumber(UI.SpeedBox.Text) or 1
    SaveConfig()
end

function toggleFavoriteMode()
    State.favoriteEnabled = not State.favoriteEnabled

    if State.favoriteEnabled then
        ApplyFavoriteButtonVisual()
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = "🔒 Favorite ON",
            Duration = 5
        })

        updateScriptPriorityOverlay()
        setEmotesButtonsActiveForFavorites()

        if State.currentMode == "emote" then
            setupEmoteClickDetection()
        else 
            updateAllFavoriteIcons()
        end
    else
        ApplyFavoriteButtonVisual()
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Favorite System',
            Content = '🔓 Favorite OFF',
            Duration = 3
        })
        
        if State.currentMode == "emote" then
            stopEmoteClickDetection()
        else
            updateAllFavoriteIcons()
        end
        clearCustomHitboxes()
        updateScriptPriorityOverlay()
    end

    pcall(function()
        local frontFrame = CoreGui.RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
        applyEmotesButtonsActiveState()
    end)
end

local clickCooldown = {}
local CLICK_COOLDOWN_TIME = 0.1

function safeButtonClick(buttonName, callback)
    if State.hudEditorActive then return end
    local currentTime = tick()
    if not clickCooldown[buttonName] or (currentTime - clickCooldown[buttonName]) > CLICK_COOLDOWN_TIME then
        clickCooldown[buttonName] = currentTime
        callback()
    end
end

function setupAnimationClickDetection()
    if State.isMonitoringClicks then
        return
    end
    
    if State.currentMode == "animation" then
        State.animationMonitorToken = State.animationMonitorToken + 1
        local token = State.animationMonitorToken
        State.isMonitoringClicks = true
        task.spawn(function()
            monitorAnimations(token)
        end)
    end
end

function toggleAutoReload()
    getgenv().autoReloadEnabled = not getgenv().autoReloadEnabled
    Config.AutoReloadEnabled = getgenv().autoReloadEnabled
    task.spawn(SaveConfig)
    
    if getgenv().autoReloadEnabled then
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Auto Reload Animation',
            Content = "🔄 Auto Reload ON",
            Duration = 5
        })
    else
        NERO_EMO_NOTIFY({
            Title = '7yd7 | Auto Reload Animation',
            Content = '🔄 Auto Reload OFF',
            Duration = 3
        })
    end
end

function connectEvents()
    disconnectAllConnections()

    if UI._1left then
        table.insert(State.guiConnections, UI._1left.MouseButton1Click:Connect(function()
            safeButtonClick("PrevPage", previousPage)
        end))
    end

    if UI._9right then
        table.insert(State.guiConnections, UI._9right.MouseButton1Click:Connect(function()
            safeButtonClick("NextPage", nextPage)
        end))
    end

    if UI._2Routenumber then
        table.insert(State.guiConnections, UI._2Routenumber.FocusLost:Connect(function(enterPressed)
            if State.hudEditorActive then return end
            local pageNum = tonumber(UI._2Routenumber.Text)
            if pageNum then
                goToPage(pageNum)
            else
                UI._2Routenumber.Text = tostring(State.currentPage)
            end
        end))
    end

    if UI.Search then
        table.insert(State.guiConnections, UI.Search.Changed:Connect(function(property)
            if State.hudEditorActive then return end
            if property == "Text" then
                if State.suppressSearch then
                    return
                end
                if State.currentMode == "emote" then
                    State.emoteSearchTerm = UI.Search.Text
                    searchEmotes(State.emoteSearchTerm)
                else
                    State.animationSearchTerm = UI.Search.Text
                    searchAnimations(State.animationSearchTerm)
                end
            end
        end))
    end

    local SECTOR_COUNT = 8
    local SECTOR_ANGLE = 360 / SECTOR_COUNT
    
    local function isAuthenticPageActive()
        if not (Config.AuthenticFirstPage and State.currentMode == "emote") then
            return false
        end
        local authenticEmotes = getgenv().OwnedAuthenticEmotes or {}
        local authenticPagesCount = calcPagesForList(#authenticEmotes, false)
        return #authenticEmotes > 0 and State.currentPage <= authenticPagesCount
    end

    table.insert(State.guiConnections, NEMO_CONN(UserInputService.InputBegan, function(input, gameProcessed)
        if State.hudEditorActive then return end
        if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
        
        local exists, emotesWheel = checkEmotesMenuExists()
        local isRecentlyVisible = (tick() - State.lastWheelVisibleTime < 0.15)
        if not (exists and (emotesWheel.Visible or isRecentlyVisible)) then return end

        
        local actualPos = Vector2.new(input.Position.X, input.Position.Y)

        local absPos = emotesWheel.AbsolutePosition
        local absSize = emotesWheel.AbsoluteSize

        local inXBounds = (actualPos.X >= absPos.X) and (actualPos.X <= absPos.X + absSize.X)
        local inYBounds = (actualPos.Y >= absPos.Y) and (actualPos.Y <= absPos.Y + absSize.Y)
        if not (inXBounds and inYBounds) then return end

        local center = absPos + (absSize / 2)
        local dx = actualPos.X - center.X
        local dy = actualPos.Y - center.Y

        local distance = math.sqrt(dx*dx + dy*dy)
        local radius = math.min(absSize.X, absSize.Y) * 0.5
        if distance > radius then return end
        local dynamicDeadzone = radius * 0.2
        if distance < dynamicDeadzone then return end

        local angle = math.deg(math.atan2(dy, dx))
        local correctedAngle = (angle + 90 + (SECTOR_ANGLE / 2)) % 360
        local index = math.floor(correctedAngle / SECTOR_ANGLE) + 1
        if not (State.favoriteEnabled or State.currentMode == "animation" or isAuthenticPageActive() or (index == 1 and isRandomSlotActive())) then return end

        handleSectorAction(index)
    end))

    local function bindWheelHotkeys()
        if not ContextActionService then return end

        local keyToIndex = {
            [Enum.KeyCode.One] = 1, [Enum.KeyCode.Two] = 2, [Enum.KeyCode.Three] = 3, [Enum.KeyCode.Four] = 4,
            [Enum.KeyCode.Five] = 5, [Enum.KeyCode.Six] = 6, [Enum.KeyCode.Seven] = 7, [Enum.KeyCode.Eight] = 8,
            [Enum.KeyCode.KeypadOne] = 1, [Enum.KeyCode.KeypadTwo] = 2, [Enum.KeyCode.KeypadThree] = 3, [Enum.KeyCode.KeypadFour] = 4,
            [Enum.KeyCode.KeypadFive] = 5, [Enum.KeyCode.KeypadSix] = 6, [Enum.KeyCode.KeypadSeven] = 7, [Enum.KeyCode.KeypadEight] = 8
        }

        local function onHotkey(actionName, inputState, inputObject)
            if inputState ~= Enum.UserInputState.Begin then return Enum.ContextActionResult.Pass end
            if State.hudEditorActive then return Enum.ContextActionResult.Pass end
            if UserInputService:GetFocusedTextBox() then return Enum.ContextActionResult.Pass end
            if State.customAnimationEditorActive and (not State.customAnimationEditingKey or not State.customAnimationEditingName or not (State.CustomAnimOverlay and State.CustomAnimOverlay.Parent)) then
                if State.exitCustomAnimationEditor then
                    State.exitCustomAnimationEditor()
                else
                    State.customAnimationEditorActive = false
                end
            end

            local index = keyToIndex[inputObject.KeyCode]
            if not index then return Enum.ContextActionResult.Pass end
            
            if isAuthenticPageActive() then
                return Enum.ContextActionResult.Pass
            end

            if not (State.favoriteEnabled or State.currentMode == "animation" or (index == 1 and isRandomSlotActive())) then
                return Enum.ContextActionResult.Pass
            end

            local exists, emotesWheel = checkEmotesMenuExists()
            local isRecentlyVisible = (tick() - State.lastWheelVisibleTime < 0.15)
            if not (exists and (emotesWheel.Visible or isRecentlyVisible)) then return Enum.ContextActionResult.Pass end

            local success, frontFrame = pcall(function()
                return game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Front.EmotesButtons
            end)
            if success and frontFrame then
                local target = frontFrame:FindFirstChild(tostring(index))
                if target and target:IsA("ImageLabel") and target.Image ~= "" then
                    handleSectorAction(index)
                    if State.currentMode == "animation" and not State.favoriteEnabled then
                        pcall(function()
                            game:GetService("GuiService"):SetEmotesMenuOpen(false)
                        end)
                        pcall(function()
                            game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false
                        end)
                    end
                    return Enum.ContextActionResult.Sink
                end
            end

            return Enum.ContextActionResult.Pass
        end

        ContextActionService:UnbindAction("7yd7_EmoteWheelHotkeys")
        ContextActionService:BindActionAtPriority(
            "7yd7_EmoteWheelHotkeys",
            onHotkey,
            false,
            (Enum.ContextActionPriority.High.Value + 50),
            Enum.KeyCode.One, Enum.KeyCode.Two, Enum.KeyCode.Three, Enum.KeyCode.Four,
            Enum.KeyCode.Five, Enum.KeyCode.Six, Enum.KeyCode.Seven, Enum.KeyCode.Eight,
            Enum.KeyCode.KeypadOne, Enum.KeyCode.KeypadTwo, Enum.KeyCode.KeypadThree, Enum.KeyCode.KeypadFour,
            Enum.KeyCode.KeypadFive, Enum.KeyCode.KeypadSix, Enum.KeyCode.KeypadSeven, Enum.KeyCode.KeypadEight
        )
    end

    bindWheelHotkeys()

    if UI.EmoteWalkButton then
        table.insert(State.guiConnections, UI.EmoteWalkButton.MouseButton1Click:Connect(function()
            safeButtonClick("EmoteWalk", toggleEmoteWalk)
        end))
    end

    if UI.Favorite then
        table.insert(State.guiConnections, UI.Favorite.MouseButton1Click:Connect(function()
            safeButtonClick("Favorite", toggleFavoriteMode)
        end))
    end

    if UI.SpeedEmote then
        table.insert(State.guiConnections, UI.SpeedEmote.MouseButton1Click:Connect(function()
            safeButtonClick("SpeedEmote", toggleSpeedEmote)
        end))
    end

    if UI.Reload then
        table.insert(State.guiConnections, UI.Reload.MouseButton1Click:Connect(function()
            safeButtonClick("AutoReload", toggleAutoReload)
        end))
    end

    if UI.Changepage then
        table.insert(State.guiConnections, UI.Changepage.MouseButton1Click:Connect(function()
            safeButtonClick("ChangePage", function()
                stopEmoteClickDetection()
                if State.animImageSpamConn then
                    State.animImageSpamConn:Disconnect()
                    State.animImageSpamConn = nil
                    State.animImageSpamMap = nil
                    State.animImageSpamTicks = nil
                    State.animImageSpamToken = State.animImageSpamToken + 1
                end
                
                if State.currentMode == "emote" then
                    State.savedEmotePage = State.currentPage
                    State.currentMode = "animation"
                    
                    local function applyAnimationModeUI()
                        State.suppressSearch = true
                        UI.Search.Text = State.animationSearchTerm
                        State.suppressSearch = false
                        if State.animationSearchTerm ~= "" then
                            searchAnimations(State.animationSearchTerm)
                        end
                        State.currentPage = State.savedAnimPage
                        State.totalPages = calculateTotalPages()
                        updatePageDisplay()
                        updateEmotes() 
                        updateScriptPriorityOverlay()
                        State.animationMonitorToken = State.animationMonitorToken + 1
                        local token = State.animationMonitorToken
                        State.isMonitoringClicks = true
                        task.spawn(function()
                            monitorAnimations(token)
                        end)
                    end

                    applyAnimationModeUI()
                    
                    local beforeVersion = State.animationCacheVersion
                    task.spawn(function()
                        fetchAllAnimations()
                        if State.currentMode ~= "animation" then return end
                        if State.animationCacheVersion ~= beforeVersion then
                            applyAnimationModeUI()
                        end
                    end)
                    
                    NERO_EMO_NOTIFY({
                        Title = '7yd7 | Animation',
                        Content = '📄 Changed to Emote > Animation Mode',
                        Duration = 3
                    })

                else
                    State.savedAnimPage = State.currentPage
                    State.currentMode = "emote"
                    clearCustomHitboxes()
                    State.suppressSearch = true
                    UI.Search.Text = State.emoteSearchTerm
                    State.suppressSearch = false
                    if State.emoteSearchTerm ~= "" and searchEmotes then
                        searchEmotes(State.emoteSearchTerm)
                    end
                    State.currentPage = State.savedEmotePage
                    State.totalPages = calculateTotalPages()
                    updatePageDisplay() 
                    updateEmotes()
                    updateScriptPriorityOverlay()
                    
                    if State.favoriteEnabled then
                        setupEmoteClickDetection()
                    end
                    
                    NERO_EMO_NOTIFY({
                        Title = '7yd7 | Emote', 
                        Content = '📄 Changed to Animation > Emote Mode',
                        Duration = 3
                    })
                end
            end)
        end))
    end



    if UI.SpeedBox then
        table.insert(State.guiConnections, UI.SpeedBox.FocusLost:Connect(function()
            if State.hudEditorActive then return end
            local speedValue = tonumber(UI.SpeedBox.Text) or 1
            Config.EmoteSpeed = speedValue
            SaveConfig()
        end))
    end

    table.insert(State.guiConnections, NEMO_CONN(UserInputService.InputBegan, function(input, gameProcessed)
        if gameProcessed then return end
        if State.hudEditorActive then return end
        local exists, emotesWheel = checkEmotesMenuExists()
        if not (exists and emotesWheel.Visible) then return end

        if input.KeyCode == Enum.KeyCode.Q then
            if UserInputService:GetFocusedTextBox() then return end
            previousPage()
        elseif input.KeyCode == Enum.KeyCode.E then
            if UserInputService:GetFocusedTextBox() then return end
            nextPage()
        elseif (input.KeyCode == Enum.KeyCode.LeftControl or input.KeyCode == Enum.KeyCode.RightControl) then
            if not UserInputService:GetFocusedTextBox() and UI.Search then
                UI.Search:CaptureFocus()
            end
        end
    end))
end






function calculateSnap(element, newPos, currentName, allMovable)
    local SNAP_THRESHOLD = 8
    local parent = element.Parent
    if not parent then return newPos, nil, nil end
    local ps = parent.AbsoluteSize
    local pp = parent.AbsolutePosition
    local absX = pp.X + newPos.X.Scale * ps.X + newPos.X.Offset
    local absY = pp.Y + newPos.Y.Scale * ps.Y + newPos.Y.Offset
    local absW = element.AbsoluteSize.X
    local absH = element.AbsoluteSize.Y
    local sX, sY = absX, absY
    local didX, didY = false, false
    local guideX, guideY
    for oName, oEl in pairs(allMovable) do
        if oName ~= currentName then
            local oX = oEl.AbsolutePosition.X
            local oY = oEl.AbsolutePosition.Y
            local oW = oEl.AbsoluteSize.X
            local oH = oEl.AbsoluteSize.Y
            if not didX then
                if math.abs(absX - oX) < SNAP_THRESHOLD then sX = oX; didX = true; guideX = oX end
                if math.abs(absX - (oX + oW)) < SNAP_THRESHOLD then sX = oX + oW; didX = true; guideX = oX + oW end
                if math.abs((absX + absW) - oX) < SNAP_THRESHOLD then sX = oX - absW; didX = true; guideX = oX end
                if math.abs((absX + absW) - (oX + oW)) < SNAP_THRESHOLD then sX = oX + oW - absW; didX = true; guideX = oX + oW end
                if math.abs((absX + absW/2) - (oX + oW/2)) < SNAP_THRESHOLD then sX = oX + oW/2 - absW/2; didX = true; guideX = oX + oW/2 end
            end
            if not didY then
                if math.abs(absY - oY) < SNAP_THRESHOLD then sY = oY; didY = true; guideY = oY end
                if math.abs(absY - (oY + oH)) < SNAP_THRESHOLD then sY = oY + oH; didY = true; guideY = oY + oH end
                if math.abs((absY + absH) - oY) < SNAP_THRESHOLD then sY = oY - absH; didY = true; guideY = oY end
                if math.abs((absY + absH) - (oY + oH)) < SNAP_THRESHOLD then sY = oY + oH - absH; didY = true; guideY = oY + oH end
                if math.abs((absY + absH/2) - (oY + oH/2)) < SNAP_THRESHOLD then sY = oY + oH/2 - absH/2; didY = true; guideY = oY + oH/2 end
            end
        end
    end
    local fsx = (sX - pp.X) / ps.X
    local fsy = (sY - pp.Y) / ps.Y
    return UDim2.new(fsx, newPos.X.Offset, fsy, newPos.Y.Offset), guideX, guideY
end

local function hudColorToRGB(c)
    return {math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5)}
end

local function copyProps(name)
    local src = Config.HUDProperties and Config.HUDProperties[name]
    if not src then return {} end
    local out = {}
    for k, v in pairs(src) do
        if type(v) == "table" then
            local t = {}
            for i, sv in pairs(v) do
                t[i] = sv
            end
            out[k] = t
        else
            out[k] = v
        end
    end
    return out
end

local function captureHUDState(n, el)
    if not n or not el then return nil end
    local cR = el:FindFirstChildWhichIsA("UICorner")
    local s = {
        name = n,
        pos = el.Position,
        size = el.Size,
        z = el.ZIndex,
        bgTrans = el.BackgroundTransparency,
        bgColor = el.BackgroundColor3,
        radius = cR and cR.CornerRadius or nil
    }
    if el:IsA("ImageLabel") or el:IsA("ImageButton") then
        s.imgTrans = el.ImageTransparency
        s.imgColor = el.ImageColor3
    end
    if el:IsA("TextLabel") or el:IsA("TextBox") then
        s.text = el.Text
        s.textTrans = el.TextTransparency
        s.textColor = el.TextColor3
        if el:IsA("TextBox") then
            s.placeholder = el.PlaceholderText
        end
    end
    s.props = copyProps(n)
    return s
end

local function pushUndo(state)
    if not state then return end
    if not HUD.UndoStack then HUD.UndoStack = {} end
    table.insert(HUD.UndoStack, state)
    if #HUD.UndoStack > 50 then
        table.remove(HUD.UndoStack, 1)
    end
end

local function sameUDim2(a, b)
    return a.X.Scale == b.X.Scale and a.X.Offset == b.X.Offset and a.Y.Scale == b.Y.Scale and a.Y.Offset == b.Y.Offset
end

local function sameUDim(a, b)
    return a.Scale == b.Scale and a.Offset == b.Offset
end

local function sameColor(a, b)
    return math.abs(a.R - b.R) < 0.001 and math.abs(a.G - b.G) < 0.001 and math.abs(a.B - b.B) < 0.001
end

local function applyHUDState(state)
    if not state or not state.name then return end
    local all = getAllHUDObjects()
    local el = all[state.name]
    if not el then return end

    if state.pos then
        el.Position = state.pos
        if not Config.HUDPositions then Config.HUDPositions = {} end
        Config.HUDPositions[state.name] = {state.pos.X.Scale, state.pos.X.Offset, state.pos.Y.Scale, state.pos.Y.Offset}
    end
    if state.size then
        el.Size = state.size
        if not Config.HUDSizes then Config.HUDSizes = {} end
        Config.HUDSizes[state.name] = {state.size.X.Scale, state.size.X.Offset, state.size.Y.Scale, state.size.Y.Offset}
    end
    if state.z ~= nil then el.ZIndex = state.z end
    if state.props and state.props.BgTrans ~= nil then el.BackgroundTransparency = state.bgTrans end
    if state.props and state.props.BgColor then el.BackgroundColor3 = state.bgColor end
    if el:IsA("ImageLabel") or el:IsA("ImageButton") then
        if state.props and state.props.ImgTrans ~= nil then el.ImageTransparency = state.imgTrans end
        if state.props and state.props.ImgColor then el.ImageColor3 = state.imgColor end
    end
    if el:IsA("TextLabel") or el:IsA("TextBox") then
        if state.props and state.props.Text ~= nil then el.Text = state.text end
        if state.props and state.props.TextTransparency ~= nil then el.TextTransparency = state.textTrans end
        if state.props and state.props.TxtColor then el.TextColor3 = state.textColor end
        if el:IsA("TextBox") and state.placeholder ~= nil then
            el.PlaceholderText = state.placeholder
        end
    end
    if state.radius then
        local cR = el:FindFirstChildWhichIsA("UICorner")
        if cR then cR.CornerRadius = state.radius end
    end

    if not Config.HUDProperties then Config.HUDProperties = {} end
    Config.HUDProperties[state.name] = state.props or {}
    SaveConfig()
    pcall(function() updateGUIColors() end)
end

local function undoLastHUD()
    if not State.hudEditorActive then return end
    if not HUD.UndoStack or #HUD.UndoStack == 0 then return end
    local state = table.remove(HUD.UndoStack)
    applyHUDState(state)
end

local function normalizeUDim2(u, ps)
    if not u or not ps or ps.X <= 0 or ps.Y <= 0 then
        return nil
    end
    local sx = u.X.Scale + (u.X.Offset / ps.X)
    local sy = u.Y.Scale + (u.Y.Offset / ps.Y)
    return sx, 0, sy, 0
end

local function tableToUDim2(v)
    if type(v) ~= "table" or #v ~= 4 then return nil end
    return UDim2.new(v[1], v[2], v[3], v[4])
end

local function normalizeHUDScale()
    local elems = getAllHUDObjects()
    for name, el in pairs(elems) do
        local parent = el and el.Parent
        if parent then
            local hasLayout = parent:FindFirstChildOfClass("UIListLayout")
            if hasLayout and not HUD.IsUnlocked then
                return
            end
            local ps = parent.AbsoluteSize
            if Config.HUDPositions and Config.HUDPositions[name] then
                local v = Config.HUDPositions[name]
                if type(v) == "table" and #v == 4 then
                    local sx, ox, sy, oy = v[1], v[2], v[3], v[4]
                    if ox ~= 0 or oy ~= 0 then
                        local nsx, nox, nsy, noy = normalizeUDim2(UDim2.new(sx, ox, sy, oy), ps)
                        if nsx then
                            Config.HUDPositions[name] = {nsx, nox, nsy, noy}
                            el.Position = UDim2.new(nsx, nox, nsy, noy)
                        end
                    end
                end
            end
            if Config.HUDSizes and Config.HUDSizes[name] then
                local v = Config.HUDSizes[name]
                if type(v) == "table" and #v == 4 then
                    local def = HUD.DefaultSizes and HUD.DefaultSizes[name]
                    local isDefault = def and sameUDim2(def, tableToUDim2(v) or UDim2.new(0,0,0,0))
                    if isDefault then
                        return
                    end
                    local sx, ox, sy, oy = v[1], v[2], v[3], v[4]
                    if ox ~= 0 or oy ~= 0 then
                        local nsx, nox, nsy, noy = normalizeUDim2(UDim2.new(sx, ox, sy, oy), ps)
                        if nsx then
                            Config.HUDSizes[name] = {nsx, nox, nsy, noy}
                            el.Size = UDim2.new(nsx, nox, nsy, noy)
                        end
                    end
                end
            end
        end
    end
    SaveConfig()
end

local function normalizeHUDScaleForElement(name, el, normalizePos, normalizeSize)
    if not name or not el or not el.Parent then return end
    if normalizePos == nil then normalizePos = true end
    if normalizeSize == nil then normalizeSize = true end
    local parent = el.Parent
    local hasLayout = parent:FindFirstChildOfClass("UIListLayout")
    if hasLayout and not HUD.IsUnlocked then return end
    local ps = parent.AbsoluteSize
    if ps.X <= 0 or ps.Y <= 0 then return end

    if normalizePos then
        local nsx, nox, nsy, noy = normalizeUDim2(el.Position, ps)
        if nsx then
            el.Position = UDim2.new(nsx, nox, nsy, noy)
            if not Config.HUDPositions then Config.HUDPositions = {} end
            Config.HUDPositions[name] = {nsx, nox, nsy, noy}
        end
    end

    if normalizeSize then
        local nsx, nox, nsy, noy = normalizeUDim2(el.Size, ps)
        if nsx then
            el.Size = UDim2.new(nsx, nox, nsy, noy)
            if not Config.HUDSizes then Config.HUDSizes = {} end
            Config.HUDSizes[name] = {nsx, nox, nsy, noy}
        end
    end

    SaveConfig()
end

function selectHUDElement(name, element)
    if HUD.SelectedElement == element then return end
    HUD.SelectedElement = element
    HUD.LastTouchedElement = element
    HUD.LastTouchedName = name

    local parent = element.Parent
    if UI and parent and (parent == UI.Top or parent == UI.Under) then
        local key = parent.Name
        local l = parent:FindFirstChildOfClass("UIListLayout") or (HUD.Layouts and HUD.Layouts[key])
        if l then
            HUD.Layouts[key] = l
            HUD.LayoutsRemoved[key] = true
            l.Parent = nil
        end
    end

    for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
    HUD.ResizeHandles = {}
    for _, c in pairs(HUD.ResizeConnections) do pcall(function() c:Disconnect() end) end
    HUD.ResizeConnections = {}

    local selectionGui = HUD.SelectionGui
    local wrapper = Instance.new("Frame")
    wrapper.Name = "SelectionWrapper"
    wrapper.BackgroundTransparency = 1
    wrapper.ZIndex = 1
    wrapper.Parent = selectionGui

    table.insert(HUD.ResizeHandles, wrapper)
    table.insert(HUD.ResizeConnections, NEMO_CONN(RunService.RenderStepped, function()
        if HUD.SelectedElement == element and element.Parent then
            wrapper.Size = UDim2.fromOffset(element.AbsoluteSize.X, element.AbsoluteSize.Y)
            wrapper.Position = UDim2.fromOffset(element.AbsolutePosition.X, element.AbsolutePosition.Y)
        end
    end))

    local handlePositions = {
        TopLeft = {UDim2.new(0,0,0,0), Vector2.new(-1, -1)},
        Top = {UDim2.new(0.5,0,0,0), Vector2.new(0, -1)},
        TopRight = {UDim2.new(1,0,0,0), Vector2.new(1, -1)},
        Left = {UDim2.new(0,0,0.5,0), Vector2.new(-1, 0)},
        Right = {UDim2.new(1,0,0.5,0), Vector2.new(1, 0)},
        BottomLeft = {UDim2.new(0,0,1,0), Vector2.new(-1, 1)},
        Bottom = {UDim2.new(0.5,0,1,0), Vector2.new(0, 1)},
        BottomRight = {UDim2.new(1,0,1,0), Vector2.new(1, 1)}
    }

    for dir, data in pairs(handlePositions) do
        local h = Instance.new("Frame")
        h.Name = "Resize_"..dir
        h.Size = UDim2.new(0, 8, 0, 8)
        h.AnchorPoint = Vector2.new(0.5, 0.5)
        h.Position = data[1]
        h.BackgroundColor3 = Color3.fromRGB(0, 255, 100)
        h.BorderColor3 = Color3.fromRGB(0, 0, 0)
        h.ZIndex = 11000
        h.Parent = wrapper

        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 4, 1, 4)
        btn.Position = UDim2.new(0.5, 0, 0.5, 0)
        btn.AnchorPoint = Vector2.new(0.5, 0.5)
        btn.BackgroundTransparency = 1
        btn.Text = ""
        btn.ZIndex = 11001
        btn.Parent = h

        local resizing = false
        local dragStart
        local startAbsSize
        local startAbsPos
        local resizeUndo

        table.insert(HUD.ResizeConnections, btn.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                resizing = true
                resizeUndo = captureHUDState(name, element)
                dragStart = input.Position
                startAbsSize = element.AbsoluteSize
                startAbsPos = element.AbsolutePosition
            end
        end))

        table.insert(HUD.ResizeConnections, NEMO_CONN(UserInputService.InputChanged, function(input)
            if not resizing then return end
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                local delta = input.Position - dragStart
                local pSize = element.Parent and element.Parent.AbsoluteSize or Vector2.new(1, 1)
                
                local dirVec = data[2]
                local newW = startAbsSize.X + (dirVec.X == 1 and delta.X or (dirVec.X == -1 and -delta.X or 0))
                local newH = startAbsSize.Y + (dirVec.Y == 1 and delta.Y or (dirVec.Y == -1 and -delta.Y or 0))
                local newX = startAbsPos.X + (dirVec.X == -1 and delta.X or 0)
                local newY = startAbsPos.Y + (dirVec.Y == -1 and delta.Y or 0)

                if newW < 20 then
                    if dirVec.X == -1 then newX = newX - (20 - newW) end
                    newW = 20
                end
                if newH < 20 then
                    if dirVec.Y == -1 then newY = newY - (20 - newH) end
                    newH = 20
                end

                local parentPos = element.Parent and element.Parent.AbsolutePosition or Vector2.new(0,0)
                local relX = (newX - parentPos.X) / pSize.X
                local relY = (newY - parentPos.Y) / pSize.Y

                element.Size = UDim2.new(newW / pSize.X, 0, newH / pSize.Y, 0)
                element.Position = UDim2.new(relX, 0, relY, 0)
            end
        end))

        table.insert(HUD.ResizeConnections, NEMO_CONN(UserInputService.InputEnded, function(input)
             if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                 if resizing then
                     resizing = false
                     if resizeUndo and (not sameUDim2(resizeUndo.pos, element.Position) or not sameUDim2(resizeUndo.size, element.Size)) then
                         pushUndo(resizeUndo)
                     end
                     local rPs = element.Parent and element.Parent.AbsoluteSize or Vector2.new(1, 1)
                     local pXs = element.Position.X.Scale + (element.Position.X.Offset / rPs.X)
                     local pYs = element.Position.Y.Scale + (element.Position.Y.Offset / rPs.Y)
                     Config.HUDPositions[name] = {pXs, 0, pYs, 0}
                     if not Config.HUDSizes then Config.HUDSizes = {} end
                     local sXs = element.Size.X.Scale + (element.Size.X.Offset / rPs.X)
                     local sYs = element.Size.Y.Scale + (element.Size.Y.Offset / rPs.Y)
                     Config.HUDSizes[name] = {sXs, 0, sYs, 0}
                 end
             end
        end))
    end
end

function setupElementDragging(name, element, allMovable, snapGuideV, snapGuideH)
    element.Visible = true
    local stroke = Instance.new("UIStroke")
    stroke.Name = "HUDEditorStroke"
    stroke.Color = Color3.fromRGB(0, 255, 100)
    stroke.Thickness = 2
    stroke.Parent = element
    table.insert(HUD.Strokes, stroke)

    local isChild = false
    for _, friendly in pairs(HUD.FriendlyNames) do
        if name == friendly then
            isChild = true
            break
        end
    end

    local inputTarget = Instance.new("TextButton")
    inputTarget.Name = "HUDDragHandle_" .. name
    inputTarget.BackgroundTransparency = 1
    inputTarget.Text = ""
    inputTarget.ZIndex = isChild and 10 or 5
    inputTarget.Active = true
    inputTarget.Parent = HUD.SelectionGui

    table.insert(HUD.Connections, NEMO_CONN(RunService.RenderStepped, function()
        if element and element.Parent then
            inputTarget.Size = UDim2.fromOffset(element.AbsoluteSize.X, element.AbsoluteSize.Y)
            inputTarget.Position = UDim2.fromOffset(element.AbsolutePosition.X, element.AbsolutePosition.Y)
        end
    end))

    local dragging = false
    local dragStart, startPos
    local dragUndo
    table.insert(HUD.Connections, inputTarget.InputBegan:Connect(function(input)
        if not State.hudEditorActive then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragUndo = captureHUDState(name, element)
            dragStart = input.Position
            startPos = element.Position
            stroke.Color = Color3.fromRGB(255, 255, 255)
            selectHUDElement(name, element)
        end
    end))

    table.insert(HUD.Connections, NEMO_CONN(UserInputService.InputChanged, function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            if not dragStart then return end
            local delta = input.Position - dragStart
            local ps = element.Parent and element.Parent.AbsoluteSize or Vector2.new(1, 1)
            local rawPos = UDim2.new(
                startPos.X.Scale + delta.X / ps.X, startPos.X.Offset,
                startPos.Y.Scale + delta.Y / ps.Y, startPos.Y.Offset
            )
            local snapped, gx, gy = calculateSnap(element, rawPos, name, allMovable)
            element.Position = snapped
            local ovP = HUD.Overlay and HUD.Overlay.AbsolutePosition or Vector2.new(0, 0)
            if snapGuideV then snapGuideV.Visible = (gx ~= nil); if gx then snapGuideV.Position = UDim2.fromOffset(gx - ovP.X, 0) end end
            if snapGuideH then snapGuideH.Visible = (gy ~= nil); if gy then snapGuideH.Position = UDim2.fromOffset(0, gy - ovP.Y) end end
        end
    end))

    table.insert(HUD.Connections, NEMO_CONN(UserInputService.InputEnded, function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            if dragging then
                dragging = false
                stroke.Color = Color3.fromRGB(0, 255, 100)
                if snapGuideV then snapGuideV.Visible = false end
                if snapGuideH then snapGuideH.Visible = false end
                if dragUndo and not sameUDim2(dragUndo.pos, element.Position) then
                    pushUndo(dragUndo)
                end
                    local dPs = element.Parent and element.Parent.AbsoluteSize or Vector2.new(1, 1)
                    local dpXs = element.Position.X.Scale + (element.Position.X.Offset / dPs.X)
                    local dpYs = element.Position.Y.Scale + (element.Position.Y.Offset / dPs.Y)
                    element.Position = UDim2.new(dpXs, 0, dpYs, 0)
                    Config.HUDPositions[name] = {dpXs, 0, dpYs, 0}
                end
        end
    end))
end

applySavedPositions = function()
    local elems = getAllHUDObjects()
    for name, el in pairs(elems) do
        local customPos = Config.HUDPositions and Config.HUDPositions[name]
        if customPos and type(customPos) == "table" and #customPos == 4 then
            el.Position = UDim2.new(customPos[1], customPos[2], customPos[3], customPos[4])
        elseif HUD.DefaultPositions and HUD.DefaultPositions[name] then
             el.Position = HUD.DefaultPositions[name]
        end

        local customSz = Config.HUDSizes and Config.HUDSizes[name]
        if customSz and type(customSz) == "table" and #customSz == 4 then
            el.Size = UDim2.new(customSz[1], customSz[2], customSz[3], customSz[4])
        elseif HUD.DefaultSizes and HUD.DefaultSizes[name] then
             el.Size = HUD.DefaultSizes[name]
        end

        local props = Config.HUDProperties and Config.HUDProperties[name]
        if props then
            for k, v in pairs(props) do
                pcall(function()
                    if k == "Radius" or k == "CornerRadius" then
                        local cR = el:FindFirstChildWhichIsA("UICorner")
                        if cR and type(v) == "table" then
                             cR.CornerRadius = UDim.new(tonumber(v[1]) or 0, tonumber(v[2]) or 0)
                        end
                    elseif k == "RadiusString" or k == "PlaceholderTransparency" then
                    else
                        el[k] = v
                    end
                end)
            end
        end
    end
end

exitHUDEditor = function()
    if not State.hudEditorActive then return end
    State.hudEditorActive = false
    if SettingsLib and SettingsLib.UI and SettingsLib.UI:IsA("ScreenGui") and HUD.SettingsDisplayOrderPrev ~= nil then
        pcall(function()
            SettingsLib.UI.DisplayOrder = HUD.SettingsDisplayOrderPrev
        end)
        HUD.SettingsDisplayOrderPrev = nil
    end
    for _, conn in pairs(HUD.Connections) do pcall(function() conn:Disconnect() end) end
    HUD.Connections = {}
    for _, conn in pairs(HUD.ResizeConnections) do pcall(function() conn:Disconnect() end) end
    HUD.ResizeConnections = {}
    for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
    HUD.ResizeHandles = {}
    HUD.SelectedElement = nil
    for _, stroke in pairs(HUD.Strokes) do
        pcall(function() if stroke and stroke.Parent then stroke:Destroy() end end)
    end
    HUD.Strokes = {}

    if HUD.SelectionGui then
        pcall(function() HUD.SelectionGui:Destroy() end)
        HUD.SelectionGui = nil
    end
    for _, el in pairs(getMovableElements()) do
        local h = el:FindFirstChild("HUDDragHandle")
        if h then h:Destroy() end
        if el:FindFirstChildOfClass("UIListLayout") then
            for _, child in pairs(el:GetChildren()) do
                if child:IsA("GuiButton") or child:IsA("TextBox") then
                    child.Active = true
                end
            end
        end
    end
    if HUD.Overlay then
        for _, g in pairs(HUD.Overlay:GetChildren()) do
            if g.Name == "SnapGuide" then g:Destroy() end
        end
    end
    if HUD.Overlay and HUD.Overlay.Parent then HUD.Overlay:Destroy() end
    HUD.Overlay = nil
    if HUD.ForceVisibleConn then HUD.ForceVisibleConn:Disconnect(); HUD.ForceVisibleConn = nil end
    if UI.Search then UI.Search.TextEditable = true; UI.Search.Active = true end
    if UI.SpeedBox then UI.SpeedBox.TextEditable = true; UI.SpeedBox.Active = true end
    if UI._2Routenumber then UI._2Routenumber.TextEditable = true; UI._2Routenumber.Active = true end
    pcall(function() game:GetService("GuiService"):SetEmotesMenuOpen(false) end)
    pcall(function() game:GetService("CoreGui").RobloxGui.EmotesMenu.Children.Main.EmotesWheel.Visible = false end)
end

enterHUDEditor = function()
    if State.hudEditorActive then return end
    State.hudEditorActive = true
    HUD.UndoStack = {}

    GuiService:SetEmotesMenuOpen(false)
    task.wait(0.15)

    local exists, emotesWheel = checkEmotesMenuExists()
    if not exists then State.hudEditorActive = false; return end
    emotesWheel.Visible = true

    HUD.ForceVisibleConn = NEMO_CONN(RunService.Heartbeat, function()
        if not State.hudEditorActive then return end
        pcall(function()
            local _, ew = checkEmotesMenuExists()
            if ew then ew.Visible = true end
        end)
    end)

    local main = getSettingsMainFrame()
    if main then main.Visible = false end
    syncToggleVisibility()
    if SettingsLib and SettingsLib.UI and SettingsLib.UI:IsA("ScreenGui") then
        if HUD.SettingsDisplayOrderPrev == nil then
            HUD.SettingsDisplayOrderPrev = SettingsLib.UI.DisplayOrder
        end
        pcall(function() SettingsLib.UI.DisplayOrder = 99998 end)
    end
    ApplyUIVisibility()

    local selectionGui = game:GetService("CoreGui"):FindFirstChild("7yd7_HUDSelection")
    if not selectionGui then
        selectionGui = Instance.new("ScreenGui")
        selectionGui.Name = "7yd7_HUDSelection"
        selectionGui.IgnoreGuiInset = false
        selectionGui.DisplayOrder = 99999
        selectionGui.Parent = game:GetService("CoreGui")
    else
        selectionGui.IgnoreGuiInset = false
        selectionGui.DisplayOrder = 99999
    end
    HUD.SelectionGui = selectionGui

    local overlay = Instance.new("Frame")
    overlay.Name = "HUDEditorOverlay"
    overlay.Parent = SettingsLib.UI
    overlay.BackgroundTransparency = 1
    overlay.Size = UDim2.fromScale(1, 1)
    overlay.ZIndex = 6000
    overlay.Active = false
    HUD.Overlay = overlay
    table.insert(HUD.Connections, NEMO_CONN(UserInputService.InputBegan, function(input, gameProcessed)
        if gameProcessed then return end
        if not State.hudEditorActive then return end
        if input.KeyCode == Enum.KeyCode.Z then
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.RightControl) then
                undoLastHUD()
            end
        end
    end))
    table.insert(HUD.Connections, NEMO_CONN(UserInputService.InputBegan, function(input, gameProcessed)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            local p = input.Position
            if HUD.SelectedElement then
                local e = HUD.SelectedElement
                local pos = e.AbsolutePosition
                local sz = e.AbsoluteSize
                if p.X < pos.X - 25 or p.X > pos.X + sz.X + 25 or p.Y < pos.Y - 25 or p.Y > pos.Y + sz.Y + 25 then
                    task.delay(0.1, function()
                        if HUD.SelectedElement == e then
                            HUD.SelectedElement = nil
                            for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
                            HUD.ResizeHandles = {}
                            for _, c in pairs(HUD.ResizeConnections) do pcall(function() c:Disconnect() end) end
                            HUD.ResizeConnections = {}
                        end
                    end)
                end
            end
        end
    end))

    local bc = Instance.new("Frame")
    bc.Parent = overlay
    bc.BackgroundTransparency = 1
    bc.AnchorPoint = Vector2.new(1, 0)
    bc.Position = UDim2.new(1, -10, 0, 10)
    bc.Size = UDim2.fromOffset(360, 42)
    bc.ZIndex = 6000

    local bl = Instance.new("UIListLayout")
    bl.FillDirection = Enum.FillDirection.Horizontal
    bl.Padding = UDim.new(0, 8)
    bl.HorizontalAlignment = Enum.HorizontalAlignment.Right
    bl.VerticalAlignment = Enum.VerticalAlignment.Center
    bl.Parent = bc

    local propertiesBtn = Instance.new("ImageButton")
    propertiesBtn.Parent = bc
    propertiesBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    propertiesBtn.BackgroundTransparency = 0.4
    propertiesBtn.Size = UDim2.fromOffset(42, 42)
    propertiesBtn.Image = "rbxassetid://111026029750357"
    propertiesBtn.ZIndex = 6001
    local propCorner = Instance.new("UICorner")
    propCorner.CornerRadius = UDim.new(0, 10)
    propCorner.Parent = propertiesBtn

    local exportBtn = Instance.new("ImageButton")
    exportBtn.Parent = bc
    exportBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    exportBtn.BackgroundTransparency = 0.4
    exportBtn.Size = UDim2.fromOffset(42, 42)
    exportBtn.Image = "rbxassetid://107588515524752"
    exportBtn.ZIndex = 6001
    local exportCorner = Instance.new("UICorner")
    exportCorner.CornerRadius = UDim.new(0, 10)
    exportCorner.Parent = exportBtn

    local importBtn = Instance.new("ImageButton")
    importBtn.Parent = bc
    importBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    importBtn.BackgroundTransparency = 0.4
    importBtn.Size = UDim2.fromOffset(42, 42)
    importBtn.Image = "rbxassetid://78317476576895"
    importBtn.ZIndex = 6001
    local importCorner = Instance.new("UICorner")
    importCorner.CornerRadius = UDim.new(0, 10)
    importCorner.Parent = importBtn

    local resetBtn = Instance.new("ImageButton")
    resetBtn.Parent = bc
    resetBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    resetBtn.BackgroundTransparency = 0.4
    resetBtn.Size = UDim2.fromOffset(42, 42)
    resetBtn.Image = "rbxassetid://123088523596870"
    resetBtn.ZIndex = 6001
    local resetCorner = Instance.new("UICorner")
    resetCorner.CornerRadius = UDim.new(0, 10)
    resetCorner.Parent = resetBtn

    local lockBtn = Instance.new("ImageButton")
    lockBtn.Parent = bc
    lockBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    lockBtn.BackgroundTransparency = 0.4
    lockBtn.Size = UDim2.fromOffset(42, 42)
    lockBtn.Image = HUD.IsUnlocked and "rbxassetid://137042445663198" or "rbxassetid://137985778533954"
    lockBtn.ZIndex = 6001
    local lockCorner = Instance.new("UICorner")
    lockCorner.CornerRadius = UDim.new(0, 10)
    lockCorner.Parent = lockBtn

    local addBtn = Instance.new("ImageButton")
    addBtn.Parent = bc
    addBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    addBtn.BackgroundTransparency = 0.4
    addBtn.Size = UDim2.fromOffset(42, 42)
    addBtn.Image = "rbxassetid://108445456753346"
    addBtn.ZIndex = 6001
    local addCorner = Instance.new("UICorner")
    addCorner.CornerRadius = UDim.new(0, 10)
    addCorner.Parent = addBtn

    local backBtn = Instance.new("ImageButton")
    backBtn.Parent = bc
    backBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    backBtn.BackgroundTransparency = 0.4
    backBtn.Size = UDim2.fromOffset(42, 42)
    backBtn.Image = "rbxassetid://79024388644722"
    backBtn.ZIndex = 6001
    local backCorner = Instance.new("UICorner")
    backCorner.CornerRadius = UDim.new(0, 10)
    backCorner.Parent = backBtn



    local function rebuildHUDOverlays()
        for _, conn in pairs(HUD.ResizeConnections) do pcall(function() conn:Disconnect() end) end
        HUD.ResizeConnections = {}
        for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
        HUD.ResizeHandles = {}
        for _, stroke in pairs(HUD.Strokes) do pcall(function() stroke:Destroy() end) end
        HUD.Strokes = {}
        if selectionGui then selectionGui:ClearAllChildren() end
        HUD.SelectedElement = nil
        
        local allMovable = getMovableElements()
        
        local snapGuideH = Instance.new("Frame")
        snapGuideH.Name = "SnapGuide"
        snapGuideH.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
        snapGuideH.BorderSizePixel = 0
        snapGuideH.Size = UDim2.new(1, 0, 0, 1)
        snapGuideH.ZIndex = 6002
        snapGuideH.Visible = false
        snapGuideH.Parent = selectionGui

        local snapGuideV = Instance.new("Frame")
        snapGuideV.Name = "SnapGuide"
        snapGuideV.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
        snapGuideV.BorderSizePixel = 0
        snapGuideV.Size = UDim2.new(0, 1, 1, 0)
        snapGuideV.ZIndex = 6002
        snapGuideV.Visible = false
        snapGuideV.Parent = selectionGui

        for name, element in pairs(allMovable) do
            setupElementDragging(name, element, allMovable, snapGuideV, snapGuideH)
        end
        
        updateHUDLayouts()
        
        applySavedPositions()
    end

    local function rebuildCustomFramesFromConfig()
        if UI.CustomFrames then
            for _, frame in pairs(UI.CustomFrames) do
                if frame and frame.Parent then frame:Destroy() end
            end
        end
        UI.CustomFrames = {}

        if not Config.CustomFrames then return end
        local _, emotesWheel = checkEmotesMenuExists()
        if not emotesWheel then return end

        for name, data in pairs(Config.CustomFrames) do
            local cf = Instance.new("Frame")
            cf.Name = name
            cf.Parent = emotesWheel
            cf.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            cf.BackgroundTransparency = 0.4
            cf.ZIndex = data and data.ZIndex or 3
            cf.BorderSizePixel = 0
            cf.Active = true

            local pos = Config.HUDPositions and Config.HUDPositions[name]
            local size = Config.HUDSizes and Config.HUDSizes[name]
            if pos and type(pos) == "table" and #pos == 4 then
                cf.Position = UDim2.new(pos[1], pos[2], pos[3], pos[4])
            else
                cf.Position = UDim2.new(0.5, 0, 0.5, 0)
            end
            if size and type(size) == "table" and #size == 4 then
                cf.Size = UDim2.new(size[1], size[2], size[3], size[4])
            else
                cf.Size = UDim2.new(0.3, 0, 0.3, 0)
            end

            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = cf

            UI.CustomFrames[name] = cf
            HUD.DefaultPositions[name] = cf.Position
            HUD.DefaultSizes[name] = cf.Size
        end
    end

    local function applyHUDSettingsReplace(settings)
        local function normalizeImportTable(tbl)
            if type(tbl) ~= "table" then return {} end
            local allElems = getAllHUDObjects()
            for eName, v in pairs(tbl) do
                if type(v) == "table" and #v == 4 then
                    local sx, ox, sy, oy = v[1], v[2], v[3], v[4]
                    if ox ~= 0 or oy ~= 0 then
                        local el = allElems[eName]
                        local ps = el and el.Parent and el.Parent.AbsoluteSize
                        if ps and ps.X > 0 and ps.Y > 0 then
                            tbl[eName] = {sx + (ox / ps.X), 0, sy + (oy / ps.Y), 0}
                        end
                    end
                end
            end
            return tbl
        end
        Config.HUDPositions = normalizeImportTable(settings.HUDPositions or {})
        Config.HUDSizes = normalizeImportTable(settings.HUDSizes or {})
        Config.HUDProperties = settings.HUDProperties or {}
        Config.CustomFrames = settings.CustomFrames or {}
        HUD.LayoutsRemoved = {}
        SaveConfig()
        rebuildCustomFramesFromConfig()
        applySavedPositions()

        rebuildHUDOverlays()
        updateHUDLayouts()
        ApplyUIVisibility()
        pcall(function() updateGUIColors() end)
    end

    table.insert(HUD.Connections, lockBtn.MouseButton1Click:Connect(function()
        HUD.IsUnlocked = not HUD.IsUnlocked
        lockBtn.Image = HUD.IsUnlocked and "rbxassetid://137042445663198" or "rbxassetid://137985778533954"
        rebuildHUDOverlays()
        pcall(function() updateGUIColors() end)
        NERO_EMO_NOTIFY({ 
            Title = "7yd7 | HUD Editor", 
            Content = HUD.IsUnlocked and "🔓 Interior Unlocked! Children are now editable." or "🔒 Interior Locked! Top-level only.", 
            Duration = 2 
        })
    end))

    rebuildHUDOverlays()

    table.insert(HUD.Connections, exportBtn.MouseButton1Click:Connect(function()
        local function normalizeExportTable(tbl)
            if type(tbl) ~= "table" then return {} end
            local out = {}
            local allElems = getAllHUDObjects()
            for eName, v in pairs(tbl) do
                if type(v) == "table" and #v == 4 then
                    local sx, ox, sy, oy = v[1], v[2], v[3], v[4]
                    if ox ~= 0 or oy ~= 0 then
                        local el = allElems[eName]
                        local ps = el and el.Parent and el.Parent.AbsoluteSize
                        if ps and ps.X > 0 and ps.Y > 0 then
                            sx = sx + (ox / ps.X)
                            sy = sy + (oy / ps.Y)
                        end
                    end
                    out[eName] = {sx, 0, sy, 0}
                else
                    out[eName] = v
                end
            end
            return out
        end
        local function normalizeExportProps(props)
            if type(props) ~= "table" then return {} end
            local out = {}
            local allElems = getAllHUDObjects()
            for eName, p in pairs(props) do
                local ep = {}
                for k, v in pairs(p) do
                    if (k == "CornerRadius" or k == "Radius") and type(v) == "table" and #v == 2 then
                        local rs, ro = v[1], v[2]
                        if ro ~= 0 and rs == 0 then
                            local el = allElems[eName]
                            if el then
                                local minDim = math.min(el.AbsoluteSize.X, el.AbsoluteSize.Y)
                                if minDim > 0 then
                                    rs = ro / minDim
                                    ro = 0
                                end
                            end
                        end
                        ep[k] = {rs, ro}
                    else
                        ep[k] = v
                    end
                end
                out[eName] = ep
            end
            return out
        end
        local data = {
            Type = "HUD",
            Settings = {
                HUDPositions = normalizeExportTable(Config.HUDPositions or {}),
                HUDSizes = normalizeExportTable(Config.HUDSizes or {}),
                HUDProperties = normalizeExportProps(Config.HUDProperties or {}),
                CustomFrames = Config.CustomFrames or {}
            }
        }
        setclipboard(HttpService:JSONEncode(data))
        NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "✅ HUD settings copied", Duration = 2 })
    end))

    table.insert(HUD.Connections, importBtn.MouseButton1Click:Connect(function()
        local popup, content = CreatePopup("Import HUD", UDim2.fromOffset(320, 240))
        local popupRoot = HUD.SelectionGui or SettingsLib.UI
        if popupRoot and popup.Parent ~= popupRoot then
            popup.Parent = popupRoot
        end

        local baseZ = 7000
        popup.ZIndex = baseZ

        local backdrop = Instance.new("TextButton")
        backdrop.Name = "HUDImportBackdrop"
        backdrop.Parent = popup.Parent
        backdrop.Size = UDim2.fromScale(1, 1)
        backdrop.BackgroundTransparency = 1
        backdrop.Text = ""
        backdrop.AutoButtonColor = false
        backdrop.ZIndex = baseZ - 1
        backdrop.Active = true

        local scroll = Instance.new("ScrollingFrame")
        scroll.Parent = content
        scroll.BackgroundTransparency = 1
        scroll.BorderSizePixel = 0
        scroll.Position = UDim2.new(0.05, 0, 0, 5)
        scroll.Size = UDim2.new(0.9, 0, 0, 130)
        scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
        scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
        scroll.ScrollBarThickness = 4
        scroll.Active = true
        scroll.ScrollingEnabled = true
        scroll.ScrollingDirection = Enum.ScrollingDirection.Y
        scroll.ElasticBehavior = Enum.ElasticBehavior.WhenScrollable

        local box = CreateInput(scroll, "Paste HUD JSON here...", "", true)
        box.Size = UDim2.new(1, -8, 0, 130)
        box.Position = UDim2.new(0, 0, 0, 0)
        box.TextYAlignment = Enum.TextYAlignment.Top
        box.ClearTextOnFocus = false

        local function updateCanvas()
            local padding = 8
            local h = math.max(130, (box.TextBounds.Y or 0) + padding)
            scroll.CanvasSize = UDim2.new(0, 0, 0, h)
        end
        box:GetPropertyChangedSignal("Text"):Connect(updateCanvas)
        box:GetPropertyChangedSignal("TextBounds"):Connect(updateCanvas)
        updateCanvas()

        local imp = CreateButton(content, "IMPORT HUD", (State.EmoteTheme and State.EmoteTheme.Accent) or Color3.fromRGB(0, 255, 150), UDim2.new(0.05, 0, 0.8, 0), UDim2.new(0.9, 0, 0, 35))

        imp.MouseButton1Click:Connect(function()
            local s, d = pcall(function() return HttpService:JSONDecode(box.Text) end)
            if s and type(d) == "table" then
                local settings = d.Settings or d
                if d.Type and d.Type ~= "HUD" then
                    NERO_EMO_NOTIFY({ Title = "Error", Content = "HUD import type mismatch!", Duration = 3 })
                    return
                end
                if type(settings) ~= "table" then
                    NERO_EMO_NOTIFY({ Title = "Error", Content = "Invalid HUD JSON", Duration = 3 })
                    return
                end
                applyHUDSettingsReplace(settings)
                HUD.UndoStack = {}
                if backdrop then backdrop:Destroy() end
                popup:Destroy()
                NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "✅ HUD settings imported", Duration = 2 })
            else
                NERO_EMO_NOTIFY({ Title = "Error", Content = "Invalid HUD JSON", Duration = 3 })
            end
        end)

        local close = Instance.new("TextButton")
        close.Size = UDim2.fromOffset(24, 24)
        close.Position = UDim2.new(1, -30, 0, 5)
        close.Text = "×"
        close.Font = Enum.Font.GothamBold
        close.TextSize = 20
        close.BackgroundTransparency = 1
        close.TextColor3 = Color3.new(1,1,1)
        close.ZIndex = baseZ + 2
        close.Active = true
        close.AutoButtonColor = false
        close.Parent = popup
        close.MouseButton1Click:Connect(function()
            if backdrop then backdrop:Destroy() end
            popup:Destroy()
        end)
        backdrop.MouseButton1Click:Connect(function()
            if backdrop then backdrop:Destroy() end
            popup:Destroy()
        end)

        local function bumpPopupZIndex(panel, z)
            if not panel then return end
            panel.ZIndex = z
            for _, d in ipairs(panel:GetDescendants()) do
                if d:IsA("GuiObject") then
                    d.ZIndex = z + 1
                end
            end
        end
        bumpPopupZIndex(popup, baseZ)
        close.ZIndex = baseZ + 2
    end))

    table.insert(HUD.Connections, backBtn.MouseButton1Click:Connect(function()
        exitHUDEditor()
    end))

    table.insert(HUD.Connections, resetBtn.MouseButton1Click:Connect(function()
        Config.HUDPositions = {}
        Config.HUDSizes = {}
        Config.CustomFrames = {}
        Config.HUDProperties = {}
        HUD.LayoutsRemoved = {}
        SaveConfig()
        
        local allElements = getAllHUDObjects()
        for name, el in pairs(allElements) do
            if name:match("^CustomFrame_") then
                el:Destroy()
                if UI.CustomFrames then UI.CustomFrames[name] = nil end
            else
                if HUD.DefaultPositions[name] then el.Position = HUD.DefaultPositions[name] end
                if HUD.DefaultSizes[name] then el.Size = HUD.DefaultSizes[name] end
                
                for internal, friendly in pairs(HUD.FriendlyNames) do
                    if name == friendly then
                        if internal:match("^Under%.") then
                            el.Parent = UI.Under
                        elseif internal:match("^Top%.") then
                            el.Parent = UI.Top
                        end
                        break
                    end
                end

                el.ZIndex = (name == "Top" or name == "Under") and 3 or (el:IsA("ImageButton") and 4 or 3)
                if name == "Under" then
                    el.BackgroundTransparency = 1
                else
                    el.BackgroundTransparency = (name == "Top" or name == "Reload" or name == "Changepage" or name == "EmoteWalkButton" or name == "SpeedBox" or name == "SpeedEmote" or name == "Favorite") and 0.4 or 1
                end
                
                if el:IsA("ImageButton") or el:IsA("ImageLabel") then
                    el.ImageTransparency = 0
                end
                
                if el:IsA("TextLabel") or el:IsA("TextBox") then
                    el.TextTransparency = 0.4
                    if HUD.DefaultTexts and HUD.DefaultTexts[name] then
                        el.Text = HUD.DefaultTexts[name]
                    end
                    if el:IsA("TextBox") and HUD.DefaultPlaceholders and HUD.DefaultPlaceholders[name] then
                        el.PlaceholderText = HUD.DefaultPlaceholders[name]
                    end
                end

                local cR = el:FindFirstChildWhichIsA("UICorner")
                if cR then
                    cR.CornerRadius = UDim.new(0, 10)
                end
            end
        end

        pcall(function() updateGUIColors() end)
        
        HUD.SelectedElement = nil
        for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
        HUD.ResizeHandles = {}
        for _, c in pairs(HUD.ResizeConnections) do pcall(function() c:Disconnect() end) end
        HUD.ResizeConnections = {}
        
        rebuildHUDOverlays()
        updateHUDLayouts()
        ApplyUIVisibility()
        State.totalPages = calculateTotalPages()
        if State.currentPage > State.totalPages then
            State.currentPage = State.totalPages
        end
        updatePageDisplay()
        
        NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "🔄 All designs and frames have been fully reset", Duration = 3 })
    end))

    local propertiesPanel = Instance.new("Frame")
    propertiesPanel.Name = "HUDPropertiesPanel"
    propertiesPanel.Parent = overlay
    propertiesPanel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    propertiesPanel.BackgroundTransparency = 0.4
    propertiesPanel.Size = UDim2.fromOffset(260, 150)
    propertiesPanel.AnchorPoint = Vector2.new(1, 0)
    propertiesPanel.Position = UDim2.new(1, -10, 0, 60)
    propertiesPanel.Visible = false
    propertiesPanel.ZIndex = 6005
    propertiesPanel.ClipsDescendants = true
    local panelCorner = Instance.new("UICorner")
    panelCorner.CornerRadius = UDim.new(0, 10)
    panelCorner.Parent = propertiesPanel
    
    local title = Instance.new("TextLabel")
    title.Parent = propertiesPanel
    title.BackgroundTransparency = 1
    title.Size = UDim2.new(1, 0, 0, 26)
    title.Position = UDim2.new(0, 0, 0, 2)
    title.Font = Enum.Font.SourceSansBold
    title.Text = "No Element"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextSize = 14
    title.TextScaled = true
    title.ZIndex = 6006

    local propContent = Instance.new("ScrollingFrame")
    propContent.Parent = propertiesPanel
    propContent.BackgroundTransparency = 1
    propContent.Position = UDim2.new(0, 0, 0, 28)
    propContent.Size = UDim2.new(1, 0, 1, -32)
    propContent.CanvasSize = UDim2.new(0, 0, 0, 0)
    propContent.ScrollBarThickness = 2
    propContent.Active = true
    propContent.ScrollingEnabled = true
    propContent.ZIndex = 6006

    local propLayout = Instance.new("UIListLayout")
    propLayout.Parent = propContent
    propLayout.SortOrder = Enum.SortOrder.LayoutOrder
    propLayout.Padding = UDim.new(0, 6)
    propLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center

    HUD.LastTouchedElement = nil
    HUD.LastTouchedName = nil

    local function createPropRow(label, lOrder, isLarge)
        local row = Instance.new("Frame")
        row.BackgroundTransparency = 1
        row.Size = UDim2.new(0.92, 0, 0, isLarge and 50 or 26)
        row.LayoutOrder = lOrder
        row.ZIndex = 6006
        row.Parent = propContent

        local lbl = Instance.new("TextLabel")
        lbl.Parent = row
        lbl.Size = UDim2.new(0, 70, 0, 26)
        lbl.BackgroundTransparency = 1
        lbl.Text = label
        lbl.TextColor3 = Color3.fromRGB(180, 180, 180)
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Font = Enum.Font.SourceSansBold
        lbl.TextSize = 12
        lbl.ZIndex = 6007

        local tbox = Instance.new("TextBox")
        tbox.Parent = row
        tbox.Size = UDim2.new(1, -75, 1, -4)
        tbox.Position = UDim2.new(0, 75, 0, 2)
        tbox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        tbox.BackgroundTransparency = 0.3
        tbox.TextColor3 = Color3.fromRGB(255, 255, 255)
        tbox.Font = Enum.Font.Code
        tbox.TextSize = 12
        tbox.TextXAlignment = isLarge and Enum.TextXAlignment.Left or Enum.TextXAlignment.Center
        tbox.TextYAlignment = isLarge and Enum.TextYAlignment.Top or Enum.TextYAlignment.Center
        tbox.ClearTextOnFocus = false
        tbox.TextWrapped = isLarge
        tbox.PlaceholderText = ""
        tbox.PlaceholderColor3 = Color3.fromRGB(80, 80, 80)
        tbox.ZIndex = 6007
        local tc = Instance.new("UICorner"); tc.CornerRadius = UDim.new(0, 6); tc.Parent = tbox

        return row, tbox
    end

    local _, posBox = createPropRow("Position", 1)
    local _, sizeBox = createPropRow("Size", 2)
    local zRow, zBox = createPropRow("ZIndex", 3)
    local bgRow, bgBox = createPropRow("BgTrans", 4)
    local bgcRow, bgcBox = createPropRow("BgColor", 5)
    local imgRow, imgBox = createPropRow("ImgTrans", 6)
    local imgcRow, imgcBox = createPropRow("ImgColor", 7)
    local radRow, radBox = createPropRow("Radius", 8)
    local txtRow, txtBox = createPropRow("Text", 9, true)
    local phRow, phBox = createPropRow("Placeholder", 10, true)
    local ttrRow, ttrBox = createPropRow("TxtTrans", 11)
    local txtcRow, txtcBox = createPropRow("TxtColor", 12)

    local deleteRow = Instance.new("Frame")
    deleteRow.BackgroundTransparency = 1
    deleteRow.Size = UDim2.new(0.92, 0, 0, 28)
    deleteRow.LayoutOrder = 13
    deleteRow.ZIndex = 6006
    deleteRow.Parent = propContent

    local deleteBtn = Instance.new("TextButton")
    deleteBtn.Parent = deleteRow
    deleteBtn.Size = UDim2.new(1, 0, 1, 0)
    deleteBtn.BackgroundColor3 = Color3.fromRGB(170, 60, 60)
    deleteBtn.BackgroundTransparency = 0.1
    deleteBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    deleteBtn.Font = Enum.Font.GothamBold
    deleteBtn.TextSize = 12
    deleteBtn.Text = "Delete Custom Frame"
    deleteBtn.ZIndex = 6007
    local delCorner = Instance.new("UICorner"); delCorner.CornerRadius = UDim.new(0, 6); delCorner.Parent = deleteBtn



    local function parseUDim2(text)
        local s1, o1, s2, o2 = text:match("{%s*([%d%.%-]+)%s*,%s*([%d%.%-]+)%s*}%s*,%s*{%s*([%d%.%-]+)%s*,%s*([%d%.%-]+)%s*}")
        if s1 and o1 and s2 and o2 then
            return tonumber(s1), tonumber(o1), tonumber(s2), tonumber(o2)
        end
        local a, b = text:match("([%d%.%-]+)%s*,%s*([%d%.%-]+)")
        if a and b then
            local va, vb = tonumber(a), tonumber(b)
            if va and vb then
                return 0, va, 0, vb
            end
        end
        return nil
    end

    local function formatUDim2(udim)
        return string.format("{%g, %g},{%g, %g}", udim.X.Scale, udim.X.Offset, udim.Y.Scale, udim.Y.Offset)
    end

    table.insert(HUD.Connections, propertiesBtn.MouseButton1Click:Connect(function()
        propertiesPanel.Visible = not propertiesPanel.Visible
    end))

    local function formatUDim(udim)
        return string.format("{%g, %g}", udim.Scale, udim.Offset)
    end

    local function formatRGB(c)
        return string.format("%d, %d, %d", math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
    end

    local function parseRGB(text)
        local a, b, c = text:match("([%d%.%-]+)%s*,%s*([%d%.%-]+)%s*,%s*([%d%.%-]+)")
        if not a then return nil end
        local r, g, b2 = tonumber(a), tonumber(b), tonumber(c)
        if not r or not g or not b2 then return nil end
        local maxv = math.max(r, g, b2)
        if maxv <= 1 then
            r, g, b2 = r * 255, g * 255, b2 * 255
        end
        r = math.clamp(r, 0, 255)
        g = math.clamp(g, 0, 255)
        b2 = math.clamp(b2, 0, 255)
        return r, g, b2
    end

    table.insert(HUD.Connections, NEMO_CONN(RunService.RenderStepped, function()
        if not propertiesPanel.Visible then return end
        local e = HUD.LastTouchedElement
        local eName = HUD.LastTouchedName
        if e and e.Parent then
            title.Text = string.format("[%s] %s", e.ClassName, eName or "Unknown")
            if not posBox:IsFocused() then posBox.Text = formatUDim2(e.Position) end
            if not sizeBox:IsFocused() then sizeBox.Text = formatUDim2(e.Size) end
            
            zRow.Visible = true
            if not zBox:IsFocused() then zBox.Text = tostring(e.ZIndex) end

            bgRow.Visible = true
            if not bgBox:IsFocused() then bgBox.Text = tostring(math.floor(e.BackgroundTransparency * 100) / 100) end

            if e:IsA("ImageLabel") or e:IsA("ImageButton") then
                imgRow.Visible = true
                if not imgBox:IsFocused() then imgBox.Text = tostring(math.floor(e.ImageTransparency * 100) / 100) end
            else
                imgRow.Visible = false
            end
            
            bgcRow.Visible = true
            if not bgcBox:IsFocused() then bgcBox.Text = formatRGB(e.BackgroundColor3) end
            
            if e:IsA("ImageLabel") or e:IsA("ImageButton") then
                imgcRow.Visible = true
                if not imgcBox:IsFocused() then imgcBox.Text = formatRGB(e.ImageColor3) end
            else
                imgcRow.Visible = false
            end
            
            if e:IsA("TextLabel") or e:IsA("TextBox") then
                ttrRow.Visible = true
                if not ttrBox:IsFocused() then ttrBox.Text = tostring(math.floor(e.TextTransparency * 100) / 100) end
                
                txtRow.Visible = true
                if not txtBox:IsFocused() then txtBox.Text = e.Text end

                txtcRow.Visible = true
                if not txtcBox:IsFocused() then txtcBox.Text = formatRGB(e.TextColor3) end
                
                if e:IsA("TextBox") then
                    phRow.Visible = true
                    if not phBox:IsFocused() then phBox.Text = e.PlaceholderText end
                else
                    phRow.Visible = false
                end
            else
                ttrRow.Visible = false
                txtRow.Visible = false
                phRow.Visible = false
                txtcRow.Visible = false
            end

            deleteRow.Visible = (eName and eName:match("^CustomFrame_")) and true or false


            local cR = e:FindFirstChildWhichIsA("UICorner")
            if cR then
                radRow.Visible = true
                if not radBox:IsFocused() then radBox.Text = formatUDim(cR.CornerRadius) end
            else
                radRow.Visible = false
            end
        else
            title.Text = "No Element Selected"
            zRow.Visible = false
            bgRow.Visible = false
            imgRow.Visible = false
            bgcRow.Visible = false
            imgcRow.Visible = false
            radRow.Visible = false
            ttrRow.Visible = false
            txtRow.Visible = false
            phRow.Visible = false
            txtcRow.Visible = false
            deleteRow.Visible = false
            if not posBox:IsFocused() then posBox.Text = "" end
            if not sizeBox:IsFocused() then sizeBox.Text = "" end
        end
        
        local totalH = propLayout.AbsoluteContentSize.Y + 10
        propContent.CanvasSize = UDim2.new(0, 0, 0, totalH)
        local vpY = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize.Y or 800
        local maxH = math.floor(vpY * 0.55)
        propertiesPanel.Size = UDim2.fromOffset(260, math.min(maxH, totalH + 40))
    end))

    local function saveHUDProp(eName, propKey, val)
        if not Config.HUDProperties then Config.HUDProperties = {} end
        if not Config.HUDProperties[eName] then Config.HUDProperties[eName] = {} end
        Config.HUDProperties[eName][propKey] = val
        SaveConfig()
    end

    table.insert(HUD.Connections, deleteBtn.MouseButton1Click:Connect(function()
        local eName = HUD.LastTouchedName
        if not eName or not eName:match("^CustomFrame_") then return end
        local frame = UI.CustomFrames and UI.CustomFrames[eName]
        if frame and frame.Parent then frame:Destroy() end
        if UI.CustomFrames then UI.CustomFrames[eName] = nil end
        if Config.CustomFrames then Config.CustomFrames[eName] = nil end
        if Config.HUDPositions then Config.HUDPositions[eName] = nil end
        if Config.HUDSizes then Config.HUDSizes[eName] = nil end
        if Config.HUDProperties then Config.HUDProperties[eName] = nil end
        if HUD.DefaultPositions then HUD.DefaultPositions[eName] = nil end
        if HUD.DefaultSizes then HUD.DefaultSizes[eName] = nil end
        if HUD.DefaultTexts then HUD.DefaultTexts[eName] = nil end
        if HUD.DefaultPlaceholders then HUD.DefaultPlaceholders[eName] = nil end
        SaveConfig()

        HUD.SelectedElement = nil
        HUD.LastTouchedElement = nil
        HUD.LastTouchedName = nil
        for _, h in pairs(HUD.ResizeHandles) do pcall(function() h:Destroy() end) end
        HUD.ResizeHandles = {}
        for _, c in pairs(HUD.ResizeConnections) do pcall(function() c:Disconnect() end) end
        HUD.ResizeConnections = {}

        rebuildHUDOverlays()
        updateHUDLayouts()
        ApplyUIVisibility()
        pcall(function() updateGUIColors() end)
        NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "🗑️ Custom Frame deleted", Duration = 2 })
    end))



    table.insert(HUD.Connections, posBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local s1, o1, s2, o2 = parseUDim2(posBox.Text)
        if s1 then
            local prev = captureHUDState(eName, e)
            e.Position = UDim2.new(s1, o1, s2, o2)
            if prev and not sameUDim2(prev.pos, e.Position) then
                pushUndo(prev)
            end
            Config.HUDPositions[eName] = {s1, o1, s2, o2}
        end
    end))

    table.insert(HUD.Connections, sizeBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local s1, o1, s2, o2 = parseUDim2(sizeBox.Text)
        if s1 then
            local prev = captureHUDState(eName, e)
            e.Size = UDim2.new(s1, o1, s2, o2)
            if prev and not sameUDim2(prev.size, e.Size) then
                pushUndo(prev)
            end
            if not Config.HUDSizes then Config.HUDSizes = {} end
            Config.HUDSizes[eName] = {s1, o1, s2, o2}
        end
    end))

    table.insert(HUD.Connections, zBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local v = tonumber(zBox.Text)
        if v then
            local prev = captureHUDState(eName, e)
            e.ZIndex = v
            if prev and prev.z ~= e.ZIndex then
                pushUndo(prev)
            end
            saveHUDProp(eName, "ZIndex", v)
        end
    end))

    table.insert(HUD.Connections, bgBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local v = tonumber(bgBox.Text)
        if v then
            local prev = captureHUDState(eName, e)
            e.BackgroundTransparency = math.clamp(v, 0, 1)
            if prev and prev.bgTrans ~= e.BackgroundTransparency then
                pushUndo(prev)
            end
            saveHUDProp(eName, "BgTrans", e.BackgroundTransparency)
        end
    end))

    table.insert(HUD.Connections, imgBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local v = tonumber(imgBox.Text)
        if v and (e:IsA("ImageLabel") or e:IsA("ImageButton")) then
            local prev = captureHUDState(eName, e)
            e.ImageTransparency = math.clamp(v, 0, 1)
            if prev and prev.imgTrans ~= e.ImageTransparency then
                pushUndo(prev)
            end
            saveHUDProp(eName, "ImgTrans", e.ImageTransparency)
        end
    end))
    
    table.insert(HUD.Connections, bgcBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local r, g, b = parseRGB(bgcBox.Text)
        if r then
            if isThemeDefaultRGB(r, g, b) then
                if Config.HUDProperties and Config.HUDProperties[eName] then
                    Config.HUDProperties[eName].BgColor = nil
                    if next(Config.HUDProperties[eName]) == nil then
                        Config.HUDProperties[eName] = nil
                    end
                    SaveConfig()
                end
                pcall(function() updateGUIColors() end)
                return
            end
            local prev = captureHUDState(eName, e)
            local c = Color3.fromRGB(r, g, b)
            pcall(function() e.BackgroundColor3 = c end)
            if prev and not sameColor(prev.bgColor, e.BackgroundColor3) then
                pushUndo(prev)
            end
            saveHUDProp(eName, "BgColor", {r, g, b})
        end
    end))
    
    table.insert(HUD.Connections, imgcBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        if not (e:IsA("ImageLabel") or e:IsA("ImageButton")) then return end
        local r, g, b = parseRGB(imgcBox.Text)
        if r then
            if isThemeDefaultRGB(r, g, b) then
                if Config.HUDProperties and Config.HUDProperties[eName] then
                    Config.HUDProperties[eName].ImgColor = nil
                    if next(Config.HUDProperties[eName]) == nil then
                        Config.HUDProperties[eName] = nil
                    end
                    SaveConfig()
                end
                pcall(function() updateGUIColors() end)
                return
            end
            local prev = captureHUDState(eName, e)
            local c = Color3.fromRGB(r, g, b)
            pcall(function() e.ImageColor3 = c end)
            if prev and prev.imgColor and not sameColor(prev.imgColor, e.ImageColor3) then
                pushUndo(prev)
            end
            saveHUDProp(eName, "ImgColor", {r, g, b})
        end
    end))

    table.insert(HUD.Connections, radBox.FocusLost:Connect(function(enter)
        if not enter then return end
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local a, b = radBox.Text:match("{%s*([%d%.%-]+)%s*,%s*([%d%.%-]+)%s*}")
        if not a and not b then a, b = radBox.Text:match("([%d%.%-]+)%s*,%s*([%d%.%-]+)") end
        if a and b then
            local va, vb = tonumber(a), tonumber(b)
            if va and vb then
                local cR = e:FindFirstChildWhichIsA("UICorner")
                if cR then
                    local prev = captureHUDState(eName, e)
                    if vb ~= 0 and va == 0 then
                        local minDim = math.min(e.AbsoluteSize.X, e.AbsoluteSize.Y)
                        if minDim > 0 then
                            va = vb / minDim
                            vb = 0
                        end
                    end
                    cR.CornerRadius = UDim.new(va, vb)
                    if prev and prev.radius and not sameUDim(prev.radius, cR.CornerRadius) then
                        pushUndo(prev)
                    end
                    saveHUDProp(eName, "CornerRadius", {va, vb})
                end
            end
        end
    end))

    table.insert(HUD.Connections, txtBox.FocusLost:Connect(function(enter)
        if not enter then return end
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        if e:IsA("TextLabel") or e:IsA("TextBox") then
            local prev = captureHUDState(eName, e)
            e.Text = txtBox.Text
            if prev and prev.text ~= e.Text then
                pushUndo(prev)
            end
            saveHUDProp(eName, "Text", txtBox.Text)
        end
    end))

    table.insert(HUD.Connections, phBox.FocusLost:Connect(function(enter)
        if not enter then return end
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        if e:IsA("TextBox") then
            local prev = captureHUDState(eName, e)
            e.PlaceholderText = phBox.Text
            if prev and prev.placeholder ~= e.PlaceholderText then
                pushUndo(prev)
            end
            saveHUDProp(eName, "PlaceholderText", phBox.Text)
        end
    end))

    table.insert(HUD.Connections, ttrBox.FocusLost:Connect(function(enter)
        if not enter then return end
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        local v = tonumber(ttrBox.Text)
        if v and (e:IsA("TextLabel") or e:IsA("TextBox")) then
            local prev = captureHUDState(eName, e)
            e.TextTransparency = math.clamp(v, 0, 1)
            if prev and prev.textTrans ~= e.TextTransparency then
                pushUndo(prev)
            end
            saveHUDProp(eName, "TextTransparency", e.TextTransparency)
        end
    end))

    table.insert(HUD.Connections, txtcBox.FocusLost:Connect(function()
        local e, eName = HUD.LastTouchedElement, HUD.LastTouchedName
        if not e or not e.Parent or not eName then return end
        if not (e:IsA("TextLabel") or e:IsA("TextBox")) then return end
        local r, g, b = parseRGB(txtcBox.Text)
        if r then
            if isThemeDefaultRGB(r, g, b) then
                if Config.HUDProperties and Config.HUDProperties[eName] then
                    Config.HUDProperties[eName].TxtColor = nil
                    if next(Config.HUDProperties[eName]) == nil then
                        Config.HUDProperties[eName] = nil
                    end
                    SaveConfig()
                end
                pcall(function() updateGUIColors() end)
                return
            end
            local prev = captureHUDState(eName, e)
            local c = Color3.fromRGB(r, g, b)
            pcall(function() e.TextColor3 = c end)
            if prev and prev.textColor and not sameColor(prev.textColor, e.TextColor3) then
                pushUndo(prev)
            end
            saveHUDProp(eName, "TxtColor", {r, g, b})
        end
    end))




    if UI.Search then UI.Search.TextEditable = false; UI.Search.Active = false; pcall(function() UI.Search:ReleaseFocus() end) end
    if UI.SpeedBox then UI.SpeedBox.TextEditable = false; UI.SpeedBox.Active = false; pcall(function() UI.SpeedBox:ReleaseFocus() end) end
    if UI._2Routenumber then UI._2Routenumber.TextEditable = false; UI._2Routenumber.Active = false; pcall(function() UI._2Routenumber:ReleaseFocus() end) end

    local allMovable = getMovableElements()
    local snapGuideH = Instance.new("Frame")
    snapGuideH.Name = "SnapGuide"
    snapGuideH.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
    snapGuideH.BorderSizePixel = 0
    snapGuideH.Size = UDim2.new(1, 0, 0, 1)
    snapGuideH.ZIndex = 6002
    snapGuideH.Visible = false
    snapGuideH.Parent = overlay

    local snapGuideV = Instance.new("Frame")
    snapGuideV.Name = "SnapGuide"
    snapGuideV.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
    snapGuideV.BorderSizePixel = 0
    snapGuideV.Size = UDim2.new(0, 1, 1, 0)
    snapGuideV.ZIndex = 6002
    snapGuideV.Visible = false
    snapGuideV.Parent = overlay

    for name, element in pairs(allMovable) do
        setupElementDragging(name, element, getMovableElements(), snapGuideV, snapGuideH)
    end

    table.insert(HUD.Connections, addBtn.MouseButton1Click:Connect(function()
        local nameIndex = 1
        while UI.CustomFrames and UI.CustomFrames["CustomFrame_"..nameIndex] do
            nameIndex = nameIndex + 1
        end
        local newName = "CustomFrame_"..nameIndex
        
        local _, emotesWheel = checkEmotesMenuExists()
        local cf = Instance.new("Frame")
        cf.Name = newName
        cf.Parent = emotesWheel
        cf.BackgroundTransparency = 0.4
        cf.ZIndex = 3
        cf.BorderSizePixel = 0
        cf.Active = true
        cf.Size = UDim2.new(0.3, 0, 0.3, 0)
        cf.Position = UDim2.new(0.5, 0, 0.5, 0)
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 10)
        corner.Parent = cf

        if not UI.CustomFrames then UI.CustomFrames = {} end
        UI.CustomFrames[newName] = cf

        HUD.DefaultSizes[newName] = UDim2.new(0.3, 0, 0.3, 0)
        HUD.DefaultPositions[newName] = UDim2.new(0.5, 0, 0.5, 0)

        Config.HUDPositions[newName] = {0.5, 0, 0.5, 0}
        if not Config.HUDSizes then Config.HUDSizes = {} end
        Config.HUDSizes[newName] = {0.3, 0, 0.3, 0}
        if not Config.CustomFrames then Config.CustomFrames = {} end
        Config.CustomFrames[newName] = {ZIndex = 3}

        pcall(function() updateGUIColors() end)

        setupElementDragging(newName, cf, getMovableElements(), snapGuideV, snapGuideH)
        selectHUDElement(newName, cf)
        
        NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "➕ Custom Frame added!", Duration = 2 })
    end))

    NERO_EMO_NOTIFY({ Title = "7yd7 | HUD Editor", Content = "✏️ Drag elements to reposition", Duration = 5 })
end

State.RefreshUI = function()
    State.totalPages = calculateTotalPages()
    updatePageDisplay()
    if State.currentMode == "animation" then
        updateAnimations()
    else
        updateEmotes()
    end
end

State.RefreshSettingsUI = function()
    if TogglesUI then
        for key, toggle in pairs(TogglesUI) do
            if Config[key] ~= nil and toggle.SetState then
                toggle.SetState(Config[key])
            end
        end
    end
end

function checkAndRecreateGUI()
    local exists, emotesWheel = checkEmotesMenuExists()
    if not exists then
        State.isGUICreated = false
        return
    end

    if not emotesWheel:FindFirstChild("Under") or not emotesWheel:FindFirstChild("Top") or
        not emotesWheel:FindFirstChild("EmoteWalkButton") or not emotesWheel:FindFirstChild("Favorite") or
        not emotesWheel:FindFirstChild("SpeedEmote") or not emotesWheel:FindFirstChild("SpeedBox") or
        not emotesWheel:FindFirstChild("Changepage") or not emotesWheel:FindFirstChild("Reload") then
        State.isGUICreated = false
        if createGUIElements() then
            updatePageDisplay()
            updateEmotes()
            loadSpeedEmoteConfig()
        end
    end
end

if player.Character then
    onCharacterAdded(player.Character)
end

NEMO_CONN(player.CharacterAdded, function(char)
    character = char
    humanoid = char:WaitForChild("Humanoid")
    onCharacterAdded(char)
    
    task.spawn(function()
        local attempts = 0
        while attempts < 20 do
            if checkEmotesMenuExists() then
                task.wait(0.2)
                if createGUIElements() then
                    updatePageDisplay()
                    updateEmotes()
                    updateGUIColors()
                    loadSpeedEmoteConfig()
                end
                break
            end
            attempts = attempts + 1
            task.wait(0.1)
        end
    end)
end)


NEMO_CONN(RunService.Heartbeat, function()
    if not State.isGUICreated then
        checkAndRecreateGUI()
    else
        updateGUIColors()
        enforceImages()
    end
end)

NEMO_CONN(RunService.Stepped, function()
    if humanoid and State.currentEmoteTrack and typeof(State.currentEmoteTrack) == "Instance" and State.currentEmoteTrack:IsA("AnimationTrack") and State.currentEmoteTrack.IsPlaying then
        if humanoid.MoveDirection.Magnitude > 0 then
            if State.toolEquipped or (State.speedEmoteEnabled and not State.emotesWalkEnabled) then
                State.currentEmoteTrack:Stop()
                State.currentEmoteTrack = nil
            end
        end
    end
end)

task.spawn(function()
    loadFavoritesAnimations()
    fetchAllEmotes()
    fetchAllAnimations()
    loadSpeedEmoteConfig()
end)

StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Chat, true)
task.spawn(function()
    while NEMO.on and NEMO.gen == NEMO_GEN do
        local robloxGui = game:GetService("CoreGui"):FindFirstChild("RobloxGui")
        local emotesMenu = robloxGui and robloxGui:FindFirstChild("EmotesMenu")

        if not emotesMenu then
            StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.EmotesMenu, true)

        else
            local exists = emotesMenu:FindFirstChild("Children") and emotesMenu.Children:FindFirstChild("Main") and
                               emotesMenu.Children.Main:FindFirstChild("EmotesWheel")

            if exists then
                local emotesWheel = emotesMenu.Children.Main.EmotesWheel
                if not emotesWheel:FindFirstChild("Under") or not emotesWheel:FindFirstChild("Top") then
                    if createGUIElements then
                        createGUIElements()
                        loadSpeedEmoteConfig()
                    end
                    updateGUIColors()
                    updatePageDisplay()
                end
            end
        end

        task.wait(0.3)
    end
end)

if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
    SafeLoad("https://raw.githubusercontent.com/7yd7/Hub/refs/heads/Branch/GUIS/OpenEmote.lua", "Open Emote")
    NERO_EMO_NOTIFY({
        Title = '7yd7 | Emote Mobile',
        Content = '📱 Added emote open button for ease of use',
        Duration = 10
    })
end

if UserInputService.KeyboardEnabled then
    NERO_EMO_NOTIFY({
        Title = '7yd7 | Emote PC',
        Content = '💻 Open menu press button "."',
        Duration = 10
    })
end

-- NERO: a cor da roleta acompanha a paleta do script mãe (aba PALETAS), ao vivo.
-- As bordas se repintam sozinhas no próximo frame; o brilho da seleção da roda precisa do ApplyTheme.
task.spawn(function()
    local ultima = NERO_COR_CHAVE(NERO_ORANGE)
    while NEMO.on and NEMO.gen == NEMO_GEN do
        task.wait(0.25)
        local nova = NERO_COR_DA_ROLETA()
        local chave = NERO_COR_CHAVE(nova)
        if chave ~= ultima then
            ultima = chave
            NERO_ORANGE = nova
            NERO_ORANGE_TBL = NERO_COR_TABELA(nova)
            for _ = 1, 10 do
                if not State.isApplyingTheme then
                    pcall(function() ApplyTheme(themes[currentThemeName] or themes.Default) end)
                    break
                end
                task.wait(0.1)
            end
            pcall(applyOrangeBorders)
        end
    end
end)
-- NERO: se desligaram o toggle durante a montagem, limpa o que sobrou
if NEMO.gen ~= NEMO_GEN then NEMO_SWEEP() end
    end
    -- ===== FIM DO CORPO ORIGINAL DA ROLETA =====

    function NEMO.start()
        if NEMO.on then return end
        NEMO.on = true
        NEMO.gen = NEMO.gen + 1
        local minhaGen = NEMO.gen
        task.spawn(function()
            while NEMO.busy do task.wait(0.1) end
            if not NEMO.on or NEMO.gen ~= minhaGen then return end
            NEMO.busy = true
            NEMO.cleanup = nil
            _G.EmotesGUIRunning = nil
            local ok, err = pcall(NEMO_BODY)
            NEMO.busy = false
            if not ok then
                warn("NERO // " .. NOME_TOGGLE .. ": " .. tostring(err))
            end
        end)
    end

    function NEMO.stop()
        if not NEMO.on then return end
        NEMO.on = false
        NEMO.gen = NEMO.gen + 1
        if NEMO.cleanup then pcall(NEMO.cleanup, RESETAR_AO_DESLIGAR) end
        for _, c in ipairs(NEMO.conns) do
            pcall(function() c:Disconnect() end)
        end
        NEMO.conns = {}
        NEMO_SWEEP()
        _G.EmotesGUIRunning = nil
    end

    -- ===== TOGGLE NO SCRIPT MÃE (mesmo nome, aba e posição do antigo) =====
    local temMae = (type(createToggle) == "function") and (type(updateToggle) == "function")
        and (tabContainers ~= nil) and (tabContainers[ABA_TOGGLE] ~= nil)

    if temMae then
        local AnimTog, AnimKnob, AnimBtn = createToggle(NOME_TOGGLE, tabContainers[ABA_TOGGLE], POS_TOGGLE)
        local ligado = false

        AnimBtn.MouseButton1Click:Connect(function()
            ligado = not ligado
            updateToggle(AnimTog, AnimKnob, ligado)
            if ligado then
                NEMO.start()
                if Notify then Notify(NOME_TOGGLE .. " ativado!") end
            else
                NEMO.stop()
                if Notify then Notify("❌ " .. NOME_TOGGLE .. " desativado!") end
            end
        end)

        -- limpeza quando o script mãe for fechado
        if NERO and NERO.Connections then
            table.insert(NERO.Connections, {Disconnect = function() NEMO.stop() end})
        end
    else
        -- rodando sozinho: liga direto
        NEMO.start()
    end
end)


-- ==========================================================
-- TOGGLE: SUPER RING PARTS (ABA 2 - TROLLING)
-- ==========================================================
task.spawn(function()
    task.wait(0.1)
    
    -- CRIA O TOGGLE NA ABA 2 (TROLLING) - SEM EMOJI
    local RingTog, RingKnob, RingBtn = createToggle("Super Ring Parts V6", tabContainers[2], 0)
    
    -- ===== VARIÁVEIS DE CONTROLE =====
    local ringAtivo = false
    local ringInstancias = {
        gui = nil,
        folder = nil,
        connections = {},
        parts = {},
        sound = nil,
        config = nil
    }
    
    -- ===== FUNÇÃO PARA LIMPAR TUDO =====
    local function limparRing()
        if ringInstancias.gui then
            pcall(function() ringInstancias.gui:Destroy() end)
            ringInstancias.gui = nil
        end
        if ringInstancias.folder then
            pcall(function() ringInstancias.folder:Destroy() end)
            ringInstancias.folder = nil
        end
        for _, conn in pairs(ringInstancias.connections) do
            pcall(function() conn:Disconnect() end)
        end
        ringInstancias.connections = {}
        ringInstancias.parts = {}
        if ringInstancias.sound then
            pcall(function() ringInstancias.sound:Stop() end)
            pcall(function() ringInstancias.sound:Destroy() end)
            ringInstancias.sound = nil
        end
        if getgenv().Network then
            getgenv().Network.BaseParts = {}
            getgenv().Network.Velocity = nil
        end
        for _, v in pairs(game:GetService("Lighting"):GetChildren()) do
            if v:IsA("BloomEffect") or v:IsA("ColorCorrectionEffect") then
                pcall(function() v:Destroy() end)
            end
        end
        ringAtivo = false
    end
    
    -- ===== FUNÇÃO PARA ATIVAR O RING =====
    local function ativarRing()
        if ringAtivo then return end
        
        -- ==================================================
        -- CÓDIGO DO SUPER RING PARTS (ORIGINAL, INTACTO)
        -- ==================================================
        
        local Players = game:GetService("Players")
        local RunService = game:GetService("RunService")
        local UserInputService = game:GetService("UserInputService")
        local SoundService = game:GetService("SoundService")
        local StarterGui = game:GetService("StarterGui")
        local HttpService = game:GetService("HttpService")
        local Workspace = game:GetService("Workspace")
        local Lighting = game:GetService("Lighting")
        
        local LocalPlayer = Players.LocalPlayer
        
        -- ===== SOUND =====
        local function playSound(soundId)
            local sound = Instance.new("Sound")
            sound.SoundId = "rbxassetid://" .. soundId
            sound.Parent = SoundService
            sound:Play()
            sound.Ended:Connect(function() sound:Destroy() end)
            return sound
        end
        
        -- ===== CONFIG =====
        local config = {
            radius = 50,
            height = 100,
            rotationSpeed = 10,
            attractionStrength = 1000
        }
        ringInstancias.config = config
        
        -- ===== CORES =====
        local BLACK = Color3.fromRGB(0, 0, 0)
        local DARK = Color3.fromRGB(15, 15, 15)
        local DARKER = Color3.fromRGB(26, 26, 26)
        local ORANGE = Color3.fromRGB(255, 100, 0)
        local ORANGE_LIGHT = Color3.fromRGB(255, 133, 51)
        local WHITE = Color3.fromRGB(255, 255, 255)
        local GRAY = Color3.fromRGB(160, 160, 170)
        
        -- ===== GUI =====
        local ScreenGui = Instance.new("ScreenGui")
        ScreenGui.Name = "SuperRingPartsGUI"
        ScreenGui.ResetOnSpawn = false
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
        ringInstancias.gui = ScreenGui
        
        local MainFrame = Instance.new("Frame")
        MainFrame.Name = "MainFrame"
        MainFrame.Size = UDim2.new(0, 280, 0, 270)
        MainFrame.Position = UDim2.new(0.5, -140, 0.5, -135)
        MainFrame.BackgroundColor3 = BLACK
        MainFrame.BorderSizePixel = 0
        MainFrame.ClipsDescendants = true
        MainFrame.Parent = ScreenGui
        
        local MainCorner = Instance.new("UICorner")
        MainCorner.CornerRadius = UDim.new(0, 16)
        MainCorner.Parent = MainFrame
        
        local MainStroke = Instance.new("UIStroke")
        MainStroke.Color = ORANGE
        MainStroke.Thickness = 1
        MainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        MainStroke.Parent = MainFrame
        
        -- TÍTULO
        local Title = Instance.new("TextLabel")
        Title.Name = "Title"
        Title.Size = UDim2.new(1, 0, 0, 36)
        Title.Position = UDim2.new(0, 0, 0, 0)
        Title.BackgroundColor3 = DARK
        Title.BorderSizePixel = 0
        Title.Text = "Super Ring Parts V6"
        Title.TextColor3 = WHITE
        Title.TextSize = 17
        Title.Font = Enum.Font.GothamSemibold
        Title.TextXAlignment = Enum.TextXAlignment.Center
        Title.TextYAlignment = Enum.TextYAlignment.Center
        Title.ZIndex = 2
        Title.Parent = MainFrame
        
        local TitleCorner = Instance.new("UICorner")
        TitleCorner.CornerRadius = UDim.new(0, 16)
        TitleCorner.Parent = Title
        
        local TitleBorder = Instance.new("Frame")    
        TitleBorder.Size = UDim2.new(1, -2, 0, 1)    
        TitleBorder.Position = UDim2.new(0, 1, 1, -1)
        TitleBorder.BackgroundColor3 = ORANGE
        TitleBorder.BorderSizePixel = 0
        TitleBorder.ZIndex = 3
        TitleBorder.Parent = Title
        
        -- MINIMIZAR
        local MinimizeButton = Instance.new("TextButton")
        MinimizeButton.Name = "MinimizeButton"
        MinimizeButton.Size = UDim2.new(0, 24, 0, 24)
        MinimizeButton.Position = UDim2.new(1, -32, 0, 6)
        MinimizeButton.BackgroundColor3 = DARKER
        MinimizeButton.BorderSizePixel = 0
        MinimizeButton.Text = "−"
        MinimizeButton.TextColor3 = GRAY
        MinimizeButton.TextSize = 16
        MinimizeButton.Font = Enum.Font.GothamSemibold
        MinimizeButton.AutoButtonColor = false
        MinimizeButton.ZIndex = 10
        MinimizeButton.Parent = MainFrame
        
        local MinimizeCorner = Instance.new("UICorner")
        MinimizeCorner.CornerRadius = UDim.new(1, 0)
        MinimizeCorner.Parent = MinimizeButton
        
        local MinimizeStroke = Instance.new("UIStroke")
        MinimizeStroke.Color = ORANGE
        MinimizeStroke.Thickness = 1
        MinimizeStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        MinimizeStroke.Parent = MinimizeButton
        
        MinimizeButton.MouseEnter:Connect(function()
            MinimizeButton.BackgroundColor3 = Color3.fromRGB(42, 42, 42)
            MinimizeButton.TextColor3 = WHITE
        end)
        MinimizeButton.MouseLeave:Connect(function()
            MinimizeButton.BackgroundColor3 = DARKER
            MinimizeButton.TextColor3 = GRAY
        end)
        
        -- CONTENT (SCROLL)
        local Content = Instance.new("ScrollingFrame")
        Content.Name = "Content"
        Content.Size = UDim2.new(1, -28, 0, 220)
        Content.Position = UDim2.new(0, 14, 0, 48)
        Content.BackgroundTransparency = 1
        Content.BorderSizePixel = 0
        Content.ClipsDescendants = false
        Content.ScrollBarThickness = 3
        Content.ScrollBarImageColor3 = DARKER
        Content.CanvasSize = UDim2.new(0, 0, 0, 0)
        Content.AutomaticCanvasSize = Enum.AutomaticSize.Y
        Content.ScrollingDirection = Enum.ScrollingDirection.Y
        Content.Parent = MainFrame
        
        local ContentPadding = Instance.new("UIPadding")
        ContentPadding.PaddingTop = UDim.new(0, 0)
        ContentPadding.PaddingBottom = UDim.new(0, 10)
        ContentPadding.PaddingLeft = UDim.new(0, 0)
        ContentPadding.PaddingRight = UDim.new(0, 2)
        ContentPadding.Parent = Content
        
        local ContentLayout = Instance.new("UIListLayout")
        ContentLayout.Padding = UDim.new(0, 10)
        ContentLayout.FillDirection = Enum.FillDirection.Vertical
        ContentLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
        ContentLayout.SortOrder = Enum.SortOrder.LayoutOrder
        ContentLayout.Parent = Content
        
        -- TOGGLE BUTTON (ON/OFF do ring)
        local ToggleButton = Instance.new("TextButton")
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Size = UDim2.new(1, 0, 0, 34)
        ToggleButton.BackgroundColor3 = DARKER
        ToggleButton.BorderSizePixel = 0
        ToggleButton.Text = "Ring Off"
        ToggleButton.TextColor3 = WHITE
        ToggleButton.TextSize = 15
        ToggleButton.Font = Enum.Font.GothamSemibold
        ToggleButton.AutoButtonColor = false
        ToggleButton.LayoutOrder = 1
        ToggleButton.Parent = Content
        
        local ToggleCorner = Instance.new("UICorner")
        ToggleCorner.CornerRadius = UDim.new(0, 8)
        ToggleCorner.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke")
        ToggleStroke.Color = ORANGE
        ToggleStroke.Thickness = 1
        ToggleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        ToggleStroke.Parent = ToggleButton
        
        -- CONTROLES (+, -, label)
        local function createControl(key, displayName, initialValue, order)
            local Row = Instance.new("Frame")
            Row.Name = key .. "Control"
            Row.Size = UDim2.new(1, 0, 0, 30)
            Row.BackgroundTransparency = 1
            Row.LayoutOrder = order
            Row.Parent = Content
            
            local Minus = Instance.new("TextButton")
            Minus.Name = "Minus"
            Minus.Size = UDim2.new(0.2, 0, 1, 0)
            Minus.Position = UDim2.new(0, 0, 0, 0)
            Minus.BackgroundColor3 = DARK
            Minus.BorderSizePixel = 0
            Minus.Text = "−"
            Minus.TextColor3 = WHITE
            Minus.TextSize = 18
            Minus.Font = Enum.Font.GothamSemibold
            Minus.AutoButtonColor = false
            Minus.Parent = Row
            local MinusCorner = Instance.new("UICorner")
            MinusCorner.CornerRadius = UDim.new(0, 6)
            MinusCorner.Parent = Minus
            local MinusStroke = Instance.new("UIStroke")
            MinusStroke.Color = ORANGE
            MinusStroke.Thickness = 1
            MinusStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
            MinusStroke.Parent = Minus
            
            local Label = Instance.new("TextLabel")
            Label.Name = "Label"
            Label.Size = UDim2.new(0.44, 0, 1, 0)
            Label.Position = UDim2.new(0.28, 0, 0, 0)
            Label.BackgroundColor3 = DARK
            Label.BorderSizePixel = 0
            Label.TextColor3 = GRAY
            Label.TextSize = 13
            Label.Font = Enum.Font.GothamMedium
            Label.TextXAlignment = Enum.TextXAlignment.Center
            Label.TextYAlignment = Enum.TextYAlignment.Center
            Label.TextTruncate = Enum.TextTruncate.AtEnd
            Label.Parent = Row
            local LabelCorner = Instance.new("UICorner")
            LabelCorner.CornerRadius = UDim.new(0, 6)
            LabelCorner.Parent = Label
            local LabelStroke = Instance.new("UIStroke")
            LabelStroke.Color = ORANGE
            LabelStroke.Thickness = 1
            LabelStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
            LabelStroke.Parent = Label
            
            local Plus = Instance.new("TextButton")
            Plus.Name = "Plus"
            Plus.Size = UDim2.new(0.2, 0, 1, 0)
            Plus.Position = UDim2.new(0.8, 0, 0, 0)
            Plus.BackgroundColor3 = DARK
            Plus.BorderSizePixel = 0
            Plus.Text = "+"
            Plus.TextColor3 = WHITE
            Plus.TextSize = 18
            Plus.Font = Enum.Font.GothamSemibold
            Plus.AutoButtonColor = false
            Plus.Parent = Row
            local PlusCorner = Instance.new("UICorner")
            PlusCorner.CornerRadius = UDim.new(0, 6)
            PlusCorner.Parent = Plus
            local PlusStroke = Instance.new("UIStroke")
            PlusStroke.Color = ORANGE
            PlusStroke.Thickness = 1
            PlusStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
            PlusStroke.Parent = Plus
            
            local function getName()
                if key == "rotationSpeed" then return "Rot. Speed"
                elseif key == "attractionStrength" then return "Attract"
                end
                return displayName
            end
            
            local function update()
                Label.Text = getName() .. ": " .. tostring(config[key])
            end
            
            Minus.MouseEnter:Connect(function()
                Minus.BackgroundColor3 = Color3.fromRGB(31, 31, 31)
            end)
            Minus.MouseLeave:Connect(function()
                Minus.BackgroundColor3 = DARK
            end)
            Plus.MouseEnter:Connect(function()
                Plus.BackgroundColor3 = Color3.fromRGB(31, 31, 31)
            end)
            Plus.MouseLeave:Connect(function()
                Plus.BackgroundColor3 = DARK
            end)
            
            Minus.MouseButton1Click:Connect(function()
                config[key] = math.max(0, config[key] - 1)
                update()
                playSound("12221967")
            end)
            Plus.MouseButton1Click:Connect(function()
                config[key] = math.min(10000, config[key] + 1)
                update()
                playSound("12221967")
            end)
            
            update()
        end
        
        createControl("radius", "Radius", config.radius, 2)
        createControl("height", "Height", config.height, 3)
        createControl("rotationSpeed", "Rotation Speed", config.rotationSpeed, 4)
        createControl("attractionStrength", "Attraction Strength", config.attractionStrength, 5)
        
        -- ===== RING TOGGLE (INTERNO) =====
        local ringPartsEnabled = false
        
        ToggleButton.MouseEnter:Connect(function()
            if not ringPartsEnabled then
                ToggleButton.BackgroundColor3 = Color3.fromRGB(42, 42, 42)
            end
        end)
        ToggleButton.MouseLeave:Connect(function()
            if not ringPartsEnabled then
                ToggleButton.BackgroundColor3 = DARKER
            end
        end)
        
        ToggleButton.MouseButton1Click:Connect(function()
            ringPartsEnabled = not ringPartsEnabled
            if ringPartsEnabled then
                ToggleButton.Text = "Tornado On"
                ToggleButton.BackgroundColor3 = ORANGE
                ToggleButton.TextColor3 = BLACK
                ToggleStroke.Color = ORANGE_LIGHT
            else
                ToggleButton.Text = "Ring Off"
                ToggleButton.BackgroundColor3 = DARKER
                ToggleButton.TextColor3 = WHITE
                ToggleStroke.Color = ORANGE
            end
            playSound("12221967")
        end)
        
        -- ===== MINIMIZE =====
        local minimized = false
        MinimizeButton.MouseButton1Click:Connect(function()
            minimized = not minimized
            if minimized then
                Content.Visible = false
                MainFrame:TweenSize(
                    UDim2.new(0, 280, 0, 36),
                    Enum.EasingDirection.Out,
                    Enum.EasingStyle.Quad,
                    0.25, true
                )
                MinimizeButton.Text = "+"
            else
                MainFrame:TweenSize(
                    UDim2.new(0, 280, 0, 270),
                    Enum.EasingDirection.Out,
                    Enum.EasingStyle.Quad,
                    0.25, true
                )
                Content.Visible = true
                MinimizeButton.Text = "−"
            end
            playSound("12221967")
        end)
        
        -- ===== DRAG =====
        local dragging = false
        local dragInput, dragStart, startPosition
        
        Title.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                dragStart = input.Position
                startPosition = MainFrame.Position
                input.Changed:Connect(function()
                    if input.UserInputState == Enum.UserInputState.End then
                        dragging = false
                    end
                end)
            end
        end)
        Title.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                dragInput = input
            end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if input == dragInput and dragging then
                local delta = input.Position - dragStart
                MainFrame.Position = UDim2.new(
                    startPosition.X.Scale,
                    startPosition.X.Offset + delta.X,
                    startPosition.Y.Scale,
                    startPosition.Y.Offset + delta.Y
                )
            end
        end)
        
        -- ===== RING PARTS (TORNADO) =====
        local character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
        local humanoidRootPart = character:WaitForChild("HumanoidRootPart")
        
        local Folder = Instance.new("Folder")
        Folder.Name = "SuperRingParts"
        Folder.Parent = Workspace
        ringInstancias.folder = Folder
        
        local Part = Instance.new("Part")
        Part.Name = "RingAttachmentPart"
        Part.Size = Vector3.new(1, 1, 1)
        Part.Anchored = true
        Part.CanCollide = false
        Part.Transparency = 1
        Part.Parent = Folder
        
        local Attachment1 = Instance.new("Attachment")
        Attachment1.Parent = Part
        
        -- ===== NETWORK =====
        if not getgenv().Network then
            getgenv().Network = {
                BaseParts = {},
                Velocity = Vector3.new(14.46262424, 14.46262424, 14.46262424)
            }
            
            Network.RetainPart = function(part)
                if typeof(part) == "Instance" and part:IsA("BasePart") and part:IsDescendantOf(Workspace) then
                    table.insert(Network.BaseParts, part)
                    part.CustomPhysicalProperties = PhysicalProperties.new(0, 0, 0, 0, 0)
                    part.CanCollide = false
                end
            end
            
            local function EnablePartControl()
                LocalPlayer.ReplicationFocus = Workspace
                local conn = RunService.Heartbeat:Connect(function()
                    sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
                    for _, part in pairs(Network.BaseParts) do
                        if part:IsDescendantOf(Workspace) then
                            part.Velocity = Network.Velocity
                        end
                    end
                end)
                table.insert(ringInstancias.connections, conn)
            end
            EnablePartControl()
        end
        
        -- ===== PART RETENTION =====
        local parts = {}
        ringInstancias.parts = parts
        
        local function RetainPart(part)
            if part:IsA("BasePart") and not part.Anchored and part:IsDescendantOf(Workspace) then
                if LocalPlayer.Character and (part.Parent == LocalPlayer.Character or part:IsDescendantOf(LocalPlayer.Character)) then
                    return false
                end
                part.CustomPhysicalProperties = PhysicalProperties.new(0, 0, 0, 0, 0)
                part.CanCollide = false
                return true
            end
            return false
        end
        
        local function addPart(part)
            if RetainPart(part) then
                if not table.find(parts, part) then
                    table.insert(parts, part)
                end
            end
        end
        
        local function removePart(part)
            local index = table.find(parts, part)
            if index then table.remove(parts, index) end
        end
        
        for _, part in pairs(Workspace:GetDescendants()) do
            addPart(part)
        end
        
        local connAdded = Workspace.DescendantAdded:Connect(addPart)
        local connRemoved = Workspace.DescendantRemoving:Connect(removePart)
        table.insert(ringInstancias.connections, connAdded)
        table.insert(ringInstancias.connections, connRemoved)
        
        -- ===== TORNADO LOOP =====
        local connTornado = RunService.Heartbeat:Connect(function()
            if not ringPartsEnabled then return end
            
            local currentCharacter = LocalPlayer.Character
            local currentRoot = currentCharacter and currentCharacter:FindFirstChild("HumanoidRootPart")
            if not currentRoot then return end
            
            local tornadoCenter = currentRoot.Position
            
            for _, part in pairs(parts) do
                if part and part.Parent and not part.Anchored then
                    local pos = part.Position
                    local distance = (Vector3.new(pos.X, tornadoCenter.Y, pos.Z) - tornadoCenter).Magnitude
                    local angle = math.atan2(pos.Z - tornadoCenter.Z, pos.X - tornadoCenter.X)
                    local newAngle = angle + math.rad(config.rotationSpeed)
                    
                    local verticalOffset = 0
                    if config.height ~= 0 then
                        verticalOffset = config.height * math.abs(math.sin((pos.Y - tornadoCenter.Y) / config.height))
                    end
                    
                    local targetPos = Vector3.new(
                        tornadoCenter.X + math.cos(newAngle) * math.min(config.radius, distance),
                        tornadoCenter.Y + verticalOffset,
                        tornadoCenter.Z + math.sin(newAngle) * math.min(config.radius, distance)
                    )
                    
                    local difference = targetPos - part.Position
                    if difference.Magnitude > 0 then
                        part.Velocity = difference.Unit * config.attractionStrength
                    end
                end
            end
        end)
        table.insert(ringInstancias.connections, connTornado)
        
        -- ===== SOUND INICIAL =====
        local soundStart = playSound("2865227271")
        ringInstancias.sound = soundStart
        
        -- ===== NOTIFICAÇÕES REMOVIDAS =====
        -- (nada aqui)
        
        ringAtivo = true
    end
    
    -- ===== EVENTO DO TOGGLE (SEM NOTIFICAÇÕES) =====
RingBtn.MouseButton1Click:Connect(function()
    local estado = not ringAtivo
    updateToggle(RingTog, RingKnob, estado)

    if estado then
        ativarRing()
    else
        limparRing()
    end
end)

-- ===== LIMPEZA AUTOMÁTICA SE O SCRIPT FECHAR =====
table.insert(NERO.Connections, game:GetService("RunService").Heartbeat:Connect(function()
    if not Gui then
        limparRing()
    end
end))

-- ===== NÃO DESATIVAR AO MORRER =====
LocalPlayer.CharacterAdded:Connect(function()
    -- O Ring não será desligado automaticamente ao morrer
end)

end)

-- ==========================================================
-- TOGGLE: ANTI-FLING (ABA 2 - TROLLING)
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- ===== CRIA TOGGLE NA ABA TROLLING =====
    local AFTog, AFKnob, AFBtn = createToggle("Anti-Fling", tabContainers[2], 288)

    local antiFlingActive = false
    local antiFlingConnection = nil
    local removeFallConnection = nil
    local removeFallLoopRunning = false

    -- ===== SISTEMA ORIGINAL (100% INTACTO) =====
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local StarterGui = game:GetService("StarterGui")

    local player = Players.LocalPlayer
    if not player then return end

    -- ===== ANTI-FLING ORIGINAL =====
    local lastPositions = setmetatable({}, {__mode = "k"})
    local range = 20
    local overlapParams = OverlapParams.new()
    overlapParams.FilterType = Enum.RaycastFilterType.Exclude

    local currentCharacter = player.Character
    local humanoid

    local function setupCharacter(char)
        if not char then return end
        currentCharacter = char
        humanoid = char:FindFirstChildOfClass("Humanoid") or char:WaitForChild("Humanoid", 5)
        overlapParams.FilterDescendantsInstances = {char}
        lastPositions = setmetatable({}, {__mode = "k"})
        if humanoid then
            pcall(function()
                humanoid:SetStateEnabled(Enum.HumanoidStateType.Seated, false)
            end)
        end
    end

    if not currentCharacter or not currentCharacter.Parent then
        currentCharacter = player.Character or player.CharacterAdded:Wait()
    end
    setupCharacter(currentCharacter)
    player.CharacterAdded:Connect(function(char) setupCharacter(char) end)

    -- ===== REMOVE FALL ORIGINAL (SEM A GUI) =====
    local function getRoot(char)
        return char and char:FindFirstChild("HumanoidRootPart")
    end

    local function startRemoveFall()
        if removeFallLoopRunning then return end
        removeFallLoopRunning = true
        
        removeFallConnection = task.spawn(function()
            while antiFlingActive do
                RunService.Heartbeat:Wait()
                local char = player.Character
                local root = getRoot(char)
                local vel, movel = nil, 0.1

                if char and char.Parent and root and root.Parent then
                    vel = root.Velocity
                    pcall(function() root.Velocity = Vector3.new(0, 0, 0) end)

                    RunService.RenderStepped:Wait()
                    if player.Character and root and root.Parent then
                        pcall(function() root.Velocity = vel end)
                    end

                    RunService.Stepped:Wait()
                    if player.Character and root and root.Parent then
                        pcall(function() root.Velocity = vel + Vector3.new(0, movel, 0) end)
                        movel = -movel
                    end
                end
            end
            removeFallLoopRunning = false
        end)
    end

    -- ===== FUNÇÃO PARA LIGAR TUDO =====
    local function startSystem()
        if antiFlingConnection then return end
        
        -- Liga Anti-Fling
        antiFlingConnection = RunService.Heartbeat:Connect(function()
            local char = player.Character
            if not char or not char.Parent then return end
            overlapParams.FilterDescendantsInstances = {char}

            local cf, size = char:GetBoundingBox()
            local regionSize = size + Vector3.new(range, range, range)
            local ok, parts = pcall(function()
                return workspace:GetPartBoundsInBox(cf, regionSize, overlapParams)
            end)
            if not ok or not parts then return end

            for _, part in ipairs(parts) do
                if part and part:IsA("BasePart") then
                    pcall(function() part.AssemblyLinearVelocity = Vector3.new(0, 0, 0) end)
                    pcall(function() part.AssemblyAngularVelocity = Vector3.new(0, 0, 0) end)
                    pcall(function() part.Velocity = Vector3.new(0, 0, 0) end)
                    pcall(function() part.RotVelocity = Vector3.new(0, 0, 0) end)

                    local lastPos = lastPositions[part]
                    if lastPos and (part.Position - lastPos).Magnitude > 1 then
                        pcall(function() part.CanCollide = false end)
                    end
                    lastPositions[part] = part.Position
                end
            end
        end)
        
        -- Liga RemoveFall
        startRemoveFall()
        
        pcall(function()
            StarterGui:SetCore("SendNotification", {
                Title = "Anti-Fling",
                Text = "Protection Enabled",
                Duration = 3
            })
        end)
    end

    -- ===== FUNÇÃO PARA DESLIGAR TUDO =====
    local function stopSystem()
        if antiFlingConnection then
            antiFlingConnection:Disconnect()
            antiFlingConnection = nil
        end
        
        if removeFallConnection then
            task.cancel(removeFallConnection)
            removeFallConnection = nil
            removeFallLoopRunning = false
        end
        
        pcall(function()
            StarterGui:SetCore("SendNotification", {
                Title = "Anti-Fling",
                Text = "Protection Disabled",
                Duration = 3
            })
        end)
    end

    -- ===== TOGGLE PRINCIPAL =====
    AFBtn.MouseButton1Click:Connect(function()
        antiFlingActive = not antiFlingActive
        updateToggle(AFTog, AFKnob, antiFlingActive)
        
        if antiFlingActive then
            startSystem()
        else
            stopSystem()
        end
    end)

    -- ===== LIMPEZA =====
    table.insert(NERO.Connections, {
        Disconnect = function()
            if antiFlingConnection then
                antiFlingConnection:Disconnect()
                antiFlingConnection = nil
            end
            if removeFallConnection then
                task.cancel(removeFallConnection)
                removeFallConnection = nil
                removeFallLoopRunning = false
            end
        end
    })
end)
-- ============================================================
-- 🎯 ESP DE ITENS TOCÁVEIS (OTIMIZADO - SEM LAG)
-- ============================================================

task.spawn(function()
    task.wait(0.1)
    
    -- ===== VARIAVEIS =====
    local itemESP = false
    local espHighlights = {}
    local espLoop = nil
    local cacheItens = {}
    local cacheTimer = 0
    
    -- ===== TOGGLE PREMIUM NA ABA OMNI - POSIÇÃO 386 =====
    local ItemTog, ItemKnob, ItemBtn = createPremiumToggle(
        "ESP de Itens", 
        "Destaca alavancas, botoes, portas e itens interativos no mapa", 
        tabContainers[7], 
        554
    )
    
    -- ===== DETECTA ITENS INTERATIVOS (COM CACHE) =====
    local function detectarItens()
        local itens = {}
        local now = tick()
        
        -- SÓ ESCANEIA A CADA 2 SEGUNDOS
        if now - cacheTimer < 2 then
            return cacheItens
        end
        cacheTimer = now
        
        for _, obj in pairs(workspace:GetDescendants()) do
            -- SÓ PROCURA EM PARTES E TOOLS (MAIS RÁPIDO)
            if obj:IsA("BasePart") or obj:IsA("Tool") then
                local nome = obj.Name:lower()
                
                -- ALAVANCAS / BOTÕES
                if obj:IsA("BasePart") and (
                    nome:find("button") or
                    nome:find("botao") or
                    nome:find("switch") or
                    nome:find("alavanca") or
                    nome:find("lever") or
                    nome:find("interruptor") or
                    nome:find("painel") or
                    nome:find("panel")
                ) then
                    table.insert(itens, obj)
                end
                
                -- PORTAS
                if obj:IsA("BasePart") and (
                    nome:find("door") or
                    nome:find("porta") or
                    nome:find("gate") or
                    nome:find("portal")
                ) then
                    table.insert(itens, obj)
                end
                
                -- CHAVES / ITENS
                if obj:IsA("Tool") and (
                    nome:find("key") or
                    nome:find("chave") or
                    nome:find("item") or
                    nome:find("objeto")
                ) then
                    table.insert(itens, obj)
                end
            end
            
            -- PROXIMITY PROMPT (MAIS RÁPIDO)
            if obj:IsA("ProximityPrompt") and obj.Parent and obj.Parent:IsA("BasePart") then
                table.insert(itens, obj.Parent)
            end
            
            -- CLICK DETECTOR
            if obj:IsA("ClickDetector") and obj.Parent and obj.Parent:IsA("BasePart") then
                table.insert(itens, obj.Parent)
            end
        end
        
        cacheItens = itens
        return itens
    end
    
    -- ===== CRIA HIGHLIGHTS (OTIMIZADO) =====
    local function criarHighlights()
        if not itemESP then 
            -- LIMPA HIGHLIGHTS SE ESTIVER DESLIGADO
            for _, hl in pairs(espHighlights) do
                pcall(function() hl:Destroy() end)
            end
            espHighlights = {}
            return 
        end
        
        local char = LP.Character
        if not char then return end
        
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        local posicao = hrp.Position
        local itens = detectarItens()
        local distancia = 100
        local novosHighlights = {}
        
        -- SÓ CRIA HIGHLIGHTS PARA ITENS PRÓXIMOS
        for _, item in pairs(itens) do
            if item and item.Parent then
                local pos = item:IsA("BasePart") and item.Position or 
                           (item:IsA("Tool") and item.Handle and item.Handle.Position) or 
                           Vector3.new(0,0,0)
                
                local dist = (pos - posicao).Magnitude
                
                if dist < distancia then
                    -- VERIFICA SE JÁ TEM HIGHLIGHT
                    local jaTem = false
                    for _, hl in pairs(espHighlights) do
                        if hl.Adornee == item then
                            jaTem = true
                            table.insert(novosHighlights, hl)
                            break
                        end
                    end
                    
                    if not jaTem then
                        local hl = Instance.new("Highlight")
                        hl.Name = "ItemHighlight"
                        hl.FillColor = Color3.fromRGB(255, 100, 0)
                        hl.FillTransparency = 0.3
                        hl.OutlineColor = Color3.fromRGB(255, 200, 50)
                        hl.OutlineTransparency = 0.1
                        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                        hl.Adornee = item
                        hl.Parent = item
                        table.insert(novosHighlights, hl)
                    end
                end
            end
        end
        
        -- REMOVE HIGHLIGHTS QUE NÃO ESTÃO MAIS PRÓXIMOS
        for _, hl in pairs(espHighlights) do
            local manter = false
            for _, novo in pairs(novosHighlights) do
                if hl == novo then
                    manter = true
                    break
                end
            end
            if not manter then
                pcall(function() hl:Destroy() end)
            end
        end
        
        espHighlights = novosHighlights
    end
    
    -- ===== LOOP (MAIS LEVE) =====
    local function startESP()
        if espLoop then espLoop:Disconnect() end
        espLoop = RS.Heartbeat:Connect(criarHighlights)  -- Heartbeat é mais leve que RenderStepped
    end
    
    local function stopESP()
        if espLoop then
            espLoop:Disconnect()
            espLoop = nil
        end
        for _, hl in pairs(espHighlights) do
            pcall(function() hl:Destroy() end)
        end
        espHighlights = {}
        cacheItens = {}
    end
    
    -- ===== TOGGLE =====
    ItemBtn.MouseButton1Click:Connect(function()
        itemESP = not itemESP
        updateToggle(ItemTog, ItemKnob, itemESP, true)
        
        if itemESP then
            Notify("ESP de Itens ATIVADO!")
            startESP()
        else
            Notify("ESP de Itens DESATIVADO!")
            stopESP()
        end
    end)
    
    -- ===== PERSISTÊNCIA NA MORTE =====
    LP.CharacterAdded:Connect(function()
        if itemESP then
            task.wait(0.5)
            startESP()
        end
    end)
    
    print("[ESP ITENS] Carregado! (Otimizado - sem lag)")
end)
-- ==========================================================
-- TOGGLE: REINICIAR (ABA 6 - CONFIG)
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- CRIA O TOGGLE NA ABA 6 (CONFIG)
    local ReiniciarTog, ReiniciarKnob, ReiniciarBtn = createToggle("Reiniciar", tabContainers[6], 96)

    ReiniciarBtn.MouseButton1Click:Connect(function()
        -- Ativa o toggle (mas ele não fica ligado, é uma ação única)
        updateToggle(ReiniciarTog, ReiniciarKnob, true)
        
        -- Pequeno delay para o efeito visual
        task.wait(0.1)

        -- MATA O PERSONAGEM (REINICIA)
        if LP.Character then
            local hum = LP.Character:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.Health = 0
            end
        end

        -- Desliga o toggle automaticamente (ação única)
        task.wait(0.2)
        updateToggle(ReiniciarTog, ReiniciarKnob, false)
    end)

    -- Impede que o toggle fique ligado acidentalmente
    ReiniciarTog:GetPropertyChangedSignal("BackgroundColor3"):Connect(function()
        if ReiniciarTog:GetAttribute("Ativo") then
            task.wait(0.3)
            updateToggle(ReiniciarTog, ReiniciarKnob, false)
        end
    end)
end)
-- ==================== MÓDULO ANTI-TELEPORTE (VERSÃO SEGURA) ====================
task.spawn(function()
    task.wait(3)

    -- Validação para garantir que a UI e tabelas existem sem quebrar o script mãe
    if typeof(tabContainers) ~= "table" or not tabContainers[10] or typeof(NERO) ~= "table" then 
        return 
    end

    local LP = game:GetService("Players").LocalPlayer
    local RS = game:GetService("RunService")

    -- Cria o toggle com proteção contra erros
    local TpTog, TpKnob, TpBtn
    pcall(function()
        TpTog, TpKnob, TpBtn = createToggle("Anti-Teleporte", tabContainers[10], 240)
    end)

    if not TpBtn then return end

    NERO.AntiTP = false
    local lastPos = nil

    -- Mantém o jogador na posição caso o jogo tente teleportá-lo no mapa
    if NERO.Connections then
        table.insert(NERO.Connections, RS.Heartbeat:Connect(function()
            if NERO.AntiTP and LP and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                local root = LP.Character.HumanoidRootPart
                if lastPos and (root.Position - lastPos).Magnitude > 50 then
                    root.CFrame = CFrame.new(lastPos)
                else
                    lastPos = root.Position
                end
            else
                lastPos = nil
            end
        end))
    end

    -- Evento de clique (liga/desliga sem notificações)
    TpBtn.MouseButton1Click:Connect(function()
        NERO.AntiTP = not NERO.AntiTP
        if typeof(updateToggle) == "function" then
            updateToggle(TpTog, TpKnob, NERO.AntiTP)
        end
    end)
end)
-- [[ NERO HUB: Módulo Anti-Deslizamento (Braking System Safe) ]] --
task.spawn(function()
    if not game:IsLoaded() then game.Loaded:Wait() end

    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local player = Players.LocalPlayer

    local brakingActive = false

    RunService.Heartbeat:Connect(function(dt)
        -- Verificação de segurança
        local char = player.Character
        if not char then return end

        local hrp = char:FindFirstChild("HumanoidRootPart")
        local humanoid = char:FindFirstChildOfClass("Humanoid")
        if not hrp or not humanoid then return end
        if humanoid.Sit or humanoid.SeatPart then brakingActive = false return end
        if humanoid.FloorMaterial == Enum.Material.Air then brakingActive = false return end

        -- Velocidade apenas no plano horizontal
        local currentVel = hrp.AssemblyLinearVelocity
        local horizontalVelocity = Vector3.new(currentVel.X, 0, currentVel.Z)
        local currentSpeed = horizontalVelocity.Magnitude

        -- Ativa em 30+ de velocidade e desativa em 20 ou menos
        if not brakingActive and currentSpeed >= 30 then
            brakingActive = true
        elseif brakingActive and currentSpeed <= 20 then
            brakingActive = false
        end

        -- Se estiver ativo e soltar o direcional: freia suavemente mas muito rápido
        if brakingActive and humanoid.MoveDirection.Magnitude == 0 then
            -- Suaviza a queda de velocidade usando Lerp com o tempo do frame (dt)
            local brakedVelocity = horizontalVelocity:Lerp(Vector3.zero, math.min(dt * 25, 1))
            hrp.AssemblyLinearVelocity = Vector3.new(brakedVelocity.X, currentVel.Y, brakedVelocity.Z)
        end
    end)
end)
-- ========== ABA 13: SHADERS (SHADERZONE V4.3 INTEGRADO) ==============--
task.spawn(function()
    task.wait(0.3)

    local tab = tabContainers and tabContainers[13]
    if not tab then
        warn("[Shaders] Aba 13 nao encontrada. Adicione 'Shaders' em tabNames.")
        return
    end

    local Lighting = game:GetService("Lighting")
    local UserInputService = game:GetService("UserInputService")
    local RunService = game:GetService("RunService")
    local Workspace = game:GetService("Workspace")
    local TweenService = game:GetService("TweenService")
    local Players = game:GetService("Players")
    local LP = Players.LocalPlayer

    tab.CanvasSize = UDim2.new(0, 0, 0, 520)

    -- ==================== TEMA LARANJA ====================
    local ORANGE = Color3.fromRGB(255, 138, 40)
    local ORANGE_DIM = Color3.fromRGB(160, 80, 20)
    local BG = Color3.fromRGB(20, 15, 10)
    local BG_ITEM = Color3.fromRGB(28, 22, 15)
    local TXT = Color3.fromRGB(240, 220, 200)
    local TXT_DIM = Color3.fromRGB(140, 120, 100)
    local BORDER_IDLE = Color3.fromRGB(80, 60, 45)

    -- ==================== SNAPSHOT DO DEV ====================
    local DEV_LIGHTING = {
        Technology               = Lighting.Technology,
        GlobalShadows            = Lighting.GlobalShadows,
        Brightness               = Lighting.Brightness,
        ExposureCompensation     = Lighting.ExposureCompensation,
        Ambient                  = Lighting.Ambient,
        OutdoorAmbient           = Lighting.OutdoorAmbient,
        ClockTime                = Lighting.ClockTime,
        ShadowSoftness           = Lighting.ShadowSoftness,
        EnvironmentDiffuseScale  = Lighting.EnvironmentDiffuseScale,
        EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
        FogEnd                   = Lighting.FogEnd,
        FogStart                 = Lighting.FogStart,
        FogColor                 = Lighting.FogColor,
        ColorShift_Top           = Lighting.ColorShift_Top,
        ColorShift_Bottom        = Lighting.ColorShift_Bottom,
    }

    -- Contêiner do Card de Páginas dentro da Aba 13
    local CARD_SIZE_X = tab.AbsoluteSize.X > 0 and (tab.AbsoluteSize.X - 10) or 170
    local CARD_SIZE_Y = 220

    local pagesContainer = Instance.new("Frame")
    pagesContainer.Size = UDim2.new(0, CARD_SIZE_X * 2, 0, CARD_SIZE_Y)
    pagesContainer.Position = UDim2.new(0, 5, 0, 5)
    pagesContainer.BackgroundTransparency = 1
    pagesContainer.Parent = tab

    local page1 = Instance.new("Frame")
    page1.Size = UDim2.new(0, CARD_SIZE_X, 1, 0)
    page1.Position = UDim2.new(0, 0, 0, 0)
    page1.BackgroundTransparency = 1
    page1.Parent = pagesContainer

    local page2 = Instance.new("Frame")
    page2.Size = UDim2.new(0, CARD_SIZE_X, 1, 0)
    page2.Position = UDim2.new(0, CARD_SIZE_X, 0, 0)
    page2.BackgroundTransparency = 1
    page2.Parent = pagesContainer

    local currentPage = 1
    local d1, d2
    local function goToPage(p)
        if p == currentPage then return end
        currentPage = p
        TweenService:Create(pagesContainer, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Position = UDim2.new(0, -(p - 1) * CARD_SIZE_X, 0, 5)}):Play()
        if d1 and d2 then
            d1.Size = (p == 1) and UDim2.new(0, 8, 0, 3) or UDim2.new(0, 3, 0, 3)
            d1.BackgroundColor3 = (p == 1) and ORANGE or ORANGE_DIM
            d2.Size = (p == 2) and UDim2.new(0, 8, 0, 3) or UDim2.new(0, 3, 0, 3)
            d2.BackgroundColor3 = (p == 2) and ORANGE or ORANGE_DIM
        end
    end

    -- ========== HEADER PAGE 1 ==========
    local header1 = Instance.new("Frame")
    header1.Size = UDim2.new(1, -10, 0, 15)
    header1.Position = UDim2.new(0, 5, 0, 0)
    header1.BackgroundTransparency = 1
    header1.Parent = page1

    local brand1 = Instance.new("TextLabel")
    brand1.Size = UDim2.new(0, 60, 1, 0)
    brand1.Position = UDim2.new(0, 3, 0, 0)
    brand1.Text = "● RTX"
    brand1.TextColor3 = ORANGE
    brand1.TextSize = 9
    brand1.Font = Enum.Font.GothamBold
    brand1.BackgroundTransparency = 1
    brand1.TextXAlignment = Enum.TextXAlignment.Left
    brand1.Parent = header1

    local nextBtn = Instance.new("TextButton")
    nextBtn.Size = UDim2.new(0, 12, 1, 0)
    nextBtn.Position = UDim2.new(1, -12, 0, 0)
    nextBtn.Text = "›"
    nextBtn.TextColor3 = ORANGE
    nextBtn.TextSize = 14
    nextBtn.Font = Enum.Font.GothamBold
    nextBtn.BackgroundTransparency = 1
    nextBtn.Parent = header1
    nextBtn.MouseButton1Click:Connect(function() goToPage(2) end)

    -- ========== HEADER PAGE 2 ==========
    local header2 = Instance.new("Frame")
    header2.Size = UDim2.new(1, -10, 0, 15)
    header2.Position = UDim2.new(0, 5, 0, 0)
    header2.BackgroundTransparency = 1
    header2.Parent = page2

    local prevBtn = Instance.new("TextButton")
    prevBtn.Size = UDim2.new(0, 12, 1, 0)
    prevBtn.Position = UDim2.new(0, 0, 0, 0)
    prevBtn.Text = "‹"
    prevBtn.TextColor3 = ORANGE
    prevBtn.TextSize = 14
    prevBtn.Font = Enum.Font.GothamBold
    prevBtn.BackgroundTransparency = 1
    prevBtn.Parent = header2
    prevBtn.MouseButton1Click:Connect(function() goToPage(1) end)

    local brand2 = Instance.new("TextLabel")
    brand2.Size = UDim2.new(0, 60, 1, 0)
    brand2.Position = UDim2.new(0, 12, 0, 0)
    brand2.Text = "● CFG"
    brand2.TextColor3 = ORANGE
    brand2.TextSize = 9
    brand2.Font = Enum.Font.GothamBold
    brand2.BackgroundTransparency = 1
    brand2.TextXAlignment = Enum.TextXAlignment.Left
    brand2.Parent = header2

    -- ========== LISTA PAGE 1 ==========
    local list1 = Instance.new("ScrollingFrame")
    list1.Size = UDim2.new(1, -10, 1, -20)
    list1.Position = UDim2.new(0, 5, 0, 18)
    list1.BackgroundTransparency = 1
    list1.BorderSizePixel = 0
    list1.ScrollBarThickness = 2
    list1.ScrollBarImageColor3 = ORANGE_DIM
    list1.CanvasSize = UDim2.new(0, 0, 0, 0)
    list1.AutomaticCanvasSize = Enum.AutomaticSize.Y
    list1.ScrollingDirection = Enum.ScrollingDirection.Y
    list1.Parent = page1
    local list1Layout = Instance.new("UIListLayout", list1)
    list1Layout.SortOrder = Enum.SortOrder.LayoutOrder
    list1Layout.Padding = UDim.new(0, 3)

    -- ========== LISTA PAGE 2 ==========
    local list2 = Instance.new("ScrollingFrame")
    list2.Size = UDim2.new(1, -10, 1, -20)
    list2.Position = UDim2.new(0, 5, 0, 18)
    list2.BackgroundTransparency = 1
    list2.BorderSizePixel = 0
    list2.ScrollBarThickness = 2
    list2.ScrollBarImageColor3 = ORANGE_DIM
    list2.CanvasSize = UDim2.new(0, 0, 0, 0)
    list2.AutomaticCanvasSize = Enum.AutomaticSize.Y
    list2.ScrollingDirection = Enum.ScrollingDirection.Y
    list2.Parent = page2
    local list2Layout = Instance.new("UIListLayout", list2)
    list2Layout.SortOrder = Enum.SortOrder.LayoutOrder
    list2Layout.Padding = UDim.new(0, 3)

    -- ========== DOTS INDICADORES DE PÁGINA ==========
    local dotsContainer = Instance.new("Frame")
    dotsContainer.Size = UDim2.new(0, 30, 0, 5)
    dotsContainer.Position = UDim2.new(0, 5, 0, 228)
    dotsContainer.BackgroundTransparency = 1
    dotsContainer.Parent = tab

    d1 = Instance.new("Frame")
    d1.Size = UDim2.new(0, 8, 0, 3)
    d1.Position = UDim2.new(0, 0, 0, 1)
    d1.BackgroundColor3 = ORANGE
    d1.BorderSizePixel = 0
    d1.Parent = dotsContainer
    Instance.new("UICorner", d1).CornerRadius = UDim.new(0, 99)

    d2 = Instance.new("Frame")
    d2.Size = UDim2.new(0, 3, 0, 3)
    d2.Position = UDim2.new(0, 12, 0, 1)
    d2.BackgroundColor3 = ORANGE_DIM
    d2.BorderSizePixel = 0
    d2.Parent = dotsContainer
    Instance.new("UICorner", d2).CornerRadius = UDim.new(0, 99)

    -- ==================== TOGGLE / SLIDER HELPERS ====================
    local toggleRefs = {}
    local function createToggle(name, callback, isPage2)
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 18)
        row.BackgroundColor3 = BG_ITEM
        row.BorderSizePixel = 0
        row.Parent = isPage2 and list2 or list1
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)
        local stroke = Instance.new("UIStroke", row)
        stroke.Color = BORDER_IDLE; stroke.Thickness = 1

        local led = Instance.new("Frame")
        led.Size = UDim2.new(0, 3, 0, 3)
        led.Position = UDim2.new(0, 6, 0.5, -1.5)
        led.BackgroundColor3 = Color3.fromRGB(60, 45, 35)
        led.BorderSizePixel = 0
        led.Parent = row
        Instance.new("UICorner", led).CornerRadius = UDim.new(0, 99)

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -40, 1, 0)
        lbl.Position = UDim2.new(0, 13, 0, 0)
        lbl.Text = name
        lbl.TextColor3 = TXT_DIM
        lbl.TextSize = 8
        lbl.Font = Enum.Font.GothamMedium
        lbl.BackgroundTransparency = 1
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.TextTruncate = Enum.TextTruncate.AtEnd
        lbl.Parent = row

        local sw = Instance.new("Frame")
        sw.Size = UDim2.new(0, 20, 0, 10)
        sw.Position = UDim2.new(1, -26, 0.5, -5)
        sw.BackgroundColor3 = Color3.fromRGB(30, 22, 15)
        sw.BorderSizePixel = 0
        sw.Parent = row
        Instance.new("UICorner", sw).CornerRadius = UDim.new(0, 99)
        local swStroke = Instance.new("UIStroke", sw)
        swStroke.Color = BORDER_IDLE; swStroke.Thickness = 1

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 6, 0, 6)
        knob.Position = UDim2.new(0, 1, 0.5, -3)
        knob.BackgroundColor3 = TXT_DIM
        knob.BorderSizePixel = 0
        knob.Parent = sw
        Instance.new("UICorner", knob).CornerRadius = UDim.new(0, 99)

        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 1, 0)
        btn.BackgroundTransparency = 1
        btn.Text = ""
        btn.Parent = row

        local state = false
        local function apply(newState)
            state = newState
            if state then
                stroke.Color = ORANGE
                led.BackgroundColor3 = ORANGE
                lbl.TextColor3 = TXT
                swStroke.Color = ORANGE
                TweenService:Create(knob, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {Position = UDim2.new(0, 13, 0.5, -3), BackgroundColor3 = ORANGE}):Play()
            else
                stroke.Color = BORDER_IDLE
                led.BackgroundColor3 = Color3.fromRGB(60, 45, 35)
                lbl.TextColor3 = TXT_DIM
                swStroke.Color = BORDER_IDLE
                TweenService:Create(knob, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {Position = UDim2.new(0, 1, 0.5, -3), BackgroundColor3 = TXT_DIM}):Play()
            end
            pcall(callback, state)
        end

        btn.MouseButton1Click:Connect(function() apply(not state) end)

        local ref = { set = apply, get = function() return state end }
        table.insert(toggleRefs, ref)
        return ref
    end

    local adjustmentRefs = {}
    local function createSlider(name, default, minV, maxV, step, onChange)
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 18)
        row.BackgroundColor3 = BG_ITEM
        row.BorderSizePixel = 0
        row.Parent = list2
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)
        local rowStroke = Instance.new("UIStroke", row)
        rowStroke.Color = BORDER_IDLE; rowStroke.Thickness = 1

        local nameLbl = Instance.new("TextLabel")
        nameLbl.Size = UDim2.new(0, 38, 1, 0)
        nameLbl.Position = UDim2.new(0, 5, 0, 0)
        nameLbl.Text = name
        nameLbl.TextColor3 = TXT_DIM
        nameLbl.TextSize = 7
        nameLbl.Font = Enum.Font.GothamBold
        nameLbl.BackgroundTransparency = 1
        nameLbl.TextXAlignment = Enum.TextXAlignment.Left
        nameLbl.Parent = row

        local valLbl = Instance.new("TextLabel")
        valLbl.Size = UDim2.new(0, 26, 1, 0)
        valLbl.Position = UDim2.new(1, -28, 0, 0)
        valLbl.Text = string.format("%.2f", default)
        valLbl.TextColor3 = ORANGE
        valLbl.TextSize = 7
        valLbl.Font = Enum.Font.GothamBold
        valLbl.BackgroundTransparency = 1
        valLbl.TextXAlignment = Enum.TextXAlignment.Right
        valLbl.Parent = row

        local slider = Instance.new("Frame")
        slider.Size = UDim2.new(1, -75, 0, 2)
        slider.Position = UDim2.new(0, 45, 0.5, -1)
        slider.BackgroundColor3 = Color3.fromRGB(60, 45, 35)
        slider.BorderSizePixel = 0
        slider.Parent = row
        Instance.new("UICorner", slider).CornerRadius = UDim.new(0, 99)

        local fill = Instance.new("Frame")
        fill.Size = UDim2.new(0, 0, 1, 0)
        fill.BackgroundColor3 = ORANGE
        fill.BorderSizePixel = 0
        fill.Parent = slider
        Instance.new("UICorner", fill).CornerRadius = UDim.new(0, 99)

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 7, 0, 7)
        knob.Position = UDim2.new(0, 0, 0.5, -3.5)
        knob.BackgroundColor3 = ORANGE
        knob.BorderSizePixel = 0
        knob.Parent = slider
        Instance.new("UICorner", knob).CornerRadius = UDim.new(0, 99)

        local hitbox = Instance.new("TextButton")
        hitbox.Size = UDim2.new(1, 0, 1, 14)
        hitbox.Position = UDim2.new(0, 0, 0.5, -7)
        hitbox.BackgroundTransparency = 1
        hitbox.Text = ""
        hitbox.Parent = slider

        local value = default
        local function render()
            local pct = (value - minV) / (maxV - minV)
            pct = math.clamp(pct, 0, 1)
            fill.Size = UDim2.new(pct, 0, 1, 0)
            knob.Position = UDim2.new(pct, 0, 0.5, -3.5)
            valLbl.Text = string.format("%.2f", value)
        end

        local function setFromX(x)
            local absPos = slider.AbsolutePosition
            local absSize = slider.AbsoluteSize
            if absSize.X <= 0 then return end
            local pct = math.clamp((x - absPos.X) / absSize.X, 0, 1)
            local nv = minV + pct * (maxV - minV)
            nv = math.floor(nv / step + 0.5) * step
            value = math.clamp(nv, minV, maxV)
            render()
            pcall(onChange, value)
        end

        hitbox.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                setFromX(input.Position.X)
                local moveConn, endConn
                moveConn = UserInputService.InputChanged:Connect(function(inp)
                    if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
                        setFromX(inp.Position.X)
                    end
                end)
                endConn = UserInputService.InputEnded:Connect(function(inp)
                    if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                        if moveConn then moveConn:Disconnect() end
                        if endConn then endConn:Disconnect() end
                    end
                end)
            end
        end)

        render()

        local ref = {
            set = function(v) value = math.clamp(v, minV, maxV); render(); pcall(onChange, value) end,
            get = function() return value end,
            reset = function() value = default; render(); pcall(onChange, value) end,
        }
        table.insert(adjustmentRefs, ref)
        return ref
    end

    -- ==================== SCRIPTS V1-V5 ====================
    local SCRIPT_V1 = [==[
    local Workspace = game:GetService("Workspace")
    local RANGE = 24
    local BRIGHTNESS = 2.5
    local processed = {}
    local connections = {}
    local createdLights = {}
    local KEYWORDS = {"glow","light","luz","blade","sword","laser","energy","emissive","neon","beam"}
    local function isGlowPart(part)
        if not part:IsA("BasePart") then return false end
        if part.Material == Enum.Material.Neon then return true end
        local name = part.Name:lower()
        for _, keyword in ipairs(KEYWORDS) do
            if name:find(keyword, 1, true) then return true end
        end
        return false
    end
    local function createLight(part)
        if processed[part] then return end
        processed[part] = true
        part.Material = Enum.Material.Neon
        local light = part:FindFirstChild("RTX_RealLight")
        if not light or not light:IsA("PointLight") then
            light = Instance.new("PointLight")
            light.Name = "RTX_RealLight"
            light.Parent = part
            table.insert(createdLights, light)
        end
        light.Color = part.Color
        light.Brightness = BRIGHTNESS
        light.Range = RANGE
        light.Shadows = true
        light.Enabled = true
        table.insert(connections, part:GetPropertyChangedSignal("Color"):Connect(function()
            if light.Parent then light.Color = part.Color end
        end))
        table.insert(connections, part.Destroying:Connect(function() processed[part] = nil end))
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if isGlowPart(obj) then createLight(obj) end
    end
    table.insert(connections, Workspace.DescendantAdded:Connect(function(obj)
        task.defer(function() if isGlowPart(obj) then createLight(obj) end end)
    end))
    return function()
        for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
        for _, l in ipairs(createdLights) do pcall(function() if l.Parent then l:Destroy() end end) end
    end
    ]==]

    local SCRIPT_V2 = [==[
    local Workspace = game:GetService("Workspace")
    local CollectionService = game:GetService("CollectionService")
    local MAX_LIGHTS = 35
    local RANGE = 18
    local BRIGHTNESS = 1.8
    local tracked = {}
    local count = 0
    local stopped = false
    local connections = {}
    local KEYWORDS = {"blade","sword","fire","flame","glow","energy","laser","emissive","magic","aura","plasma","lightning"}
    local function recognized(obj)
        if CollectionService:HasTag(obj, "RTXGlow") then return true end
        local name = obj.Name:lower()
        for _, word in ipairs(KEYWORDS) do
            if name:find(word, 1, true) then return true end
        end
        return false
    end
    local function getColor(obj)
        if obj:IsA("BasePart") then return obj.Color
        elseif obj:IsA("ParticleEmitter") then return obj.Color.Keypoints[1].Value
        elseif obj:IsA("Beam") or obj:IsA("Trail") then return obj.Color.Keypoints[1].Value
        elseif obj:IsA("Fire") then return obj.Color end
        return Color3.new(1, 1, 1)
    end
    local function getTarget(obj)
        local parent = obj.Parent
        if obj:IsA("BasePart") then return obj end
        if parent and parent:IsA("Attachment") then return parent end
        if parent and parent:IsA("BasePart") then return parent end
        return nil
    end
    local function register(obj)
        if stopped or tracked[obj] or count >= MAX_LIGHTS then return end
        local valid = obj:IsA("BasePart") or obj:IsA("ParticleEmitter") or obj:IsA("Beam") or obj:IsA("Trail") or obj:IsA("Fire")
        if not valid then return end
        if obj:IsA("BasePart") then
            if obj.Material ~= Enum.Material.Neon and not recognized(obj) then return end
        elseif not recognized(obj) then return end
        local target = getTarget(obj)
        if not target then return end
        local light = Instance.new("PointLight")
        light.Name = "RTX_SmartLight"
        light.Color = getColor(obj)
        light.Brightness = BRIGHTNESS
        light.Range = RANGE
        light.Shadows = false
        light.Parent = target
        tracked[obj] = {light = light, target = target}
        count += 1
        if obj:IsA("BasePart") and recognized(obj) then obj.Material = Enum.Material.Neon end
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do register(obj) end
    table.insert(connections, Workspace.DescendantAdded:Connect(function(obj) task.defer(register, obj) end))
    task.spawn(function()
        while not stopped do
            task.wait(0.2)
            for obj, data in pairs(tracked) do
                if not obj.Parent or not data.target.Parent then
                    if data.light.Parent then data.light:Destroy() end
                    tracked[obj] = nil
                    count -= 1
                else
                    data.light.Color = getColor(obj)
                end
            end
        end
    end)
    return function()
        stopped = true
        for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
        for obj, data in pairs(tracked) do
            pcall(function() if data.light.Parent then data.light:Destroy() end end)
        end
        tracked = {}
        count = 0
    end
    ]==]

    local SCRIPT_V3 = [==[
    local Lighting = game:GetService("Lighting")
    local created = {}
    local function getEffect(className, name)
        local effect = Lighting:FindFirstChild(name)
        if effect and not effect:IsA(className) then effect:Destroy() effect = nil end
        if not effect then
            effect = Instance.new(className)
            effect.Name = name
            effect.Parent = Lighting
            table.insert(created, effect)
        end
        return effect
    end
    local bloom = getEffect("BloomEffect", "RTX_CinematicBloom")
    bloom.Intensity = 0.35 bloom.Size = 32 bloom.Threshold = 1.2
    local correction = getEffect("ColorCorrectionEffect", "RTX_CinematicColor")
    correction.Brightness = -0.02 correction.Contrast = 0.12 correction.Saturation = 0.08 correction.TintColor = Color3.fromRGB(255, 245, 230)
    local rays = getEffect("SunRaysEffect", "RTX_CinematicRays")
    rays.Intensity = 0.12 rays.Spread = 0.7
    return function()
        for _, e in ipairs(created) do pcall(function() if e.Parent then e:Destroy() end end) end
    end
    ]==]

    local SCRIPT_V4 = [==[
    local Workspace = game:GetService("Workspace")
    local MAX_LIGHTS = 24 local RANGE = 20 local BRIGHTNESS = 3
    local lights = {} local stopped = false local connections = {}
    local function isEnergy(part)
        if not part:IsA("BasePart") then return false end
        if part.Material == Enum.Material.Neon then return true end
        local name = part.Name:lower()
        for _, word in ipairs({"sword","blade","laser","energy","plasma","glow"}) do
            if name:find(word, 1, true) then return true end
        end
        return false
    end
    local function addEnergy(part)
        if stopped or lights[part] or #lights >= MAX_LIGHTS then return end
        if not isEnergy(part) then return end
        local light = Instance.new("PointLight")
        light.Name = "RTX_UltraEnergy" light.Color = part.Color light.Brightness = BRIGHTNESS light.Range = RANGE light.Shadows = false light.Parent = part
        lights[part] = light
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do if obj:IsA("BasePart") then addEnergy(obj) end end
    table.insert(connections, Workspace.DescendantAdded:Connect(function(obj) task.defer(addEnergy, obj) end))
    task.spawn(function()
        while not stopped do
            task.wait(0.2)
            for part, light in pairs(lights) do
                if not part.Parent then light:Destroy() lights[part] = nil
                else light.Color = part.Color end
            end
        end
    end)
    return function()
        stopped = true
        for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
        for part, light in pairs(lights) do pcall(function() if light.Parent then light:Destroy() end end) end
        lights = {}
    end
    ]==]

    local SCRIPT_V5 = [==[
    local Workspace = game:GetService("Workspace")
    local MAX_LIGHTS = 20 local RANGE = 14 local BRIGHTNESS = 1.5
    local active = {} local stopped = false local connections = {}
    local function isGlow(part)
        if not part:IsA("BasePart") then return false end
        if part.Material == Enum.Material.Neon then return true end
        local name = part.Name:lower()
        return name:find("glow", 1, true) or name:find("light", 1, true) or name:find("laser", 1, true) or name:find("energy", 1, true) or name:find("blade", 1, true) or name:find("sword", 1, true)
    end
    local function register(part)
        if stopped or active[part] or not isGlow(part) then return end
        local count = 0 for _ in pairs(active) do count += 1 end
        if count >= MAX_LIGHTS then return end
        local light = Instance.new("PointLight")
        light.Name = "RTX_AdaptiveLight" light.Color = part.Color light.Brightness = BRIGHTNESS light.Range = RANGE light.Shadows = false light.Parent = part
        active[part] = light
    end
    for _, obj in ipairs(Workspace:GetDescendants()) do register(obj) end
    table.insert(connections, Workspace.DescendantAdded:Connect(function(obj) task.defer(register, obj) end))
    task.spawn(function()
        while not stopped do
            task.wait(0.25)
            for part, light in pairs(active) do
                if not part.Parent then light:Destroy() active[part] = nil
                else light.Color = part.Color end
            end
        end
    end)
    return function()
        stopped = true
        for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
        for part, light in pairs(active) do pcall(function() if light.Parent then light:Destroy() end end) end
        active = {}
    end
    ]==]

    local SCRIPT_FUTURE = [==[
    local Lighting = game:GetService("Lighting")
    pcall(function() Lighting.Technology = Enum.Technology.Future end)
    pcall(function() Lighting.LightingStyle = Enum.LightingStyle.Realistic end)
    pcall(function() Lighting.PrioritizeLightingQuality = true end)
    Lighting.GlobalShadows = true Lighting.ShadowSoftness = 0.15 Lighting.Brightness = 2.5 Lighting.ExposureCompensation = 0
    Lighting.Ambient = Color3.fromRGB(70, 73, 82) Lighting.OutdoorAmbient = Color3.fromRGB(135, 143, 158)
    Lighting.EnvironmentDiffuseScale = 1 Lighting.EnvironmentSpecularScale = 1
    local atmosphere = Lighting:FindFirstChild("FutureAtmosphere") or Instance.new("Atmosphere", Lighting)
    atmosphere.Name = "FutureAtmosphere" atmosphere.Density = 0.22 atmosphere.Color = Color3.fromRGB(210, 220, 240) atmosphere.Decay = Color3.fromRGB(105, 120, 155)
    local bloom = Lighting:FindFirstChild("FutureBloom") or Instance.new("BloomEffect", Lighting)
    bloom.Name = "FutureBloom" bloom.Intensity = 0.35 bloom.Size = 32 bloom.Threshold = 0.85
    local sunRays = Lighting:FindFirstChild("FutureSunRays") or Instance.new("SunRaysEffect", Lighting)
    sunRays.Name = "FutureSunRays" sunRays.Intensity = 0.12 sunRays.Spread = 0.8
    return function()
        for _, n in ipairs({"FutureBloom","FutureSunRays","FutureAtmosphere"}) do
            local i = Lighting:FindFirstChild(n) if i then pcall(function() i:Destroy() end) end
        end
    end
    ]==]

    local SCRIPT_VOXEL = [==[
    local Lighting = game:GetService("Lighting")
    pcall(function() Lighting.Technology = Enum.Technology.Future end)
    Lighting.GlobalShadows = true Lighting.ShadowSoftness = 0.15 Lighting.Brightness = 3 Lighting.ExposureCompensation = 0.15
    Lighting.Ambient = Color3.fromRGB(65, 61, 48) Lighting.OutdoorAmbient = Color3.fromRGB(115, 105, 80)
    Lighting.EnvironmentDiffuseScale = 1 Lighting.EnvironmentSpecularScale = 1
    local atmosphere = Lighting:FindFirstChild("Voxel_Atmosphere") or Instance.new("Atmosphere", Lighting)
    atmosphere.Name = "Voxel_Atmosphere" atmosphere.Density = 0.28 atmosphere.Color = Color3.fromRGB(255, 207, 145) atmosphere.Decay = Color3.fromRGB(100, 65, 35)
    local bloom = Lighting:FindFirstChild("Voxel_Bloom") or Instance.new("BloomEffect", Lighting)
    bloom.Name = "Voxel_Bloom" bloom.Intensity = 0.45 bloom.Size = 42 bloom.Threshold = 1.1
    return function()
        for _, n in ipairs({"Voxel_Atmosphere","Voxel_Bloom"}) do
            local i = Lighting:FindFirstChild(n) if i then pcall(function() i:Destroy() end) end
        end
    end
    ]==]

    local SCRIPT_V4_OLD = [==[
    local Players=game:GetService("Players") local Lighting=game:GetService("Lighting") local RunService=game:GetService("RunService") local CollectionService=game:GetService("CollectionService") local Workspace=game:GetService("Workspace")
    local player=Players.LocalPlayer if not player then return end
    local CONFIG={Enabled=true,Quality="High",UseDepthOfField=false,UseDust=true,UseMetalSparkles=true,UseLocalLightHalos=false,UseTaggedLightShafts=true,SunExposureStrength=0.22,ShadeDarkening=0.16,ShadeCheckInterval=0.05,ExposureUpdateInterval=0.03,SunDustEnabled=true,SunDustRate=85,ShadeEnterThreshold=0.22,ShadeExitThreshold=0.68,ShadeConfirmSeconds=0.10,ShadeReleaseSeconds=0.06,ShadeBrightnessResponse=4.5,ShadeRecoveryResponse=3.0,ShadeMaxConfidence=0.78,ShadeMinSunElevation=0.04,MaxMetalSparkleParts=18,MetalScanInterval=1.5,LightScanInterval=1.5,LightShaftTag="RTXLightShaft",MetalTag="RTXMetal",Brightness=2.0,ExposureCompensation=0.05,Ambient=Color3.fromRGB(105,108,120),OutdoorAmbient=Color3.fromRGB(145,148,160),ColorSaturation=0.08,Contrast=0.12,BloomIntensity=0.28,BloomSize=28,BloomThreshold=1.05,SunRaysIntensity=0.10,AtmosphereDensity=0.24,AtmosphereHaze=1.25,AtmosphereGlare=0.16,SmoothTransitionSeconds=0.65}
    local QUALITY={Low={sunDustRate=0,metalCount=4,shaftCount=4,shadeRays=3},Medium={sunDustRate=35,metalCount=8,shaftCount=8,shadeRays=5},High={sunDustRate=85,metalCount=18,shaftCount=14,shadeRays=7},Ultra={sunDustRate=140,metalCount=28,shaftCount=20,shadeRays=9}}
    local quality=QUALITY[CONFIG.Quality] or QUALITY.High
    local alive=true local connections={} local ownedInstances={} local metalEmitters={} local shaftRecords={} local lightHalos={}
    local character=player.Character local rootPart
    local shadeTimer=0 local exposureTimer=0 local metalTimer=0 local lightTimer=0 local isInShade=false
    local baseExposure=CONFIG.ExposureCompensation
    local function own(i) table.insert(ownedInstances,i) return i end
    local function connect(s,cb) local c=s:Connect(cb) table.insert(connections,c) return c end
    local function getOrCreate(cls,name,parent) local ex=parent:FindFirstChild(name) if ex and ex.ClassName==cls then return ex end if ex then ex:Destroy() end local o=Instance.new(cls) o.Name=name o.Parent=parent own(o) return o end
    local function safeDestroy(o) if o and o.Parent then pcall(function() o:Destroy() end) end end
    local atmosphere=getOrCreate("Atmosphere","RTX_Atmosphere",Lighting)
    atmosphere.Color=Color3.fromRGB(205,218,255) atmosphere.Decay=Color3.fromRGB(105,116,145) atmosphere.Density=CONFIG.AtmosphereDensity atmosphere.Haze=CONFIG.AtmosphereHaze atmosphere.Glare=CONFIG.AtmosphereGlare atmosphere.Offset=0.05
    local bloom=getOrCreate("BloomEffect","RTX_Bloom",Lighting) bloom.Intensity=CONFIG.BloomIntensity bloom.Size=CONFIG.BloomSize bloom.Threshold=CONFIG.BloomThreshold
    local sunRays=getOrCreate("SunRaysEffect","RTX_SunRays",Lighting) sunRays.Intensity=CONFIG.SunRaysIntensity sunRays.Spread=0.78
    local colorGrade=getOrCreate("ColorCorrectionEffect","RTX_ColorGrade",Lighting) colorGrade.Brightness=0 colorGrade.Contrast=CONFIG.Contrast colorGrade.Saturation=CONFIG.ColorSaturation colorGrade.TintColor=Color3.fromRGB(245,246,255)
    pcall(function() Lighting.Technology=Enum.Technology.Future end)
    Lighting.GlobalShadows=true Lighting.Brightness=CONFIG.Brightness Lighting.ExposureCompensation=CONFIG.ExposureCompensation Lighting.Ambient=CONFIG.Ambient Lighting.OutdoorAmbient=CONFIG.OutdoorAmbient Lighting.ShadowSoftness=0.22
    local rayParams=RaycastParams.new() rayParams.FilterType=Enum.RaycastFilterType.Exclude rayParams.IgnoreWater=true
    local function updateRayFilter() local ex={} if character then table.insert(ex,character) end rayParams.FilterDescendantsInstances=ex end
    local function getSunDirection() local d=Vector3.new(0,1,0) local ok=pcall(function() d=Lighting:GetSunDirection() end) if not ok or d.Magnitude<0.01 then return Vector3.new(0,1,0) end d=d.Unit if d.Y<0 then d=-d end return d end
    local function castToSun(o) local s=getSunDirection() if s.Y<CONFIG.ShadeMinSunElevation then return nil end return Workspace:Raycast(o,s*420,rayParams) end
    local function countVisibleSkyRays(o,n) local s=getSunDirection() if s.Y<CONFIG.ShadeMinSunElevation then return 1 end local v=0 local offs={Vector3.new(0,0,0),Vector3.new(0,1.25,0),Vector3.new(0.9,0.9,0),Vector3.new(-0.9,0.9,0),Vector3.new(0,0.9,0.9),Vector3.new(0,0.9,-0.9),Vector3.new(1.2,0,0.6),Vector3.new(-1.2,0,-0.6),Vector3.new(0.6,0,-1.2)} local sc=math.min(n,#offs) for i=1,sc do if not Workspace:Raycast(o+offs[i],s*420,rayParams) then v+=1 end end return v/math.max(1,sc) end
    local dustEmitters={} local dustCellSize=52 local dustGridRadius=2
    if CONFIG.SunDustEnabled and quality.sunDustRate>0 then
    local folder=own(Instance.new("Folder")) folder.Name="RTX_WorldSunDust" folder.Parent=Workspace
    for gx=-dustGridRadius,dustGridRadius do for gz=-dustGridRadius,dustGridRadius do
    local a=Instance.new("Part") a.Size=Vector3.new(1,1,1) a.Transparency=1 a.Anchored=true a.CanCollide=false a.CanTouch=false a.CanQuery=false a.CastShadow=false a.Parent=folder
    local att=Instance.new("Attachment") att.Parent=a
    local e=Instance.new("ParticleEmitter") e.Texture="rbxasset://textures/particles/sparkles_main.dds" e.Enabled=false e.Rate=math.floor(quality.sunDustRate*0.7) e.Lifetime=NumberRange.new(1.8,3.4) e.Speed=NumberRange.new(0.12,0.65) e.SpreadAngle=Vector2.new(180,180) e.Acceleration=Vector3.new(0,0.035,0) e.Drag=0.35 e.LightEmission=1 e.LightInfluence=0 e.Shape=Enum.ParticleEmitterShape.Box e.ShapeStyle=Enum.ParticleEmitterShapeStyle.Volume e.Size=NumberSequence.new({NumberSequenceKeypoint.new(0,0.018),NumberSequenceKeypoint.new(0.22,0.06),NumberSequenceKeypoint.new(0.68,0.035),NumberSequenceKeypoint.new(1,0)}) e.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,0.12),NumberSequenceKeypoint.new(0.62,0.32),NumberSequenceKeypoint.new(1,1)}) e.Color=ColorSequence.new(Color3.fromRGB(255,249,224),Color3.fromRGB(255,221,155)) e.Parent=att
    table.insert(dustEmitters,{anchor=a,emitter=e,gx=gx,gz=gz})
    end end
    end
    local function updateDustGrid() local cam=Workspace.CurrentCamera if not cam or #dustEmitters==0 then return end local cx=math.floor(cam.CFrame.Position.X/dustCellSize) local cz=math.floor(cam.CFrame.Position.Z/dustCellSize) for _,cell in ipairs(dustEmitters) do local wx=(cx+cell.gx)*dustCellSize+dustCellSize*0.5 local wz=(cz+cell.gz)*dustCellSize+dustCellSize*0.5 local h=((cell.gx*17+cell.gz*29)%5)*5 cell.anchor.Position=Vector3.new(wx,cam.CFrame.Position.Y+h,wz) end end
    local function setWorldDustEnabled(en) for _,c in ipairs(dustEmitters) do c.emitter.Enabled=en end end
    local function isMetalLike(p) if not p or not p:IsA("BasePart") then return false end if CollectionService:HasTag(p,CONFIG.MetalTag) then return true end return p.Material==Enum.Material.Metal or p.Material==Enum.Material.DiamondPlate or p.Material==Enum.Material.CorrodedMetal end
    local function makeMetalEmitter(p) if metalEmitters[p] or not p:IsDescendantOf(Workspace) then return end local a=Instance.new("Attachment") a.Parent=p local e=Instance.new("ParticleEmitter") e.Texture="rbxasset://textures/particles/sparkles_main.dds" e.Rate=0.45 e.Lifetime=NumberRange.new(0.25,0.65) e.Speed=NumberRange.new(0,0.08) e.SpreadAngle=Vector2.new(180,180) e.LightEmission=1 e.LightInfluence=0 e.Size=NumberSequence.new({NumberSequenceKeypoint.new(0,0.035),NumberSequenceKeypoint.new(0.35,0.10),NumberSequenceKeypoint.new(1,0)}) e.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,0.05),NumberSequenceKeypoint.new(0.5,0.15),NumberSequenceKeypoint.new(1,1)}) e.Color=ColorSequence.new(Color3.fromRGB(255,244,205)) e.Parent=a metalEmitters[p]={attachment=a,emitter=e} end
    local function scanMetal() if not CONFIG.UseMetalSparkles then return end local cam=Workspace.CurrentCamera if not cam then return end local cands={} for _,i in ipairs(CollectionService:GetTagged(CONFIG.MetalTag)) do if i:IsA("BasePart") then table.insert(cands,i) end end local sc=0 for _,i in ipairs(Workspace:GetDescendants()) do if i:IsA("BasePart") and i.Material==Enum.Material.Metal then table.insert(cands,i) sc+=1 if sc>=160 then break end end end local seen,near={},{} for _,p in ipairs(cands) do if not seen[p] and p:IsDescendantOf(Workspace) then seen[p]=true local d=(p.Position-cam.CFrame.Position).Magnitude if d<70 and isMetalLike(p) then table.insert(near,{part=p,distance=d}) end end end table.sort(near,function(a,b) return a.distance<b.distance end) local keep={} for i=1,math.min(#near,quality.metalCount,CONFIG.MaxMetalSparkleParts) do local p=near[i].part keep[p]=true makeMetalEmitter(p) end for p,r in pairs(metalEmitters) do if not keep[p] or not p:IsDescendantOf(Workspace) then safeDestroy(r.attachment) metalEmitters[p]=nil end end end
    local function removeShaftRecord(src) local r=shaftRecords[src] if not r then return end safeDestroy(r.beam) safeDestroy(r.startAttachment) safeDestroy(r.endPart) shaftRecords[src]=nil end
    local function makeShaft(src) if shaftRecords[src] or not src:IsA("BasePart") then return end local sa=Instance.new("Attachment") sa.Parent=src local ep=Instance.new("Part") ep.Size=Vector3.new(0.1,0.1,0.1) ep.Transparency=1 ep.Anchored=true ep.CanCollide=false ep.CanTouch=false ep.CanQuery=false ep.CastShadow=false ep.Parent=Workspace local ea=Instance.new("Attachment") ea.Parent=ep local b=Instance.new("Beam") b.Attachment0=sa b.Attachment1=ea b.FaceCamera=true b.LightEmission=0.7 b.LightInfluence=0 b.CurveSize0=0 b.CurveSize1=0 b.Segments=8 b.Color=ColorSequence.new(Color3.fromRGB(255,232,175)) b.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,0.68),NumberSequenceKeypoint.new(0.4,0.82),NumberSequenceKeypoint.new(1,1)}) b.Parent=src shaftRecords[src]={beam=b,startAttachment=sa,endPart=ep,endAttachment=ea} end
    local function refreshShafts() if not CONFIG.UseTaggedLightShafts then return end local all=CollectionService:GetTagged(CONFIG.LightShaftTag) local allowed={} local cam=Workspace.CurrentCamera for _,src in ipairs(all) do if src:IsA("BasePart") and src:IsDescendantOf(Workspace) then local d=cam and (src.Position-cam.CFrame.Position).Magnitude or 0 if d<180 and #allowed<quality.shaftCount then allowed[src]=true makeShaft(src) local r=shaftRecords[src] if r then local len=math.clamp(src:GetAttribute("RTXShaftLength") or 45,8,120) r.endPart.CFrame=CFrame.new(src.Position+src.CFrame.LookVector*len) local w=math.clamp(src:GetAttribute("RTXShaftWidth") or 5,0.5,24) r.beam.Width0=math.max(0.08,w*0.04) r.beam.Width1=w end end end end for src in pairs(shaftRecords) do if not allowed[src] or not src:IsDescendantOf(Workspace) then removeShaftRecord(src) end end end
    local function scanLocalLights() if not CONFIG.UseLocalLightHalos then return end local cam=Workspace.CurrentCamera if not cam then return end local cands={} for _,i in ipairs(Workspace:GetDescendants()) do if i:IsA("PointLight") or i:IsA("SpotLight") or i:IsA("SurfaceLight") then local pp=i.Parent if pp and pp:IsA("BasePart") then local d=(pp.Position-cam.CFrame.Position).Magnitude if d<65 and i.Brightness>0 then table.insert(cands,{light=i,part=pp,dist=d}) end end end end table.sort(cands,function(a,b) return a.dist<b.dist end) local keep={} for i=1,math.min(#cands,10) do local it=cands[i] local l=it.light keep[l]=true if not lightHalos[l] then local g=Instance.new("BillboardGui") g.Size=UDim2.fromOffset(90,90) g.AlwaysOnTop=false g.LightInfluence=0 g.MaxDistance=70 g.Parent=it.part local im=Instance.new("ImageLabel") im.BackgroundTransparency=1 im.Size=UDim2.fromScale(1,1) im.Image="rbxasset://textures/particles/sparkles_main.dds" im.ImageTransparency=0.82 im.ImageColor3=l.Color im.Parent=g lightHalos[l]={gui=g,image=im} else lightHalos[l].image.ImageColor3=l.Color lightHalos[l].gui.Parent=it.part end end for l,r in pairs(lightHalos) do if not keep[l] or not l:IsDescendantOf(Workspace) then safeDestroy(r.gui) lightHalos[l]=nil end end end
    local function onChar(c) character=c rootPart=c:FindFirstChild("HumanoidRootPart") or c:WaitForChild("HumanoidRootPart",8) updateRayFilter() end
    if character then rootPart=character:FindFirstChild("HumanoidRootPart") updateRayFilter() end
    connect(player.CharacterAdded,onChar) connect(player.CharacterRemoving,function() character=nil rootPart=nil updateRayFilter() end)
    local function smoothExp(c,t,dt,r) local a=1-math.exp(-math.max(dt,0)/math.max(r,0.001)) return c+(t-c)*a end
    local shadeCandidateTimer=0 local sunCandidateTimer=0 local filteredSunVisibility=1 local shadeConfidence=0 local sunDustVisible=false
    local function updateShade(dt) if not rootPart or not rootPart:IsDescendantOf(Workspace) then isInShade=false shadeCandidateTimer=0 sunCandidateTimer=0 filteredSunVisibility=1 shadeConfidence=0 colorGrade.Brightness=smoothExp(colorGrade.Brightness,0,dt,CONFIG.ShadeRecoveryResponse) sunDustVisible=false setWorldDustEnabled(false) return end shadeTimer+=dt if shadeTimer<CONFIG.ShadeCheckInterval then return end local elapsed=shadeTimer shadeTimer=0 local s=getSunDirection() local sunAbove=s.Y>=CONFIG.ShadeMinSunElevation local o=rootPart.Position+Vector3.new(0,2.6,0) if not sunAbove then isInShade=false shadeCandidateTimer=0 sunCandidateTimer=0 shadeConfidence=0 filteredSunVisibility=1 else local vis=countVisibleSkyRays(o,quality.shadeRays) filteredSunVisibility=smoothExp(filteredSunVisibility,vis,elapsed,0.32) local blocked=castToSun(o)~=nil local raw=math.clamp((CONFIG.ShadeExitThreshold-filteredSunVisibility)/math.max(0.01,CONFIG.ShadeExitThreshold-CONFIG.ShadeEnterThreshold),0,1) if blocked then raw=math.max(raw,0.55) else raw=raw*0.45 end shadeConfidence=smoothExp(shadeConfidence,raw,elapsed,0.42) local wantsShade=blocked and filteredSunVisibility<=CONFIG.ShadeEnterThreshold and shadeConfidence>=CONFIG.ShadeMaxConfidence local wantsSun=(not blocked) or filteredSunVisibility>=CONFIG.ShadeExitThreshold or shadeConfidence<0.28 if not isInShade then sunCandidateTimer=0 if wantsShade then shadeCandidateTimer+=elapsed if shadeCandidateTimer>=CONFIG.ShadeConfirmSeconds then isInShade=true shadeCandidateTimer=0 end else shadeCandidateTimer=0 end else sunCandidateTimer=0 if wantsSun then sunCandidateTimer+=elapsed if sunCandidateTimer>=CONFIG.ShadeReleaseSeconds then isInShade=false shadeCandidateTimer=0 end else sunCandidateTimer=0 end end end local tb=isInShade and -CONFIG.ShadeDarkening or 0 local resp=isInShade and CONFIG.ShadeBrightnessResponse or CONFIG.ShadeRecoveryResponse colorGrade.Brightness=smoothExp(colorGrade.Brightness,tb,elapsed,resp) local camera=Workspace.CurrentCamera local camDot=camera and camera.CFrame.LookVector:Dot(getSunDirection()) or 0 local inSun=(not isInShade) and sunAbove and filteredSunVisibility>=CONFIG.ShadeExitThreshold and camDot>-0.25 sunDustVisible=inSun setWorldDustEnabled(inSun and CONFIG.Enabled and CONFIG.SunDustEnabled) end
    local function updateExposure(dt) exposureTimer+=dt if exposureTimer<CONFIG.ExposureUpdateInterval then return end local e=exposureTimer exposureTimer=0 local cam=Workspace.CurrentCamera if not cam then return end local s=getSunDirection() local dot=cam.CFrame.LookVector:Dot(s) local look=math.clamp((dot-0.15)/0.85,0,1) Lighting.ExposureCompensation=smoothExp(Lighting.ExposureCompensation,baseExposure-look*CONFIG.SunExposureStrength,e,0.75) sunRays.Intensity=smoothExp(sunRays.Intensity,CONFIG.SunRaysIntensity*(0.35+look*1.3),e,0.55) end
    local function update(dt) if not alive or not CONFIG.Enabled then return end local cam=Workspace.CurrentCamera if cam then updateDustGrid() setWorldDustEnabled(CONFIG.Enabled and CONFIG.SunDustEnabled and sunDustVisible) end updateShade(dt) updateExposure(dt) metalTimer+=dt if metalTimer>=CONFIG.MetalScanInterval then metalTimer=0 scanMetal() end lightTimer+=dt if lightTimer>=CONFIG.LightScanInterval then lightTimer=0 refreshShafts() scanLocalLights() end end
    connect(RunService.Heartbeat,update)
    local controls=Instance.new("Folder") controls.Name="RTXLightingControls" controls.Parent=player own(controls)
    local shutdown=Instance.new("BindableEvent") shutdown.Name="Shutdown" shutdown.Parent=controls
    connect(shutdown.Event,function() alive=false for _,c in ipairs(connections) do pcall(function() c:Disconnect() end) end for src in pairs(shaftRecords) do removeShaftRecord(src) end for p,r in pairs(metalEmitters) do safeDestroy(r.attachment) metalEmitters[p]=nil end for l,r in pairs(lightHalos) do safeDestroy(r.gui) lightHalos[l]=nil end for _,i in ipairs(ownedInstances) do safeDestroy(i) end _G.RTXLightingShutdown=nil end)
    _G.RTXLightingShutdown=function() if controls and controls.Parent then shutdown:Fire() end end
    task.defer(function() if not alive then return end scanMetal() refreshShafts() scanLocalLights() end)
    ]==]

    -- ==================== RESTAURADOR TOTAL ====================
    local function restoreDevTechnology()
        for _, name in ipairs({
            "FutureBloom", "FutureSunRays", "FutureColorCorrection", "FutureAtmosphere",
            "Voxel_Atmosphere", "Voxel_Bloom", "Voxel_Color", "Voxel_Rays", "Voxel_Depth", "Voxel_SunLight",
            "RTX_CinematicBloom", "RTX_CinematicColor", "RTX_CinematicRays", "RTX_Bloom", "RTX_Atmosphere", "RTX_SunRays", "RTX_ColorGrade"
        }) do
            local obj = Lighting:FindFirstChild(name)
            if obj then pcall(function() obj:Destroy() end) end
        end

        local target = DEV_LIGHTING.Technology
        local ok = pcall(function() Lighting.Technology = target end)
        if not ok or Lighting.Technology ~= target then
            pcall(function() Lighting.Technology = Enum.Technology.ShadowMap end)
        end

        pcall(function()
            Lighting.GlobalShadows            = DEV_LIGHTING.GlobalShadows
            Lighting.Brightness               = DEV_LIGHTING.Brightness
            Lighting.ExposureCompensation     = DEV_LIGHTING.ExposureCompensation
            Lighting.Ambient                  = DEV_LIGHTING.Ambient
            Lighting.OutdoorAmbient           = DEV_LIGHTING.OutdoorAmbient
            Lighting.ClockTime                = DEV_LIGHTING.ClockTime
            Lighting.ShadowSoftness           = DEV_LIGHTING.ShadowSoftness
            Lighting.EnvironmentDiffuseScale  = DEV_LIGHTING.EnvironmentDiffuseScale
            Lighting.EnvironmentSpecularScale = DEV_LIGHTING.EnvironmentSpecularScale
            Lighting.FogEnd                   = DEV_LIGHTING.FogEnd
            Lighting.FogStart                 = DEV_LIGHTING.FogStart
            Lighting.FogColor                 = DEV_LIGHTING.FogColor
            Lighting.ColorShift_Top           = DEV_LIGHTING.ColorShift_Top
            Lighting.ColorShift_Bottom        = DEV_LIGHTING.ColorShift_Bottom
        end)
    end

    -- ==================== ATIVADORES ====================
    local function makeSimpleActivator(scriptSrc, warnName)
        local cleanup = nil
        return {
            start = function()
                if cleanup then return end
                local fn = loadstring(scriptSrc)
                if not fn then return end
                local ok, result = pcall(fn)
                if ok then cleanup = result end
            end,
            stop = function()
                if cleanup then pcall(cleanup); cleanup = nil end
            end
        }
    end

    local function makeGraphicActivator(scriptSrc, warnName)
        local cleanup = nil
        return {
            start = function()
                if cleanup then return end
                local fn = loadstring(scriptSrc)
                if not fn then return end
                local ok, result = pcall(fn)
                if ok then cleanup = result end
            end,
            stop = function()
                if cleanup then pcall(cleanup); cleanup = nil end
                restoreDevTechnology()
            end
        }
    end

    local activatorV1 = makeSimpleActivator(SCRIPT_V1, "RTX V1")
    local activatorV2 = makeSimpleActivator(SCRIPT_V2, "RTX V2")
    local activatorV3 = makeSimpleActivator(SCRIPT_V3, "RTX V3")
    local activatorV4 = makeSimpleActivator(SCRIPT_V4, "RTX V4")
    local activatorV5 = makeSimpleActivator(SCRIPT_V5, "RTX V5")
    local activatorFuture = makeGraphicActivator(SCRIPT_FUTURE, "Future")
    local activatorVoxel  = makeGraphicActivator(SCRIPT_VOXEL,  "Voxel")

    -- ==================== UPSCALING ====================
    local upActive = false
    local upShutdowns = {}

    local function startUpscaling()
        if upActive then return end
        upActive = true
        upShutdowns = {}
        local prevShut = _G.RTXLightingShutdown
        for _, src in ipairs({SCRIPT_V4_OLD}) do
            local fn = loadstring(src)
            if fn then
                pcall(fn)
                local thisShut = _G.RTXLightingShutdown
                _G.RTXLightingShutdown = prevShut
                if thisShut and thisShut ~= prevShut then table.insert(upShutdowns, thisShut) end
            end
        end
    end

    local function stopUpscaling()
        if not upActive then return end
        upActive = false
        for _, fn in ipairs(upShutdowns) do pcall(fn) end
        upShutdowns = {}
        _G.RTXLightingShutdown = nil
    end

    -- ==================== REFLEXO CORRIGIDO ====================
    local reflexoActive = false
    local reflexoConns = {}
    local reflexoMirrors = {}

    local function startReflexoInfinito()
        if reflexoActive then return end
        reflexoActive = true

        local function processLight(light)
            if not light:IsA("PointLight") and not light:IsA("SpotLight") then return end
            if reflexoMirrors[light] then return end

            local mirrorPart = Instance.new("Part")
            mirrorPart.Size = Vector3.new(0.1, 0.1, 0.1)
            mirrorPart.Transparency = 1
            mirrorPart.Anchored = true
            mirrorPart.CanCollide = false
            mirrorPart.CanTouch = false
            mirrorPart.CanQuery = false
            mirrorPart.CastShadow = false
            mirrorPart.Name = "RTX_ReflexoMirror"
            mirrorPart.Parent = Workspace

            local mirrorLight = Instance.new("PointLight")
            mirrorLight.Name = "RTX_ReflexoLight"
            mirrorLight.Color = light.Color
            mirrorLight.Brightness = math.min(light.Brightness, 2.5)
            mirrorLight.Range = math.clamp(light.Range, 10, 20)
            mirrorLight.Shadows = false
            mirrorLight.Parent = mirrorPart

            reflexoMirrors[light] = {part = mirrorPart, light = mirrorLight}

            local throttle = 0
            local conn = RunService.Heartbeat:Connect(function(dt)
                if not reflexoActive then return end
                local part = light.Parent
                if not light.Parent or not part or not part:IsA("BasePart") or not light.Enabled or light.Brightness <= 0 then
                    if mirrorLight then mirrorLight.Enabled = false end
                    return
                else
                    if mirrorLight then mirrorLight.Enabled = true end
                end

                throttle += dt
                if throttle < 0.08 then return end
                throttle = 0

                local cam = Workspace.CurrentCamera
                if cam and (part.Position - cam.CFrame.Position).Magnitude > 60 then
                    mirrorLight.Enabled = false
                    return
                end

                local rayOrigin = part.Position
                local rayDir = Vector3.new(0, -1, 0) * 80
                local params = RaycastParams.new()
                params.FilterType = Enum.RaycastFilterType.Exclude
                params.FilterDescendantsInstances = {part, mirrorPart}
                local hit = Workspace:Raycast(rayOrigin, rayDir, params)
                local groundY = hit and hit.Position.Y or (part.Position.Y - 5)

                mirrorPart.Position = Vector3.new(part.Position.X, groundY + 0.1, part.Position.Z)
                mirrorLight.Color = light.Color
                mirrorLight.Brightness = math.min(light.Brightness, 2.5)
                mirrorLight.Range = math.clamp(light.Range, 10, 20)
            end)
            table.insert(reflexoConns, conn)
        end

        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("PointLight") or obj:IsA("SpotLight") then processLight(obj) end
        end
        table.insert(reflexoConns, Workspace.DescendantAdded:Connect(function(obj)
            if obj:IsA("PointLight") or obj:IsA("SpotLight") then processLight(obj) end
        end))
    end

    local function stopReflexoInfinito()
        if not reflexoActive then return end
        reflexoActive = false
        for _, c in ipairs(reflexoConns) do pcall(function() c:Disconnect() end) end
        reflexoConns = {}
        for _, data in pairs(reflexoMirrors) do
            pcall(function()
                if data.part then data.part:Destroy() end
            end)
        end
        reflexoMirrors = {}
    end

    local noAmbientActive = false
    local ambientBackup = {}

    local function startNoAmbient()
        if noAmbientActive then return end
        noAmbientActive = true
        ambientBackup = {
            Ambient = Lighting.Ambient,
            OutdoorAmbient = Lighting.OutdoorAmbient,
            Brightness = Lighting.Brightness,
            EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
            EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
        }
        pcall(function()
            Lighting.Ambient = Color3.new(0,0,0)
            Lighting.OutdoorAmbient = Color3.new(0,0,0)
            Lighting.Brightness = 0
            Lighting.EnvironmentDiffuseScale = 0
            Lighting.EnvironmentSpecularScale = 0
        end)
        for _, obj in ipairs(Lighting:GetChildren()) do
            if obj:IsA("Atmosphere") then obj.Density = 0 end
        end
    end

    local function stopNoAmbient()
        if not noAmbientActive then return end
        noAmbientActive = false
        pcall(function()
            Lighting.Ambient = ambientBackup.Ambient
            Lighting.OutdoorAmbient = ambientBackup.OutdoorAmbient
            Lighting.Brightness = ambientBackup.Brightness
            Lighting.EnvironmentDiffuseScale = ambientBackup.EnvironmentDiffuseScale
            Lighting.EnvironmentSpecularScale = ambientBackup.EnvironmentSpecularScale
        end)
    end

    -- ==================== RAY TRACING ====================
    local smartShaderActive = false
    local smartFolder = nil
    local smartModifiedFloors = {}
    local smartTrackedNeon = {}
    local smartBodyShadow = nil
    local smartConn = nil

    local function startSmartRayTracing()
        if smartShaderActive then return end
        smartShaderActive = true

        smartFolder = Workspace:FindFirstChild("SmartShaderFolder") or Instance.new("Folder", Workspace)
        smartFolder.Name = "SmartShaderFolder"
        smartFolder:ClearAllChildren()

        smartModifiedFloors = {}
        smartTrackedNeon = {}
        smartBodyShadow = nil

        local lastGlobalScan = 0
        smartConn = RunService.RenderStepped:Connect(function()
            if not smartShaderActive then return end

            local char = LP.Character
            if not char or not char:FindFirstChild("HumanoidRootPart") then return end
            local rootPos = char.HumanoidRootPart.Position

            local currentTime = tick()
            if currentTime - lastGlobalScan >= 0.3 then
                lastGlobalScan = currentTime

                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and obj ~= char and obj.Transparency < 0.7 and obj.Anchored then
                        local dist = (obj.Position - rootPos).Magnitude
                        
                        if dist < 55 then
                            local isHorizontalFloor = obj.CFrame.UpVector:Dot(Vector3.new(0, 1, 0)) > 0.5 and obj.Size.Y <= 12
                            local isSmoothMaterial = obj.Material == Enum.Material.SmoothPlastic or obj.Material == Enum.Material.Glass or obj.Material == Enum.Material.Ice or obj.Material == Enum.Material.Foil

                            if isHorizontalFloor or isSmoothMaterial then
                                if not smartModifiedFloors[obj] and obj.Material ~= Enum.Material.SmoothPlastic then
                                    smartModifiedFloors[obj] = {Material = obj.Material, Reflectance = obj.Reflectance}
                                end
                                obj.Material = Enum.Material.SmoothPlastic
                                obj.Reflectance = 0.08
                            end

                            local hasLight = false
                            for _, d in ipairs(obj:GetDescendants()) do if d:IsA("Light") then hasLight = true break end end

                            if (obj.Material == Enum.Material.Neon or hasLight) and obj.Size.Magnitude < 40 then
                                if not smartTrackedNeon[obj] then
                                    local clone = obj:Clone()
                                    clone.Name = "SmartNeon_" .. obj.Name
                                    clone.Anchored = true
                                    clone.CanCollide = false
                                    clone.CanQuery = false
                                    clone.Transparency = 0.25
                                    clone.Parent = smartFolder
                                    for _, child in ipairs(clone:GetChildren()) do
                                        if child:IsA("Script") or child:IsA("LocalScript") or child:IsA("Light") then child:Destroy() end
                                    end
                                    smartTrackedNeon[obj] = clone
                                end
                            end
                        end
                    end
                end
            end

            local floorRayParams = RaycastParams.new()
            floorRayParams.FilterDescendantsInstances = {char, smartFolder}
            floorRayParams.FilterType = Enum.RaycastFilterType.Exclude

            local floorRay = Workspace:Raycast(rootPos + Vector3.new(0, 2, 0), Vector3.new(0, -35, 0), floorRayParams)
            if not floorRay or not floorRay.Instance then return end
            local currentFloorY = floorRay.Position.Y

            if not smartBodyShadow or not smartBodyShadow.Parent then
                smartBodyShadow = Instance.new("Model")
                smartBodyShadow.Name = "SmartBodyShadow"
                smartBodyShadow.Parent = smartFolder

                for _, part in ipairs(char:GetChildren()) do
                    if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                        local shadowPart = part:Clone()
                        shadowPart.Name = "ShadowPart_" .. part.Name
                        shadowPart.Anchored = true
                        shadowPart.CanCollide = false
                        shadowPart.CanQuery = false
                        shadowPart.Transparency = 0.52
                        shadowPart.Color = Color3.fromRGB(12, 12, 18)
                        shadowPart.Material = Enum.Material.SmoothPlastic
                        shadowPart.Parent = smartBodyShadow
                        for _, child in ipairs(shadowPart:GetChildren()) do if not child:IsA("SpecialMesh") then child:Destroy() end end
                    end
                end
            else
                for _, origPart in ipairs(char:GetChildren()) do
                    if origPart:IsA("BasePart") then
                        local shadowPart = smartBodyShadow:FindFirstChild("ShadowPart_" .. origPart.Name)
                        if shadowPart then
                            local cf = origPart.CFrame
                            local relY = cf.Position.Y - currentFloorY
                            local projectedPos = Vector3.new(cf.Position.X, currentFloorY - relY + 0.04, cf.Position.Z)
                            local rx, ry, rz = cf:ToEulerAnglesXYZ()
                            shadowPart.CFrame = CFrame.new(projectedPos) * CFrame.fromEulerAnglesXYZ(-rx, ry, -rz)
                            shadowPart.Transparency = origPart.Transparency > 0.5 and 1 or 0.52
                        end
                    end
                end
            end

            for original, clone in pairs(smartTrackedNeon) do
                if original and original.Parent and clone and clone.Parent then
                    local origPos = original.Position
                    if (origPos - rootPos).Magnitude > 55 or original.Transparency >= 0.8 then
                        clone:Destroy()
                        smartTrackedNeon[original] = nil
                    else
                        local distToFloor = origPos.Y - currentFloorY
                        clone.CFrame = CFrame.new(origPos.X, currentFloorY - distToFloor, origPos.Z) * original.CFrame.Rotation
                        clone.Size = original.Size
                        clone.Color = original.Color
                        clone.Material = Enum.Material.Neon
                    end
                else
                    if clone then clone:Destroy() end
                    smartTrackedNeon[original] = nil
                end
            end
        end)
    end

    local function stopSmartRayTracing()
        if not smartShaderActive then return end
        smartShaderActive = false

        if smartConn then pcall(function() smartConn:Disconnect() end) smartConn = nil end
        if smartBodyShadow then pcall(function() smartBodyShadow:Destroy() end) smartBodyShadow = nil end

        for _, clone in pairs(smartTrackedNeon) do if clone then pcall(function() clone:Destroy() end) end end
        smartTrackedNeon = {}

        for part, data in pairs(smartModifiedFloors) do
            if part and part.Parent then
                pcall(function()
                    part.Material = data.Material
                    part.Reflectance = data.Reflectance
                end)
            end
        end
        smartModifiedFloors = {}

        if smartFolder then pcall(function() smartFolder:Destroy() end) smartFolder = nil end
    end

    -- ==================== AJUSTES ====================
    local adjValues = { Bloom = 0.35, Reflexo = 1.0, Atmosfera = 0.3, SunRays = 0.2, Exposicao = 0 }
    local function applyAllAdjustments()
        for _, i in ipairs(Lighting:GetChildren()) do
            if i:IsA("BloomEffect") then i.Intensity = adjValues.Bloom end
            if i:IsA("Atmosphere") then i.Density = adjValues.Atmosfera end
            if i:IsA("SunRaysEffect") then i.Intensity = adjValues.SunRays end
        end
        pcall(function() 
            Lighting.EnvironmentSpecularScale = adjValues.Reflexo 
            Lighting.ExposureCompensation = adjValues.Exposicao
        end)
    end

    Lighting.DescendantAdded:Connect(function(obj)
        task.defer(function()
            if obj:IsA("BloomEffect") then obj.Intensity = adjValues.Bloom end
            if obj:IsA("Atmosphere") then obj.Density = adjValues.Atmosfera end
            if obj:IsA("SunRaysEffect") then obj.Intensity = adjValues.SunRays end
        end)
    end)

    local function makeAdjCb(k) return function(v) adjValues[k] = v; applyAllAdjustments() end end

    createSlider("Bloom", adjValues.Bloom, 0, 3, 0.05, makeAdjCb("Bloom"))
    createSlider("Reflexo", adjValues.Reflexo, 0, 1, 0.05, makeAdjCb("Reflexo"))
    createSlider("Atmos", adjValues.Atmosfera, 0, 1, 0.05, makeAdjCb("Atmosfera"))
    createSlider("Rays", adjValues.SunRays, 0, 1, 0.05, makeAdjCb("Rays"))
    createSlider("Expo", adjValues.Exposicao, -2, 2, 0.1, makeAdjCb("Exposicao"))

    -- ==================== TOGGLES (PÁGINA 1) ====================
    createToggle("Upscaling", function(s) if s then startUpscaling() else stopUpscaling() end end)
    createToggle("Future", function(s) if s then activatorFuture.start() else activatorFuture.stop() end end)
    createToggle("Voxel", function(s) if s then activatorVoxel.start() else activatorVoxel.stop() end end)
    createToggle("V1 Emissive", function(s) if s then activatorV1.start() else activatorV1.stop() end end)
    createToggle("V2 Smart", function(s) if s then activatorV2.start() else activatorV2.stop() end end)
    createToggle("V3 Cinematic", function(s) if s then activatorV3.start() else activatorV3.stop() end end)
    createToggle("V4 Energy", function(s) if s then activatorV4.start() else activatorV4.stop() end end)
    createToggle("V5 Adaptive", function(s) if s then activatorV5.start() else activatorV5.stop() end end)
    createToggle("Reflexo", function(s) if s then startReflexoInfinito() else stopReflexoInfinito() end end)
    createToggle("Sem Luz", function(s) if s then startNoAmbient() else stopNoAmbient() end end)

    -- ==================== TOGGLE & RESET (PÁGINA 2) ====================
    createToggle("Ray Tracing", function(s) if s then startSmartRayTracing() else stopSmartRayTracing() end end, true)

    local resetBtn = Instance.new("TextButton")
    resetBtn.Size = UDim2.new(1, 0, 0, 18)
    resetBtn.BackgroundColor3 = Color3.fromRGB(70, 25, 18)
    resetBtn.Text = "↻ RESET"
    resetBtn.TextColor3 = Color3.fromRGB(255, 176, 160)
    resetBtn.TextSize = 8
    resetBtn.Font = Enum.Font.GothamBold
    resetBtn.AutoButtonColor = false
    resetBtn.Parent = list2
    Instance.new("UICorner", resetBtn).CornerRadius = UDim.new(0, 5)
    local rbs = Instance.new("UIStroke", resetBtn)
    rbs.Color = Color3.fromRGB(180, 70, 50); rbs.Thickness = 1

    resetBtn.MouseButton1Click:Connect(function()
        for _, ref in ipairs(toggleRefs) do
            if ref.get() then ref.set(false) end
        end
        for _, ref in ipairs(adjustmentRefs) do
            ref.reset()
        end
        restoreDevTechnology()
        print("[Reset] Sistema restaurado ao estado original do dev.")
    end)

    print("[ShaderZone V4.3] Aba 13 carregada perfeitamente!")
end)
--========== FIM DA ABA 13 ==============--

-- ===== MÓDULO: ITENS GIGANTES (efeito de várias execuções de uma vez) =====
-- Roda dentro de uma função própria: não gasta locais do script mãe
-- e, se der erro aqui, só este módulo falha.
task.spawn(function()
	local Players = game:GetService("Players")
	local player = Players.LocalPlayer

	local MULT = 100          -- multiplicador de força por "execução"
	local REPETIR = 10        -- quantas execuções simula (10 = igual rodar 10 vezes)
	local TAMANHO_CABO = 5    -- aumento da área de acerto por "execução" (1 = não mexe)

	local FATOR = MULT ^ REPETIR
	local FATOR_TAMANHO = TAMANHO_CABO ^ REPETIR
	local MAX_INT = 2147483647
	local MAX_TAMANHO = 2048  -- limite do Roblox por eixo

	local container = tabContainers[1]

	-- ---------- posição do toggle ----------
	local Y = 384

	local NovoTog, NovoKnob, NovoBtn =
		createToggle("ITENS " .. MULT .. "X FORTES", container, Y)

	updateToggle(NovoTog, NovoKnob, false)

	container.CanvasSize = UDim2.new(0, 0, 0, Y + 54) -- rolagem pra caber o toggle novo

	-- ---------- nomes que serão multiplicados / ignorados ----------
	local PALAVRAS = {
		"damage", "dano", "power", "poder", "force", "forca", "força",
		"strength", "knockback", "hit", "atk", "attack",
	}
	-- tempos NÃO podem ser multiplicados (um cooldown de 1e20 travaria o item)
	local IGNORAR = {
		"cooldown", "delay", "wait", "debounce", "time", "tempo", "duration", "interval", "rate", "speed",
	}

	local function combina(nome)
		nome = nome:lower()
		for _, p in ipairs(IGNORAR) do
			if nome:find(p, 1, true) then
				return false
			end
		end
		for _, p in ipairs(PALAVRAS) do
			if nome:find(p, 1, true) then
				return true
			end
		end
		return false
	end

	local ativo = false
	local conexoes = {}

	local feito = setmetatable({}, { __mode = "k" })
	local origValores = setmetatable({}, { __mode = "k" }) -- [Number/IntValue] = valor base
	local origAttrs = setmetatable({}, { __mode = "k" })   -- [Instance] = { nome = valor base }
	local origCabos = setmetatable({}, { __mode = "k" })   -- [Handle] = { Size, Massless }

	local function atributos(obj)
		for nome, valor in pairs(obj:GetAttributes()) do
			if typeof(valor) == "number" and combina(nome) then
				origAttrs[obj] = origAttrs[obj] or {}
				if origAttrs[obj][nome] == nil then
					origAttrs[obj][nome] = valor
					obj:SetAttribute(nome, valor * FATOR)
				end
			end
		end
	end

	local function varrer(obj)
		if origValores[obj] == nil and combina(obj.Name) then
			-- NumberValue / IntValue (Damage, Power, etc.)
			if obj:IsA("NumberValue") then
				origValores[obj] = obj.Value
				obj.Value = obj.Value * FATOR
			elseif obj:IsA("IntValue") then
				origValores[obj] = obj.Value
				obj.Value = math.clamp(obj.Value * FATOR, -MAX_INT, MAX_INT)
			end
		end
		atributos(obj)
	end

	local function fortalecer(tool)
		if feito[tool] then return end
		feito[tool] = true

		for _, obj in ipairs(tool:GetDescendants()) do
			varrer(obj)
		end
		atributos(tool)

		-- área de acerto gigante
		local handle = tool:FindFirstChild("Handle")
		if handle and handle:IsA("BasePart") and TAMANHO_CABO ~= 1 and origCabos[handle] == nil then
			origCabos[handle] = { Size = handle.Size, Massless = handle.Massless }
			handle.Massless = true
			local s = handle.Size
			handle.Size = Vector3.new(
				math.min(s.X * FATOR_TAMANHO, MAX_TAMANHO),
				math.min(s.Y * FATOR_TAMANHO, MAX_TAMANHO),
				math.min(s.Z * FATOR_TAMANHO, MAX_TAMANHO)
			)
		end
	end

	local function restaurar()
		for obj, v in pairs(origValores) do
			pcall(function() obj.Value = v end)
		end
		for obj, tabela in pairs(origAttrs) do
			for nome, v in pairs(tabela) do
				pcall(function() obj:SetAttribute(nome, v) end)
			end
		end
		for handle, o in pairs(origCabos) do
			pcall(function()
				handle.Size = o.Size
				handle.Massless = o.Massless
			end)
		end
		table.clear(origValores)
		table.clear(origAttrs)
		table.clear(origCabos)
		table.clear(feito)
	end

	local function monitorar(cont)
		for _, v in ipairs(cont:GetChildren()) do
			if v:IsA("Tool") then
				fortalecer(v)
			end
		end
		table.insert(conexoes, cont.ChildAdded:Connect(function(v)
			if ativo and v:IsA("Tool") then
				task.wait()
				if ativo then
					fortalecer(v)
				end
			end
		end))
	end

	local function aoNascer(char)
		if not ativo then return end
		monitorar(char)
		local backpack = player:WaitForChild("Backpack")
		if ativo then
			monitorar(backpack)
		end
	end

	local function ligar()
		ativo = true
		if player.Character then
			task.spawn(aoNascer, player.Character)
		end
		table.insert(conexoes, player.CharacterAdded:Connect(aoNascer))
	end

	local function desligar()
		ativo = false
		for _, c in ipairs(conexoes) do
			c:Disconnect()
		end
		table.clear(conexoes)
		restaurar() -- volta tudo ao normal
	end

	local estado = false
	local function alternar()
		estado = not estado
		updateToggle(NovoTog, NovoKnob, estado)
		if estado then
			ligar()
		else
			desligar()
		end
	end

	-- funciona tanto se NovoBtn for botão quanto se for Frame
	if NovoBtn:IsA("GuiButton") then
		NovoBtn.MouseButton1Click:Connect(alternar)
	else
		NovoBtn.InputBegan:Connect(function(i)
			if i.UserInputType == Enum.UserInputType.MouseButton1
				or i.UserInputType == Enum.UserInputType.Touch then
				alternar()
			end
		end)
	end
end)

-- ==========================================================
-- MÓDULO: PALETAS DE CORES (ABA 14 - PALETAS)
-- Cola esse bloco no FINAL do script mãe (depois dos outros módulos).
-- Ele mesmo cria a aba "PALETAS" (não precisa mexer no tabNames).
-- Troca a cor da GUI inteira E o fundo, e lembra a paleta escolhida.
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- >>> AJUSTES: mexa só aqui <<<
    local NOME_ABA = "PALETAS"
    local ARQUIVO  = "NERO_paleta.txt" -- onde lembra a paleta (só funciona se o executor tiver writefile)

    -- ==================== BASE ====================
    local PAPEIS = {"bg", "surface", "tabBg", "primary", "text", "subtext", "premium", "premiumBg"}

    -- chave de texto de uma cor (cor não serve de chave direto na tabela)
    local function chave(c)
        return string.format("%d_%d_%d", math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
    end

    -- paleta ORIGINAL = exatamente as cores que a GUI tem agora (antes de qualquer troca)
    local ORIGINAL = { id = "original", nome = "Original" }
    local PADRAO_CHAVE = {}
    for _, papel in ipairs(PAPEIS) do
        ORIGINAL[papel] = C[papel]
        PADRAO_CHAVE[chave(C[papel])] = papel
    end

    -- garante que nenhuma cor se repete dentro da paleta e que nenhuma é igual à cor
    -- ORIGINAL de OUTRO papel (senão a troca poderia confundir um papel com outro)
    local function ajustar(c)
        local r, g, b = math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5)
        if b < 255 then b = b + 1 else b = b - 1 end
        return Color3.fromRGB(r, g, b)
    end

    local function sanear(p)
        local usadas = {}
        for _, papel in ipairs(PAPEIS) do
            local c = p[papel]
            local n = 0
            while n < 12 do
                local k = chave(c)
                local dono = PADRAO_CHAVE[k]
                if not usadas[k] and (dono == nil or dono == papel) then break end
                c = ajustar(c)
                n = n + 1
            end
            p[papel] = c
            usadas[chave(c)] = true
        end
        return p
    end

    local function P(id, nome, bg, surface, tabBg, primary, subtext, premium, premiumBg)
        return sanear({
            id = id, nome = nome,
            bg = Color3.fromRGB(table.unpack(bg)),
            surface = Color3.fromRGB(table.unpack(surface)),
            tabBg = Color3.fromRGB(table.unpack(tabBg)),
            primary = Color3.fromRGB(table.unpack(primary)),
            text = Color3.fromRGB(255, 255, 255),
            subtext = Color3.fromRGB(table.unpack(subtext)),
            premium = Color3.fromRGB(table.unpack(premium)),
            premiumBg = Color3.fromRGB(table.unpack(premiumBg)),
        })
    end

    -- ==================== AS PALETAS ====================
    --                    id          nome            fundo          cartões        abas           cor principal   subtexto         premium          fundo premium
    local PALETAS = {
        ORIGINAL,
        P("azul",     "Azul Neon",     {0, 5, 16},    {9, 16, 34},   {5, 11, 25},   {20, 125, 255}, {150, 165, 190}, {90, 215, 255},  {0, 11, 26}),
        P("roxo",     "Roxo Místico",  {7, 0, 13},    {20, 11, 33},  {13, 6, 23},   {150, 60, 235}, {172, 155, 195}, {225, 135, 255}, {17, 6, 27}),
        P("verde",    "Verde Hacker",  {0, 9, 3},     {9, 22, 12},   {4, 15, 7},    {0, 175, 70},   {150, 188, 162}, {150, 255, 120}, {2, 19, 7}),
        P("sangue",   "Sangue",        {11, 0, 0},    {28, 9, 9},    {19, 4, 4},    {215, 20, 40},  {192, 155, 155}, {255, 115, 95},  {25, 4, 4}),
        P("rosa",     "Rosa Neon",     {13, 0, 8},    {32, 9, 21},   {23, 4, 15},   {230, 30, 125}, {192, 152, 172}, {255, 145, 205}, {27, 4, 17}),
        P("ciano",    "Ciano Gelo",    {0, 9, 11},    {9, 24, 28},   {4, 16, 19},   {0, 160, 180},  {150, 182, 188}, {150, 245, 255}, {2, 21, 25}),
        P("dourado",  "Dourado Real",  {9, 6, 0},     {26, 21, 8},   {17, 13, 3},   {195, 135, 0},  {188, 177, 148}, {255, 222, 115}, {23, 17, 2}),
        P("prata",    "Prata",         {6, 6, 8},     {24, 24, 29},  {15, 15, 19},  {110, 116, 135}, {165, 168, 180}, {215, 220, 232}, {19, 19, 24}),
        P("indigo",   "Índigo",        {4, 5, 18},    {16, 18, 44},  {9, 11, 30},   {85, 95, 235},  {158, 162, 205}, {165, 172, 255}, {10, 12, 34}),
        P("chumbo",   "Chumbo",        {32, 34, 40},  {48, 51, 59},  {40, 43, 51},  {255, 100, 20}, {185, 188, 198}, {255, 175, 70},  {52, 45, 38}),
    }
    local porId = {}
    for _, p in ipairs(PALETAS) do porId[p.id] = p end

    -- paleta aleatória: parte de uma cor (matiz) e monta o resto combinando
    local function gerarAleatoria(h)
        h = h % 1
        local primary = Color3.fromHSV(h, 0.9, 0.95)
        local lum = 0.2126 * primary.R + 0.7152 * primary.G + 0.0722 * primary.B
        if lum > 0.5 then -- cor clara demais (amarelo, ciano...): escurece pro texto branco continuar legível
            primary = Color3.fromHSV(h, 0.9, 0.95 * 0.5 / lum)
        end
        return sanear({
            id = "aleatoria", nome = "Aleatória", hue = h,
            bg = Color3.fromHSV(h, 0.75, 0.05),
            surface = Color3.fromHSV(h, 0.55, 0.12),
            tabBg = Color3.fromHSV(h, 0.65, 0.08),
            primary = primary,
            text = Color3.fromRGB(255, 255, 255),
            subtext = Color3.fromHSV(h, 0.12, 0.72),
            premium = Color3.fromHSV((h + 0.06) % 1, 0.55, 1),
            premiumBg = Color3.fromHSV(h, 0.85, 0.10),
        })
    end

    -- ==================== TROCA DE COR ====================
    local function mapaDe(a, b)
        local m = {}
        for _, papel in ipairs(PAPEIS) do m[chave(a[papel])] = b[papel] end
        return m
    end

    local function trocar(inst, prop, mapa)
        local novo = mapa[chave(inst[prop])]
        if novo then inst[prop] = novo end
    end

    local function recolorir(inst, mapa)
        if inst:GetAttribute("NaoRecolorir") then return end -- as bolinhas de amostra da própria aba
        if inst:IsA("GuiObject") then
            trocar(inst, "BackgroundColor3", mapa)
            if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
                trocar(inst, "TextColor3", mapa)
                if inst:IsA("TextBox") then trocar(inst, "PlaceholderColor3", mapa) end
            end
            if inst:IsA("ScrollingFrame") then trocar(inst, "ScrollBarImageColor3", mapa) end
            if inst:IsA("ImageLabel") or inst:IsA("ImageButton") then trocar(inst, "ImageColor3", mapa) end
        elseif inst:IsA("UIStroke") then
            trocar(inst, "Color", mapa)
        elseif inst:IsA("UIGradient") then
            local mudou = false
            local novos = {}
            for _, kp in ipairs(inst.Color.Keypoints) do
                local n = mapa[chave(kp.Value)]
                if n then mudou = true end
                table.insert(novos, ColorSequenceKeypoint.new(kp.Time, n or kp.Value))
            end
            if mudou then inst.Color = ColorSequence.new(novos) end
        end
    end

    local atual = ORIGINAL
    local mapaTarde = nil -- cor ORIGINAL -> cor da paleta atual (pega coisas criadas depois, tipo o dedo da busca)

    local function aplicar(p)
        -- 1) o que a GUI está usando agora
        local antiga = {}
        for _, papel in ipairs(PAPEIS) do antiga[papel] = C[papel] end
        local mapa = mapaDe(antiga, p)

        -- 2) a tabela de cores do script passa a ser a nova (toggles e abas criados depois já nascem certos)
        for _, papel in ipairs(PAPEIS) do C[papel] = p[papel] end

        -- 3) repinta tudo que já existe na tela
        for _, d in ipairs(Gui:GetDescendants()) do
            pcall(recolorir, d, mapa)
        end

        if p == ORIGINAL then mapaTarde = nil else mapaTarde = mapaDe(ORIGINAL, p) end
        atual = p
    end

    -- qualquer coisa nova que apareça na GUI com a cor ORIGINAL (ex.: onda e moldura da busca) vira a cor da paleta
    Gui.DescendantAdded:Connect(function(inst)
        if not mapaTarde then return end
        task.defer(function()
            if inst.Parent and mapaTarde then
                pcall(recolorir, inst, mapaTarde)
            end
        end)
    end)

    -- ==================== LEMBRAR A ESCOLHA ====================
    local function salvar(p)
        pcall(function()
            if writefile then
                local txt = p.id
                if p.hue then txt = txt .. "|" .. tostring(p.hue) end
                writefile(ARQUIVO, txt)
            end
        end)
    end

    local function carregar()
        local ok, txt = pcall(function()
            if isfile and readfile and isfile(ARQUIVO) then return readfile(ARQUIVO) end
            return nil
        end)
        if not ok or type(txt) ~= "string" then return nil end
        local id, extra = txt:match("^([^|]+)|?(.*)$")
        if not id then return nil end
        if id == "aleatoria" then
            local h = tonumber(extra)
            if h then return gerarAleatoria(h) end
            return nil
        end
        return porId[id]
    end

    -- ==================== CRIA A ABA 14 (PALETAS) ====================
    local idx
    for i, n in ipairs(tabNames) do
        if n == NOME_ABA then idx = i break end
    end

    local totalLinhas = #PALETAS + 1 -- + a linha "Aleatória"

    if not idx then
        idx = #tabNames + 1
        table.insert(tabNames, NOME_ABA)

        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 0, tabBtnHeight)
        btn.Position = UDim2.new(0, 0, 0, (idx - 1) * (tabBtnHeight + tabBtnGap))
        btn.BackgroundColor3 = C.tabBg
        btn.Text = NOME_ABA
        btn.TextColor3 = C.primary
        btn.TextSize = 8; btn.Font = Enum.Font.GothamBold
        btn.ZIndex = 2
        btn.Parent = TabFrame
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 10)

        local novaCont = Instance.new("ScrollingFrame")
        novaCont.Size = UDim2.new(1, -130, 1, -40)
        novaCont.Position = UDim2.new(0, 20, 0, 20)
        novaCont.BackgroundTransparency = 1
        novaCont.ScrollBarThickness = 2
        novaCont.ScrollBarImageColor3 = C.primary
        novaCont.CanvasSize = UDim2.new(0, 0, 0, totalLinhas * 50 + 10)
        novaCont.Visible = false
        novaCont.ZIndex = 1
        novaCont.Parent = Main

        table.insert(tabs, btn)
        tabContainers[idx] = novaCont

        btn.MouseButton1Click:Connect(function()
            SelecionarAba(idx)
        end)

        TabFrame.CanvasSize = UDim2.new(0, 0, 0, #tabNames * (tabBtnHeight + tabBtnGap))
    end

    local cont = tabContainers[idx]
    cont.CanvasSize = UDim2.new(0, 0, 0, totalLinhas * 50 + 10)

    -- ==================== LINHAS (UMA POR PALETA) ====================
    local linhas = {}

    local function marcar(id)
        for _, l in ipairs(linhas) do
            updateToggle(l.tog, l.knob, l.id == id)
        end
    end

    -- 3 bolinhas de amostra (fundo, cor principal, premium) dentro da linha
    local function criarAmostras(frame, cores)
        local bolas = {}
        for k = 1, 3 do
            local b = Instance.new("Frame")
            b:SetAttribute("NaoRecolorir", true)
            b.Size = UDim2.new(0, 14, 0, 14)
            b.Position = UDim2.new(0, 112 + (k - 1) * 18, 0, 15)
            b.BackgroundColor3 = cores[k]
            b.BorderSizePixel = 0
            b.Active = false
            b.ZIndex = 2
            b.Parent = frame
            Instance.new("UICorner", b).CornerRadius = UDim.new(1, 0)
            local s = Instance.new("UIStroke")
            s:SetAttribute("NaoRecolorir", true)
            s.Color = Color3.fromRGB(110, 110, 118)
            s.Thickness = 1
            s.Transparency = 0.2
            s.Parent = b
            bolas[k] = b
        end
        return bolas
    end

    local function escolher(id)
        local p
        if id == "aleatoria" then
            p = gerarAleatoria(math.random())
        else
            p = porId[id]
        end
        if not p then return end
        aplicar(p)
        marcar(id)
        salvar(p)
        Notify("Paleta: " .. p.nome)
        return p
    end

    for i, p in ipairs(PALETAS) do
        local tog, knob, btn = createToggle(p.nome, cont, (i - 1) * 50)
        criarAmostras(tog.Parent, { p.bg, p.primary, p.premium })
        linhas[#linhas + 1] = { id = p.id, tog = tog, knob = knob }
        btn.MouseButton1Click:Connect(function()
            escolher(p.id)
        end)
    end

    -- linha "Aleatória": cada toque sorteia uma paleta nova
    do
        local tog, knob, btn = createToggle("Aleatória", cont, #PALETAS * 50)
        local bolas = criarAmostras(tog.Parent, {
            Color3.fromRGB(255, 80, 80), Color3.fromRGB(80, 255, 120), Color3.fromRGB(90, 140, 255)
        })
        linhas[#linhas + 1] = { id = "aleatoria", tog = tog, knob = knob, bolas = bolas }
        btn.MouseButton1Click:Connect(function()
            local p = escolher("aleatoria")
            if p then
                bolas[1].BackgroundColor3 = p.bg
                bolas[2].BackgroundColor3 = p.primary
                bolas[3].BackgroundColor3 = p.premium
            end
        end)
    end

    marcar("original")

    -- ==================== PALETA SALVA (volta do jeito que você deixou) ====================
    local salva = carregar()
    if salva and salva ~= ORIGINAL then
        aplicar(salva)
        marcar(salva.id)
        if salva.id == "aleatoria" then
            for _, l in ipairs(linhas) do
                if l.id == "aleatoria" and l.bolas then
                    l.bolas[1].BackgroundColor3 = salva.bg
                    l.bolas[2].BackgroundColor3 = salva.primary
                    l.bolas[3].BackgroundColor3 = salva.premium
                end
            end
        end
    end
end)


-- ==========================================================
-- MÓDULO: PONTINHO DE ATIVO NAS ABAS
-- Cola no FINAL do script mãe (depois dos outros módulos).
-- Mostra um pontinho no cantinho do botão da aba quando tem
-- algum toggle LIGADO dentro dela. Ele oscila entre branco e a
-- cor principal da paleta (acompanha a paleta escolhida).
-- Obs.: só conta toggles. Um toggle que já nasce ligado só
-- aparece no ponto depois que mudar de estado uma vez.
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- >>> AJUSTES: mexa só aqui <<<
    local TAMANHO        = 4          -- tamanho do pontinho em pixels
    local PERIODO        = 1.2        -- segundos de uma oscilada completa (menor = mais rápido)
    local CANTO          = "direita"  -- "direita" ou "esquerda"
    local MARGEM         = 3          -- distância da borda do botão da aba
    local ABAS_IGNORADAS = { "paletas" } -- abas que nunca mostram o pontinho

    local RunService = game:GetService("RunService")
    local BRANCO = Color3.fromRGB(255, 255, 255)
    local esquerda = (CANTO == "esquerda")

    local function ignorada(nome)
        nome = string.lower(tostring(nome or ""))
        for _, n in ipairs(ABAS_IGNORADAS) do
            if string.lower(n) == nome then return true end
        end
        return false
    end

    -- número da aba onde o objeto está
    local function idxDe(inst)
        for i, c in pairs(tabContainers) do
            if typeof(c) == "Instance" and inst:IsDescendantOf(c) then return i end
        end
        return nil
    end

    local ligados = {} -- ligados[aba] = { [toggle] = true }
    local pontos = {}  -- pontos[aba] = bolinha

    -- cria a bolinha no botão da aba (só quando precisa)
    local function pontoDe(idx)
        local p = pontos[idx]
        if p and p.Parent then return p end
        local btn = tabs[idx]
        if typeof(btn) ~= "Instance" then return nil end

        p = Instance.new("Frame")
        p:SetAttribute("NaoRecolorir", true) -- a cor é controlada aqui, o módulo de paletas não mexe
        p.Name = "PontoAtivo"
        p.AnchorPoint = Vector2.new(esquerda and 0 or 1, 0)
        p.Position = UDim2.new(esquerda and 0 or 1, esquerda and MARGEM or -MARGEM, 0, MARGEM)
        p.Size = UDim2.new(0, TAMANHO, 0, TAMANHO)
        p.BackgroundColor3 = BRANCO
        p.BorderSizePixel = 0
        p.Active = false -- não atrapalha o toque na aba
        p.Visible = false
        p.ZIndex = 5
        local canto = Instance.new("UICorner")
        canto.CornerRadius = UDim.new(1, 0)
        canto.Parent = p
        p.Parent = btn

        pontos[idx] = p
        return p
    end

    local function atualizar(idx)
        local mostrar = ligados[idx] ~= nil and next(ligados[idx]) ~= nil
        local p
        if mostrar then p = pontoDe(idx) else p = pontos[idx] end
        if p then p.Visible = mostrar end
    end

    -- toda vez que um toggle muda, vê se a aba dele tem algo ligado
    if type(updateToggle) == "function" then
        local original = updateToggle
        updateToggle = function(tog, knob, estado, ...)
            local r = original(tog, knob, estado, ...)
            pcall(function()
                local idx = idxDe(tog)
                if idx and not ignorada(tabNames[idx]) then
                    if not ligados[idx] then
                        ligados[idx] = setmetatable({}, { __mode = "k" })
                    end
                    ligados[idx][tog] = estado and true or nil
                    atualizar(idx)
                end
            end)
            return r
        end
    end

    -- oscilação: branco <-> cor principal da paleta atual (lê C.primary ao vivo)
    RunService.Heartbeat:Connect(function()
        local t = (math.sin(os.clock() * (2 * math.pi) / PERIODO) + 1) / 2
        local cor = BRANCO:Lerp(C.primary, t)
        for _, p in pairs(pontos) do
            if p.Visible then p.BackgroundColor3 = cor end
        end
    end)
end)
-- ==========================================================
task.spawn(function()
    -- foto das cores ORIGINAIS (tem que vir antes de qualquer espera,
    -- antes do módulo de paletas trocar alguma coisa)
    local PAPEIS = {"bg", "surface", "tabBg", "primary", "text", "subtext", "premium", "premiumBg"}
    local ORIG = {}
    for _, papel in ipairs(PAPEIS) do ORIG[papel] = C[papel] end

    -- >>> AJUSTES: mexa só aqui <<<
    local MODO            = "forcar" -- "forcar": todo destaque vira a cor da paleta | "girar": gira o matiz e mantém a variedade
    local JANELA          = 10       -- segundos de olho aberto depois de ligar um toggle
    local PASSADO         = 3        -- também pega GUIs criadas até X segundos ANTES do toggle avisar
    local ALVOS_EXTRA     = {}       -- nomes de ScreenGui que sempre recebem o filtro, ex.: {"AutoClick", "BarraVida"}
    local NOMES_IGNORADOS = { "Roblox", "Prompt", "Purchase", "TopBar", "Chat", "Emote" } -- GUIs do próprio Roblox
    local ABAS_IGNORADAS  = { "paletas" } -- toggles dessas abas não abrem a janela
    local SAT_MIN         = 0.20     -- abaixo disso a cor é considerada cinza
    local ESCURO_MAX      = 0.32     -- abaixo disso a cor é considerada fundo escuro
    local TINGIR_CINZAS   = true

    local Players = game:GetService("Players")

    -- ==================== AJUDANTES ====================
    local function chave(c)
        return string.format("%d_%d_%d", math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
    end

    local function contem(lista, texto)
        texto = string.lower(tostring(texto or ""))
        for _, p in ipairs(lista) do
            if string.find(texto, string.lower(p), 1, true) then return true end
        end
        return false
    end

    local function igual(lista, texto)
        texto = string.lower(tostring(texto or ""))
        for _, p in ipairs(lista) do
            if string.lower(p) == texto then return true end
        end
        return false
    end

    -- ==================== O FILTRO ====================
    local P = {}
    local identidade = true
    local ultimaAssinatura = ""

    local hO, sO, vO = ORIG.primary:ToHSV()
    sO = math.max(sO, 0.2)
    vO = math.max(vO, 0.2)

    local function assinaturaPaleta()
        local t = {}
        for i, papel in ipairs(PAPEIS) do t[i] = chave(C[papel]) end
        return table.concat(t, ",")
    end

    -- recalcula os parâmetros do filtro a partir da paleta atual (C.*)
    local function recalcular()
        identidade = true
        for _, papel in ipairs(PAPEIS) do
            if chave(C[papel]) ~= chave(ORIG[papel]) then identidade = false break end
        end
        P.hP, P.sP, P.vP = C.primary:ToHSV()
        P.hS, P.sS = C.subtext:ToHSV()
        P.bg, P.surface = C.bg, C.surface
        P.dh = (P.hP - hO) % 1
        P.escalaS = P.sP / sO
        P.escalaV = P.vP / vO
    end

    -- uma cor original entra, a cor filtrada sai
    local function filtrar(c)
        if identidade then return c end
        local h, s, v = c:ToHSV()

        if v < ESCURO_MAX then
            -- escuro (fundos, cartões): vira fundo -> cartão da paleta, conforme o brilho
            local t = math.clamp(v / ESCURO_MAX, 0, 1)
            return P.bg:Lerp(P.surface, t)
        end

        if s < SAT_MIN then
            if TINGIR_CINZAS and v < 0.9 then
                return Color3.fromHSV(P.hS, P.sS, v)
            end
            return c -- branco / quase branco continua
        end

        -- destaque (laranja etc.)
        local nh
        if MODO == "girar" then nh = (h + P.dh) % 1 else nh = P.hP end
        local ns = math.clamp(s * P.escalaS, 0, 1)
        local nv = math.clamp(v * P.escalaV, 0, 1)
        return Color3.fromHSV(nh, ns, nv)
    end

    -- ==================== COR <-> TEXTO (pra comparar sem erro de arredondamento) ====================
    local function assinatura(v)
        if typeof(v) == "Color3" then return chave(v) end
        if typeof(v) == "ColorSequence" then
            local t = {}
            for _, kp in ipairs(v.Keypoints) do
                t[#t + 1] = string.format("%.3f:%s", kp.Time, chave(kp.Value))
            end
            return table.concat(t, "|")
        end
        return tostring(v)
    end

    local function filtrarValor(v)
        if typeof(v) == "Color3" then return filtrar(v) end
        local novos = {}
        for _, kp in ipairs(v.Keypoints) do
            novos[#novos + 1] = ColorSequenceKeypoint.new(kp.Time, filtrar(kp.Value))
        end
        return ColorSequence.new(novos)
    end

    -- ==================== REPINTAR ====================
    local orig  = setmetatable({}, { __mode = "k" }) -- orig[obj][prop]  = cor que o script deu
    local nosso = setmetatable({}, { __mode = "k" }) -- nosso[obj][prop] = assinatura da cor que NÓS colocamos

    local function aplicar(inst, prop)
        local o = orig[inst] and orig[inst][prop]
        if o == nil then return end
        local novo = filtrarValor(o)
        nosso[inst][prop] = assinatura(novo)
        pcall(function() inst[prop] = novo end)
    end

    local function observar(inst, prop)
        orig[inst] = orig[inst] or {}
        nosso[inst] = nosso[inst] or {}
        if orig[inst][prop] ~= nil then return end
        local ok, atual = pcall(function() return inst[prop] end)
        if not ok then return end
        orig[inst][prop] = atual
        inst:GetPropertyChangedSignal(prop):Connect(function()
            local novoAtual = inst[prop]
            if assinatura(novoAtual) == nosso[inst][prop] then return end
            -- o script mudou a cor por conta própria: guarda como nova original e filtra
            orig[inst][prop] = novoAtual
            aplicar(inst, prop)
        end)
        aplicar(inst, prop)
    end

    local function propsDe(inst)
        if inst:IsA("GuiObject") then
            local l = { "BackgroundColor3" }
            if inst:IsA("TextLabel") or inst:IsA("TextButton") then
                table.insert(l, "TextColor3")
            elseif inst:IsA("TextBox") then
                table.insert(l, "TextColor3")
                table.insert(l, "PlaceholderColor3")
            elseif inst:IsA("ImageLabel") or inst:IsA("ImageButton") then
                table.insert(l, "ImageColor3")
            elseif inst:IsA("ScrollingFrame") then
                table.insert(l, "ScrollBarImageColor3")
            end
            return l
        elseif inst:IsA("UIStroke") or inst:IsA("UIGradient") then
            return { "Color" }
        end
        return nil
    end

    local function tratar(inst)
        if inst:GetAttribute("NaoRecolorir") then return end
        local l = propsDe(inst)
        if not l then return end
        for _, prop in ipairs(l) do pcall(observar, inst, prop) end
    end

    local function reaplicarTudo()
        for inst, props in pairs(orig) do
            for prop in pairs(props) do
                pcall(aplicar, inst, prop)
            end
        end
    end

    -- vê se a paleta mudou; se mudou, repinta tudo que já está sob o filtro
    local function verificarPaleta()
        local a = assinaturaPaleta()
        if a ~= ultimaAssinatura then
            ultimaAssinatura = a
            recalcular()
            reaplicarTudo()
        end
    end

    -- ==================== ALVOS (GUIs dos scripts externos) ====================
    local registradas = setmetatable({}, { __mode = "k" })

    local function registrarGui(raiz)
        if typeof(raiz) ~= "Instance" or registradas[raiz] or raiz == Gui then return end
        if raiz:GetAttribute("NaoRecolorir") then return end
        registradas[raiz] = true
        verificarPaleta()
        for _, d in ipairs(raiz:GetDescendants()) do pcall(tratar, d) end
        raiz.DescendantAdded:Connect(function(d)
            task.defer(function() pcall(tratar, d) end)
        end)
    end

    local recentes = {}  -- ScreenGuis que apareceram há pouco (caso o toggle avise só depois)
    local janelaAte = 0

    local function candidato(f)
        return typeof(f) == "Instance" and f ~= Gui and f:IsA("ScreenGui")
            and not f:GetAttribute("NaoRecolorir")
            and not contem(NOMES_IGNORADOS, f.Name)
    end

    local function aoAparecer(f)
        if not candidato(f) then return end
        if igual(ALVOS_EXTRA, f.Name) or os.clock() <= janelaAte then
            task.defer(registrarGui, f)
            return
        end
        local agora = os.clock()
        table.insert(recentes, { inst = f, t = agora })
        for i = #recentes, 1, -1 do
            if agora - recentes[i].t > PASSADO + 2 then table.remove(recentes, i) end
        end
    end

    local function abaIgnorada(tog)
        for i, c in pairs(tabContainers) do
            if typeof(c) == "Instance" and tog:IsDescendantOf(c) then
                return contem(ABAS_IGNORADAS, tabNames[i])
            end
        end
        return false
    end

    -- quando um toggle é LIGADO, abre a janela de olho aberto
    if type(updateToggle) == "function" then
        local original = updateToggle
        updateToggle = function(tog, knob, estado, ...)
            local r = original(tog, knob, estado, ...)
            if estado then
                pcall(function()
                    if abaIgnorada(tog) then return end
                    local agora = os.clock()
                    janelaAte = agora + JANELA
                    for _, rec in ipairs(recentes) do
                        if agora - rec.t <= PASSADO and rec.inst.Parent then
                            task.defer(registrarGui, rec.inst)
                        end
                    end
                end)
            end
            return r
        end
    end

    -- onde as GUIs dos scripts costumam aparecer
    local raizes = {}
    local function addRaiz(r)
        if typeof(r) == "Instance" and not table.find(raizes, r) then table.insert(raizes, r) end
    end
    addRaiz(Gui.Parent)
    pcall(function() addRaiz(Players.LocalPlayer:FindFirstChildOfClass("PlayerGui")) end)
    pcall(function() if gethui then addRaiz(gethui()) end end)
    pcall(function() addRaiz(game:GetService("CoreGui")) end)

    for _, r in ipairs(raizes) do
        pcall(function()
            r.ChildAdded:Connect(aoAparecer)
            for _, f in ipairs(r:GetChildren()) do
                if candidato(f) and igual(ALVOS_EXTRA, f.Name) then
                    task.defer(registrarGui, f)
                end
            end
        end)
    end

    -- ==================== LIGA TUDO ====================
    ultimaAssinatura = assinaturaPaleta()
    recalcular()

    task.spawn(function()
        while true do
            task.wait(0.25)
            pcall(verificarPaleta)
        end
    end)

    -- plano B: dentro de um script externo, depois de criar a ScreenGui, dá pra chamar:
    --   if getgenv().NERO_FiltrarGui then getgenv().NERO_FiltrarGui(minhaScreenGui) end
    pcall(function()
        getgenv().NERO_FiltrarGui = function(gui)
            pcall(registrarGui, gui)
        end
    end)
end)

-- ==================== NERO: NICKS NO ESP (v2) ====================
-- COLE NO FINAL DO SCRIPT MÃE (depois de tudo).
--  * Os Nicks só LIGAM quando o ESP normal (o Highlight) já não está mais visível:
--    jogador pequeno demais na tela (longe) ou sem Highlight.
--  * O nome tem tamanho FIXO na tela: não encolhe nem some com a distância.
--  * Junto do nome fica um pontinho marcando onde o jogador está.
--  * Seus AMIGOS do Roblox ficam em VERDE (nome, ponto e o próprio ESP normal).
task.spawn(function()
    task.wait(2)

    if typeof(NERO) ~= "table" then return end

    local Players = game:GetService("Players")
    local LP = Players.LocalPlayer

    -- ===== AJUSTES =====
    local PIXELS_MIN           = 12    -- o Nick liga quando o jogador fica com menos de X pixels de altura na tela
    local TAM_NOME             = 14    -- tamanho FIXO do nome
    local TAM_PONTO            = 9     -- tamanho do pontinho
    local ALTURA               = 1.9   -- altura do nome acima da cabeça (studs)
    local MOSTRAR_USUARIO      = false -- true = mostra "Nick (@usuario)"
    local AMIGOS_VERDES_NO_ESP = true  -- true = o ESP normal dos amigos também fica verde
    local VERDE                = Color3.fromRGB(0, 230, 80)

    local BRANCO       = Color3.fromRGB(255, 255, 255)
    local ALTURA_CORPO = 5.5           -- altura aproximada de um jogador (studs)

    local nicks = {}      -- [player] = dados do Nick
    local amigos = {}     -- [UserId] = true/false
    local proxima = {}    -- [UserId] = quando consultar de novo
    local consultando = false

    local function corPrincipal()
        if typeof(C) == "table" and typeof(C.primary) == "Color3" then
            return C.primary
        end
        return Color3.fromRGB(255, 85, 0)
    end

    local function textoNick(p)
        if MOSTRAR_USUARIO and p.DisplayName ~= p.Name then
            return p.DisplayName .. " (@" .. p.Name .. ")"
        end
        return p.DisplayName
    end

    -- consulta de amizade: uma por vez, devagar (não trava e não spamma)
    local function consultarAmigo(p)
        if consultando then return end
        consultando = true
        task.spawn(function()
            local ok, r = pcall(function() return LP:IsFriendsWith(p.UserId) end)
            if ok then
                amigos[p.UserId] = (r == true)
                proxima[p.UserId] = os.clock() + 120
            else
                proxima[p.UserId] = os.clock() + 15
            end
            consultando = false
        end)
    end

    -- o ESP normal (Highlight) ainda está visível?
    local function normalVisivel(char, dist, cam, nickLigado)
        local hl = char:FindFirstChild("NERO_ESP")
        if not hl or not hl:IsA("Highlight") or not hl.Enabled then return false end
        local alt = ALTURA_CORPO * cam.ViewportSize.Y
            / (2 * math.max(dist, 1) * math.tan(math.rad(cam.FieldOfView) / 2))
        -- folga pra não ficar piscando na borda
        local limite = nickLigado and (PIXELS_MIN * 1.25) or PIXELS_MIN
        return alt >= limite
    end

    local function destruir(p)
        local d = nicks[p]
        if d then
            nicks[p] = nil
            if d.gui then pcall(function() d.gui:Destroy() end) end
        end
    end

    local function criar(p)
        local char = p.Character
        if not char then return nil end
        local alvo = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
        if not alvo then return nil end

        local d = nicks[p]
        if d and d.gui and d.gui.Parent == alvo then return d end
        destruir(p)

        local gui = Instance.new("BillboardGui")
        gui.Name = "NERO_Nick"
        gui.Adornee = alvo
        gui.AlwaysOnTop = true
        gui.Size = UDim2.fromOffset(240, 60)   -- em pixels: NÃO muda com a distância
        gui.StudsOffsetWorldSpace = Vector3.new(0, ALTURA, 0)
        gui.MaxDistance = math.huge
        gui.LightInfluence = 0
        gui.Enabled = false                    -- só liga quando o ESP normal sumir
        gui.Parent = alvo

        local nome = Instance.new("TextLabel")
        nome.Name = "Nome"
        nome.AnchorPoint = Vector2.new(0.5, 1)
        nome.Position = UDim2.new(0.5, 0, 0.5, -6)
        nome.Size = UDim2.new(1, 0, 0, TAM_NOME + 6)
        nome.BackgroundTransparency = 1
        nome.Text = textoNick(p)
        nome.TextColor3 = BRANCO
        nome.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        nome.TextStrokeTransparency = 0.2
        nome.Font = Enum.Font.GothamBold
        nome.TextSize = TAM_NOME
        nome.TextScaled = false
        nome.Parent = gui

        local ponto = Instance.new("Frame")
        ponto.Name = "Ponto"
        ponto.AnchorPoint = Vector2.new(0.5, 0.5)
        ponto.Position = UDim2.new(0.5, 0, 0.5, 0)
        ponto.Size = UDim2.fromOffset(TAM_PONTO, TAM_PONTO)
        ponto.BackgroundColor3 = corPrincipal()
        ponto.BorderSizePixel = 0
        ponto.Parent = gui
        Instance.new("UICorner", ponto).CornerRadius = UDim.new(1, 0)
        local contorno = Instance.new("UIStroke", ponto)
        contorno.Color = BRANCO
        contorno.Thickness = 1.5

        d = { gui = gui, alvo = alvo, nome = nome, ponto = ponto, ativo = false, hlVerde = false }
        nicks[p] = d
        return d
    end

    local function limparTudo()
        for p in pairs(nicks) do
            destruir(p)
        end
    end

    local function atualizar()
        local cam = workspace.CurrentCamera
        if not cam then return end
        local camPos = cam.CFrame.Position
        local cor = corPrincipal()

        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LP then
                if os.clock() >= (proxima[p.UserId] or 0) then
                    consultarAmigo(p)
                end

                local d = criar(p)
                if d and d.alvo and d.alvo.Parent then
                    local char = p.Character
                    local amigo = amigos[p.UserId] == true
                    local dist = (camPos - d.alvo.Position).Magnitude

                    -- ESP normal dos amigos em verde
                    local hl = char:FindFirstChild("NERO_ESP")
                    if hl and hl:IsA("Highlight") then
                        if AMIGOS_VERDES_NO_ESP and amigo then
                            if hl.FillColor ~= VERDE then hl.FillColor = VERDE end
                            d.hlVerde = true
                        elseif d.hlVerde then
                            hl.FillColor = cor
                            d.hlVerde = false
                        end
                    end

                    -- Nick liga só quando o normal já não está visível (e o jogador está vivo)
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    local vivo = (not hum) or hum.Health > 0
                    local ativo = not normalVisivel(char, dist, cam, d.ativo)
                    d.ativo = ativo
                    local mostrar = ativo and vivo
                    if d.gui.Enabled ~= mostrar then d.gui.Enabled = mostrar end

                    -- cores: amigo = verde
                    local corNome = amigo and VERDE or BRANCO
                    local corPonto = amigo and VERDE or cor
                    if d.nome.TextColor3 ~= corNome then d.nome.TextColor3 = corNome end
                    if d.ponto.BackgroundColor3 ~= corPonto then d.ponto.BackgroundColor3 = corPonto end

                    local txt = textoNick(p)
                    if d.nome.Text ~= txt then d.nome.Text = txt end
                end
            end
        end

        -- limpa quem saiu do jogo
        for p in pairs(nicks) do
            if p.Parent ~= Players then
                destruir(p)
            end
        end
    end

    local estavaLigado = false
    while true do
        task.wait(0.1)
        pcall(function()
            if NERO.ESP then
                estavaLigado = true
                atualizar()
            elseif estavaLigado then
                estavaLigado = false
                limparTudo()
            end
        end)
    end
end)

-- ==========================================================
-- MEMÓRIA DAS ANIMAÇÕES (NERO) - COLE NO FINAL DE TUDO
-- Mantém o pacote de Animações ativo mesmo com o toggle
-- "Animaçoes .v20" desligado, lembra ao renascer e também
-- ao executar o script de novo (salva em arquivo).
-- Não cria nenhuma variável fora do task.spawn.
-- ==========================================================
task.spawn(function()
    local ok, err = pcall(function()
        local Players = game:GetService("Players")
        local HttpService = game:GetService("HttpService")
        local lp = Players.LocalPlayer
        if not lp then return end

        local G = (getgenv and getgenv()) or _G

        -- se executar o script de novo, derruba a versão anterior da memória
        if G.NERO_ANIM_MEM_LIMPEZA then
            pcall(G.NERO_ANIM_MEM_LIMPEZA)
        end

        -- ===== CONFIG =====
        local ARQUIVO = "NERO_AnimMemoria.json"
        local PASTAS = {
            idle = true, pose = true, walk = true, run = true, jump = true,
            climb = true, fall = true, swim = true, swimidle = true
        }
        local LIMITE = 3            -- quantos IDs precisam ser diferentes do padrão pra contar como "pacote"
        local JANELA_SPAWN = 4      -- segundos depois de nascer em que mudanças são ignoradas (jogo mexendo)
        local INTERVALO_GUARDIAO = 1.5

        -- ===== ESTADO =====
        local pacote = nil          -- o que está memorizado: chave -> AnimationId
        local originais = nil       -- padrão do jogo: chave -> AnimationId
        local conexoes = {}         -- vigias do Animate atual
        local conexaoCharAdded = nil
        local conexaoChar = nil
        local nascimento = 0
        local ultimaMudanca = 0
        local ultimoDisabled = -100
        local avaliacaoId = 0
        local gerAplic = 0
        local vivo = true

        -- ===== AUXILIARES =====
        local function norm(v)
            v = tostring(v or "")
            return v:match("(%d+)%s*$") or v
        end

        local function copiar(t)
            local c = {}
            for k, v in pairs(t) do c[k] = v end
            return c
        end

        local function temItens(t)
            return t ~= nil and next(t) ~= nil
        end

        local function notificar(msg)
            pcall(function()
                if Notify then Notify(msg) end
            end)
        end

        -- ===== RECONHECIMENTO DE AVATAR (só funciona em R15) =====
        local function ehR15(char)
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            return hum ~= nil and hum.RigType == Enum.HumanoidRigType.R15
        end

        -- ===== SALVAR / LER (arquivo + memória da sessão) =====
        local function persistir()
            G.NERO_ANIM_MEM_PACOTE = pacote
            if not writefile then return end
            pcall(function()
                local dados = { v = 1 }
                if pacote then dados.pacote = pacote end
                writefile(ARQUIVO, HttpService:JSONEncode(dados))
            end)
        end

        local function carregar()
            local achado = nil
            if isfile and readfile then
                pcall(function()
                    if isfile(ARQUIVO) then
                        local dados = HttpService:JSONDecode(readfile(ARQUIVO))
                        if type(dados) == "table" and type(dados.pacote) == "table" then
                            achado = dados.pacote
                        end
                    end
                end)
            end
            if not achado and type(G.NERO_ANIM_MEM_PACOTE) == "table" then
                achado = G.NERO_ANIM_MEM_PACOTE
            end
            if not achado then return nil end
            local limpo = {}
            for k, v in pairs(achado) do
                if type(k) == "string" and type(v) == "string" then
                    limpo[k] = v
                end
            end
            if next(limpo) then return limpo end
            return nil
        end

        -- ===== LER / APLICAR O ANIMATE =====
        local function lerChaves(anim)
            local t = {}
            for nome in pairs(PASTAS) do
                local pasta = anim:FindFirstChild(nome)
                if pasta then
                    for _, a in ipairs(pasta:GetChildren()) do
                        if a:IsA("Animation") then
                            t[nome .. "/" .. a.Name] = a.AnimationId
                        end
                    end
                end
            end
            return t
        end

        local function contarDiferencas(atual, base)
            local n = 0
            for k, v in pairs(atual) do
                if base[k] ~= nil and norm(v) ~= norm(base[k]) then
                    n = n + 1
                end
            end
            return n
        end

        local function estaAplicado(anim)
            if not temItens(pacote) then return true end
            local atual = lerChaves(anim)
            for k, v in pairs(pacote) do
                if atual[k] ~= nil and norm(atual[k]) ~= norm(v) then
                    return false
                end
            end
            return true
        end

        local function aplicarMapa(anim, mapa)
            local mudou = false
            for chave, id in pairs(mapa) do
                local pastaNome, animNome = chave:match("^(.-)/(.+)$")
                if pastaNome then
                    local pasta = anim:FindFirstChild(pastaNome)
                    local a = pasta and pasta:FindFirstChild(animNome)
                    if a and a:IsA("Animation") and norm(a.AnimationId) ~= norm(id) then
                        a.AnimationId = id
                        mudou = true
                    end
                end
            end
            return mudou
        end

        -- mesmo truque do módulo: força o Humanoid a reavaliar a animação atual
        local function empurrar(char)
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if not hum or hum.Health <= 0 or hum.Sit then return end
            local estado = hum:GetState()
            if estado == Enum.HumanoidStateType.Dead or estado == Enum.HumanoidStateType.Seated then return end
            hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
            task.wait(0.02)
            if hum.Parent and hum.Health > 0 then
                hum:ChangeState(estado)
            end
        end

        -- aplica o pacote memorizado em 3 passadas (pra garantir, sem travar)
        local function reaplicar(char)
            gerAplic = gerAplic + 1
            local minha = gerAplic
            for i = 1, 3 do
                if i > 1 then task.wait(0.45) end
                if not vivo or minha ~= gerAplic or lp.Character ~= char or not temItens(pacote)
                    or not ehR15(char) then
                    return
                end
                local anim = char:FindFirstChild("Animate")
                if anim then
                    local mudou = false
                    pcall(function() mudou = aplicarMapa(anim, pacote) end)
                    if i == 2 or (i == 3 and mudou) then
                        pcall(empurrar, char)
                    end
                end
            end
        end

        -- apaga a memória (e opcionalmente volta pro padrão do jogo)
        local function limparMemoria(restaurar)
            pacote = nil
            persistir()
            if restaurar and originais and ehR15(lp.Character) then
                local char = lp.Character
                local anim = char and char:FindFirstChild("Animate")
                if anim then
                    pcall(function() aplicarMapa(anim, originais) end)
                    task.spawn(function() pcall(empurrar, char) end)
                end
            end
            notificar("Memória de animação apagada")
        end

        -- ===== DECIDE O QUE FAZER QUANDO O ANIMATE MUDA =====
        local function avaliar()
            if not vivo or not originais then return end
            local char = lp.Character
            local anim = char and char:FindFirstChild("Animate")
            if not anim or not ehR15(char) then return end
            if os.clock() - nascimento < JANELA_SPAWN then return end

            -- já está igual ao que foi memorizado: nada a fazer
            if temItens(pacote) and estaAplicado(anim) then return end

            local atual = lerChaves(anim)
            if contarDiferencas(atual, originais) >= LIMITE then
                -- você escolheu um pacote novo no módulo: memoriza
                pacote = copiar(atual)
                persistir()
                notificar("Animação memorizada")
            elseif temItens(pacote) then
                if os.clock() - ultimoDisabled < 3 then
                    -- você desligou pelo módulo (clicou de novo na mesma animação)
                    limparMemoria(false)
                else
                    -- o jogo resetou sozinho: devolve o pacote
                    task.spawn(reaplicar, char)
                end
            end
        end

        local function agendar()
            ultimaMudanca = os.clock()
            avaliacaoId = avaliacaoId + 1
            local meu = avaliacaoId
            task.delay(0.4, function()
                if meu ~= avaliacaoId then return end
                pcall(avaliar)
            end)
        end

        -- ===== VIGIAS DO ANIMATE =====
        local function limparVigias()
            for _, c in ipairs(conexoes) do
                pcall(function() c:Disconnect() end)
            end
            conexoes = {}
        end

        local function vigiarAnimacao(a)
            if a:IsA("Animation") then
                table.insert(conexoes, a:GetPropertyChangedSignal("AnimationId"):Connect(agendar))
            end
        end

        local function vigiarAnimate(anim)
            limparVigias()
            for _, d in ipairs(anim:GetDescendants()) do
                vigiarAnimacao(d)
            end
            table.insert(conexoes, anim.DescendantAdded:Connect(function(d)
                if d:IsA("Animation") then
                    vigiarAnimacao(d)
                    agendar()
                end
            end))
            table.insert(conexoes, anim:GetPropertyChangedSignal("Disabled"):Connect(function()
                if anim.Disabled then ultimoDisabled = os.clock() end
            end))
        end

        -- ===== PREPARA UM ANIMATE (personagem novo ou Animate trocado) =====
        local function prepararAnimate(char, anim, jaExistia)
            if jaExistia and type(G.NERO_ANIM_ORIG) == "table"
                and G.NERO_ANIM_ORIG.lugar == game.PlaceId
                and type(G.NERO_ANIM_ORIG.chaves) == "table" then
                -- reexecutou o script no mesmo jogo: o padrão guardado antes é o certo
                originais = copiar(G.NERO_ANIM_ORIG.chaves)
            else
                originais = lerChaves(anim)
                G.NERO_ANIM_ORIG = { lugar = game.PlaceId, chaves = copiar(originais) }
            end
            nascimento = jaExistia and (os.clock() - 100) or os.clock()
            vigiarAnimate(anim)
            if temItens(pacote) then
                task.spawn(reaplicar, char)
            end
        end

        local function aoNascer(char, jaExistia)
            if not vivo then return end

            -- avatar novo: solta as vigias do anterior antes de checar o tipo
            limparVigias()
            originais = nil
            if conexaoChar then
                pcall(function() conexaoChar:Disconnect() end)
                conexaoChar = nil
            end

            local hum = char:WaitForChild("Humanoid", 15)
            if not hum or not vivo or lp.Character ~= char then return end
            if not ehR15(char) then
                -- R6: bloqueia tudo, mas mantém o pacote salvo pra quando voltar ao R15
                notificar("Animação bloqueada: só funciona em R15")
                return
            end

            local anim = char:WaitForChild("Animate", 15)
            if not anim or not vivo or lp.Character ~= char then return end
            anim:WaitForChild("idle", 5)
            anim:WaitForChild("walk", 5)
            if not vivo or lp.Character ~= char then return end

            prepararAnimate(char, anim, jaExistia)

            -- se o jogo trocar o Animate no meio da vida, liga tudo de novo
            conexaoChar = char.ChildAdded:Connect(function(c)
                if c.Name == "Animate" and vivo and lp.Character == char then
                    task.spawn(function()
                        task.wait(0.2)
                        if vivo and lp.Character == char then
                            prepararAnimate(char, c, false)
                        end
                    end)
                end
            end)
        end

        -- ===== LIGA TUDO =====
        pacote = carregar()
        G.NERO_ANIM_MEM_PACOTE = pacote

        conexaoCharAdded = lp.CharacterAdded:Connect(function(char)
            task.spawn(aoNascer, char, false)
        end)

        if lp.Character then
            task.spawn(aoNascer, lp.Character, true)
        end

        if temItens(pacote) and ehR15(lp.Character) then
            notificar("Animação restaurada da memória")
        end

        -- guardião: se o jogo devolver o padrão sem você pedir, ele reaplica o pacote
        task.spawn(function()
            while vivo do
                task.wait(INTERVALO_GUARDIAO)
                if not vivo then break end
                pcall(function()
                    if not temItens(pacote) or not originais then return end
                    local char = lp.Character
                    local anim = char and char:FindFirstChild("Animate")
                    if not anim or anim.Disabled or not ehR15(char) then return end
                    if os.clock() - nascimento < JANELA_SPAWN then return end
                    if os.clock() - ultimaMudanca < 2.5 then return end
                    if os.clock() - ultimoDisabled < 3 then return end
                    if estaAplicado(anim) then return end
                    if contarDiferencas(lerChaves(anim), originais) < LIMITE then
                        reaplicar(char)
                    end
                end)
            end
        end)

        -- ===== LIMPEZA E COMANDO MANUAL =====
        G.NERO_ANIM_MEM_LIMPEZA = function()
            vivo = false
            limparVigias()
            if conexaoCharAdded then pcall(function() conexaoCharAdded:Disconnect() end) end
            if conexaoChar then pcall(function() conexaoChar:Disconnect() end) end
        end

        -- pra apagar a memória e voltar pro padrão do jogo: getgenv().NERO_ANIM_LIMPAR()
        G.NERO_ANIM_LIMPAR = function()
            limparMemoria(true)
        end
    end)

    if not ok then
        warn("[NERO Memória Animações] erro: " .. tostring(err))
    end
end)

-- ==========================================================
-- COORDENADOR CENTRAL (anti-bug entre módulos)
-- Cole ESSA PARTE PRIMEIRO, antes de qualquer módulo de física
-- (Fly, TRV, antifling, etc.) no script mãe.
--
-- O QUE ISSO RESOLVE:
-- Hoje cada módulo (TRV, antifling...) cria sua própria conexão
-- em RunService e mexe na física (CanCollide, Velocity, CFrame)
-- sem saber o que os outros estão fazendo no MESMO frame. Isso é
-- a causa mais comum de "andar devagar"/travando quando dois
-- módulos de física ficam ligados ao mesmo tempo - cada um corrige
-- o personagem baseado no frame anterior, e os dois ficam
-- empurrando em direções diferentes.
--
-- COMO FUNCIONA:
-- Em vez de cada módulo criar sua própria conexão, ele chama
-- Coordenador.registrar(nome, prioridade, funcao). O Coordenador
-- roda 1 conexão só (Heartbeat), chama cada módulo em ordem de
-- prioridade (menor número primeiro) e protege cada um com pcall -
-- um módulo quebrando não trava os outros nem o personagem.
--
-- Também existe um "estado compartilhado" (Estado, passado pra
-- cada função registrada) que qualquer módulo pode ler e escrever.
-- Ex.: o TRV marca Estado.chaoTravado = true/false e
-- Estado.alturaChaoTravado = <altura>: um antifling adaptado pra
-- ler isso pode escolher não competir com o chão travado, em vez
-- de forçar velocidade contra ele.
--
-- PRIORIDADE SUGERIDA (pode ajustar):
--   10 = travas de posição/chão (TRV)
--   50 = voo (Fly)
--   90 = correções de segurança por último (antifling), porque
--        ele deve corrigir o resultado final dos outros, não brigar
--        com eles no meio do caminho.
-- ==========================================================
do
    local RunService = game:GetService("RunService")
    local G = (getgenv and getgenv()) or _G

    -- se o script mãe for executado de novo, derruba o coordenador antigo
    if G.NERO_COORD_LIMPAR then
        pcall(G.NERO_COORD_LIMPAR)
    end

    local registrados = {}  -- {nome, prioridade, fn}
    local conn = nil

    -- estado compartilhado entre módulos (sobrevive a reexecução do script)
    G.NERO_ESTADO = (type(G.NERO_ESTADO) == "table") and G.NERO_ESTADO or {}
    local Estado = G.NERO_ESTADO

    local Coordenador = {}
    G.NERO_COORDENADOR = Coordenador

    -- registra uma função pra rodar todo frame, recebendo o Estado compartilhado.
    -- prioridade menor roda primeiro.
    function Coordenador.registrar(nome, prioridade, fn)
        for i = #registrados, 1, -1 do
            if registrados[i].nome == nome then
                table.remove(registrados, i) -- evita duplicar se o módulo recarregar
            end
        end
        table.insert(registrados, { nome = nome, prioridade = prioridade or 50, fn = fn })
        table.sort(registrados, function(a, b) return a.prioridade < b.prioridade end)
    end

    function Coordenador.remover(nome)
        for i = #registrados, 1, -1 do
            if registrados[i].nome == nome then
                table.remove(registrados, i)
            end
        end
    end

    local function rodarTudo()
        for _, item in ipairs(registrados) do
            local ok, err = pcall(item.fn, Estado)
            if not ok then
                warn("[Coordenador] erro no módulo '" .. item.nome .. "': " .. tostring(err))
            end
        end
    end

    conn = RunService.Heartbeat:Connect(rodarTudo)

    -- comando manual pra ver o que está registrado agora (debug)
    G.NERO_COORD_DEBUG = function()
        for _, item in ipairs(registrados) do
            print("[Coordenador] registrado: " .. item.nome .. " (prioridade " .. item.prioridade .. ")")
        end
    end

    G.NERO_COORD_LIMPAR = function()
        if conn then conn:Disconnect() end
        registrados = {}
    end
end


-- ==========================================================
-- NERO: ANIMAÇÕES DO ANTIGO DENTRO DA ROLETA (com foto)
-- Cole ESTE bloco no FINAL de tudo, abaixo do script mãe.
-- Ele só grava as animações em 7yd7/CustomAnimations.json,
-- que é o arquivo que a própria roleta já lê ao ligar.
-- ==========================================================
task.spawn(function()
    ----------------------- CONFIG ---------------------------
    -- true = inclui também Sporty, Scientist, Explorer, Builder, Catwalk,
    -- Dragon e Gentleman (os IDs parecem inventados e devem falhar)
    local INCLUIR_SUSPEITAS = false
    ----------------------------------------------------------

    -- {nome, ID do pacote (foto), idle1, idle2, walk, run, jump, climb, fall, swim, swimidle}
    local LISTA = {
        -- com foto do pacote
        {"Stylish", 83, "616136790", "616138447", "616146177", "616140816", "616139451", "616133594", "616134815", "616143378", "616144772"},
        {"Zombie", 80, "616158929", "616160636", "616168032", "616163682", "616161997", "616156119", "616157476", "616165109", "616166655"},
        {"Robot", 82, "616088211", "616089559", "616095330", "616091570", "616090535", "616086039", "616087089", "616092998", "616094091"},
        {"Toy", 43, "782841498", "782845736", "782843345", "782842708", "782847020", "782843869", "782846423", "782844582", "782845186"},
        {"Cartoony", 56, "742637544", "742638445", "742640026", "742638842", "742637942", "742636889", "742637151", "742639220", "742639812"},
        {"Superhero", 81, "616111295", "616113536", "616122287", "616117076", "616115533", "616104706", "616108001", "616119360", "616120861"},
        {"Mage", 63, "707742142", "707855907", "707897309", "707861613", "707853694", "707826056", "707829716", "707876443", "707894699"},
        {"Levitation", 79, "616006778", "616008087", "616013216", "616010382", "616008936", "616003713", "616005863", "616011509", "616012453"},
        {"Vampire", 33, "1083445855", "1083450166", "1083473930", "1083462077", "1083455352", "1083439238", "1083443587", "1083464683", "1083467779"},
        {"Elder", 48, "845397899", "845400520", "845403856", "845386501", "845398858", "845392038", "845396048", "845401742", "845403127"},
        {"Werewolf", 32, "1083195517", "1083214717", "1083178339", "1083216690", "1083218792", "1083182000", "1083189019", "1083222527", "1083225406"},
        {"Knight", 68, "657595757", "657568135", "657552124", "657564596", "658409194", "658360781", "657600338", "657560551", "657557095"},
        {"Bold", 331856, "16738333868", "16738334710", "16738340646", "16738337225", "16738336650", "16738332169", "16738333171", "16738339158", "16738339817"},
        {"Astronaut", 34, "891621366", "891633237", "891667138", "891636393", "891627522", "891609353", "891617961", "891639666", "891663592"},
        {"Bubbly", 39, "910004836", "910009958", "910034870", "910025107", "910016857", "909997997", "910001910", "910028158", "910030921"},
        {"Pirate", 55, "750781874", "750782770", "750785693", "750783738", "750782230", "750779899", "750780242", "750784579", "750785176"},
        {"Rthro", 356, "2510196951", "2510197257", "2510202577", "2510198475", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {"Ninja", 75, "656117400", "656118341", "656121766", "656118852", "656117878", "656114359", "656115606", "656119721", "656121397"},
        {"Oldschool", 667, "5319828216", "5319831086", "5319847204", "5319844329", "5319841935", "5319816685", "5319839762", "5319850266", "5319852613"},
        {"No Boundaries", 455003, "18747067405", "18747063918", "18747074203", "18747070484", "18747069148", "18747060903", "18747062535", "18747073181", "18747071682"},
        {"NFL Animation", 932296, "92080889861410", "74451233229259", "110358958299415", "117333533048078", "119846112151352", "134630013742019", "129773241321032", "132697394189921", "79090109939093"},
        {"Adidas Aura", 4294795, "110211186840347", "114191137265065", "83842218823011", "118320322718866", "109996626521204", "97824616490448", "95603166884636", "134530128383903", "94922130551805"},
        {"Adidas Sports", 427999, "18537376492", "18537371272", "18537392113", "18537384940", "18537380791", "18537363391", "18537367238", "18537389531", "18537387180"},
        {"Adidas Community", 2623795, "122257458498464", "102357151005774", "122150855457006", "82598234841035", "75290611992385", "88763136693023", "98600215928904", "133308483266208", "109346520324160"},
        {"Wickled Popular", 1189398, "118832222982049", "76049494037641", "92072849924640", "72301599441680", "104325245285198", "131326830509784", "121152442762481", "99384245425157", "113199415118199"},
        {"Catwalk Glam", 1601900, "133806214992291", "94970088341563", "109168724482748", "81024476153754", "116936326516985", "119377220967554", "92294537340807", "134591743181628", "98854111361360"},
        {"Udzal", 495, "3303162274", "3303162549", "3303162967", "3236836670", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {"Oinan Thickhoof", 501, "657595757", "657568135", "2510202577", "3236836670", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {'Wicked "Dancing Through Life"', 4128695, "92849173543269", "132238900951109", "73718308412641", "135515454877967", "78508480717326", "129447497744818", "78147885297412", "110657013921774", "129183123083281"},
        {"Unboxed", 4164795, "98281136301627", "138183121662404", "90478085024465", "134824450619865", "121454505477205", "121145883950231", "94788218468396", "105962919001086", "129126268464847"},
        -- repetem os movimentos de outro pacote (mesma foto dele)
        {"Ghost", 79, "616006778", "616008087", "616013216", "616013216", "616008936", "0", "616005863", "616011509", "616012453"},
        {"Parkour", 79, "616006778", "616008087", "616013216", "616010382", "616008936", "616003713", "616005863", "616011509", "616012453"},
        {"Alien", 82, "616088211", "616089559", "616095330", "616091570", "616090535", "616086039", "616087089", "616092998", "616094091"},
        {"Ninja Run", 75, "656117400", "656118341", "656121766", "656118852", "656117878", "656114359", "656115606", "656119721", "656121397"},
        {"Witch", 63, "707742142", "707855907", "707897309", "707861613", "707853694", "707826056", "707829716", "707876443", "707894699"},
        {"Cyborg", 81, "616111295", "616113536", "616122287", "616117076", "616115533", "616104706", "616108001", "616119360", "616120861"},
        -- sem foto conhecida (0 = mostra o seu avatar)
        {"Realistic", 0, "17172918855", "17173014241", "11600249883", "11600211410", "11600210487", "11600205519", "11600206437", "11600212676", "11600213505"},
        {"Princess", 0, "941003647", "941013098", "941028902", "941015281", "941008832", "940996062", "941000007", "941018893", "941025398"},
        {"Confident", 0, "1069977950", "1069987858", "1070017263", "1070001516", "1069984524", "1069946257", "1069973677", "1070009914", "1070012133"},
        {"Popstar", 0, "1212900985", "1150842221", "1212980338", "1212980348", "1212954642", "1213044953", "1212900995", "1212852603", "1070012133"},
        {"Patrol", 0, "1149612882", "1150842221", "1151231493", "1150967949", "1150944216", "1148811837", "1148863382", "1151204998", "1151221899"},
        {"Sneaky", 0, "1132473842", "1132477671", "1132510133", "1132494274", "1132489853", "1132461372", "1132469004", "1132500520", "1132506407"},
        {"Cowboy", 0, "1014390418", "1014398616", "1014421541", "1014401683", "1014394726", "1014380606", "1014384571", "1014406523", "1014411816"},
        {"Ghost 2", 0, "1151221899", "1151221899", "1151221899", "1151221899", "1151221899", "0", "1151221899", "16738339158", "1151221899"},
        {"Mr. Toilet", 0, "4417977954", "4417978624", "2510202577", "4417979645", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {"Borock", 0, "3293641938", "3293642554", "2510202577", "3236836670", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {"Blocky Mech", 0, "4417977954", "4417978624", "2510202577", "4417979645", "2510197830", "2510192778", "2510195892", "2510199791", "2510201162"},
        {"Stylized Female", 0, "4708191566", "4708192150", "4708193840", "4708192705", "4708188025", "4708184253", "4708186162", "4708189360", "4708190607"},
        {"R15", 0, "4211217646", "4211218409", "4211223236", "4211220381", "4211219390", "4211214992", "4211216152", "4211221314", "4374694239"},
        {"Mocap", 0, "913367814", "913373430", "913402848", "913376220", "913370268", "913362637", "913365531", "913384386", "913389285"},
    }

    local SUSPEITAS = {
        {"Sporty", 0, "3337994105", "3337994106", "3337994108", "3337994109", "3337994110", "3337994111", "3337994112", "3337994113", "3337994114"},
        {"Scientist", 0, "3338097973", "3338097974", "3338097976", "3338097977", "3338097978", "3338097979", "3338097980", "3338097981", "3338097982"},
        {"Explorer", 0, "3338066331", "3338066332", "3338066334", "3338066335", "3338066336", "3338066337", "3338066338", "3338066339", "3338066340"},
        {"Builder", 0, "3338055167", "3338055168", "3338055170", "3338055171", "3338055172", "3338055173", "3338055174", "3338055175", "3338055176"},
        {"Catwalk", 0, "3334424322", "3334424323", "3334424325", "3334424326", "3334424327", "3334424328", "3334424329", "3334424330", "3334424331"},
        {"Dragon", 0, "3337966527", "3337966528", "3337966530", "3337966531", "3337966532", "3337966533", "3337966534", "3337966535", "3337966536"},
        {"Gentleman", 0, "3334424322", "3334424323", "3334424325", "3334424326", "3334424327", "3334424328", "3334424329", "3334424330", "3334424331"},
    }

    if not (writefile and readfile and isfile and isfolder and makefolder) then
        warn("[NERO] Este executor não salva arquivos; as animações antigas não entraram.")
        return
    end

    local Http = game:GetService("HttpService")
    local eu = game:GetService("Players").LocalPlayer
    local FOTO_AVATAR = "rbxthumb://type=Avatar&id=" .. tostring(eu.UserId) .. "&w=420&h=420"
    local ARQUIVO = "7yd7/CustomAnimations.json"

    local ok, erro = pcall(function()
        if not isfolder("7yd7") then makefolder("7yd7") end

        local dados = {}
        if isfile(ARQUIVO) then
            local texto = readfile(ARQUIVO)
            local leu, r = pcall(function() return Http:JSONDecode(texto) end)
            if leu and type(r) == "table" then
                dados = r
            else
                writefile(ARQUIVO .. ".bak", texto) -- guarda cópia do arquivo com defeito
            end
        end
        local sets = type(dados.Sets) == "table" and dados.Sets or {}

        -- só mexe no que este script criou (não apaga os seus sets)
        local function livre(nome)
            local s = sets[nome]
            return s == nil or (type(s) == "table" and type(s.__meta) == "table" and s.__meta.NeroAntigo == true)
        end

        local nossos = {}
        local function adicionar(a)
            local nome = a[1]
            if not livre(nome) then return end
            local foto = FOTO_AVATAR
            if a[2] > 0 then
                foto = "rbxthumb://type=BundleThumbnail&id=" .. tostring(a[2]) .. "&w=420&h=420"
            end
            sets[nome] = {
                idle     = { Animation1 = a[3], Animation2 = a[4] },
                walk     = { WalkAnim = a[5] },
                run      = { RunAnim = a[6] },
                jump     = { JumpAnim = a[7] },
                climb    = { ClimbAnim = a[8] },
                fall     = { FallAnim = a[9] },
                swim     = { Swim = a[10] },
                swimidle = { SwimIdle = a[11] },
                __meta   = { IconImage = foto, IconColor = {255, 255, 255}, NeroAntigo = true },
            }
            table.insert(nossos, nome)
        end

        for _, a in ipairs(LISTA) do adicionar(a) end
        for _, a in ipairs(SUSPEITAS) do
            if INCLUIR_SUSPEITAS then
                adicionar(a)
            elseif livre(a[1]) then
                sets[a[1]] = nil
            end
        end

        -- a roleta lê a ordem de trás para frente, por isso grava invertido
        local ordem, visto = { "Default" }, { Default = true }
        for i = #nossos, 1, -1 do
            table.insert(ordem, nossos[i])
            visto[nossos[i]] = true
        end
        for _, nome in ipairs(type(dados.Order) == "table" and dados.Order or {}) do
            if sets[nome] and not visto[nome] then
                table.insert(ordem, nome)
                visto[nome] = true
            end
        end

        writefile(ARQUIVO, Http:JSONEncode({
            Sets = sets,
            Order = ordem,
            Selected = dados.Selected or "Default",
        }))
        print("[NERO] " .. #nossos .. " animações antigas adicionadas na roleta.")
    end)

    if not ok then warn("[NERO] erro ao adicionar animações: " .. tostring(erro)) end
end)
-- ==========================================================
-- NERO: CORREÇÃO DA ROLETA (lista de animações sumindo)
-- Cole no FINAL de tudo (abaixo do bloco das animações antigas).
-- A roleta apaga a lista e baixa de novo toda hora; se o download
-- falha, sobram poucas. Este bloco guarda a lista completa.
-- ==========================================================
task.spawn(function()
    local ARQUIVO = "7yd7/ListaAnimacoes.json"
    local Http = game:GetService("HttpService")

    local pegarUpvalues = (debug and debug.getupvalues) or getupvalues
    if not pegarUpvalues then
        warn("[NERO] Este executor não permite a correção (falta getupvalues).")
        return
    end

    local guardadas, jaTem = {}, {}

    local function guardar(lista)
        local novas = 0
        for _, a in ipairs(lista) do
            local id = tonumber(a.id)
            if id and id > 0 and not jaTem[id] then
                jaTem[id] = true
                table.insert(guardadas, a)
                novas = novas + 1
            end
        end
        return novas
    end

    -- lista salva de outra vez que você jogou
    pcall(function()
        if isfile(ARQUIVO) then
            guardar(Http:JSONDecode(readfile(ARQUIVO)))
        end
    end)

    local function salvar()
        pcall(function()
            if not isfolder("7yd7") then makefolder("7yd7") end
            writefile(ARQUIVO, Http:JSONEncode(guardadas))
        end)
    end

    -- acha a "memória" interna da roleta
    local function acharState(fn)
        local ok, valores = pcall(pegarUpvalues, fn)
        if not ok then return nil end
        for _, v in pairs(valores) do
            if type(v) == "table" and rawget(v, "originalAnimationsData") and rawget(v, "favoriteAnimationsFileName") then
                return v
            end
        end
        return nil
    end

    -- se a lista da roleta encolheu, coloca a completa de volta
    local function completar(S)
        local atual = S.originalAnimationsData
        if #guardadas == 0 or type(atual) ~= "table" then return false end

        local online, lista = 0, {}
        for _, a in ipairs(atual) do
            if (tonumber(a.id) or 0) > 0 then
                online = online + 1
            else
                table.insert(lista, a) -- animações antigas / suas
            end
        end
        if online >= #guardadas then return false end

        for _, a in ipairs(guardadas) do table.insert(lista, a) end
        S.animationsData = lista
        S.originalAnimationsData = lista
        if (S.animationSearchTerm or "") == "" then
            S.filteredAnimations = lista
        end
        S.animationCacheVersion = (S.animationCacheVersion or 0) + 1
        return true
    end

    local S, minhaFuncao, ultimaLista
    local tentativas, ultimaTentativa = 0, 0

    while true do
        task.wait(0.5)
        local ok, erro = pcall(function()
            if not _G.EmotesGUIRunning then return end

            -- roleta ligou (ou religou): intercepta o recarregamento
            local fn = fetchAllAnimations
            if type(fn) == "function" and fn ~= minhaFuncao then
                local achado = acharState(fn)
                if achado then
                    S, ultimaLista = achado, nil
                    minhaFuncao = function(...)
                        fn(...)
                        completar(achado)
                    end
                    fetchAllAnimations = minhaFuncao
                    tentativas, ultimaTentativa = 0, os.clock()
                end
            end
            if not S then return end

            if S.originalAnimationsData ~= ultimaLista then
                ultimaLista = S.originalAnimationsData
                if guardar(ultimaLista) > 0 then
                    salvar()
                    print("[NERO] lista guardada: " .. #guardadas .. " animações")
                end
                if completar(S) then
                    ultimaLista = S.originalAnimationsData
                    if S.currentMode == "animation" and not S.isLoading then
                        searchAnimations(S.animationSearchTerm or "")
                    end
                end
            end

            -- ainda não veio a lista grande: tenta baixar de novo (até 5 vezes)
            if #guardadas < 1000 and tentativas < 5 and os.clock() - ultimaTentativa > 20 then
                tentativas, ultimaTentativa = tentativas + 1, os.clock()
                fetchAllAnimations()
            end
        end)
        if not ok then warn("[NERO] correção: " .. tostring(erro)) end
    end
end)
-- ==========================================================
-- MÓDULO: TEMAS (fotos em pixel no fundo da GUI mãe)
-- Cola esse bloco no FINAL do script mãe, DEPOIS do módulo de paletas.
-- Ele cria 7 toggles novos na aba PALETAS, abaixo das cores.
-- Os temas são desenhados por código (sem imagem de fora) e usam as
-- cores da paleta que estiver ativa. Escolher tema não muda a cor.
-- Tocar no tema ativo desliga ele. A escolha fica salva.
-- ==========================================================
task.spawn(function()
    task.wait(0.8)

    -- >>> AJUSTES: mexa só aqui <<<
    local NOME_ABA  = "PALETAS"        -- nome da aba do módulo de paletas
    local ARQUIVO   = "NERO_tema.txt"  -- onde lembra o tema (precisa de writefile)
    local LARGURA   = 280              -- pixels da foto (maior = mais nítida e mais pesada)
    local OPACIDADE = 0.1              -- 0 = foto forte, 1 = invisível

    local AssetService = game:GetService("AssetService")
    local TweenService = game:GetService("TweenService")

    local sqrt, abs, sin, cos, atan2 = math.sqrt, math.abs, math.sin, math.cos, math.atan2
    local floor, max, min, exp, pi = math.floor, math.max, math.min, math.exp, math.pi

    -- ==================== MATEMÁTICA BASE ====================
    local function hash(x, y)
        local n = sin(x * 127.1 + y * 311.7) * 43758.5453
        return n - floor(n)
    end

    local function suave(a, b, x)
        local t = (x - a) / (b - a)
        if t < 0 then t = 0 elseif t > 1 then t = 1 end
        return t * t * (3 - 2 * t)
    end

    local function ruido(x, y)
        local ix, iy = floor(x), floor(y)
        local fx, fy = x - ix, y - iy
        local a, b = hash(ix, iy), hash(ix + 1, iy)
        local c, d = hash(ix, iy + 1), hash(ix + 1, iy + 1)
        local ux, uy = fx * fx * (3 - 2 * fx), fy * fy * (3 - 2 * fy)
        return a + (b - a) * ux + (c - a) * uy + (a - b - c + d) * ux * uy
    end

    local function fbm(x, y)
        return ruido(x, y) * 0.5 + ruido(x * 2.1, y * 2.1) * 0.25 + ruido(x * 4.3, y * 4.3) * 0.125
    end

    local function distSeg(px, py, ax, ay, bx, by)
        local dx, dy = bx - ax, by - ay
        local t = ((px - ax) * dx + (py - ay) * dy) / (dx * dx + dy * dy)
        if t < 0 then t = 0 elseif t > 1 then t = 1 end
        local qx, qy = ax + dx * t, ay + dy * t
        return sqrt((px - qx) * (px - qx) + (py - qy) * (py - qy))
    end

    -- ==================== AS CENAS ====================
    -- Cada cena recebe (aspecto, tamanho de 1 pixel) e devolve uma função f(x, y)
    -- que dá o brilho de 0 a 1. x vai de 0 a aspecto, y vai de 0 a 1.

    -- ---------- 1) RELÓGIOS ----------
    local function cenaRelogios(asp, px)
        local lista = {
            {0.02, 0.05, 0.40}, {0.42, -0.03, 0.14}, {0.97, 0.68, 0.37}, {0.80, 0.56, 0.08},
            {0.57, 0.88, 0.17}, {0.09, 1.05, 0.23}, {0.93, 1.06, 0.13},
        }
        local n = #lista
        local cx, cy, rr, th, a1, a2 = {}, {}, {}, {}, {}, {}
        for i = 1, n do
            cx[i] = lista[i][1] * asp
            cy[i] = lista[i][2]
            rr[i] = lista[i][3]
            th[i] = max(lista[i][3] * 0.022, px * 0.9)
            a1[i] = i * 2.3
            a2[i] = i * 5.1 + 1
        end

        return function(x, y)
            local out = 0
            for i = 1, n do
                local R = rr[i]
                local dx, dy = x - cx[i], y - cy[i]
                local d2 = dx * dx + dy * dy
                local lim = R * 1.08
                if d2 < lim * lim then
                    local d = sqrt(d2)
                    local rel = d / R
                    local t = th[i]
                    local ang = atan2(dy, dx)
                    local v = 0
                    if rel < 1 then v = 0.05 end
                    if abs(rel - 1) * R < t * 1.4 then v = 0.85 end
                    if abs(rel - 0.94) * R < t * 0.6 then v = max(v, 0.5) end
                    if rel > 0.82 and rel < 0.9 then
                        local k = ang / (2 * pi) * 60
                        if abs(k - floor(k + 0.5)) < 0.14 then v = max(v, 0.55) end
                    end
                    if rel > 0.56 and rel < 0.78 then
                        local k = ang / (2 * pi) * 12
                        if abs(k - floor(k + 0.5)) < 0.085 + (0.78 - rel) * 0.15 then
                            v = max(v, 0.75)
                        end
                    end
                    if abs(rel - 0.5) * R < t * 0.8 then v = max(v, 0.4) end
                    local h1 = distSeg(x, y, cx[i], cy[i],
                        cx[i] + cos(a1[i]) * R * 0.4, cy[i] + sin(a1[i]) * R * 0.4)
                    local h2 = distSeg(x, y, cx[i], cy[i],
                        cx[i] + cos(a2[i]) * R * 0.6, cy[i] + sin(a2[i]) * R * 0.6)
                    if h1 < t * 1.2 or h2 < t * 0.8 then v = max(v, 0.8) end
                    if d < R * 0.035 then v = max(v, 0.8) end
                    if v > 0.3 then
                        v = v * (0.6 + 0.4 * hash(floor(x * 130), floor(y * 130)))
                    end
                    if v > out then out = v end
                end
            end
            if hash(floor(x * 220) + 7, floor(y * 220) + 3) > 0.9985 then
                out = max(out, 0.5)
            end
            return min(1, out * 0.95)
        end
    end

    -- ---------- 2) ARAME FARPADO ----------
    local function cenaArame(asp, px)
        -- x1, y1, x2, y2, brilho, espessura, maciez, deslocamento da farpa, tem farpa
        local def = {
            {0.04, -0.05, 0.72, 1.05, 0.58, 0.0065, 0.0, 0.00, true},
            {-0.05, 0.20, 1.05, 0.46, 0.55, 0.0060, 0.0, 0.03, true},
            {-0.05, 0.80, 0.95, -0.05, 0.50, 0.0060, 0.0, 0.05, true},
            {0.25, 1.05, 1.05, 0.28, 0.54, 0.0065, 0.0, 0.02, true},
            {-0.05, 0.52, 1.05, 0.66, 0.26, 0.012, 0.7, 0.00, false},
            {0.58, -0.05, 0.18, 1.05, 0.24, 0.014, 0.8, 0.04, false},
            {-0.05, 0.60, 1.05, 0.70, 0.42, 0.0045, 0.0, 0.00, true},
            {0.12, 1.05, 0.62, 0.20, 0.40, 0.0045, 0.0, 0.00, true},
            {0.80, -0.05, 0.45, 0.90, 0.38, 0.0045, 0.0, 0.00, true},
        }
        local W = {}
        for i, d in ipairs(def) do
            local ax, ay = d[1] * asp, d[2]
            local dxl, dyl = (d[3] - d[1]) * asp, d[4] - d[2]
            local len = sqrt(dxl * dxl + dyl * dyl)
            local th = max(d[6], px * 0.8)
            W[i] = {
                ax = ax, ay = ay, ux = dxl / len, uy = dyl / len,
                amp = d[5], th = th, sf = d[7], off = d[8], barb = d[9],
                fase = (i - 1) * 1.7, lim = 0.03 + th * 4,
            }
        end
        local n = #W

        return function(x, y)
            local gx, gy = x - asp * 0.48, y - 0.58
            local v = 0.04 + 0.15 * (1 - suave(0, 0.42, sqrt(gx * gx + gy * gy)))
            for i = 1, n do
                local w = W[i]
                local rx, ry = x - w.ax, y - w.ay
                local p = -rx * w.uy + ry * w.ux
                local ap = abs(p)
                if ap < w.lim then
                    local s = rx * w.ux + ry * w.uy
                    local tw = sin(s * 85 + w.fase) * w.th * 0.9
                    local dd = min(abs(p - tw), abs(p + tw))
                    local i1 = w.amp * (1 - suave(w.th * 0.55, w.th * (1.25 + w.sf * 3), dd))
                    if w.barb then
                        local sl = ((s + w.off) % 0.12) - 0.06
                        if abs(sl) < 0.022 and ap < 0.026 then
                            local bd = min(abs(p - sl), abs(p + sl)) * 0.7071
                            local ib = w.amp * 0.9 * (1 - suave(w.th * 0.5, w.th * (1.1 + w.sf * 3), bd))
                            if ib > i1 then i1 = ib end
                        end
                    end
                    if i1 > v then v = i1 end
                end
            end
            return v
        end
    end

    -- ---------- 3) CORRENTES + BORBOLETA ----------
    local function cenaCorrentes(asp, px)
        -- cx, cy, ângulo, curvatura, tamanho do elo, meia largura, força, maciez
        local def = {
            {0.80, 0.55, 1.62, -0.9, 0.085, 0.024, 0.95, 0.0},
            {0.30, 0.45, 0.35, 0.8, 0.040, 0.011, 0.90, 0.0},
            {0.55, 0.62, -0.30, 0.5, 0.038, 0.010, 0.85, 0.0},
            {0.10, 0.80, -0.9, 0.9, 0.040, 0.010, 0.85, 0.0},
            {0.35, 0.55, 0.62, 0.3, 0.20, 0.07, 0.80, 0.9},
            {0.62, 0.40, -0.15, 0.4, 0.07, 0.020, 0.30, 0.7},
            {0.55, 0.82, 0.10, -0.5, 0.06, 0.016, 0.28, 0.8},
        }
        local K = {}
        for i, d in ipairs(def) do
            local b = d[6]
            local t = max(0.35 * b, px * 1.1)
            local ri = max(0.1, 1 - t / b)
            K[i] = {
                cx = d[1] * asp, cy = d[2], ca = cos(d[3]), sa = sin(d[3]), k = d[4],
                L = d[5], b = b, amp = d[7], sf = d[8],
                e0 = ri * ri, tb = max(b * 0.30, px * 0.8),
            }
        end
        local n = #K
        local bs = max(0.04, px * 3)
        local bx, by = 0.74 * asp, 0.13
        local cb, sb = cos(0.4), sin(0.4)

        local function elo(sl, p, c, i)
            local w = c.sf * 0.4 + 0.06
            if i % 2 == 0 then
                local q = sl / (c.L * 0.78)
                local r = p / c.b
                local e = q * q + r * r
                return suave(c.e0 - w, c.e0 + w, e) * (1 - suave(1 - w, 1 + w, e))
            else
                local lim = c.L * 0.62
                local h1 = 1 - suave(lim * (1 - w), lim * (1 + w), abs(sl))
                local h2 = 1 - suave(c.tb * (1 - w), c.tb * (1 + w), abs(p))
                return h1 * h2
            end
        end

        local function elipse(ux, uy, cx, cy, rx, ry, rot)
            local c, s = cos(rot), sin(rot)
            local qx, qy = ux - cx, uy - cy
            local u = qx * c + qy * s
            local w = -qx * s + qy * c
            return (u / rx) * (u / rx) + (w / ry) * (w / ry)
        end

        return function(x, y)
            local fundo = 0.02 + 0.34 * suave(0.10, 1.0, y)
            local cad = 0
            for ci = 1, n do
                local c = K[ci]
                local dx, dy = x - c.cx, y - c.cy
                local X = dx * c.ca + dy * c.sa
                local Y = -dx * c.sa + dy * c.ca
                local p = (Y - c.k * X * X) / sqrt(1 + 4 * c.k * c.k * X * X)
                if abs(p) < c.b * 2.4 + c.sf * c.b * 1.5 then
                    local i0 = floor(X / c.L)
                    local best = 0
                    for i = i0 - 1, i0 + 1 do
                        local sl = X - (i + 0.5) * c.L
                        local e = elo(sl, p, c, i)
                        if e > best then best = e end
                    end
                    best = best * c.amp
                    if best > cad then cad = best end
                end
            end
            local v = fundo * (1 - cad)

            -- estrelinhas no alto
            if y < 0.45 and hash(floor(x * 300), floor(y * 300)) > 0.9988 then
                v = max(v, 0.8)
            end

            -- borboleta
            local dx, dy = (x - bx) / bs, (y - by) / bs
            if dx * dx + dy * dy < 4 then
                local rx, ry = dx * cb - dy * sb, dx * sb + dy * cb
                local ax = abs(rx)
                local e1 = elipse(ax, ry, 0.62, -0.38, 0.72, 0.52, -0.45)
                local e2 = elipse(ax, ry, 0.45, 0.35, 0.42, 0.34, 0.35)
                local asa = (1 - suave(0.85, 1.0, e1)) + (1 - suave(0.85, 1.0, e2))
                if asa > 1 then asa = 1 end
                if ax < 0.07 and abs(ry) < 0.7 then asa = 1 end
                if asa > v then v = asa end
            end
            return v
        end
    end

    -- ---------- 4) GALÁXIA ----------
    local function cenaGalaxia(asp, px)
        local R = max(0.07, px * 4)
        local mx, my = 0.82 * asp, 0.2
        local sg = max(px * 1.1, 0.004)
        local cs = 0.09

        return function(x, y)
            local u = x / asp
            local d = y - (0.85 - u * 0.62)
            local banda = exp(-(d * 3.4) * (d * 3.4))
            local n = fbm(x * 4.2 + 3, y * 4.2)
            local v = 0.03 + banda * (0.10 + 0.32 * n)
            v = v * (1 - 0.35 * suave(0.55, 0.8, fbm(x * 7, y * 7 + 9)))

            -- estrelas pequenas
            local gx, gy = floor(x * 320), floor(y * 320)
            if hash(gx, gy) > 0.9965 then
                v = max(v, 0.35 + 0.65 * hash(gx + 5, gy + 9))
            end

            -- estrelas grandes com brilho
            local cx, cy = floor(x / cs), floor(y / cs)
            if hash(cx * 3 + 1, cy * 7 + 2) > 0.78 then
                local sx = (cx + 0.2 + 0.6 * hash(cx, cy + 11)) * cs
                local sy = (cy + 0.2 + 0.6 * hash(cx + 4, cy)) * cs
                local dd = sqrt((x - sx) * (x - sx) + (y - sy) * (y - sy))
                local est = 0.9 * exp(-(dd * dd) / (sg * sg))
                if min(abs(x - sx), abs(y - sy)) < px * 0.6 and dd < sg * 5 then
                    est = max(est, 0.5 * (1 - dd / (sg * 5)))
                end
                v = max(v, est)
            end

            -- lua crescente
            local d1 = sqrt((x - mx) * (x - mx) + (y - my) * (y - my))
            local ox, oy = x - mx - R * 0.38, y - my + R * 0.15
            local d2 = sqrt(ox * ox + oy * oy)
            local m = (1 - suave(R - px, R + px, d1)) * suave(R * 0.9 - px, R * 0.9 + px, d2)
            v = max(v, 0.9 * m) + 0.12 * exp(-(d1 / (R * 2.5)) * (d1 / (R * 2.5)))
            return min(1, v)
        end
    end

    -- ---------- 5) CIDADE NOTURNA ----------
    local function cenaCidade(asp, px)
        local mx, my, mr = asp * 0.22, 0.2, max(0.05, px * 4)
        local ch = max(0.028, px * 3)

        return function(x, y)
            local ceu = 0.05 + 0.22 * suave(0.2, 1.0, y)
            local md = sqrt((x - mx) * (x - mx) + (y - my) * (y - my))
            local v = ceu + 0.10 * exp(-(md / (mr * 3)) * (md / (mr * 3)))
            v = max(v, 0.75 * (1 - suave(mr - px, mr + px, md)))

            for cam = 1, 2 do
                local wcol = (cam == 1) and 0.055 or 0.075
                local c = floor(x / wcol)
                local alt
                if cam == 1 then
                    alt = 0.30 + 0.34 * hash(c, 3)
                else
                    alt = 0.14 + 0.32 * hash(c, 17)
                end
                local topo = 1 - alt
                if y > topo then
                    local corpo = (cam == 1) and 0.07 or 0.012
                    local row = floor((y - topo) / ch)
                    local fx = (x / wcol) % 1
                    local fy = ((y - topo) / ch) % 1
                    v = corpo
                    if fx > 0.22 and fx < 0.78 and fy > 0.25 and fy < 0.75
                        and hash(c * 13 + row, row * 5 + c) > 0.6 then
                        if cam == 1 then
                            v = 0.40
                        else
                            v = 0.55 + 0.35 * hash(row, c)
                        end
                    end
                end
            end
            return v
        end
    end

    -- ---------- 6) MONTANHAS COM NÉVOA ----------
    local function cenaMontanhas(asp, px)
        local cam = {
            {0.52, 0.10, 2.2, 0.25, 0.27},
            {0.63, 0.12, 3.0, 1.30, 0.19},
            {0.75, 0.13, 3.8, 2.70, 0.11},
            {0.88, 0.10, 5.0, 4.10, 0.04},
        }
        local mr = max(0.06, px * 4)
        local mx, my = asp * 0.74, 0.24

        return function(x, y)
            local ceu = 0.06 + 0.26 * suave(0.0, 0.75, y)
            local md = sqrt((x - mx) * (x - mx) + (y - my) * (y - my))
            local v = ceu + 0.18 * exp(-(md / (mr * 3.2)) * (md / (mr * 3.2)))
            v = max(v, 0.9 * (1 - suave(mr - px, mr + px, md)))
            for k = 1, 4 do
                local c = cam[k]
                local rid = c[1] - c[2] * (0.5 * sin(x * c[3] + c[4])
                    + 0.3 * sin(x * c[3] * 2.3 + c[4] * 1.7)
                    + 0.4 * ruido(x * c[3] * 1.5 + k * 9, k * 3.1))
                if y > rid then
                    v = c[5] + 0.10 * (1 - suave(rid, rid + 0.22, y))
                end
            end
            return v
        end
    end

    -- ---------- 7) CHUVA DIGITAL ----------
    local function cenaDigital(asp, px)
        local wc = max(0.016, px * 2.2)

        return function(x, y)
            local c = floor(x / wc)
            local fx = (x / wc) % 1
            local v = 0.035
            if fx > 0.12 and fx < 0.88 and hash(c, 3) > 0.22 then
                local dist = (hash(c, 5) * 1.35 - 0.05) - y
                local comp = 0.25 + 0.55 * hash(c, 9)
                if dist >= 0 and dist < comp then
                    local q = 1 - dist / comp
                    local cel = floor(y / (wc * 1.5))
                    local glifo = 0.35
                    if hash(c + 31, cel) > 0.3 then glifo = 1 end
                    local val = (q ^ 1.7) * 0.72 * glifo
                    if dist < wc * 1.5 then val = 0.95 end
                    if val > v then v = val end
                end
            end
            return v
        end
    end

    local TEMAS = {
        { id = "relogios",  nome = "Relógios",  cena = cenaRelogios },
        { id = "arame",     nome = "Arame",     cena = cenaArame },
        { id = "correntes", nome = "Correntes", cena = cenaCorrentes },
        { id = "galaxia",   nome = "Galáxia",   cena = cenaGalaxia },
        { id = "cidade",    nome = "Cidade",    cena = cenaCidade },
        { id = "montanhas", nome = "Montanhas", cena = cenaMontanhas },
        { id = "digital",   nome = "Digital",   cena = cenaDigital },
    }
    local porId = {}
    for _, t in ipairs(TEMAS) do porId[t.id] = t end

    -- ==================== PALETA ATUAL ====================
    local function paleta()
        return { bg = C.bg, surface = C.surface, primary = C.primary, premium = C.premium, text = C.text }
    end

    local function assinatura(p)
        return tostring(p.bg) .. tostring(p.surface) .. tostring(p.primary)
            .. tostring(p.premium) .. tostring(p.text)
    end

    -- brilho (0 a 1) -> cor da paleta
    local function criarLUT(pal)
        local stops = {
            {0, pal.bg}, {0.22, pal.surface}, {0.5, pal.primary}, {0.82, pal.premium}, {1, pal.text},
        }
        local lr, lg, lb = {}, {}, {}
        for k = 0, 255 do
            local t = k / 255
            local a, b = stops[1], stops[2]
            for s = 1, #stops - 1 do
                if t <= stops[s + 1][1] then
                    a, b = stops[s], stops[s + 1]
                    break
                end
            end
            local f = (t - a[1]) / (b[1] - a[1])
            local ca, cb = a[2], b[2]
            lr[k + 1] = floor((ca.R + (cb.R - ca.R) * f) * 255 + 0.5)
            lg[k + 1] = floor((ca.G + (cb.G - ca.G) * f) * 255 + 0.5)
            lb[k + 1] = floor((ca.B + (cb.B - ca.B) * f) * 255 + 0.5)
        end
        return lr, lg, lb
    end

    -- desenha a cena em w x h pixels e devolve os bytes RGBA (ou nil se cancelou)
    local function renderizar(tema, w, h, asp, pal, cancelado)
        local cena = tema.cena(asp, 1 / h)
        local lr, lg, lb = criarLUT(pal)
        local dados = table.create(w * h * 4, 255)
        local idx = 1
        for j = 0, h - 1 do
            local y = (j + 0.5) / h
            for i = 0, w - 1 do
                local x = (i + 0.5) / w * asp
                local I = cena(x, y) + (hash(i + 0.5, j + 0.5) - 0.5) * 0.03
                if I < 0 then I = 0 elseif I > 1 then I = 1 end
                local k = floor(I * 255 + 0.5) + 1
                dados[idx] = lr[k]
                dados[idx + 1] = lg[k]
                dados[idx + 2] = lb[k]
                idx = idx + 4
            end
            if cancelado and j % 8 == 7 then
                task.wait()
                if cancelado() then return nil end
            end
        end
        return dados
    end

    -- ==================== IMAGEM EDITÁVEL (com plano B) ====================
    local function novaImagem(w, h)
        local ok, img = pcall(function()
            return AssetService:CreateEditableImage({ Size = Vector2.new(w, h) })
        end)
        if ok and img then return img end
        ok, img = pcall(function()
            local i = Instance.new("EditableImage")
            i.Size = Vector2.new(w, h)
            return i
        end)
        if ok and img then return img end
        return nil
    end

    local function gravar(img, w, h, dados)
        local ok = false
        if buffer then
            ok = pcall(function()
                local b = buffer.create(#dados)
                for i = 1, #dados do buffer.writeu8(b, i - 1, dados[i]) end
                img:WritePixelsBuffer(Vector2.zero, Vector2.new(w, h), b)
            end)
        end
        if not ok then
            ok = pcall(function()
                local f = table.create(#dados)
                for i = 1, #dados do f[i] = dados[i] / 255 end
                img:WritePixels(Vector2.zero, Vector2.new(w, h), f)
            end)
        end
        return ok
    end

    local function mostrarImagem(label, img)
        local ok = pcall(function()
            label.ImageContent = Content.fromObject(img)
        end)
        if not ok then
            ok = pcall(function() img.Parent = label end)
        end
        return ok
    end

    local function testarModo()
        local ok = pcall(function()
            local img = novaImagem(4, 4)
            assert(img, "sem imagem")
            assert(gravar(img, 4, 4, table.create(64, 255)), "sem gravar")
            local l = Instance.new("ImageLabel")
            assert(mostrarImagem(l, img), "sem mostrar")
            l:Destroy()
            pcall(function() img:Destroy() end)
        end)
        return ok and "img" or "grad"
    end

    -- ==================== INSTÂNCIAS (nunca recoloridas pelo módulo de paletas) ====================
    local function novo(classe, props, pai)
        local o = Instance.new(classe)
        o:SetAttribute("NaoRecolorir", true)
        for k, v in pairs(props) do o[k] = v end
        o.Parent = pai
        return o
    end

    -- plano B: monta a foto com faixas de degradê (mais suave, menos detalhe)
    local function pintarGradiente(tela, dados, w, h)
        tela:ClearAllChildren()
        local segs = w / 20
        for j = 0, h - 1 do
            for s = 0, segs - 1 do
                local quadro = novo("Frame", {
                    BackgroundColor3 = Color3.new(1, 1, 1),
                    BorderSizePixel = 0,
                    Active = false,
                    Position = UDim2.new(s / segs, 0, j / h, 0),
                    Size = UDim2.new(1 / segs, 1, 1 / h, 1),
                }, tela)
                local ks = {}
                for k = 0, 19 do
                    local o = ((j * w + s * 20 + k) * 4) + 1
                    ks[#ks + 1] = ColorSequenceKeypoint.new(
                        k / 19, Color3.fromRGB(dados[o], dados[o + 1], dados[o + 2]))
                end
                novo("UIGradient", { Color = ColorSequence.new(ks) }, quadro)
            end
        end
    end

    -- ==================== MAIN ====================
    local function principal()
        local modo = testarModo()

        -- acha a aba de paletas
        local cont
        for _ = 1, 40 do
            for i, n in ipairs(tabNames) do
                if n == NOME_ABA and tabContainers[i] then
                    cont = tabContainers[i]
                    break
                end
            end
            if cont then break end
            task.wait(0.25)
        end
        if not cont then
            warn("[TEMAS] aba '" .. NOME_ABA .. "' não encontrada (o módulo de paletas vem antes?)")
            return
        end

        -- onde começam as linhas dos temas (logo abaixo das cores)
        local y0, refX, refScale = 0, 0, 0
        for _, ch in ipairs(cont:GetChildren()) do
            if ch:IsA("GuiObject") then
                y0 = max(y0, ch.Position.Y.Offset + 50)
                refX, refScale = ch.Position.X.Offset, ch.Position.X.Scale
            end
        end
        if y0 == 0 then y0 = 600 end

        local titulo = novo("TextLabel", {
            BackgroundTransparency = 1,
            Position = UDim2.new(refScale, refX + 6, 0, y0 + 4),
            Size = UDim2.new(1, -(refX + 6), 0, 18),
            Text = "TEMAS",
            TextColor3 = C.subtext,
            TextSize = 10,
            Font = Enum.Font.GothamBold,
            TextXAlignment = Enum.TextXAlignment.Left,
            ZIndex = 2,
        }, cont)
        titulo:SetAttribute("NaoRecolorir", nil) -- o título acompanha a paleta
        y0 = y0 + 26
        cont.CanvasSize = UDim2.new(0, 0, 0, y0 + #TEMAS * 50 + 10)

        -- ---------- estado ----------
        local temaAtual = nil
        local geracao = 0
        local linhas = {}
        local minis = {}
        local fundo, bgImg, bgLabel, bgTela, bgW, bgH, bgTema

        local MW, MH = 54, 30            -- tamanho da miniatura na linha
        local TW, TH = 72, 40            -- pixels da miniatura (modo imagem)
        local TWG, THG = 20, 10          -- pixels da miniatura (plano B)

        local function aspectoMain()
            local s = Main.AbsoluteSize
            if s.X > 50 and s.Y > 50 then
                return math.clamp(s.X / s.Y, 0.7, 2.6)
            end
            return 1.6
        end

        -- ---------- fundo da GUI mãe ----------
        local function garantirFundo()
            if fundo and fundo.Parent then return fundo end
            fundo = novo("Frame", {
                Name = "NeroTemaFundo",
                Size = UDim2.new(1, 0, 1, 0),
                BackgroundTransparency = 1,
                BorderSizePixel = 0,
                ClipsDescendants = true,
                Active = false,
                ZIndex = 0,
            }, Main)
            local uc = Main:FindFirstChildOfClass("UICorner")
            if uc then novo("UICorner", { CornerRadius = uc.CornerRadius }, fundo) end
            return fundo
        end

        local function limparFundo()
            if bgLabel then pcall(function() bgLabel:Destroy() end) end
            if bgImg then pcall(function() bgImg:Destroy() end) end
            if bgTela then pcall(function() bgTela:ClearAllChildren() end) end
            bgLabel, bgImg, bgW, bgH, bgTema = nil, nil, nil, nil, nil
        end

        local function pintarFundo(tema, pal, minha)
            local asp = aspectoMain()
            local cancelado = function() return minha ~= geracao end

            if modo == "img" then
                local w = LARGURA
                local h = max(60, floor(w / asp + 0.5))
                local dados = renderizar(tema, w, h, w / h, pal, cancelado)
                if not dados or cancelado() then return end
                local cont2 = garantirFundo()

                if bgTema ~= tema.id or not bgImg or bgW ~= w or bgH ~= h then
                    limparFundo()
                    bgImg = novaImagem(w, h)
                    if not bgImg then return end
                    bgW, bgH, bgTema = w, h, tema.id
                    bgLabel = novo("ImageLabel", {
                        Size = UDim2.new(1, 0, 1, 0),
                        BackgroundTransparency = 1,
                        BorderSizePixel = 0,
                        ScaleType = Enum.ScaleType.Stretch,
                        ImageTransparency = 1,
                        Active = false,
                        ZIndex = 1,
                    }, cont2)
                    local uc = Main:FindFirstChildOfClass("UICorner")
                    if uc then novo("UICorner", { CornerRadius = uc.CornerRadius }, bgLabel) end
                    gravar(bgImg, w, h, dados)
                    mostrarImagem(bgLabel, bgImg)
                    TweenService:Create(bgLabel, TweenInfo.new(0.4), { ImageTransparency = OPACIDADE }):Play()
                else
                    gravar(bgImg, w, h, dados)
                end
            else
                local w, h = 60, 60
                local dados = renderizar(tema, w, h, asp, pal, cancelado)
                if not dados or cancelado() then return end
                local cont2 = garantirFundo()
                if not bgTela or not bgTela.Parent then
                    bgTela = novo("Frame", {
                        Size = UDim2.new(1, 0, 1, 0),
                        BackgroundTransparency = 1,
                        BorderSizePixel = 0,
                        Active = false,
                        ZIndex = 1,
                    }, cont2)
                end
                bgTema = tema.id
                pintarGradiente(bgTela, dados, w, h)
            end
        end

        local function atualizarFundo()
            geracao = geracao + 1
            local minha = geracao
            if not temaAtual then
                limparFundo()
                return
            end
            local tema = temaAtual
            task.spawn(function()
                local ok, err = pcall(pintarFundo, tema, paleta(), minha)
                if not ok then warn("[TEMAS] " .. tostring(err)) end
            end)
        end

        -- ---------- miniaturas ----------
        local function criarMiniatura(linha, tema)
            local moldura = novo("Frame", {
                Size = UDim2.new(0, MW, 0, MH),
                Position = UDim2.new(0, 112, 0.5, -MH / 2),
                BackgroundColor3 = Color3.fromRGB(8, 8, 10),
                BorderSizePixel = 0,
                ClipsDescendants = true,
                Active = false,
                ZIndex = 2,
            }, linha)
            novo("UICorner", { CornerRadius = UDim.new(0, 6) }, moldura)
            novo("UIStroke", {
                Color = Color3.fromRGB(110, 110, 118), Thickness = 1, Transparency = 0.2,
            }, moldura)

            local m = { tema = tema }
            if modo == "img" then
                m.img = novaImagem(TW, TH)
                m.label = novo("ImageLabel", {
                    Size = UDim2.new(1, 0, 1, 0),
                    BackgroundTransparency = 1,
                    BorderSizePixel = 0,
                    ScaleType = Enum.ScaleType.Stretch,
                    Active = false,
                    ZIndex = 3,
                }, moldura)
                if m.img then mostrarImagem(m.label, m.img) end
            else
                m.tela = novo("Frame", {
                    Size = UDim2.new(1, 0, 1, 0),
                    BackgroundTransparency = 1,
                    BorderSizePixel = 0,
                    Active = false,
                    ZIndex = 3,
                }, moldura)
            end
            return m
        end

        local function atualizarMiniatura(m, pal)
            if modo == "img" then
                if not m.img then return end
                local dados = renderizar(m.tema, TW, TH, TW / TH, pal)
                if dados then gravar(m.img, TW, TH, dados) end
            else
                local dados = renderizar(m.tema, TWG, THG, MW / MH, pal)
                if dados then pintarGradiente(m.tela, dados, TWG, THG) end
            end
        end

        local function atualizarMiniaturas()
            local pal = paleta()
            for _, m in ipairs(minis) do
                pcall(atualizarMiniatura, m, pal)
                task.wait()
            end
        end

        -- ---------- escolha e memória ----------
        local function marcar(id)
            for _, l in ipairs(linhas) do
                pcall(updateToggle, l.tog, l.knob, l.id == id)
            end
        end

        local function salvar(id)
            pcall(function()
                if writefile then writefile(ARQUIVO, id or "nenhum") end
            end)
        end

        local function carregar()
            local ok, txt = pcall(function()
                if isfile and readfile and isfile(ARQUIVO) then return readfile(ARQUIVO) end
                return nil
            end)
            if ok and type(txt) == "string" then return porId[txt] end
            return nil
        end

        local function escolher(id, silencioso)
            if temaAtual and temaAtual.id == id then
                temaAtual = nil
            else
                temaAtual = porId[id]
            end
            marcar(temaAtual and temaAtual.id or nil)
            salvar(temaAtual and temaAtual.id or nil)
            atualizarFundo()
            if not silencioso then
                pcall(Notify, temaAtual and ("Tema: " .. temaAtual.nome) or "Tema desligado")
            end
        end

        -- ---------- linhas (uma por tema) ----------
        for i, t in ipairs(TEMAS) do
            local tog, knob, btn = createToggle(t.nome, cont, y0 + (i - 1) * 50)
            minis[#minis + 1] = criarMiniatura(tog.Parent, t)
            linhas[#linhas + 1] = { id = t.id, tog = tog, knob = knob }
            btn.MouseButton1Click:Connect(function()
                escolher(t.id)
            end)
        end
        marcar(nil)

        -- desenha as miniaturas (uma por vez, sem travar)
        task.spawn(atualizarMiniaturas)

        -- tema salvo volta do jeito que você deixou
        local salvo = carregar()
        if salvo then
            task.defer(function()
                escolher(salvo.id, true)
            end)
        end

        -- acompanha a paleta: quando a cor muda, os temas se repintam
        task.spawn(function()
            local ultima = assinatura(paleta())
            while cont.Parent do
                task.wait(0.3)
                local atual = assinatura(paleta())
                if atual ~= ultima then
                    ultima = atual
                    task.wait(0.1)
                    atualizarMiniaturas()
                    if temaAtual then atualizarFundo() end
                end
            end
        end)

        print("[TEMAS] pronto | modo: " .. (modo == "img" and "imagem" or "degradê (plano B)"))
    end

    local ok, err = pcall(principal)
    if not ok then warn("[TEMAS] erro: " .. tostring(err)) end
end)
-- ==========================================================
-- MÓDULO: SALVAR TUDO (sem aba)
-- Cola no FINAL do script mãe (depois do módulo de paletas).
-- Lembra sozinho, no Delta:
--   * toggles ligados/desligados
--   * texto das caixas (ex.: quantidade de cliques)
--   * posição da GUI
-- A paleta de cores continua sendo salva pelo módulo de paletas.
-- Tudo fica no arquivo NERO_config.txt (pra zerar tudo, apague ele).
-- Obs.: supõe que os toggles começam DESLIGADOS quando o script abre.
-- ==========================================================
task.spawn(function()
    task.wait(0.3)

    -- >>> AJUSTES: mexa só aqui <<<
    local ARQUIVO           = "NERO_config.txt"
    local SALVAR_TOGGLES    = true
    local SALVAR_TEXTOS     = true
    local SALVAR_POSICAO    = true
    local SILENCIAR_AVISOS  = true   -- não mostra o aviso de cada toggle ao restaurar
    local ATRASO            = 0.6    -- espera o script mãe terminar de montar antes de restaurar
    local ABAS_IGNORADAS    = { "paletas" }                   -- abas que não são lembradas aqui
    local CAIXAS_IGNORADAS  = { "pesquis", "search", "busc" } -- caixas que NÃO guardam texto (barra de pesquisa)
    local TOGGLES_IGNORADOS = {}                              -- nomes de toggles a ignorar, ex.: {"Fly"}
    local RAIZES            = { Gui }                         -- onde procurar caixas de texto (pode por outra ScreenGui aqui)

    -- ==================== BASE ====================
    local HttpService = game:GetService("HttpService")
    local dados = { toggles = {}, textos = {} }
    local restaurando = true
    local ultimo = {} -- último estado visto de cada toggle

    local function contem(lista, texto)
        texto = string.lower(texto or "")
        for _, p in ipairs(lista) do
            if string.find(texto, string.lower(p), 1, true) then return true end
        end
        return false
    end

    local function igual(lista, texto)
        texto = string.lower(texto or "")
        for _, p in ipairs(lista) do
            if string.lower(p) == texto then return true end
        end
        return false
    end

    -- nome da aba onde o objeto está
    local function abaDe(inst)
        for i, c in pairs(tabContainers) do
            if typeof(c) == "Instance" and inst:IsDescendantOf(c) then
                return tostring(tabNames[i] or i)
            end
        end
        return "-"
    end

    local function textoDe(obj)
        if (obj:IsA("TextLabel") or obj:IsA("TextButton")) and obj.Text ~= "" then
            return obj.Text
        end
        return nil
    end

    -- nome do toggle = texto da linha dele
    local function nomeDaLinha(linha)
        local t = textoDe(linha)
        if t then return t end
        for _, d in ipairs(linha:GetDescendants()) do
            local x = textoDe(d)
            if x then return x end
        end
        return nil
    end

    local function chaveDaLinha(linha)
        if typeof(linha) ~= "Instance" then return nil end
        local nome = nomeDaLinha(linha)
        if not nome then return nil end
        local aba = abaDe(linha)
        if contem(ABAS_IGNORADAS, aba) or igual(TOGGLES_IGNORADOS, nome) then return nil end
        return aba .. "/" .. nome
    end

    -- ==================== ARQUIVO ====================
    local function carregar()
        local ok, txt = pcall(function()
            if isfile and readfile and isfile(ARQUIVO) then return readfile(ARQUIVO) end
            return nil
        end)
        if not ok or type(txt) ~= "string" or #txt < 2 then return end
        local ok2, t = pcall(function() return HttpService:JSONDecode(txt) end)
        if ok2 and type(t) == "table" then
            dados.toggles = type(t.toggles) == "table" and t.toggles or {}
            dados.textos  = type(t.textos)  == "table" and t.textos  or {}
            dados.pos     = type(t.pos)     == "table" and t.pos     or nil
        end
    end

    local salvarPendente = false
    local function salvar()
        if restaurando or salvarPendente then return end
        salvarPendente = true
        task.delay(0.5, function()
            salvarPendente = false
            pcall(function()
                if writefile then writefile(ARQUIVO, HttpService:JSONEncode(dados)) end
            end)
        end)
    end
    -- ==================== TOGGLES ====================
    -- aperta o botão da linha como se fosse o dedo (roda a função original do toggle)
    local function clicar(linha)
        local alvos = {}
        if linha:IsA("GuiButton") then table.insert(alvos, linha) end
        for _, d in ipairs(linha:GetDescendants()) do
            if d:IsA("GuiButton") then table.insert(alvos, d) end
        end
        for _, b in ipairs(alvos) do
            local ok, conns = pcall(function() return getconnections(b.MouseButton1Click) end)
            if ok and conns and #conns > 0 then
                for _, c in ipairs(conns) do
                    pcall(function() c:Fire() end)
                end
                return true
            end
        end
        for _, b in ipairs(alvos) do
            if firesignal then
                local ok = pcall(function() firesignal(b.MouseButton1Click) end)
                if ok then return true end
            end
        end
        return false
    end

    -- toda vez que um toggle muda, anota o estado dele
    if SALVAR_TOGGLES and type(updateToggle) == "function" then
        local original = updateToggle
        updateToggle = function(tog, knob, estado, ...)
            local r = original(tog, knob, estado, ...)
            pcall(function()
                local k = chaveDaLinha(tog.Parent)
                if k then
                    ultimo[k] = estado and true or false
                    if not restaurando then
                        dados.toggles[k] = ultimo[k]
                        salvar()
                    end
                end
            end)
            return r
        end
    end

    local function restaurarToggles()
        if not SALVAR_TOGGLES then return 0 end
        local n = 0
        local feito = {}
        for _, cont in pairs(tabContainers) do
            if typeof(cont) == "Instance" then
                for _, linha in ipairs(cont:GetChildren()) do
                    if linha:IsA("GuiObject") then
                        local k = chaveDaLinha(linha)
                        if k and not feito[k] and dados.toggles[k] == true then
                            feito[k] = true
                            ultimo[k] = nil
                            if clicar(linha) then
                                task.wait(0.05)
                                -- se o toggle já nascia ligado e desligou, aperta de novo
                                if ultimo[k] == false then clicar(linha) end
                                n = n + 1
                            end
                        end
                    end
                end
            end
        end
        return n
    end

    -- ==================== CAIXAS DE TEXTO ====================
    local vistos = {}
    local registradas = {}

    local function registrarCaixa(tb)
        if registradas[tb] or not SALVAR_TEXTOS then return end
        if tb:GetAttribute("NaoSalvar") then return end
        if contem(CAIXAS_IGNORADAS, tb.Name .. " " .. tb.PlaceholderText) then return end
        registradas[tb] = true

        local base = abaDe(tb) .. "/" .. tb.Name .. "/" .. tb.PlaceholderText
        vistos[base] = (vistos[base] or 0) + 1
        local k = base .. "#" .. vistos[base]

        local salvo = dados.textos[k]
        if type(salvo) == "string" then
            pcall(function() tb.Text = salvo end)
        end

        tb.FocusLost:Connect(function()
            dados.textos[k] = tb.Text
            salvar()
        end)
    end

    -- ==================== POSIÇÃO DA GUI ====================
    local function naTela(frame)
        local cam = workspace.CurrentCamera
        if not cam then return true end
        local vp = cam.ViewportSize
        local c = frame.AbsolutePosition + frame.AbsoluteSize / 2
        return c.X > 0 and c.Y > 0 and c.X < vp.X and c.Y < vp.Y
    end

    local function vigiarPosicao()
        if not SALVAR_POSICAO or typeof(Main) ~= "Instance" then return end
        local contador = 0
        Main:GetPropertyChangedSignal("Position"):Connect(function()
            if restaurando then return end
            contador = contador + 1
            local meu = contador
            task.delay(1.2, function()
                if meu ~= contador then return end -- ainda está arrastando
                if not Main.Visible or not naTela(Main) then return end
                local p = Main.Position
                dados.pos = { p.X.Scale, p.X.Offset, p.Y.Scale, p.Y.Offset }
                salvar()
            end)
        end)
    end

    local function restaurarPosicao()
        if not SALVAR_POSICAO or not dados.pos or typeof(Main) ~= "Instance" then return end
        local p = dados.pos
        if #p < 4 then return end
        local antes = Main.Position
        local ok = pcall(function()
            Main.Position = UDim2.new(p[1], p[2], p[3], p[4])
        end)
        if ok then
            task.wait(0.1)
            -- se ficou fora da tela (ex.: tela girou), volta pro lugar de antes
            if Main.Visible and not naTela(Main) then Main.Position = antes end
        end
    end

    -- ==================== LIGA TUDO ====================
    carregar()

    for _, raiz in ipairs(RAIZES) do
        if typeof(raiz) == "Instance" then
            for _, d in ipairs(raiz:GetDescendants()) do
                if d:IsA("TextBox") then pcall(registrarCaixa, d) end
            end
            raiz.DescendantAdded:Connect(function(d)
                if d:IsA("TextBox") then
                    task.defer(function() pcall(registrarCaixa, d) end)
                end
            end)
        end
    end

    vigiarPosicao()
    task.wait(ATRASO)

    local avisoOriginal = Notify
    local silenciado = false
    if SILENCIAR_AVISOS then
        silenciado = pcall(function() Notify = function() end end)
    end
    local ok, qtd = pcall(restaurarToggles)
    if silenciado then pcall(function() Notify = avisoOriginal end) end

    pcall(restaurarPosicao)
    restaurando = false

    if ok and qtd and qtd > 0 and type(Notify) == "function" then
        pcall(Notify, "Configurações restauradas")
    end
end)
