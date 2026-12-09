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
A_Btn.MouseButton1Click:Connect(function() NERO.AetherMagnet = not NERO.AetherMagnet; updateToggle(A_Tog, A_Knob, NERO.AetherMagnet, true); if NERO.AetherMagnet then PremiumNotify("Vacuum Magnet", "Coletor sincronizado.") end end)
 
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


-- ==================== ABA 11: 💣 EXTREMO (VISÍVEL PARA TODOS) ====================
local FAllTog, FAllKnob, FAllBtn = createToggle("Fling All (Física Replicada)", tabContainers[11], 0)
local GWTog, GWKnob, GWBtn = createToggle("Glitch Avatar (Convulsão FE)", tabContainers[11], 48)

local flingAllConn
FAllBtn.MouseButton1Click:Connect(function()
    NERO.FlingAll = not NERO.FlingAll
    updateToggle(FAllTog, FAllKnob, NERO.FlingAll)
    if NERO.FlingAll then
        local bav = Instance.new("BodyAngularVelocity")
        bav.Name = "NERO_Fling_Bav"
        bav.AngularVelocity = Vector3.new(0, 9999999, 0)
        bav.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
        if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then bav.Parent = LP.Character.HumanoidRootPart end
        
        flingAllConn = RS.Heartbeat:Connect(function()
            if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = LP.Character.HumanoidRootPart
                for _, p in pairs(Players:GetPlayers()) do
                    if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                        hrp.CFrame = p.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 0.5)
                        task.wait(0.05)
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

local glitchConn
GWBtn.MouseButton1Click:Connect(function()
    NERO.GlitchWalk = not NERO.GlitchWalk
    updateToggle(GWTog, GWKnob, NERO.GlitchWalk)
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

    -- ===== TOGGLE NA POSIÇÃO 0 =====
    local LanternaTog, LanternaKnob, LanternaBtn =
        createToggle("LANTERNA", tabContainers[4], 0)

    -- ===== PAINEL DE POTÊNCIA (FUNDO PRETO) =====
    local powerPanel = Instance.new("Frame")
    powerPanel.Size = UDim2.new(1, -20, 0, 38)
    powerPanel.Position = UDim2.new(0, 10, 0, 48)
    powerPanel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    powerPanel.BorderSizePixel = 0
    powerPanel.Parent = tabContainers[4]
    Instance.new("UICorner", powerPanel).CornerRadius = UDim.new(0, 8)

    -- BORDA DO PAINEL
    local panelStroke = Instance.new("UIStroke", powerPanel)
    panelStroke.Color = Color3.fromRGB(255, 100, 0)
    panelStroke.Thickness = 1
    panelStroke.Transparency = 0

    -- ===== BOTÃO - =====
    local btnMinus = Instance.new("TextButton")
    btnMinus.Size = UDim2.new(0, 32, 0, 26)
    btnMinus.Position = UDim2.new(0, 6, 0.5, -13)
    btnMinus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    btnMinus.BorderSizePixel = 0
    btnMinus.Text = "−"
    btnMinus.TextColor3 = Color3.fromRGB(255, 100, 0)
    btnMinus.TextSize = 18
    btnMinus.Font = Enum.Font.GothamSemibold
    btnMinus.AutoButtonColor = false
    btnMinus.Parent = powerPanel
    Instance.new("UICorner", btnMinus).CornerRadius = UDim.new(0, 6)

    local strokeMinus = Instance.new("UIStroke", btnMinus)
    strokeMinus.Color = Color3.fromRGB(255, 100, 0)
    strokeMinus.Thickness = 0.5
    strokeMinus.Transparency = 0

    btnMinus.MouseEnter:Connect(function()
        btnMinus.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    end)

    btnMinus.MouseLeave:Connect(function()
        btnMinus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    end)

    -- ===== DISPLAY CENTRAL =====
    local displayText = Instance.new("TextLabel")
    displayText.Size = UDim2.new(0, 120, 0, 26)
    displayText.Position = UDim2.new(0.5, -60, 0.5, -13)
    displayText.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    displayText.BorderSizePixel = 0
    displayText.Text = "Potencia: 5%"
    displayText.TextColor3 = Color3.fromRGB(255, 100, 0)
    displayText.TextSize = 13
    displayText.Font = Enum.Font.GothamMedium
    displayText.Parent = powerPanel
    Instance.new("UICorner", displayText).CornerRadius = UDim.new(0, 6)

    local strokeDisplay = Instance.new("UIStroke", displayText)
    strokeDisplay.Color = Color3.fromRGB(255, 100, 0)
    strokeDisplay.Thickness = 0.5
    strokeDisplay.Transparency = 0

    -- ===== BOTÃO + =====
    local btnPlus = Instance.new("TextButton")
    btnPlus.Size = UDim2.new(0, 32, 0, 26)
    btnPlus.Position = UDim2.new(1, -38, 0.5, -13)
    btnPlus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    btnPlus.BorderSizePixel = 0
    btnPlus.Text = "+"
    btnPlus.TextColor3 = Color3.fromRGB(255, 100, 0)
    btnPlus.TextSize = 18
    btnPlus.Font = Enum.Font.GothamSemibold
    btnPlus.AutoButtonColor = false
    btnPlus.Parent = powerPanel
    Instance.new("UICorner", btnPlus).CornerRadius = UDim.new(0, 6)

    local strokePlus = Instance.new("UIStroke", btnPlus)
    strokePlus.Color = Color3.fromRGB(255, 100, 0)
    strokePlus.Thickness = 0.5
    strokePlus.Transparency = 0

    btnPlus.MouseEnter:Connect(function()
        btnPlus.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    end)

    btnPlus.MouseLeave:Connect(function()
        btnPlus.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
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
        
        
-- ==========================================================
-- TOGGLE: CORPO ANIMATIONS (NERO) - COMPLETO (NEW UI) - FIX SEM TRAVAR
-- ==========================================================
task.spawn(function()
    task.wait(0.1)

    -- ===== CRIA TOGGLE NA ABA VISUAIS =====
    local AnimTog, AnimKnob, AnimBtn = createToggle("Animaçoes .v20", tabContainers[4], 96)

    local janelaAberta = false
    local guiJanela = nil
    local framePrincipal = nil
    local emoteAtual = nil
    local animAtual = nil
    local origAnims = {}
    local minimizado = false

    -- Variáveis de Configuração
    local configLoop = true
    local configSpeed = 1.0
    local manterAnimacoes = false  -- NOVA VARIÁVEL

    -- Cores baseadas na nova paleta fornecida (Nero) - AJUSTADAS CONFORME SOLICITADO
    local Cores = {
        BgPrincipal = Color3.fromRGB(0, 0, 0),        -- 100% Preto
        BgSecundario = Color3.fromRGB(10, 10, 10),
        BgCartao = Color3.fromRGB(12, 12, 12),
        BgCartaoHover = Color3.fromRGB(20, 8, 0),
        BgTop = Color3.fromRGB(0, 0, 0),               -- 100% Preto
        Laranja = Color3.fromRGB(255, 68, 0),          -- Laranja mais forte/vivo
        LaranjaVib = Color3.fromRGB(255, 120, 0),       -- Laranja vibrante
        LaranjaEscuro = Color3.fromRGB(200, 45, 0),
        Texto = Color3.fromRGB(255, 255, 255),
        TextoMuted = Color3.fromRGB(160, 160, 170),
        BorderGlow = Color3.fromRGB(255, 68, 0)
    }

-- ============================================================
    -- ===== TODOS OS 262 EMOTES =====
    -- ============================================================
    local Emotes = {
        ["Fashion"] = 3333331310, ["Baby Dance"] = 4265725525, ["Cha-Cha"] = 6862001787,
        ["Monkey"] = 3333499508, ["Shuffle"] = 4349242221, ["Top Rock"] = 3361276673,
        ["Around Town"] = 3303391864, ["Fancy Feet"] = 3333432454, ["Hype Dance"] = 3695333486,
        ["Bodybuilder"] = 3333387824, ["Idol"] = 4101966434, ["Curtsy"] = 4555816777,
        ["Happy"] = 4841405708, ["Quiet Waves"] = 7465981288, ["Sleep"] = 4686925579,
        ["Floss Dance"] = 5917459365, ["Shy"] = 3337978742, ["Godlike"] = 3337994105,
        ["Hero Landing"] = 5104344710, ["High Wave"] = 5915690960, ["Cower"] = 4940563117,
        ["Bored"] = 5230599789, ["Show Dem Wrists -KSI"] = 7198989668, ["Celebrate"] = 3338097973,
        ["Dash"] = 582855105, ["Beckon"] = 5230598276, ["Haha"] = 3337966527,
        ["Lasso Turn - Tai Verdes"] = 7942896991, ["Line Dance"] = 4049037604, ["Shrug"] = 3334392772,
        ["Point2"] = 3344585679, ["Stadium"] = 3338055167, ["Confused"] = 4940561610,
        ["Side to Side"] = 3333136415, ["Old Town Road Dance - Lil Nas X"] = 5937560570,
        ["Hello"] = 3344650532, ["Dolphin Dance"] = 5918726674, ["Samba"] = 6869766175,
        ["Break Dance"] = 5915648917, ["Hips Poppin' - Zara Larsson"] = 6797888062,
        ["Wake Up Call - KSI"] = 7199000883, ["Greatest"] = 3338042785,
        ["On The Outside - Twenty One"] = 7422779536, ["Boxing Punch - KSI"] = 7202863182,
        ["Sad"] = 4841407203, ["Flowing Breeze"] = 7465946930, ["Twirl"] = 3334968680,
        ["Jumping Wave"] = 4940564896, ["HOLIDAY Dance - Lil Nas X (LNX)"] = 5937558680,
        ["Take Me Under - Zara Larsson"] = 6797890377, ["Dizzy"] = 3361426436,
        ["Dancing' Shoes - Twenty One"] = 7404878500, ["Fast Hands"] = 4265701731,
        ["Tree"] = 4049551434, ["Agree"] = 4841397952, ["Power Blast"] = 4841403964,
        ["Swoosh"] = 3361481910, ["Jumping Cheer"] = 5895324424, ["Disagree"] = 4841401869,
        ["Rodeo Dance - Lil Nas X (LNX)"] = 5918728267, ["It Ain't My Fault - Zara Larsson"] = 6797891807,
        ["Rock On"] = 5915714366, ["Block Partier"] = 6862022283, ["Dorky Dance"] = 4212455378,
        ["Zombie"] = 4210116953, ["AOK - Tai Verdes"] = 7942885103, ["T"] = 3338010159,
        ["Cobra Arms - Tai Verdes"] = 7942890105, ["Panini Dance - Lil Nas X (LNX)"] = 5915713518,
        ["Fishing"] = 3334832150, ["Robot"] = 3338025566, ["Saturday Dance - Twenty One"] = 7422807549,
        ["Keeping Time"] = 4555808220, ["Air Dance"] = 4555782893, ["Rock Guitar - Royal Blood"] = 6532134724,
        ["Borock's Rage"] = 3236842542, ["Ud'zal's Summoning"] = 3303161675, ["Y"] = 4349285876,
        ["Swan Dance"] = 7465997989, ["Louder"] = 3338083565, ["Up and Down - Twenty One"] = 7422797678,
        ["Drummer Moves - Twenty One"] = 7422527690, ["Sneaky"] = 3334424322, ["Heisman Pose"] = 3695263073,
        ["Jacks"] = 3338066331, ["Cha-Cha 2"] = 3695322025, ["BURBERRY LOLA ATTITUDE - NIMBUS"] = 10147821284,
        ["BURBERRY LOLA ATTITUDE - GEM"] = 10147815602, ["BURBERRY LOLA ATTITUDE - HYDRO"] = 10147823318,
        ["BURBERRY LOLA ATTITUDE - BLOOM"] = 10147817997, ["Superhero Reveal"] = 3695373233,
        ["Air Guitar"] = 3695300085, ["Dismissive Wave"] = 3333272779,
        ["Country Line Dance - Lil Nas X"] = 5915712534, ["Salute"] = 3333474484,
        ["Applaud"] = 5915693819, ["Get Out"] = 3333272779, ["Hwaiting (화이팅)"] = 9527885267,
        ["Annyeong (안녕)"] = 9527883498, ["Bunny Hop"] = 4641985101, ["Sandwich Dance"] = 4406555273,
        ["Hyperfast 5G Dance Move"] = 9408617181, ["Victory - 24kGoldn"] = 9178377686,
        ["Tantrum"] = 5104341999, ["Rock Star - Royal Blood"] = 10714400171,
        ["Drum Solo - Royal Blood"] = 6532839007, ["Drum Master - Royal Blood"] = 6531483720,
        ["High Hands"] = 9710985298, ["Tilt"] = 3334538554, ["Gashina - SUNMI"] = 9527886709,
        ["Chicken Dance"] = 4841399916, ["You can't sit with us - Sunmi"] = 9983520970,
        ["Frosty Flair - Tommy Hilfiger"] = 10214311282, ["Floor Rock Freeze - Tommy Hilfiger"] = 10214314957,
        ["Boom Boom Clap - George Ezra"] = 10370346995, ["Cartwheel - George Ezra"] = 10370351535,
        ["Chill Vibes - George Ezra"] = 10370353969, ["Sidekicks - George Ezra"] = 10370362157,
        ["The Conductor - George Ezra"] = 10370359115, ["Super Charge"] = 10478338114,
        ["Swag Walk"] = 10478341260, ["Mean Mug - Tommy Hilfiger"] = 10214317325,
        ["V Pose - Tommy Hilfiger"] = 10214319518, ["Uprise - Tommy Hilfiger"] = 10275008655,
        ["2 Baddies Dance Move - NCT 127"] = 12259828678, ["Kick It Dance Move - NCT 127"] = 12259826609,
        ["Sticker Dance Move - NCT 127"] = 12259825026, ["Elton John - Rock Out"] = 11753474067,
        ["Elton John - Heart Skip"] = 11309255148, ["Elton John - Still Standing"] = 11444443576,
        ["Elton John - Elevate"] = 11394033602, ["Elton John - Cat Man"] = 11444441914,
        ["Elton John - Piano Jump"] = 11453082181, ["Alo Yoga Pose - Triangle"] = 12507084541,
        ["Alo Yoga Pose - Warrior II"] = 12507083048, ["Alo Yoga Pose - Lotus Position"] = 12507085924,
        ["TWICE-Moonlight-Sunrise"] = 12714233242, ["TWICE-Set-Me-Free-Dance-1"] = 12714228341,
        ["TWICE-Set-Me-Free-Dance-2"] = 12714231087, ["Ay-Yo-Dance-Move-NCT-127"] = 12804157977,
        ["TWICE-The-Feels"] = 12874447851, ["Rise-Above-The-Chainsmokers"] = 12992262118,
        ["TWICE-What-Is-Love"] = 13327655243, ["Man-City-Bicycle-Kick"] = 13421057998,
        ["TWICE-Fancy"] = 13520524517, ["TWICE Pop by Nayeon"] = 13768941455,
        ["Tommy - Archer"] = 13823324057, ["Man City Backflip"] = 13694100677,
        ["Man-City-Scorpion-Kick"] = 13694096724, ["Arm Twist"] = 10713968716,
        ["YUNGBLUD – HIGH KICK"] = 14022936101, ["TWICE Like Ooh-Ahh"] = 14123781004,
        ["Baby Queen - Air Guitar & Knee Slide"] = 14352335202, ["Baby Queen - Dramatic Bow"] = 14352337694,
        ["Baby Queen - Face Frame"] = 14352340648, ["Baby Queen - Bouncy Twirl"] = 14352343065,
        ["Baby Queen - Strut"] = 14352362059, ["BLACKPINK Pink Venom - Get em Get em Get em"] = 14548619594,
        ["BLACKPINK Pink Venom - I Bring the Pain Like…"] = 14548620495,
        ["BLACKPINK Pink Venom - Straight to Ya Dome"] = 14548621256, ["TWICE LIKEY"] = 14899979575,
        ["TWICE Feel Special"] = 14899980745, ["BLACKPINK Shut Down - Part 1"] = 14901306096,
        ["BLACKPINK Shut Down - Part 2"] = 14901308987, ["Bone Chillin' Bop"] = 15122972413,
        ["Paris Hilton - Sliving For The Groove"] = 15392759696, ["Paris Hilton - Iconic IT-Grrrl"] = 15392756794,
        ["Paris Hilton - Checking My Angles"] = 15392752812, ["BLACKPINK JISOO Flower"] = 15439354020,
        ["BLACKPINK JENNIE You and Me"] = 15439356296, ["Rock n Roll"] = 15505458452,
        ["Victory Dance"] = 15505456446, ["Flex Walk"] = 15505459811, ["Olivia Rodrigo Head Bop"] = 15517864808,
        ["Olivia Rodrigo good 4 u"] = 15517862739, ["Olivia Rodrigo Fall Back to Float"] = 15549124879,
        ["Nicki Minaj That's That Super Bass"] = 15571446961, ["Nicki Minaj Boom Boom Boom"] = 15571448688,
        ["Nicki Minaj Anaconda"] = 15571450952, ["Nicki Minaj Starships"] = 15571453761,
        ["Yungblud Happier Jump"] = 15609995579, ["Festive Dance"] = 15679621440,
        ["BLACKPINK LISA Money"] = 15679623052, ["BLACKPINK ROSÉ On The Ground"] = 15679624464,
        ["Imagine Dragons - “Bones” Dance"] = 15689279687, ["GloRilla - \"Tomorrow\" Dance"] = 15689278184,
        ["d4vd - Backflip"] = 15693621070, ["ericdoa - dance"] = 15698402762, ["Cuco - Levitate"] = 15698404340,
        ["Mean Girls Dance Break"] = 15963314052, ["Paris Hilton Sanasa"] = 16126469463,
        ["BLACKPINK Ice Cream"] = 16181797368, ["BLACKPINK Kill This Love"] = 16181798319,
        ["TWICE I GOT YOU part 1"] = 16215030041, ["TWICE I GOT YOU part 2"] = 16256203246,
        ["Dave's Spin Move - Glass Animals"] = 16272432203, ["Sol de Janeiro - Samba"] = 16270690701,
        ["Beauty Touchdown"] = 16302968986, ["Skadoosh Emote - Kung Fu Panda 4"] = 16371217304,
        ["Jawny - Stomp"] = 16392075853, ["Mae Stephens - Piano Hands"] = 16553163212,
        ["BLACKPINK Boombayah Emote"] = 16553164850, ["BLACKPINK DDU-DU DDU-DU"] = 16553170471,
        ["HIPMOTION - Amaarae"] = 16572740012, ["Mae Stephens – Arm Wave"] = 16584481352,
        ["Wanna play?"] = 16646423316, ["BLACKPINK-How-You-Like-That"] = 16874470507,
        ["BLACKPINK - Lovesick Girls"] = 16874472321, ["Mini Kong"] = 17000021306,
        ["HUGO Let's Drive!"] = 17360699557, ["Wisp - air guitar"] = 17370775305,
        ["Vans Ollie"] = 18305395285, ["Sturdy Dance - Ice Spice"] = 17746180844,
        ["Rolling Stones Guitar Strum"] = 18148804340, ["Rock Out - Bebe Rexha"] = 18225053113,
        ["SpongeBob Imaginaaation 🌈"] = 18443237526, ["SpongeBob Dance"] = 18443245017,
        ["Shrek Roar"] = 18524313628, ["Team USA Breaking Emote"] = 18526288497,
        ["NBA WNBA Fadeaway"] = 18526362841, ["Vroom Vroom"] = 18526397037,
        ["TMNT Dance"] = 18665811005, ["Olympic Dismount"] = 18665825805,
        ["BLACKPINK As If It's Your Last"] = 18855536648, ["BLACKPINK Don't know what to do"] = 18855531354,
        ["TWICE ABCD by Nayeon"] = 18933706381, ["Charli xcx - Apple Dance"] = 18946844622,
        ["The Zabb"] = 129470135909814, ["Fashion Klossette - Runway my way"] = 80995190624232,
        ["ALTÉGO - Couldn’t Care Less"] = 107875941017127, ["Fashion Roadkill"] = 136831243854748,
        ["Skibidi Toilet - Titan Speakerman Laser Spin"] = 134283166482394,
        ["Chappell Roan HOT TO GO!"] = 85267023718407, ["Secret Handshake Dance"] = 71243990877913,
        ["KATSEYE - Touch"] = 135876612109535, ["Fashion Spin"] = 131669256082047,
        ["TWICE Strategy"] = 97311229290836, ["NBA Monster Dunk"] = 132748833449150,
        ["DearALICE - Ariana"] = 134318425949290, ["The Weeknd Starboy Strut"] = 71105746210464,
        ["The Weeknd Opening Night"] = 133110725387025, ["Robot M3GAN"] = 125803725853577,
        ["M3GAN's Dance"] = 99649534578309, ["Rasputin – Boney M."] = 114872820353992,
        ["Thanos Happy Jump - Squid Game"] = 97611664803614, ["Young-hee Head Spin - Squid Game"] = 112011282168475,
        ["TWICE Takedown"] = 140182843839424, ["Stray Kids Walkin On Water"] = 125064469983655,
        ["TWICE TAKEDOWN DANCE 2"] = 127104635954695
    }

    -- ============================================================
    -- ===== TODAS AS 57 ANIMAÇÕES =====
    -- ============================================================
    local Animations = {
        ["Stylish"] = {Idle = 616136790, Idle2 = 616138447, Idle3 = 886888594, Walk = 616146177, Run = 616140816, Jump = 616139451, Climb = 616133594, Fall = 616134815, Swim = 616143378, SwimIdle = 616144772},
        ["Zombie"] = {Idle = 616158929, Idle2 = 616160636, Idle3 = 885545458, Walk = 616168032, Run = 616163682, Jump = 616161997, Climb = 616156119, Fall = 616157476, Swim = 616165109, SwimIdle = 616166655},
        ["Robot"] = {Idle = 616088211, Idle2 = 616089559, Idle3 = 885531463, Walk = 616095330, Run = 616091570, Jump = 616090535, Climb = 616086039, Fall = 616087089, Swim = 616092998, SwimIdle = 616094091},
        ["Toy"] = {Idle = 782841498, Idle2 = 782845736, Idle3 = 980952228, Walk = 782843345, Run = 782842708, Jump = 782847020, Climb = 782843869, Fall = 782846423, Swim = 782844582, SwimIdle = 782845186},
        ["Cartoony"] = {Idle = 742637544, Idle2 = 742638445, Idle3 = 885477856, Walk = 742640026, Run = 742638842, Jump = 742637942, Climb = 742636889, Fall = 742637151, Swim = 742639220, SwimIdle = 742639812},
        ["Superhero"] = {Idle = 616111295, Idle2 = 616113536, Idle3 = 885535855, Walk = 616122287, Run = 616117076, Jump = 616115533, Climb = 616104706, Fall = 616108001, Swim = 616119360, SwimIdle = 616120861},
        ["Mage"] = {Idle = 707742142, Idle2 = 707855907, Idle3 = 885508740, Walk = 707897309, Run = 707861613, Jump = 707853694, Climb = 707826056, Fall = 707829716, Swim = 707876443, SwimIdle = 707894699},
        ["Levitation"] = {Idle = 616006778, Idle2 = 616008087, Idle3 = 886862142, Walk = 616013216, Run = 616010382, Jump = 616008936, Climb = 616003713, Fall = 616005863, Swim = 616011509, SwimIdle = 616012453},
        ["Vampire"] = {Idle = 1083445855, Idle2 = 1083450166, Idle3 = 1088037547, Walk = 1083473930, Run = 1083462077, Jump = 1083455352, Climb = 1083439238, Fall = 1083443587, Swim = 1083464683, SwimIdle = 1083467779},
        ["Elder"] = {Idle = 845397899, Idle2 = 845400520, Idle3 = 901160519, Walk = 845403856, Run = 845386501, Jump = 845398858, Climb = 845392038, Fall = 845396048, Swim = 845401742, SwimIdle = 845403127},
        ["Werewolf"] = {Idle = 1083195517, Idle2 = 1083214717, Idle3 = 1099492820, Walk = 1083178339, Run = 1083216690, Jump = 1083218792, Climb = 1083182000, Fall = 1083189019, Swim = 1083222527, SwimIdle = 1083225406},
        ["Knight"] = {Idle = 657595757, Idle2 = 657568135, Idle3 = 885499184, Walk = 657552124, Run = 657564596, Jump = 658409194, Climb = 658360781, Fall = 657600338, Swim = 657560551, SwimIdle = 657557095},
        ["Bold"] = {Idle = 16738333868, Idle2 = 16738334710, Idle3 = 16738335517, Walk = 16738340646, Run = 16738337225, Jump = 16738336650, Climb = 16738332169, Fall = 16738333171, Swim = 16738339158, SwimIdle = 16738339817},
        ["Astronaut"] = {Idle = 891621366, Idle2 = 891633237, Idle3 = 1047759695, Walk = 891667138, Run = 891636393, Jump = 891627522, Climb = 891609353, Fall = 891617961, Swim = 891639666, SwimIdle = 891663592},
        ["Bubbly"] = {Idle = 910004836, Idle2 = 910009958, Idle3 = 1018536639, Walk = 910034870, Run = 910025107, Jump = 910016857, Climb = 909997997, Fall = 910001910, Swim = 910028158, SwimIdle = 910030921},
        ["Pirate"] = {Idle = 750781874, Idle2 = 750782770, Idle3 = 885515365, Walk = 750785693, Run = 750783738, Jump = 750782230, Climb = 750779899, Fall = 750780242, Swim = 750784579, SwimIdle = 750785176},
        ["Rthro"] = {Idle = 2510196951, Idle2 = 2510197257, Idle3 = 3711062489, Walk = 2510202577, Run = 2510198475, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Ninja"] = {Idle = 656117400, Idle2 = 656118341, Idle3 = 886742569, Walk = 656121766, Run = 656118852, Jump = 656117878, Climb = 656114359, Fall = 656115606, Swim = 656119721, SwimIdle = 656121397},
        ["Oldschool"] = {Idle = 5319828216, Idle2 = 5319831086, Idle3 = 5392107832, Walk = 5319847204, Run = 5319844329, Jump = 5319841935, Climb = 5319816685, Fall = 5319839762, Swim = 5319850266, SwimIdle = 5319852613},
        ["Realistic"] = {Idle = 17172918855, Idle2 = 17173014241, Idle3 = 17173014241, Walk = 11600249883, Run = 11600211410, Jump = 11600210487, Climb = 11600205519, Fall = 11600206437, Swim = 11600212676, SwimIdle = 11600213505},
        ["No Boundaries"] = {Idle = 18747067405, Idle2 = 18747063918, Idle3 = 18747063918, Walk = 18747074203, Run = 18747070484, Jump = 18747069148, Climb = 18747060903, Fall = 18747062535, Swim = 18747073181, SwimIdle = 18747071682},
        ["NFL Animation"] = {Idle = 92080889861410, Idle2 = 74451233229259, Idle3 = 80884010501210, Walk = 110358958299415, Run = 117333533048078, Jump = 119846112151352, Climb = 134630013742019, Fall = 129773241321032, Swim = 132697394189921, SwimIdle = 79090109939093},
        ["Adidas Aura"] = {Idle = 110211186840347, Idle2 = 114191137265065, Idle3 = 99129837931148, Walk = 83842218823011, Run = 118320322718866, Jump = 109996626521204, Climb = 97824616490448, Fall = 95603166884636, Swim = 134530128383903, SwimIdle = 94922130551805},
        ["Adidas Sports"] = {Idle = 18537376492, Idle2 = 18537371272, Idle3 = 18537374150, Walk = 18537392113, Run = 18537384940, Jump = 18537380791, Climb = 18537363391, Fall = 18537367238, Swim = 18537389531, SwimIdle = 18537387180},
        ["Adidas Community"] = {Idle = 122257458498464, Idle2 = 102357151005774, Idle3 = 89262795687364, Walk = 122150855457006, Run = 82598234841035, Jump = 75290611992385, Climb = 88763136693023, Fall = 98600215928904, Swim = 133308483266208, SwimIdle = 109346520324160},
        ["Wickled Popular"] = {Idle = 118832222982049, Idle2 = 76049494037641, Idle3 = 138255200176080, Walk = 92072849924640, Run = 72301599441680, Jump = 104325245285198, Climb = 131326830509784, Fall = 121152442762481, Swim = 99384245425157, SwimIdle = 113199415118199},
        ["Catwalk Glam"] = {Idle = 133806214992291, Idle2 = 94970088341563, Idle3 = 87105332133518, Walk = 109168724482748, Run = 81024476153754, Jump = 116936326516985, Climb = 119377220967554, Fall = 92294537340807, Swim = 134591743181628, SwimIdle = 98854111361360},
        ["Princess"] = {Idle = 941003647, Idle2 = 941013098, Idle3 = 1159195712, Walk = 941028902, Run = 941015281, Jump = 941008832, Climb = 940996062, Fall = 941000007, Swim = 941018893, SwimIdle = 941025398},
        ["Confident"] = {Idle = 1069977950, Idle2 = 1069987858, Idle3 = 1116160740, Walk = 1070017263, Run = 1070001516, Jump = 1069984524, Climb = 1069946257, Fall = 1069973677, Swim = 1070009914, SwimIdle = 1070012133},
        ["Popstar"] = {Idle = 1212900985, Idle2 = 1150842221, Idle3 = 1239733474, Walk = 1212980338, Run = 1212980348, Jump = 1212954642, Climb = 1213044953, Fall = 1212900995, Swim = 1212852603, SwimIdle = 1070012133},
        ["Patrol"] = {Idle = 1149612882, Idle2 = 1150842221, Idle3 = 1159573567, Walk = 1151231493, Run = 1150967949, Jump = 1150944216, Climb = 1148811837, Fall = 1148863382, Swim = 1151204998, SwimIdle = 1151221899},
        ["Sneaky"] = {Idle = 1132473842, Idle2 = 1132477671, Idle3 = "None", Walk = 1132510133, Run = 1132494274, Jump = 1132489853, Climb = 1132461372, Fall = 1132469004, Swim = 1132500520, SwimIdle = 1132506407},
        ["Cowboy"] = {Idle = 1014390418, Idle2 = 1014398616, Idle3 = 1159487651, Walk = 1014421541, Run = 1014401683, Jump = 1014394726, Climb = 1014380606, Fall = 1014384571, Swim = 1014406523, SwimIdle = 1014411816},
        ["Ghost"] = {Idle = 616006778, Idle2 = 616008087, Idle3 = 616008087, Walk = 616013216, Run = 616013216, Jump = 616008936, Climb = 0, Fall = 616005863, Swim = 616011509, SwimIdle = 616012453},
        ["Ghost 2"] = {Idle = 1151221899, Idle2 = 1151221899, Idle3 = "None", Walk = 1151221899, Run = 1151221899, Jump = 1151221899, Climb = 0, Fall = 1151221899, Swim = 16738339158, SwimIdle = 1151221899},
        ["Mr. Toilet"] = {Idle = 4417977954, Idle2 = 4417978624, Idle3 = 4441285342, Walk = 2510202577, Run = 4417979645, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Udzal"] = {Idle = 3303162274, Idle2 = 3303162549, Idle3 = 3710161342, Walk = 3303162967, Run = 3236836670, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Oinan Thickhoof"] = {Idle = 657595757, Idle2 = 657568135, Idle3 = 885499184, Walk = 2510202577, Run = 3236836670, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Borock"] = {Idle = 3293641938, Idle2 = 3293642554, Idle3 = 3710131919, Walk = 2510202577, Run = 3236836670, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Blocky Mech"] = {Idle = 4417977954, Idle2 = 4417978624, Idle3 = 4441285342, Walk = 2510202577, Run = 4417979645, Jump = 2510197830, Climb = 2510192778, Fall = 2510195892, Swim = 2510199791, SwimIdle = 2510201162},
        ["Stylized Female"] = {Idle = 4708191566, Idle2 = 4708192150, Idle3 = 121221, Walk = 4708193840, Run = 4708192705, Jump = 4708188025, Climb = 4708184253, Fall = 4708186162, Swim = 4708189360, SwimIdle = 4708190607},
        ["R15"] = {Idle = 4211217646, Idle2 = 4211218409, Idle3 = "None", Walk = 4211223236, Run = 4211220381, Jump = 4211219390, Climb = 4211214992, Fall = 4211216152, Swim = 4211221314, SwimIdle = 4374694239},
        ["Mocap"] = {Idle = 913367814, Idle2 = 913373430, Idle3 = "None", Walk = 913402848, Run = 913376220, Jump = 913370268, Climb = 913362637, Fall = 913365531, Swim = 913384386, SwimIdle = 913389285},
        ['Wicked "Dancing Through Life"'] = {Idle = 92849173543269, Idle2 = 132238900951109, Idle3 = 87867222929430, Walk = 73718308412641, Run = 135515454877967, Jump = 78508480717326, Climb = 129447497744818, Fall = 78147885297412, Swim = 110657013921774, SwimIdle = 129183123083281},
        ["Unboxed"] = {Idle = 98281136301627, Idle2 = 138183121662404, Idle3 = 133117300343405, Walk = 90478085024465, Run = 134824450619865, Jump = 121454505477205, Climb = 121145883950231, Fall = 94788218468396, Swim = 105962919001086, SwimIdle = 129126268464847},

        -- ===== NOVOS PACOTES ADICIONADOS =====
        ["Sporty"] = {Idle = 3337994105, Idle2 = 3337994106, Idle3 = 3337994107, Walk = 3337994108, Run = 3337994109, Jump = 3337994110, Climb = 3337994111, Fall = 3337994112, Swim = 3337994113, SwimIdle = 3337994114},
        ["Scientist"] = {Idle = 3338097973, Idle2 = 3338097974, Idle3 = 3338097975, Walk = 3338097976, Run = 3338097977, Jump = 3338097978, Climb = 3338097979, Fall = 3338097980, Swim = 3338097981, SwimIdle = 3338097982},
        ["Explorer"] = {Idle = 3338066331, Idle2 = 3338066332, Idle3 = 3338066333, Walk = 3338066334, Run = 3338066335, Jump = 3338066336, Climb = 3338066337, Fall = 3338066338, Swim = 3338066339, SwimIdle = 3338066340},
        ["Builder"] = {Idle = 3338055167, Idle2 = 3338055168, Idle3 = 3338055169, Walk = 3338055170, Run = 3338055171, Jump = 3338055172, Climb = 3338055173, Fall = 3338055174, Swim = 3338055175, SwimIdle = 3338055176},
        ["Parkour"] = {Idle = 616006778, Idle2 = 616008087, Idle3 = 616008936, Walk = 616013216, Run = 616010382, Jump = 616008936, Climb = 616003713, Fall = 616005863, Swim = 616011509, SwimIdle = 616012453},
        ["Catwalk"] = {Idle = 3334424322, Idle2 = 3334424323, Idle3 = 3334424324, Walk = 3334424325, Run = 3334424326, Jump = 3334424327, Climb = 3334424328, Fall = 3334424329, Swim = 3334424330, SwimIdle = 3334424331},
        ["Alien"] = {Idle = 616088211, Idle2 = 616089559, Idle3 = 616090535, Walk = 616095330, Run = 616091570, Jump = 616090535, Climb = 616086039, Fall = 616087089, Swim = 616092998, SwimIdle = 616094091},
        ["Dragon"] = {Idle = 3337966527, Idle2 = 3337966528, Idle3 = 3337966529, Walk = 3337966530, Run = 3337966531, Jump = 3337966532, Climb = 3337966533, Fall = 3337966534, Swim = 3337966535, SwimIdle = 3337966536},
        ["Ninja Run"] = {Idle = 656117400, Idle2 = 656118341, Idle3 = 656117878, Walk = 656121766, Run = 656118852, Jump = 656117878, Climb = 656114359, Fall = 656115606, Swim = 656119721, SwimIdle = 656121397},
        ["Witch"] = {Idle = 707742142, Idle2 = 707855907, Idle3 = 707853694, Walk = 707897309, Run = 707861613, Jump = 707853694, Climb = 707826056, Fall = 707829716, Swim = 707876443, SwimIdle = 707894699},
        ["Gentleman"] = {Idle = 3334424322, Idle2 = 3334424323, Idle3 = 3334424324, Walk = 3334424325, Run = 3334424326, Jump = 3334424327, Climb = 3334424328, Fall = 3334424329, Swim = 3334424330, SwimIdle = 3334424331},
        ["Cyborg"] = {Idle = 616111295, Idle2 = 616113536, Idle3 = 616115533, Walk = 616122287, Run = 616117076, Jump = 616115533, Climb = 616104706, Fall = 616108001, Swim = 616119360, SwimIdle = 616120861}
    }
    -- ===== FUNÇÕES DE ANIMAÇÃO =====
    local function aplicarAtributosTrilhas()
        local char = game.Players.LocalPlayer.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                for _, track in pairs(hum:GetPlayingAnimationTracks()) do
                    track:AdjustSpeed(configSpeed)
                end
            end
        end
    end

    local function PlayAnimation(id)
        local char = game.Players.LocalPlayer.Character
        if not char then return nil end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return nil end
        local anim = Instance.new("Animation")
        anim.AnimationId = "rbxassetid://" .. tostring(id)
        local track = hum:LoadAnimation(anim)
        if track then
            track.Looped = configLoop
            track:Play()
            track:AdjustSpeed(configSpeed)
        end
        return track
    end

    local function salvarOriginais()
        local char = game.Players.LocalPlayer.Character
        if not char then return end
        local anim = char:FindFirstChild("Animate")
        if not anim then return end
        if next(origAnims) then return end
        
        origAnims.idle1 = anim.idle.Animation1.AnimationId
        origAnims.idle2 = anim.idle.Animation2.AnimationId
        origAnims.walk = anim.walk:FindFirstChildOfClass("Animation").AnimationId
        origAnims.run = anim.run:FindFirstChildOfClass("Animation").AnimationId
        origAnims.jump = anim.jump:FindFirstChildOfClass("Animation").AnimationId
        origAnims.climb = anim.climb:FindFirstChildOfClass("Animation").AnimationId
        origAnims.fall = anim.fall:FindFirstChildOfClass("Animation").AnimationId
        if anim:FindFirstChild("swim") then
            origAnims.swim = anim.swim:FindFirstChildOfClass("Animation").AnimationId
            origAnims.swimidle = anim.swimidle:FindFirstChildOfClass("Animation").AnimationId
        end
    end

    local function resetarAnims()
        local char = game.Players.LocalPlayer.Character
        if not char then return end
        local anim = char:FindFirstChild("Animate")
        if not anim then return end
        
        if origAnims.idle1 then anim.idle.Animation1.AnimationId = origAnims.idle1 end
        if origAnims.idle2 then anim.idle.Animation2.AnimationId = origAnims.idle2 end
        if origAnims.walk then anim.walk:FindFirstChildOfClass("Animation").AnimationId = origAnims.walk end
        if origAnims.run then anim.run:FindFirstChildOfClass("Animation").AnimationId = origAnims.run end
        if origAnims.jump then anim.jump:FindFirstChildOfClass("Animation").AnimationId = origAnims.jump end
        if origAnims.climb then anim.climb:FindFirstChildOfClass("Animation").AnimationId = origAnims.climb end
        if origAnims.fall then anim.fall:FindFirstChildOfClass("Animation").AnimationId = origAnims.fall end
        if origAnims.swim and anim:FindFirstChild("swim") then
            anim.swim:FindFirstChildOfClass("Animation").AnimationId = origAnims.swim
            anim.swimidle:FindFirstChildOfClass("Animation").AnimationId = origAnims.swimidle or ""
        end
        
        anim.Disabled = true
        task.wait(0.05)
        anim.Disabled = false
    end

    local function tocarEmote(nome)
        local char = game.Players.LocalPlayer.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        
        if emoteAtual == nome then
            for _, track in pairs(hum:GetPlayingAnimationTracks()) do track:Stop() end
            emoteAtual = nil
            return
        end
        
        for _, track in pairs(hum:GetPlayingAnimationTracks()) do track:Stop() end
        
        local id = Emotes[nome]
        if id then
            local track = PlayAnimation(id)
            if track then
                emoteAtual = nome
            end
        end
    end

    -- ============================================================
    -- ===== FUNÇÃO TOCAR ANIMAÇÃO CORRIGIDA SEM TRAVAR =====
    -- ============================================================
    local function tocarAnimacao(nome, forcar)
        local char = game.Players.LocalPlayer.Character
        if not char then return end
        
        -- Aguarda o Character carregar completamente
        char:WaitForChild("Humanoid")
        char:WaitForChild("Animate")
        
        local anim = char:FindFirstChild("Animate")
        if not anim then return end
        
        -- Se clicou na mesma animação, reseta (apenas se não for forçado)
        if not forcar and animAtual == nome then
            resetarAnims()
            animAtual = nil
            return
        end
        
        local data = Animations[nome]
        if not data then return end
        
        -- Para todas as tracks atuais
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            for _, track in pairs(hum:GetPlayingAnimationTracks()) do
                track:Stop()
            end
        end
        
        -- Salva originais se não tiver salvo ainda
        salvarOriginais()
        
        local URL = "http://www.roblox.com/asset/?id="
        
        -- Aplica IDLE
        if anim:FindFirstChild("idle") then
            local idle1 = anim.idle:FindFirstChild("Animation1")
            local idle2 = anim.idle:FindFirstChild("Animation2")
            if idle1 then
                idle1.AnimationId = URL .. tostring(data.Idle)
                idle1.Weight.Value = 9
            end
            if idle2 then
                idle2.AnimationId = URL .. tostring(data.Idle2)
                idle2.Weight.Value = 1
            end
        end
        
        -- Aplica POSE (Idle3)
        if data.Idle3 and data.Idle3 ~= "None" and anim:FindFirstChild("pose") then
            local pose = anim.pose:FindFirstChildOfClass("Animation")
            if pose then
                pose.AnimationId = URL .. tostring(data.Idle3)
            end
        end
        
        -- Aplica WALK
        local walkAnim = anim:FindFirstChild("walk")
        if walkAnim then
            local walk = walkAnim:FindFirstChildOfClass("Animation")
            if walk then
                walk.AnimationId = URL .. tostring(data.Walk)
            end
        end
        
        -- Aplica RUN
        local runAnim = anim:FindFirstChild("run")
        if runAnim then
            local run = runAnim:FindFirstChildOfClass("Animation")
            if run then
                run.AnimationId = URL .. tostring(data.Run)
            end
        end
        
        -- Aplica JUMP
        local jumpAnim = anim:FindFirstChild("jump")
        if jumpAnim then
            local jump = jumpAnim:FindFirstChildOfClass("Animation")
            if jump then
                jump.AnimationId = URL .. tostring(data.Jump)
            end
        end
        
        -- Aplica CLIMB
        local climbAnim = anim:FindFirstChild("climb")
        if climbAnim then
            local climb = climbAnim:FindFirstChildOfClass("Animation")
            if climb then
                climb.AnimationId = URL .. tostring(data.Climb)
            end
        end
        
        -- Aplica FALL
        local fallAnim = anim:FindFirstChild("fall")
        if fallAnim then
            local fall = fallAnim:FindFirstChildOfClass("Animation")
            if fall then
                fall.AnimationId = URL .. tostring(data.Fall)
            end
        end
        
        -- Aplica SWIM e SWIMIDLE
        if anim:FindFirstChild("swim") then
            local swim = anim.swim:FindFirstChildOfClass("Animation")
            local swimIdle = anim.swimidle:FindFirstChildOfClass("Animation")
            if swim then
                swim.AnimationId = URL .. tostring(data.Swim)
            end
            if swimIdle then
                swimIdle.AnimationId = URL .. tostring(data.SwimIdle)
            end
        end
        
        -- Força o Humanoid a reavaliar o estado atual (sem desligar o Animate)
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            local estadoAtual = hum:GetState()
            hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
            task.wait(0.02)
            hum:ChangeState(estadoAtual)
        end
        
        animAtual = nome
        task.delay(0.2, aplicarAtributosTrilhas)
    end

    -- ============================================================
    -- ===== CRIAÇÃO DA JANELA PRINCIPAL (Nero Style) =====
    -- ============================================================
    local function criarJanela()
        if guiJanela then
            guiJanela:Destroy()
            guiJanela = nil
            framePrincipal = nil
        end

        guiJanela = Instance.new("ScreenGui")
        guiJanela.Name = "NeroCorpoAnimationsUI"
        guiJanela.ResetOnSpawn = false
        guiJanela.DisplayOrder = 10 -- Define prioridade de exibição ajustada para não sobrepor a UI mãe
        guiJanela.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        guiJanela.Parent = game:GetService("CoreGui")

        framePrincipal = Instance.new("CanvasGroup")
        framePrincipal.Size = UDim2.new(0, 420, 0, 310)
        framePrincipal.Position = UDim2.new(0.5, -210, 0.5, -155)
        framePrincipal.BackgroundColor3 = Cores.BgPrincipal
        framePrincipal.BorderSizePixel = 0
        framePrincipal.ClipsDescendants = true
        framePrincipal.Parent = guiJanela

        -- Borda mais fina (Thickness = 1)
        local strokePrincipal = Instance.new("UIStroke")
        strokePrincipal.Color = Cores.BorderGlow
        strokePrincipal.Thickness = 1
        strokePrincipal.Parent = framePrincipal

        local cornerPrincipal = Instance.new("UICorner")
        cornerPrincipal.CornerRadius = UDim.new(0, 16)
        cornerPrincipal.Parent = framePrincipal

        -- .topbar
        local topbar = Instance.new("Frame")
        topbar.Size = UDim2.new(1, 0, 0, 38)
        topbar.BackgroundColor3 = Cores.BgTop
        topbar.BorderSizePixel = 0
        topbar.Parent = framePrincipal

        local topbarBottomBorder = Instance.new("Frame")
        topbarBottomBorder.Size = UDim2.new(1, 0, 0, 1)
        topbarBottomBorder.Position = UDim2.new(0, 0, 1, -1)
        topbarBottomBorder.BackgroundColor3 = Cores.Laranja
        topbarBottomBorder.BackgroundTransparency = 0.75
        topbarBottomBorder.BorderSizePixel = 0
        topbarBottomBorder.Parent = topbar

        local titulo = Instance.new("TextLabel")
        titulo.Size = UDim2.new(1, -60, 1, 0)
        titulo.Position = UDim2.new(0, 24, 0, 0)
        titulo.BackgroundTransparency = 1
        titulo.Text = "Animaçoes .v20"
        titulo.TextColor3 = Cores.LaranjaVib
        titulo.TextSize = 13
        titulo.Font = Enum.Font.GothamBold
        titulo.TextXAlignment = Enum.TextXAlignment.Left
        titulo.Parent = topbar

        -- ===== BOTÃO MINIMIZAR ESTILIZADO COM O DISCO/ANEL GIRATÓRIO CSS =====
        local btnMinimizar = Instance.new("TextButton")
        btnMinimizar.Size = UDim2.new(0, 22, 0, 22)
        btnMinimizar.Position = UDim2.new(1, -30, 0, 8)
        btnMinimizar.BackgroundTransparency = 1
        btnMinimizar.Text = ""
        btnMinimizar.Parent = topbar

        local anelOuter = Instance.new("Frame")
        anelOuter.Size = UDim2.new(1, 0, 1, 0)
        anelOuter.BackgroundTransparency = 0
        anelOuter.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        anelOuter.BorderSizePixel = 0
        anelOuter.Parent = btnMinimizar

        local cornerOuter = Instance.new("UICorner")
        cornerOuter.CornerRadius = UDim.new(1, 0)
        cornerOuter.Parent = anelOuter

        local gradAnel = Instance.new("UIGradient")
        gradAnel.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0.00, Color3.fromRGB(179, 18, 0)),   -- #B31200 (0deg)
            ColorSequenceKeypoint.new(0.25, Color3.fromRGB(255, 51, 0)),   -- #FF3300 (90deg)
            ColorSequenceKeypoint.new(0.50, Color3.fromRGB(255, 153, 0)),  -- #FF9900 (180deg)
            ColorSequenceKeypoint.new(0.61, Color3.fromRGB(255, 199, 102)),-- #FFC766 (220deg)
            ColorSequenceKeypoint.new(0.80, Color3.fromRGB(255, 51, 0)),   -- #FF3300 (290deg)
            ColorSequenceKeypoint.new(1.00, Color3.fromRGB(179, 18, 0))    -- #B31200 (360deg)
        })
        gradAnel.Rotation = 0
        gradAnel.Parent = anelOuter


        local mioloVazado = Instance.new("Frame")
        mioloVazado.Size = UDim2.new(1, -6, 1, -6)
        mioloVazado.Position = UDim2.new(0, 3, 0, 3)
        mioloVazado.BackgroundColor3 = Cores.BgTop
        mioloVazado.BorderSizePixel = 0
        mioloVazado.Parent = anelOuter

        local cornerMiolo = Instance.new("UICorner")
        cornerMiolo.CornerRadius = UDim.new(1, 0)
        cornerMiolo.Parent = mioloVazado

        -- Animação de Giro do Anel (CSS @keyframes girar)
        local rotConn = game:GetService("RunService").RenderStepped:Connect(function(dt)
            if gradAnel and gradAnel.Parent then
                gradAnel.Rotation = (gradAnel.Rotation + (dt * (360 / 1.4))) % 360
            end
        end)

        -- .content
        local content = Instance.new("Frame")
        content.Size = UDim2.new(1, -24, 1, -74)
        content.Position = UDim2.new(0, 12, 0, 48)
        content.BackgroundTransparency = 1
        content.Parent = framePrincipal

        -- .abas (Container)
        local abas = Instance.new("Frame")
        abas.Size = UDim2.new(1, 0, 0, 32)
        abas.BackgroundColor3 = Cores.BgSecundario
        abas.BorderSizePixel = 0
        abas.Parent = content

        local cornerAbas = Instance.new("UICorner")
        cornerAbas.CornerRadius = UDim.new(0, 10)
        cornerAbas.Parent = abas
        
        local strokeAbas = Instance.new("UIStroke")
        strokeAbas.Color = Cores.Laranja
        strokeAbas.Transparency = 0.85
        strokeAbas.Thickness = 1
        strokeAbas.Parent = abas

        local listAbas = Instance.new("UIListLayout")
        listAbas.FillDirection = Enum.FillDirection.Horizontal
        listAbas.HorizontalAlignment = Enum.HorizontalAlignment.Center
        listAbas.VerticalAlignment = Enum.VerticalAlignment.Center
        listAbas.Padding = UDim.new(0, 4)
        listAbas.Parent = abas

        -- Páginas Container
        local paginas = Instance.new("Frame")
        paginas.Size = UDim2.new(1, 0, 1, -42)
        paginas.Position = UDim2.new(0, 0, 0, 42)
        paginas.BackgroundTransparency = 1
        paginas.Parent = content

        local btnAbas = {}
        local framesPaginas = {}

        local function criarAba(nome, index)
            local aba = Instance.new("TextButton")
            aba.Size = UDim2.new(0.33, -3, 1, -6)
            aba.BackgroundColor3 = Cores.Texto
            aba.BackgroundTransparency = 1
            aba.Text = nome
            aba.TextColor3 = Cores.TextoMuted
            aba.TextSize = 11
            aba.Font = Enum.Font.GothamBold
            aba.Parent = abas
            
            local cornerAba = Instance.new("UICorner")
            cornerAba.CornerRadius = UDim.new(0, 7)
            cornerAba.Parent = aba

            local grad = Instance.new("UIGradient")
            grad.Color = ColorSequence.new{
                ColorSequenceKeypoint.new(0, Cores.LaranjaVib),
                ColorSequenceKeypoint.new(1, Cores.LaranjaEscuro)
            }
            grad.Rotation = 90
            grad.Enabled = false
            grad.Parent = aba

            local pagina = Instance.new("ScrollingFrame")
            pagina.Size = UDim2.new(1, 0, 1, 0)
            pagina.BackgroundTransparency = 1
            pagina.BorderSizePixel = 0
            pagina.ScrollBarThickness = 4
            pagina.ScrollBarImageColor3 = Cores.Laranja
            pagina.Visible = false
            pagina.Parent = paginas

            if index == 3 then
                local listLayout = Instance.new("UIListLayout", pagina)
                listLayout.SortOrder = Enum.SortOrder.LayoutOrder
                listLayout.Padding = UDim.new(0, 10)
            else
                local grid = Instance.new("UIGridLayout", pagina)
                grid.CellSize = UDim2.new(0.333, -6, 0, 38)
                grid.CellPadding = UDim2.new(0, 8, 0, 8)
                grid.SortOrder = Enum.SortOrder.LayoutOrder
            end

            btnAbas[index] = aba
            framesPaginas[index] = pagina

            aba.MouseButton1Click:Connect(function()
                for i, a in ipairs(btnAbas) do
                    a.BackgroundTransparency = 1
                    a.TextColor3 = Cores.TextoMuted
                    a:FindFirstChildOfClass("UIGradient").Enabled = false
                    framesPaginas[i].Visible = false
                end
                aba.BackgroundTransparency = 0
                aba.TextColor3 = Cores.BgPrincipal
                aba:FindFirstChildOfClass("UIGradient").Enabled = true
                pagina.Visible = true
            end)

            return pagina
        end

        local pageEmotes = criarAba("EMOTES", 1)
        local pageAnims = criarAba("ANIMAÇÕES", 2)
        local pageConfig = criarAba("CONFIG", 3)

        -- ===== STATUSBAR =====
        local statusbar = Instance.new("Frame")
        statusbar.Size = UDim2.new(1, 0, 0, 24)
        statusbar.Position = UDim2.new(0, 0, 1, -24)
        statusbar.BackgroundColor3 = Cores.BgTop
        statusbar.BorderSizePixel = 0
        statusbar.Parent = framePrincipal

        local statusTopBorder = Instance.new("Frame")
        statusTopBorder.Size = UDim2.new(1, 0, 0, 1)
        statusTopBorder.BackgroundColor3 = Cores.Laranja
        statusTopBorder.BackgroundTransparency = 0.8
        statusTopBorder.BorderSizePixel = 0
        statusTopBorder.Parent = statusbar

        local statusText = Instance.new("TextLabel")
        statusText.Size = UDim2.new(1, -48, 1, 0)
        statusText.Position = UDim2.new(0, 24, 0, 0)
        statusText.BackgroundTransparency = 1
        statusText.Text = "📦 Emotes: 262   🎬 Animações: 57"
        statusText.TextColor3 = Cores.LaranjaVib
        statusText.TextSize = 10
        statusText.Font = Enum.Font.GothamMedium
        statusText.TextXAlignment = Enum.TextXAlignment.Left
        statusText.Parent = statusbar

        local statusHint = Instance.new("TextLabel")
        statusHint.Size = UDim2.new(0, 100, 1, 0)
        statusHint.Position = UDim2.new(1, -124, 0, 0)
        statusHint.BackgroundTransparency = 1
        statusHint.Text = "arraste a barra superior"
        statusHint.TextColor3 = Cores.TextoMuted
        statusHint.TextSize = 9
        statusHint.Font = Enum.Font.Gotham
        statusHint.TextXAlignment = Enum.TextXAlignment.Right
        statusHint.Parent = statusbar

        -- ===== CRIAÇÃO DE CARDS =====
        local activeCards = {}
        local function criarCartao(parent, texto, tipo)
            local cartao = Instance.new("TextButton")
            cartao.BackgroundColor3 = Cores.BgCartao
            cartao.Text = texto
            cartao.TextColor3 = Cores.Texto
            cartao.TextSize = 10
            cartao.Font = Enum.Font.GothamSemibold
            cartao.TextScaled = true
            cartao.Parent = parent

            local constraint = Instance.new("UITextSizeConstraint", cartao)
            constraint.MaxTextSize = 11
            constraint.MinTextSize = 7

            local padding = Instance.new("UIPadding", cartao)
            padding.PaddingLeft = UDim.new(0, 4)
            padding.PaddingRight = UDim.new(0, 4)
            padding.PaddingTop = UDim.new(0, 4)
            padding.PaddingBottom = UDim.new(0, 4)

            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 8)
            corner.Parent = cartao

            local stroke = Instance.new("UIStroke")
            stroke.Color = Cores.Texto
            stroke.Transparency = 0.95
            stroke.Thickness = 1
            stroke.Parent = cartao

            local grad = Instance.new("UIGradient")
            grad.Color = ColorSequence.new{
                ColorSequenceKeypoint.new(0, Cores.LaranjaVib),
                ColorSequenceKeypoint.new(1, Cores.LaranjaEscuro)
            }
            grad.Rotation = 90
            grad.Enabled = false
            grad.Parent = cartao

            if (tipo == "Emote" and emoteAtual == texto) or (tipo == "Anim" and animAtual == texto) then
                cartao.BackgroundTransparency = 0
                cartao.TextColor3 = Cores.BgPrincipal
                cartao.Font = Enum.Font.GothamBold
                grad.Enabled = true
                stroke.Color = Cores.Laranja
                stroke.Transparency = 0
                activeCards[tipo] = cartao
            end

            cartao.MouseButton1Click:Connect(function()
                if activeCards[tipo] then
                    activeCards[tipo].BackgroundTransparency = 0
                    activeCards[tipo].TextColor3 = Cores.Texto
                    activeCards[tipo].Font = Enum.Font.GothamSemibold
                    activeCards[tipo]:FindFirstChildOfClass("UIGradient").Enabled = false
                    activeCards[tipo]:FindFirstChildOfClass("UIStroke").Color = Cores.Texto
                    activeCards[tipo]:FindFirstChildOfClass("UIStroke").Transparency = 0.95
                end
                
                cartao.BackgroundTransparency = 0
                cartao.TextColor3 = Cores.BgPrincipal
                cartao.Font = Enum.Font.GothamBold
                grad.Enabled = true
                stroke.Color = Cores.Laranja
                stroke.Transparency = 0
                
                activeCards[tipo] = cartao

                if tipo == "Emote" then
                    tocarEmote(texto)
                else
                    tocarAnimacao(texto)
                end
            end)
        end

        local emoteNames = {}
        for nome, _ in pairs(Emotes) do table.insert(emoteNames, nome) end
        table.sort(emoteNames, function(a, b) return a:lower() < b:lower() end)
        for _, nome in ipairs(emoteNames) do
            criarCartao(pageEmotes, nome, "Emote")
        end
        pageEmotes.CanvasSize = UDim2.new(0, 0, 0, math.ceil(#emoteNames/3) * (38 + 8) + 8)

        local animNames = {}
        for nome, _ in pairs(Animations) do table.insert(animNames, nome) end
        table.sort(animNames, function(a, b) return a:lower() < b:lower() end)
        for _, nome in ipairs(animNames) do
            criarCartao(pageAnims, nome, "Anim")
        end
        pageAnims.CanvasSize = UDim2.new(0, 0, 0, math.ceil(#animNames/3) * (38 + 8) + 8)

        -- ===== CRIAÇÃO DA ABA CONFIGURAÇÕES =====
        local function criarLinhaConfig(titulo, subtitulo)
            local row = Instance.new("Frame")
            row.Size = UDim2.new(1, 0, 0, 52)
            row.BackgroundColor3 = Cores.BgSecundario
            row.Parent = pageConfig

            local stroke = Instance.new("UIStroke")
            stroke.Color = Cores.Laranja
            stroke.Transparency = 0.85
            stroke.Thickness = 1
            stroke.Parent = row

            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 10)
            corner.Parent = row
            
            local lblTit = Instance.new("TextLabel", row)
            lblTit.Size = UDim2.new(0.6, 0, 0, 16)
            lblTit.Position = UDim2.new(0, 14, 0, 10)
            lblTit.BackgroundTransparency = 1
            lblTit.Text = titulo
            lblTit.TextColor3 = Cores.Texto
            lblTit.TextSize = 12
            lblTit.Font = Enum.Font.GothamBold
            lblTit.TextXAlignment = Enum.TextXAlignment.Left

            local lblSub = Instance.new("TextLabel", row)
            lblSub.Size = UDim2.new(0.6, 0, 0, 14)
            lblSub.Position = UDim2.new(0, 14, 0, 26)
            lblSub.BackgroundTransparency = 1
            lblSub.Text = subtitulo
            lblSub.TextColor3 = Cores.TextoMuted
            lblSub.TextSize = 10
            lblSub.Font = Enum.Font.Gotham
            lblSub.TextXAlignment = Enum.TextXAlignment.Left

            return row
        end

        local rowLoop = criarLinhaConfig("Loop das Animações", "Repetir automaticamente ao terminar")
        
        local switchBg = Instance.new("TextButton", rowLoop)
        switchBg.Size = UDim2.new(0, 44, 0, 22)
        switchBg.Position = UDim2.new(1, -58, 0.5, -11)
        switchBg.BackgroundColor3 = configLoop and Cores.Laranja or Color3.fromRGB(42, 42, 53)
        switchBg.Text = ""
        local switchCorner = Instance.new("UICorner", switchBg)
        switchCorner.CornerRadius = UDim.new(0, 11)

        local switchKnob = Instance.new("Frame", switchBg)
        switchKnob.Size = UDim2.new(0, 16, 0, 16)
        switchKnob.Position = configLoop and UDim2.new(0, 25, 0, 3) or UDim2.new(0, 3, 0, 3)
        switchKnob.BackgroundColor3 = configLoop and Cores.BgPrincipal or Cores.Texto
        local knobCorner = Instance.new("UICorner", switchKnob)
        knobCorner.CornerRadius = UDim.new(1, 0)

        switchBg.MouseButton1Click:Connect(function()
            configLoop = not configLoop
            if configLoop then
                switchBg:TweenSizeAndPosition(UDim2.new(0, 44, 0, 22), UDim2.new(1, -58, 0.5, -11), "Out", "Quad", 0.2, true)
                switchBg.BackgroundColor3 = Cores.Laranja
                switchKnob:TweenPosition(UDim2.new(0, 25, 0, 3), "Out", "Quad", 0.2, true)
                switchKnob.BackgroundColor3 = Cores.BgPrincipal
            else
                switchBg.BackgroundColor3 = Color3.fromRGB(42, 42, 53)
                switchKnob:TweenPosition(UDim2.new(0, 3, 0, 3), "Out", "Quad", 0.2, true)
                switchKnob.BackgroundColor3 = Cores.Texto
            end
        end)

        local rowSpeed = criarLinhaConfig("Velocidade da Animação", "Ajuste a velocidade de execução")

        local sliderWrap = Instance.new("Frame", rowSpeed)
        sliderWrap.Size = UDim2.new(0, 140, 1, 0)
        sliderWrap.Position = UDim2.new(1, -154, 0, 0)
        sliderWrap.BackgroundTransparency = 1

        local valTxt = Instance.new("TextLabel", sliderWrap)
        valTxt.Size = UDim2.new(0, 32, 1, 0)
        valTxt.Position = UDim2.new(1, 0, 0, 0)
        valTxt.BackgroundTransparency = 1
        valTxt.Text = string.format("%.1fx", configSpeed)
        valTxt.TextColor3 = Cores.LaranjaVib
        valTxt.TextSize = 11
        valTxt.Font = Enum.Font.GothamBold
        valTxt.TextXAlignment = Enum.TextXAlignment.Right

        local sliderBg = Instance.new("TextButton", sliderWrap)
        sliderBg.Size = UDim2.new(1, -36, 0, 6)
        sliderBg.Position = UDim2.new(0, 0, 0.5, -3)
        sliderBg.BackgroundColor3 = Color3.fromRGB(42, 42, 53)
        sliderBg.Text = ""
        sliderBg.AutoButtonColor = false
        local sbgCorner = Instance.new("UICorner", sliderBg)
        sbgCorner.CornerRadius = UDim.new(0, 3)

        local sliderFill = Instance.new("Frame", sliderBg)
        local initialPercent = (configSpeed - 0.2) / 2.8
        sliderFill.Size = UDim2.new(initialPercent, 0, 1, 0)
        sliderFill.BackgroundColor3 = Cores.LaranjaVib
        local fillCorner = Instance.new("UICorner", sliderFill)
        fillCorner.CornerRadius = UDim.new(0, 3)

        local sliderKnobUI = Instance.new("Frame", sliderBg)
        sliderKnobUI.Size = UDim2.new(0, 14, 0, 14)
        sliderKnobUI.Position = UDim2.new(initialPercent, -7, 0.5, -7)
        sliderKnobUI.BackgroundColor3 = Cores.LaranjaVib
        local snobCorner = Instance.new("UICorner", sliderKnobUI)
        snobCorner.CornerRadius = UDim.new(1, 0)

        local isDragging = false
        local function updateSlider(input)
            local rx = math.clamp(input.Position.X - sliderBg.AbsolutePosition.X, 0, sliderBg.AbsoluteSize.X)
            local percent = rx / sliderBg.AbsoluteSize.X
            sliderKnobUI.Position = UDim2.new(percent, -7, 0.5, -7)
            sliderFill.Size = UDim2.new(percent, 0, 1, 0)
            
            local val = 0.2 + (percent * 2.8)
            configSpeed = math.floor(val * 10) / 10 
            valTxt.Text = string.format("%.1fx", configSpeed)
            
            aplicarAtributosTrilhas()
        end

        sliderBg.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isDragging = true
                updateSlider(input)
            end
        end)
        
        sliderBg.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isDragging = false
            end
        end)
        
        game:GetService("UserInputService").InputChanged:Connect(function(input)
            if isDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                updateSlider(input)
            end
        end)

        -- ===== NOVA LINHA: MANTER ANIMAÇÕES =====
        local rowManter = criarLinhaConfig("Manter Animações", "Reaplicar após renascer")

        local manterBg = Instance.new("TextButton", rowManter)
        manterBg.Size = UDim2.new(0, 44, 0, 22)
        manterBg.Position = UDim2.new(1, -58, 0.5, -11)
        manterBg.BackgroundColor3 = manterAnimacoes and Cores.Laranja or Color3.fromRGB(42, 42, 53)
        manterBg.Text = ""
        local manterCorner = Instance.new("UICorner", manterBg)
        manterCorner.CornerRadius = UDim.new(0, 11)

        local manterKnob = Instance.new("Frame", manterBg)
        manterKnob.Size = UDim2.new(0, 16, 0, 16)
        manterKnob.Position = manterAnimacoes and UDim2.new(0, 25, 0, 3) or UDim2.new(0, 3, 0, 3)
        manterKnob.BackgroundColor3 = manterAnimacoes and Cores.BgPrincipal or Cores.Texto
        local manterKnobCorner = Instance.new("UICorner", manterKnob)
        manterKnobCorner.CornerRadius = UDim.new(1, 0)

        manterBg.MouseButton1Click:Connect(function()
            manterAnimacoes = not manterAnimacoes
            if manterAnimacoes then
                manterBg.BackgroundColor3 = Cores.Laranja
                manterKnob:TweenPosition(UDim2.new(0, 25, 0, 3), "Out", "Quad", 0.2, true)
                manterKnob.BackgroundColor3 = Cores.BgPrincipal
            else
                manterBg.BackgroundColor3 = Color3.fromRGB(42, 42, 53)
                manterKnob:TweenPosition(UDim2.new(0, 3, 0, 3), "Out", "Quad", 0.2, true)
                manterKnob.BackgroundColor3 = Cores.Texto
            end
        end)

        pageConfig.CanvasSize = UDim2.new(0, 0, 0, 180)

        btnAbas[1].BackgroundTransparency = 0
        btnAbas[1].TextColor3 = Cores.BgPrincipal
        btnAbas[1]:FindFirstChildOfClass("UIGradient").Enabled = true
        framesPaginas[1].Visible = true

        -- ===== LÓGICA DE MINIMIZAR (LARGURA REDUZIDA PELA METADE: 210px) =====
        btnMinimizar.MouseButton1Click:Connect(function()
            minimizado = not minimizado
            if minimizado then
                content.Visible = false
                statusbar.Visible = false
                topbarBottomBorder.Visible = false
                framePrincipal:TweenSize(UDim2.new(0, 210, 0, 38), "Out", "Quad", 0.28, true)
                cornerPrincipal.CornerRadius = UDim.new(0, 16)
            else
                framePrincipal:TweenSize(UDim2.new(0, 420, 0, 310), "Out", "Quad", 0.28, true)
                cornerPrincipal.CornerRadius = UDim.new(0, 16)
                topbarBottomBorder.Visible = true
                task.delay(0.2, function()
                    if not minimizado and guiJanela then
                        content.Visible = true
                        statusbar.Visible = true
                    end
                end)
            end
        end)

        -- ===== ARRASTAR A JANELA =====
        local draggingWindow = false
        local dragStartPos = nil
        local startPosUI = nil

        topbar.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                draggingWindow = true
                dragStartPos = input.Position
                startPosUI = framePrincipal.Position

                input.Changed:Connect(function()
                    if input.UserInputState == Enum.UserInputState.End then
                        draggingWindow = false
                    end
                end)
            end
        end)

        topbar.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                if draggingWindow then
                    local delta = input.Position - dragStartPos
                    framePrincipal.Position = UDim2.new(startPosUI.X.Scale, startPosUI.X.Offset + delta.X, startPosUI.Y.Scale, startPosUI.Y.Offset + delta.Y)
                end
            end
        end)
    end

    -- ===== TOGGLE PRINCIPAL =====
    AnimBtn.MouseButton1Click:Connect(function()
        janelaAberta = not janelaAberta
        updateToggle(AnimTog, AnimKnob, janelaAberta)

        if janelaAberta then
            minimizado = false
            criarJanela()
            if Notify then Notify("Animaçoes .v20 ativado!") end
        else
            if guiJanela then
                guiJanela:Destroy()
                guiJanela = nil
                framePrincipal = nil
            end
            if Notify then Notify("❌ Animaçoes .v20 desativado!") end
        end
    end)

    -- ===== CONEXÃO PARA REAPLICAR ANIMAÇÃO APÓS RENASCER (SIMPLES E DIRETO) =====
    local charAddedConn
    charAddedConn = game.Players.LocalPlayer.CharacterAdded:Connect(function(char)
        if manterAnimacoes and animAtual then
            task.spawn(function()
                -- Aguarda um pouco para o Roblox carregar tudo
                char:WaitForChild("Humanoid")
                char:WaitForChild("Animate")
                task.wait(0.3)

                -- Chama a mesma função que o clique do botão usa, 3 vezes para garantir
                for i = 1, 3 do
                    tocarAnimacao(animAtual, true)
                    task.wait(0.1)
                end
            end)
        end
    end)

    -- ===== LIMPEZA PARA QUANDO FECHAR O SCRIPT =====
    local function cleanup()
        if guiJanela then
            guiJanela:Destroy()
            guiJanela = nil
            framePrincipal = nil
        end
        if charAddedConn then
            charAddedConn:Disconnect()
            charAddedConn = nil
        end
    end

    table.insert(NERO.Connections, {Disconnect = cleanup})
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
                if not vivo or minha ~= gerAplic or lp.Character ~= char or not temItens(pacote) then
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
            if restaurar and originais then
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
            if not anim then return end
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
            local anim = char:WaitForChild("Animate", 15)
            if not anim or not vivo or lp.Character ~= char then return end
            anim:WaitForChild("idle", 5)
            anim:WaitForChild("walk", 5)

            if conexaoChar then
                pcall(function() conexaoChar:Disconnect() end)
                conexaoChar = nil
            end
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

        if temItens(pacote) then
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
                    if not anim or anim.Disabled then return end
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

