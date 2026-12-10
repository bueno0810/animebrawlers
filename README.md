-- ============================================================================
-- ANIME BRAWLERS ADVANCED HUB - VERSÃO ÚNICA / TUDO EM UM SÓ ARQUIVO LUA
-- Anime Brawlers Simulator | Some Random Games Studio | Roblox
-- Patch de referência: UPD4 (Dez/2026)
--
-- O QUE É:
-- Companion + framework modular: tracker, planejador, calculadora,
-- registro, diagnóstico e UI. NÃO automatiza gameplay.
--
-- O QUE NÃO FAZ:
-- NÃO usa loadstring(HttpGet), NÃO chama remotes não documentados,
-- NÃO move personagem, NÃO ataca, NÃO invoca sozinho no jogo.
--
-- COMO USAR:
-- 1. No Roblox Studio, crie um Script em ServerScriptService
-- 2. Cole TODO este arquivo
-- 3. Dê Play -> o hub inicializa e roda os testes no Output
-- ============================================================================

local Hub = {}
Hub.VERSION = "1.0.0"
Hub.GAME_NAME = "Anime Brawlers Simulator"
Hub.GAME_PLACE_ID = 117337409758030
Hub.DEVELOPER = "Some Random Games Studio"

-- ============================================================================
-- CORE / CONFIG
-- ============================================================================
local Config = {}

Config.GAME_PLACE_ID = Hub.GAME_PLACE_ID
Config.GAME_NAME = Hub.GAME_NAME
Config.DEVELOPER = Hub.DEVELOPER
Config.VERSION = Hub.VERSION

Config.defaults = {
	profile = { nickname = "Jogador", level = 1, yen = 0 },
	crystals = {
		Universal = 0, Bizarre = 0, Ghoul = 0, Dragon = 0, Ninja = 0,
		Titan = 0, Vacuum = 0, Oni = 0, Hunter = 0,
		Green = 0, Red = 0, Yellow = 0,
	},
	potions = {},
	inventory = {},
	farm = { island = "Plant Town", rateKillsPerMin = 30, rateYenPerMin = 1200 },
	settings = { notifications = true, sound = true, autosave = true, accent = "purple" },
}

-- Taxas documentadas pela comunidade (Ninja Star / Plant Town).
-- Secret NÃO tem % impressa no painel -> tratado como ESTIMADO.
Config.RATES = {
	Common = 0.3904,
	Rare = 0.1591,
	Epic = 0.0477,
	Legendary = 0.0121,
	Mythical = 0.0006,
	Secret = 0.0002,
}

Config.MYTHICAL_PITY = 7500

Config.ISLANDS = {
	["Plant Town"] = { kills = 30, yen = 1200 },
	["Westwall"] = { kills = 24, yen = 2400 },
	["Fun District"] = { kills = 20, yen = 4200 },
	["Super Island"] = { kills = 16, yen = 7000 },
	["Vacuum World"] = { kills = 18, yen = 5500 },
}

function Config.validate()
	local s = 0
	for _, v in pairs(Config.RATES) do
		s += v
	end
	assert(s < 1, "Soma das taxas deve ser < 1 (resto = Secret/outros)")
	assert(Config.MYTHICAL_PITY == 7500, "Pity documentado = 7500")
	return true
end

-- ============================================================================
-- CORE / STATE - estado central único
-- ============================================================================
local State = { data = nil, listeners = {} }

function State.init(defaults)
	State.data = defaults
	State.data.log = {}
	State.data.counters = {
		summons = 0, kills = 0, bosses = 0,
		rifts = 0, raids = 0, trials = 0,
	}
end

function State.get(path)
	local cur = State.data
	for k in string.gmatch(path, "[^.]+") do
		cur = cur[k]
		if cur == nil then return nil end
	end
	return cur
end

function State.set(path, value)
	local cur = State.data
	local parts = {}
	for k in string.gmatch(path, "[^.]+") do
		table.insert(parts, k)
	end
	for i = 1, #parts - 1 do
		cur = cur[parts[i]]
	end
	cur[parts[#parts]] = value
	State.emit("changed", path, value)
end

function State.log(msg)
	table.insert(State.data.log, 1, { t = os.time(), msg = msg })
	if #State.data.log > 200 then
		table.remove(State.data.log)
	end
end

function State.on(event, fn)
	State.listeners[event] = State.listeners[event] or {}
	table.insert(State.listeners[event], fn)
end

function State.emit(event, ...)
	local l = State.listeners[event]
	if l then
		for _, fn in ipairs(l) do
			pcall(fn, ...)
		end
	end
end

-- ============================================================================
-- CORE / EVENT BUS
-- ============================================================================
local Bus = { handlers = {} }

function Bus.on(e, fn)
	Bus.handlers[e] = Bus.handlers[e] or {}
	table.insert(Bus.handlers[e], fn)
end

function Bus.emit(e, ...)
	local h = Bus.handlers[e]
	if h then
		for _, fn in ipairs(h) do
			pcall(fn, ...)
		end
	end
end

-- ============================================================================
-- CORE / LOGGER
-- ============================================================================
local Logger = {}

function Logger.info(m)
	print("[AB-HUB][INFO] " .. tostring(m))
end

function Logger.warn(m)
	warn("[AB-HUB][WARN] " .. tostring(m))
end

function Logger.error(m)
	warn("[AB-HUB][ERROR] " .. tostring(m))
end

-- ============================================================================
-- CORE / DIAGNOSTICS
-- ============================================================================
local Diagnostics = {
	modules = {},
	lastError = "Nenhum",
	lastUpdate = 0,
}

function Diagnostics.register(name, status)
	Diagnostics.modules[name] = status
end

function Diagnostics.setLastError(e)
	Diagnostics.lastError = e
end

function Diagnostics.setLastUpdate(t)
	Diagnostics.lastUpdate = t
end

function Diagnostics.report()
	return {
		modules = Diagnostics.modules,
		lastError = Diagnostics.lastError,
		lastUpdate = Diagnostics.lastUpdate,
	}
end

-- ============================================================================
-- CORE / ERROR HANDLER
-- ============================================================================
local ErrorHandler = {}

function ErrorHandler.try(name, fn)
	local ok, res = pcall(fn)
	if not ok then
		Diagnostics.setLastError(name .. ": " .. tostring(res))
	end
	return ok, res
end

-- ============================================================================
-- CORE / PERSISTENCE - DataStore real com pcall
-- ============================================================================
local Persistence = {}
local DataStoreService = game:GetService("DataStoreService")
local store = nil

pcall(function()
	store = DataStoreService:GetDataStore("ABHub_v1")
end)

function Persistence.save(userId, data)
	if not store then
		return false, "DataStore indisponível"
	end
	local ok, err = pcall(function()
		store:SetAsync("u_" .. tostring(userId), data)
	end)
	return ok, err
end

function Persistence.load(userId)
	if not store then return nil end
	local ok, v = pcall(function()
		return store:GetAsync("u_" .. tostring(userId))
	end)
	if ok then return v end
	return nil
end

-- ============================================================================
-- MODULE / DASHBOARD
-- ============================================================================
local Dashboard = {}

function Dashboard.init()
	State.log("Dashboard inicializado")
	return true
end

function Dashboard.summary()
	return {
		counters = State.data.counters,
		logCount = #State.data.log,
		profile = State.data.profile,
	}
end

-- ============================================================================
-- MODULE / FARM
-- ============================================================================
local Farm = {}

function Farm.init()
	return true
end

function Farm.startSession(island, goalKills)
	local isl = Config.ISLANDS[island] or Config.ISLANDS["Plant Town"]
	State.set("farm.island", island)
	State.set("farm.session", {
		active = true,
		island = island,
		kills = 0,
		yen = 0,
		goal = goalKills or 100,
		rate = isl,
		startedAt = os.time(),
	})
	State.log("Farm iniciado: " .. island)
	return true
end

function Farm.tick(dtMin)
	local s = State.data.farm.session
	if not s or not s.active then return false end
	s.kills += s.rate.kills * dtMin
	s.yen += s.rate.yen * dtMin
	State.data.counters.kills += s.rate.kills * dtMin
	return true
end

function Farm.stopSession()
	local s = State.data.farm.session
	if s then
		s.active = false
		State.log("Farm parado: " .. math.floor(s.kills) .. " kills, " .. math.floor(s.yen) .. " Yen")
	end
	return true
end

function Farm.progress()
	local s = State.data.farm.session
	if not s then return 0 end
	return math.clamp(s.kills / s.goal, 0, 1)
end

-- ============================================================================
-- MODULE / BOSSES
-- ============================================================================
local Bosses = {}
Bosses.DEFAULT = { "Boss 1", "Boss 2", "Boss 3" }

function Bosses.init()
	State.data.bosses = State.data.bosses or {}
	for _, n in ipairs(Bosses.DEFAULT) do
		if not State.data.bosses[n] then
			State.data.bosses[n] = { defeats = 0, priority = "Media", status = "Disponível" }
		end
	end
	return true
end

function Bosses.defeat(name, reward)
	local b = State.data.bosses[name]
	assert(b, "Boss desconhecido: " .. tostring(name))
	b.defeats += 1
	b.status = "Derrotado"
	State.data.counters.bosses += 1
	State.log("Boss derrotado: " .. name .. " (" .. tostring(reward or "") .. ")")
	return true
end

function Bosses.setPriority(name, priority)
	local b = State.data.bosses[name]
	assert(b, "Boss desconhecido: " .. tostring(name))
	b.priority = priority
	return true
end

-- ============================================================================
-- MODULE / SUMMON
-- ============================================================================
local Summon = {}

function Summon.init()
	State.data.pity = State.data.pity or 0
	State.data.summonHistory = State.data.summonHistory or {}
	return true
end

function Summon.roll(rng)
	local r = rng or math.random()
	local rates = Config.RATES
	local order = { "Common", "Rare", "Epic", "Legendary", "Mythical", "Secret" }
	local acc = 0
	for _, k in ipairs(order) do
		acc += rates[k]
		if r <= acc then return k end
	end
	return "Common"
end

function Summon.summon(crystal, count)
	assert(
		State.data.crystals[crystal] and State.data.crystals[crystal] >= count,
		"Saldo insuficiente de " .. tostring(crystal)
	)
	State.data.crystals[crystal] -= count

	local results = {}
	for i = 1, count do
		State.data.pity += 1
		local rarity = Summon.roll()
		if rarity == "Mythical" or rarity == "Secret" then
			State.data.pity = 0
		end
		State.data.counters.summons += 1
		table.insert(results, rarity)
		table.insert(State.data.summonHistory, 1, {
			crystal = crystal,
			rarity = rarity,
			pity = State.data.pity,
			t = os.time(),
		})
	end

	State.log("Summon " .. count .. "x " .. crystal)
	return results
end

function Summon.addCrystals(crystal, amount)
	assert(State.data.crystals[crystal] ~= nil, "Cristal inválido: " .. tostring(crystal))
	State.data.crystals[crystal] += amount
	State.log("+" .. amount .. " " .. crystal)
	return State.data.crystals[crystal]
end

function Summon.pityProgress()
	return math.clamp(State.data.pity / Config.MYTHICAL_PITY, 0, 1)
end

-- ============================================================================
-- MODULE / POTIONS
-- ============================================================================
local Potions = {}
Potions.TYPES = { "Damage", "Yen", "Luck", "XP" }

function Potions.init()
	State.data.potions = State.data.potions or {}
	return true
end

function Potions.start(kind, minutes)
	assert(table.find(Potions.TYPES, kind), "Poção inválida")
	State.data.potions[kind] = {
		endsAt = os.time() + minutes * 60,
		minutes = minutes,
		active = true,
	}
	State.log("Poção iniciada: " .. kind .. " (" .. minutes .. "min)")
	return true
end

function Potions.remaining(kind)
	local p = State.data.potions[kind]
	if not p or not p.active then return 0 end
	local r = p.endsAt - os.time()
	if r <= 0 then
		p.active = false
		return 0
	end
	return r
end

function Potions.stop(kind)
	local p = State.data.potions[kind]
	if p then p.active = false end
	return true
end

-- ============================================================================
-- MODULE / INVENTORY
-- ============================================================================
local Inventory = {}

function Inventory.init()
	State.data.inventory = State.data.inventory or {}
	return true
end

function Inventory.add(item)
	assert(item.name and item.name ~= "", "Nome obrigatório")
	item.favorite = item.favorite or false
	item.id = os.time() .. "-" .. math.random(1000, 9999)
	table.insert(State.data.inventory, item)
	State.log("Brawler adicionado: " .. item.name)
	return item
end

function Inventory.remove(id)
	for i, it in ipairs(State.data.inventory) do
		if it.id == id then
			table.remove(State.data.inventory, i)
			State.log("Brawler removido: " .. it.name)
			return true
		end
	end
	return false
end

function Inventory.toggleFavorite(id)
	for _, it in ipairs(State.data.inventory) do
		if it.id == id then
			it.favorite = not it.favorite
			return it.favorite
		end
	end
	return nil
end

function Inventory.byRarity(rarity)
	local out = {}
	for _, it in ipairs(State.data.inventory) do
		if it.rarity == rarity then
			table.insert(out, it)
		end
	end
	return out
end

function Inventory.countByRarity()
	local counts = {}
	for _, it in ipairs(State.data.inventory) do
		counts[it.rarity] = (counts[it.rarity] or 0) + 1
	end
	return counts
end

-- ============================================================================
-- MODULE / TRIALS
-- ============================================================================
local Trials = {}

function Trials.init()
	State.data.trials = State.data.trials or {}
	return true
end

function Trials.complete(name, reward)
	State.data.trials[name] = (State.data.trials[name] or 0) + 1
	State.data.counters.trials += 1
	State.log("Trial concluído: " .. name .. " (" .. tostring(reward or "") .. ")")
	return true
end

-- ============================================================================
-- MODULE / RIFTS
-- ============================================================================
local Rifts = {}

function Rifts.init()
	State.data.rifts = State.data.rifts or {
		Green = { attempts = 0, clears = 0 },
		Red = { attempts = 0, clears = 0 },
		Yellow = { attempts = 0, clears = 0 },
	}
	return true
end

function Rifts.attempt(color)
	local r = State.data.rifts[color]
	assert(r, "Cor inválida")
	r.attempts += 1
	State.log("Rift tentativa: " .. color)
	return true
end

function Rifts.clear(color, reward)
	local r = State.data.rifts[color]
	assert(r, "Cor inválida")
	r.clears += 1
	State.data.counters.rifts += 1
	State.log("Rift concluído: " .. color .. " (" .. tostring(reward or "") .. ")")
	return true
end

-- ============================================================================
-- MODULE / RAIDS
-- ============================================================================
local Raids = {}

function Raids.init()
	State.data.raids = State.data.raids or {}
	return true
end

function Raids.complete(name, reward)
	State.data.raids[name] = (State.data.raids[name] or 0) + 1
	State.data.counters.raids += 1
	State.log("Raid concluída: " .. name .. " (" .. tostring(reward or "") .. ")")
	return true
end

-- ============================================================================
-- MODULE / SETTINGS
-- ============================================================================
local HttpService = game:GetService("HttpService")

local Settings = {}

function Settings.init()
	State.data.profiles = State.data.profiles or {}
	return true
end

function Settings.saveProfile(name)
	State.data.profiles[name] = State.data.settings
	State.log("Perfil salvo: " .. name)
	return true
end

function Settings.loadProfile(name)
	local p = State.data.profiles[name]
	assert(p, "Perfil não encontrado: " .. tostring(name))
	State.data.settings = p
	State.log("Perfil carregado: " .. name)
	return true
end

function Settings.export()
	return HttpService:JSONEncode(State.data)
end

function Settings.import(json)
	local ok, d = pcall(function()
		return HttpService:JSONDecode(json)
	end)
	assert(ok, "JSON inválido")
	State.data = d
	return true
end

function Settings.reset()
	State.init(Config.defaults)
	-- Re-inicializa os módulos depois do reset
	Dashboard.init()
	Farm.init()
	Bosses.init()
	Summon.init()
	Potions.init()
	Inventory.init()
	Trials.init()
	Rifts.init()
	Raids.init()
	Settings.init()
	State.log("Configurações restauradas")
	return true
end

-- ============================================================================
-- UI / THEME + COMPONENTS + APP
-- ============================================================================
local Theme = {}
Theme.BG = Color3.fromRGB(12, 10, 20)
Theme.PANEL = Color3.fromRGB(24, 20, 38)
Theme.ACCENT = Color3.fromRGB(139, 92, 246)
Theme.TEXT = Color3.fromRGB(240, 240, 255)
Theme.MUTED = Color3.fromRGB(160, 160, 185)

local Components = {}

function Components.card(parent, title)
	local f = Instance.new("Frame")
	f.BackgroundColor3 = Theme.PANEL
	f.Parent = parent
	local l = Instance.new("TextLabel")
	l.Text = title
	l.TextColor3 = Theme.TEXT
	l.BackgroundTransparency = 1
	l.Size = UDim2.new(1, 0, 0, 28)
	l.Parent = f
	return f
end

function Components.button(parent, text, onClick)
	local b = Instance.new("TextButton")
	b.Text = text
	b.BackgroundColor3 = Theme.ACCENT
	b.TextColor3 = Color3.new(1, 1, 1)
	b.TextScaled = true
	b.Parent = parent
	if onClick then
		b.MouseButton1Click:Connect(function()
			pcall(onClick)
		end)
	end
	return b
end

function Components.progress(parent, ratio)
	local bg = Instance.new("Frame")
	bg.BackgroundColor3 = Color3.fromRGB(40, 35, 60)
	bg.Size = UDim2.new(1, 0, 0, 18)
	bg.Parent = parent
	local fill = Instance.new("Frame")
	fill.BackgroundColor3 = Theme.ACCENT
	fill.Size = UDim2.new(math.clamp(ratio, 0, 1), 0, 1, 0)
	fill.Parent = bg
	return bg, fill
end

local App = {}

function App.init()
	local Players = game:GetService("Players")
	local player = Players.LocalPlayer
	if not player then return nil end

	local gui = Instance.new("ScreenGui")
	gui.Name = "ABAdvancedHub"
	gui.ResetOnSpawn = false

	local frame = Instance.new("Frame")
	frame.Size = UDim2.new(0, 900, 0, 560)
	frame.Position = UDim2.new(0.5, -450, 0.5, -280)
	frame.BackgroundColor3 = Theme.BG
	frame.BorderSizePixel = 0
	frame.Parent = gui

	local title = Instance.new("TextLabel")
	title.Text = "ANIME BRAWLERS — ADVANCED HUB  •  UPD4  •  Companion (não automatiza gameplay)"
	title.TextColor3 = Theme.TEXT
	title.BackgroundTransparency = 1
	title.Size = UDim2.new(1, 0, 0, 32)
	title.TextScaled = true
	title.Parent = frame

	-- Painel de status
	local statusCard = Components.card(frame, "STATUS — Módulos + Diagnóstico")
	statusCard.Size = UDim2.new(1, -32, 0, 140)
	statusCard.Position = UDim2.new(0, 16, 0, 44)

	local statusLabel = Instance.new("TextLabel")
	statusLabel.Text = "Carregando diagnóstico..."
	statusLabel.TextColor3 = Theme.MUTED
	statusLabel.BackgroundTransparency = 1
	statusLabel.Size = UDim2.new(1, -16, 1, -36)
	statusLabel.Position = UDim2.new(0, 8, 0, 32)
	statusLabel.TextXAlignment = Enum.TextXAlignment.Left
	statusLabel.TextYAlignment = Enum.TextYAlignment.Top
	statusLabel.TextWrapped = true
	statusLabel.Parent = statusCard

	-- Botões que REALMENTE chamam os módulos
	local btnTest = Components.button(frame, "RODAR TESTES", function()
		Hub.runTests()
		statusLabel.Text = "Testes executados. Veja o Output (F9)."
	end)
	btnTest.Size = UDim2.new(0, 200, 0, 40)
	btnTest.Position = UDim2.new(0, 16, 0, 200)

	local btnSummon = Components.button(frame, "TESTAR SUMMON x10 Universal", function()
		Summon.addCrystals("Universal", 10)
		local results = Summon.summon("Universal", 10)
		statusLabel.Text = "Summon x10: " .. table.concat(results, ", ") .. "\nPity: " .. State.data.pity .. "/7500"
	end)
	btnSummon.Size = UDim2.new(0, 280, 0, 40)
	btnSummon.Position = UDim2.new(0, 232, 0, 200)

	local btnFarm = Components.button(frame, "TESTAR FARM Plant Town", function()
		Farm.startSession("Plant Town", 100)
		Farm.tick(1)
		local s = State.data.farm.session
		statusLabel.Text = "Farm: " .. math.floor(s.kills) .. " kills, " .. math.floor(s.yen) .. " Yen"
		Farm.stopSession()
	end)
	btnFarm.Size = UDim2.new(0, 280, 0, 40)
	btnFarm.Position = UDim2.new(0, 528, 0, 200)

	local btnPotion = Components.button(frame, "INICIAR POÇÃO LUCK 30min", function()
		Potions.start("Luck", 30)
		statusLabel.Text = "Poção Luck iniciada. Restam: " .. Potions.remaining("Luck") .. "s"
	end)
	btnPotion.Size = UDim2.new(0, 280, 0, 40)
	btnPotion.Position = UDim2.new(0, 16, 0, 256)

	local btnDiag = Components.button(frame, "VER DIAGNÓSTICO", function()
		local rep = Diagnostics.report()
		local lines = { "Último erro: " .. rep.lastError }
		for name, st in pairs(rep.modules) do
			table.insert(lines, name .. ": " .. st)
		end
		statusLabel.Text = table.concat(lines, "\n")
	end)
	btnDiag.Size = UDim2.new(0, 280, 0, 40)
	btnDiag.Position = UDim2.new(0, 312, 0, 256)

	local info = Instance.new("TextLabel")
	info.Text = "Hub companion: registra e planeja. Não automatiza gameplay. Taxas: Comunidade / Wiki - confirmar no painel in-game."
	info.TextColor3 = Theme.MUTED
	info.BackgroundTransparency = 1
	info.Size = UDim2.new(1, -32, 0, 40)
	info.Position = UDim2.new(0, 16, 0, 320)
	info.TextWrapped = true
	info.Parent = frame

	gui.Parent = player:WaitForChild("PlayerGui")
	return gui
end

-- ============================================================================
-- TESTES REAIS
-- ============================================================================
function Hub.runTests()
	local passed, failed = 0, 0
	local function check(name, cond)
		if cond then
			passed += 1
			print("PASS " .. name)
		else
			failed += 1
			warn("FAIL " .. name)
		end
	end

	check("Config.validate", pcall(Config.validate))
	check("State.init", State.data ~= nil)
	check("Summon.init", Summon.init())
	check("Summon saldo insuficiente bloqueia", not pcall(function()
		Summon.summon("Universal", 999999)
	end))

	State.data.crystals.Universal = 10
	local r = Summon.summon("Universal", 10)
	check("Summon consome saldo + 10 resultados", State.data.crystals.Universal == 0 and #r == 10)
	check("Pity incrementa", State.data.pity == 10)

	check("Farm start/tick/stop", (function()
		Farm.startSession("Plant Town", 100)
		Farm.tick(1)
		local k = State.data.farm.session.kills
		Farm.stopSession()
		return k == 30 and State.data.farm.session.active == false
	end)())

	check("Potions remaining>0", (function()
		Potions.start("Luck", 30)
		return Potions.remaining("Luck") > 0
	end)())

	check("Inventory add+filter", (function()
		Inventory.add({ name = "Teste", rarity = "Mythical", passive = "Blessed" })
		return #Inventory.byRarity("Mythical") == 1
	end)())

	check("Rifts attempt/clear", (function()
		Rifts.attempt("Green")
		Rifts.clear("Green", "Shard")
		return State.data.rifts.Green.clears == 1
	end)())

	check("Bosses defeat", (function()
		Bosses.defeat("Boss 1", "Yen")
		return State.data.bosses["Boss 1"].defeats >= 1
	end)())

	print(string.format("[AB-HUB] RESULTADO: %d PASS, %d FAIL", passed, failed))
	return passed, failed
end

-- ============================================================================
-- INICIALIZAÇÃO ORDENADA + EXPORT DO HUB
-- ============================================================================
Hub.Config = Config
Hub.State = State
Hub.Bus = Bus
Hub.Logger = Logger
Hub.Diagnostics = Diagnostics
Hub.ErrorHandler = ErrorHandler
Hub.Persistence = Persistence
Hub.Dashboard = Dashboard
Hub.Farm = Farm
Hub.Bosses = Bosses
Hub.Summon = Summon
Hub.Potions = Potions
Hub.Inventory = Inventory
Hub.Trials = Trials
Hub.Rifts = Rifts
Hub.Raids = Raids
Hub.Settings = Settings
Hub.Theme = Theme
Hub.Components = Components
Hub.App = App

function Hub.init()
	local ok, err = pcall(function()
		assert(Config.validate(), "Config inválida")
		State.init(Config.defaults)

		local modules = {
			Dashboard = Dashboard, Farm = Farm, Bosses = Bosses,
			Summon = Summon, Potions = Potions, Inventory = Inventory,
			Trials = Trials, Rifts = Rifts, Raids = Raids, Settings = Settings,
		}

		for name, m in pairs(modules) do
			local result = m.init()
			Diagnostics.register(name, result and "OK" or "FALHOU")
			Logger.info("Módulo " .. name .. " inicializado")
		end

		Diagnostics.setLastUpdate(os.time())
		Hub.runTests()
	end)

	if not ok then
		Diagnostics.setLastError(tostring(err))
		Logger.error(tostring(err))
		warn("[AB-HUB] Falha na inicialização: " .. tostring(err))
	end

	-- UI só no cliente (LocalScript / PlayerGui). Se rodar como Script de servidor,
	-- pule a UI sem quebrar o resto.
	pcall(function()
		if game:GetService("RunService"):IsClient() then
			App.init()
		end
	end)

	return Hub
end

-- Auto-inicializa quando colado como Script
Hub.init()

return Hub
