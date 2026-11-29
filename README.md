--!nocheck
-- Venice Hub | Blox Fruits | Keybind: RightShift
if not game:IsLoaded() then repeat task.wait(0.1) until game:IsLoaded() end

local P = game:GetService("Players")
if not P.LocalPlayer then repeat task.wait(0.1) until P.LocalPlayer end
local LP = P.LocalPlayer
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TS = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local SG = game:GetService("StarterGui")
local CoreGui = game:GetService("CoreGui")
local TPS = game:GetService("TeleportService")
local HS = game:GetService("HttpService")

local CONFIG = {
    KEYBIND = Enum.KeyCode.RightShift, COMBAT_CHECK = true, COMBAT_WINDOW = 3,
    SPEED = 120, FLY_SPEED = 130, FARM_RADIUS = 1400, ATTACK_DELAY = 0.15,
    TP_SPEED = 1000, BOSS_LEVEL_GAP = 120, HOP_ON_BOSS = false,
    RAID_FRUIT = "Flame", RAID_LOOP = false,
}
local ESP = { Players = false, Mobs = false, Fruits = false, Chests = false, Dist = true }
local S = {
    AutoFarm = false, AutoNearest = false, GodMode = false, SpeedHack = false, Fly = false,
    AntiAfk = true, KillAura = false, AutoBoss = false, AutoRaid = false, AutoFruit = false,
    AutoChest = false, Weapon = nil, LastDamage = 0, Destroyed = false, RaidStage = "idle",
}

local function notify(t)
    pcall(function() SG:SetCore("SendNotification", { Title = "Venice Hub", Text = tostring(t), Duration = 3 }) end)
end
local function commF()
    local r = RS:FindFirstChild("Remotes")
    return r and r:FindFirstChild("CommF_")
end
local function invoke(...)
    local r = commF(); if not r then return nil end
    local ok, res = pcall(r.InvokeServer, r, ...)
    return ok and res or nil
end
local function humanoid()
    local c = LP.Character; return c and c:FindFirstChildOfClass("Humanoid")
end
local function hrp()
    local c = LP.Character; return c and c:FindFirstChild("HumanoidRootPart")
end
local function level()
    local l = 1; pcall(function() l = LP.Data.Level.Value end); return l
end
local function inCombat() return (tick() - S.LastDamage) < CONFIG.COMBAT_WINDOW end
local function hookCombat()
    local h = humanoid(); if not h then return end
    h.HealthChanged:Connect(function(v) if v < h.MaxHealth then S.LastDamage = tick() end end)
end
LP.CharacterAdded:Connect(function() task.wait(1); pcall(hookCombat) end)
pcall(hookCombat)

local PORTALS = {
    FishmanQuest = Vector3.new(61163.85, 11.68, 1819.78),
    SkyExp1Quest = Vector3.new(-7894.62, 5547.14, -380.29),
    SkyExp2Quest = Vector3.new(-7894.62, 5547.14, -380.29),
    ShipQuest1 = Vector3.new(923.21, 126.98, 32852.83),
    ShipQuest2 = Vector3.new(923.21, 126.98, 32852.83),
    FrostQuest = Vector3.new(-6508.56, 89.03, -132.84),
}
local activeTween
local function travelTo(cf, qn, spd)
    local r = hrp(); if not r then return end
    local d = (cf.Position - r.Position).Magnitude
    if d < 8 then return end
    if qn and d > 2500 then
        local p = PORTALS[qn]
        if p and (p - r.Position).Magnitude > 1000 then
            invoke("requestEntrance", p); task.wait(0.45)
            d = (cf.Position - r.Position).Magnitude
        end
    end
    if activeTween then activeTween:Cancel() end
    activeTween = TS:Create(r, TweenInfo.new(math.clamp(d / (spd or CONFIG.TP_SPEED), 0.12, 1.6), Enum.EasingStyle.Linear), { CFrame = cf })
    activeTween:Play()
end
local function equip(name)
    if not name then return end
    local c, b = LP.Character, LP:FindFirstChild("Backpack")
    if c and c:FindFirstChild(name) then return end
    if b and b:FindFirstChild(name) then
        local h = humanoid(); if h then pcall(function() h:EquipTool(b[name]) end) end
    end
end

local CombatFW
pcall(function()
    local ps = LP:FindFirstChild("PlayerScripts")
    local cf = ps and ps:WaitForChild("CombatFramework", 10)
    if cf then CombatFW = debug.getupvalues(require(cf))[2] end
end)
local function attack()
    if not CombatFW or not LP.Character then return end
    local ac = CombatFW.activeController; if not ac then return end
    pcall(function()
        local hits = require(RS.CombatFramework.RigLib).getBladeHits(LP.Character, { LP.Character.HumanoidRootPart }, 65)
        if #hits <= 0 then return end
        local a, b, c, d = debug.getupvalue(ac.attack, 4), debug.getupvalue(ac.attack, 5), debug.getupvalue(ac.attack, 6), debug.getupvalue(ac.attack, 7)
        local x = (b * 798405 + a * 727595) % c
        local y = a * 798405
        x = (x * c + y) % 1099511627776
        b = math.floor(x / c); a = x - b * c; d = d + 1
        debug.setupvalue(ac.attack, 4, a); debug.setupvalue(ac.attack, 5, b)
        debug.setupvalue(ac.attack, 6, c); debug.setupvalue(ac.attack, 7, d)
        if LP.Character:FindFirstChildOfClass("Tool") and ac.blades and ac.blades[1] then
            local bl = ac.blades[1]
            while bl.Parent ~= LP.Character do bl = bl.Parent end
            ac.animator.anims.basic[1]:Play(0.01, 0.01, 0.01)
            RS.RigControllerEvent:FireServer("weaponChange", tostring(bl))
            RS.Remotes.Validator:FireServer(math.floor(x / 1099511627776 * 16777215), d)
            RS.RigControllerEvent:FireServer("hit", hits, 1, "")
        end
    end)
end

local Q = {
[1]={"BanditQuest1",1,CFrame.new(1060,16,1547),"Bandit [Lv. 5]",CFrame.new(1038,41,1576)},
[10]={"JungleQuest",1,CFrame.new(-1601,36,153),"Monkey [Lv. 14]",CFrame.new(-1448,50,63)},
[15]={"JungleQuest",2,CFrame.new(-1601,36,153),"Gorilla [Lv. 20]",CFrame.new(-1142,40,-515)},
[30]={"BuggyQuest1",1,CFrame.new(-1140,4,3827),"Pirate [Lv. 35]",CFrame.new(-1201,40,3857)},
[40]={"BuggyQuest1",2,CFrame.new(-1140,4,3827),"Brute [Lv. 45]",CFrame.new(-1387,24,4100)},
[60]={"DesertQuest",1,CFrame.new(896,6,4390),"Desert Bandit [Lv. 60]",CFrame.new(984,16,4417)},
[75]={"DesertQuest",2,CFrame.new(896,6,4390),"Desert Officer [Lv. 70]",CFrame.new(1547,14,4381)},
[90]={"SnowQuest",1,CFrame.new(1386,87,-1298),"Snow Bandit [Lv. 90]",CFrame.new(1356,105,-1328)},
[100]={"SnowQuest",2,CFrame.new(1386,87,-1298),"Snowman [Lv. 100]",CFrame.new(1218,138,-1488)},
[120]={"MarineQuest2",1,CFrame.new(-5035,28,4324),"Chief Petty Officer [Lv. 120]",CFrame.new(-4931,65,4121)},
[150]={"SkyQuest",1,CFrame.new(-4842,717,-2623),"Sky Bandit [Lv. 150]",CFrame.new(-4955,365,-2908)},
[175]={"SkyQuest",2,CFrame.new(-4842,717,-2623),"Dark Master [Lv. 175]",CFrame.new(-5148,439,-2332)},
[190]={"PrisonerQuest",1,CFrame.new(5308,1,475),"Prisoner [Lv. 190]",CFrame.new(5433,88,514)},
[210]={"PrisonerQuest",2,CFrame.new(5308,1,475),"Dangerous Prisoner [Lv. 210]",CFrame.new(5433,88,514)},
[250]={"ColosseumQuest",1,CFrame.new(-1577,7,-2984),"Toga Warrior [Lv. 250]",CFrame.new(-1872,49,-2913)},
[275]={"ColosseumQuest",2,CFrame.new(-1577,7,-2984),"Gladiator [Lv. 275]",CFrame.new(-1521,81,-3066)},
[300]={"MagmaQuest",1,CFrame.new(-5316,12,8517),"Military Soldier [Lv. 300]",CFrame.new(-5369,61,8556)},
[325]={"MagmaQuest",2,CFrame.new(-5316,12,8517),"Military Spy [Lv. 325]",CFrame.new(-5984,82,8753)},
[375]={"FishmanQuest",1,CFrame.new(61122,18,1569),"Fishman Warrior [Lv. 375]",CFrame.new(60844,98,1298)},
[400]={"FishmanQuest",2,CFrame.new(61122,18,1569),"Fishman Commando [Lv. 400]",CFrame.new(61738,64,1433)},
[450]={"SkyExp1Quest",1,CFrame.new(-4721,845,-1953),"God's Guard [Lv. 450]",CFrame.new(-4628,866,-1931)},
[475]={"SkyExp1Quest",2,CFrame.new(-7863,5545,-378),"Shanda [Lv. 475]",CFrame.new(-7685,5601,-441)},
[525]={"SkyExp2Quest",1,CFrame.new(-7903,5635,-1410),"Royal Squad [Lv. 525]",CFrame.new(-7654,5637,-1407)},
[550]={"SkyExp2Quest",2,CFrame.new(-7903,5635,-1410),"Royal Soldier [Lv. 550]",CFrame.new(-7760,5679,-1884)},
[625]={"FountainQuest",1,CFrame.new(5258,38,4050),"Galley Pirate [Lv. 625]",CFrame.new(5557,152,3998)},
[650]={"FountainQuest",2,CFrame.new(5258,38,4050),"Galley Captain [Lv. 650]",CFrame.new(5677,92,4966)},
[700]={"Area1Quest",1,CFrame.new(-427,72,1835),"Raider [Lv. 700]",CFrame.new(68,93,2429)},
[725]={"Area1Quest",2,CFrame.new(-427,72,1835),"Mercenary [Lv. 725]",CFrame.new(-864,122,1453)},
[775]={"Area2Quest",1,CFrame.new(635,73,917),"Swan Pirate [Lv. 775]",CFrame.new(1065,137,1324)},
[800]={"Area2Quest",2,CFrame.new(635,73,917),"Factory Staff [Lv. 800]",CFrame.new(533,128,355)},
[875]={"MarineQuest3",1,CFrame.new(-2440,73,-3217),"Marine Lieutenant [Lv. 875]",CFrame.new(-2489,84,-3151)},
[900]={"MarineQuest3",2,CFrame.new(-2440,73,-3217),"Marine Captain [Lv. 900]",CFrame.new(-2335,79,-3245)},
[950]={"ZombieQuest",1,CFrame.new(-5494,48,-794),"Zombie [Lv. 950]",CFrame.new(-5536,101,-835)},
[975]={"ZombieQuest",2,CFrame.new(-5494,48,-794),"Vampire [Lv. 975]",CFrame.new(-5806,16,-1164)},
[1000]={"SnowMountainQuest",1,CFrame.new(607,401,-5370),"Snow Trooper [Lv. 1000]",CFrame.new(535,432,-5484)},
[1050]={"SnowMountainQuest",2,CFrame.new(607,401,-5370),"Winter Warrior [Lv. 1050]",CFrame.new(1234,456,-5174)},
[1100]={"IceSideQuest",1,CFrame.new(-6061,15,-4902),"Lab Subordinate [Lv. 1100]",CFrame.new(-5720,63,-4784)},
[1125]={"IceSideQuest",2,CFrame.new(-6061,15,-4902),"Horned Warrior [Lv. 1125]",CFrame.new(-6292,91,-5502)},
[1175]={"FireSideQuest",1,CFrame.new(-5429,15,-5297),"Magma Ninja [Lv. 1175]",CFrame.new(-5461,130,-5836)},
[1200]={"FireSideQuest",2,CFrame.new(-5429,15,-5297),"Lava Pirate [Lv. 1200]",CFrame.new(-5251,55,-4774)},
[1250]={"ShipQuest1",1,CFrame.new(1040,125,32911),"Ship Deckhand [Lv. 1250]",CFrame.new(921,125,33088)},
[1275]={"ShipQuest1",2,CFrame.new(1040,125,32911),"Ship Engineer [Lv. 1275]",CFrame.new(886,40,32800)},
[1300]={"ShipQuest2",1,CFrame.new(971,125,33245),"Ship Steward [Lv. 1300]",CFrame.new(943,129,33444)},
[1325]={"ShipQuest2",2,CFrame.new(971,125,33245),"Ship Officer [Lv. 1325]",CFrame.new(955,181,33331)},
[1350]={"FrostQuest",1,CFrame.new(5668,28,-6484),"Arctic Warrior [Lv. 1350]",CFrame.new(5935,77,-6472)},
[1375]={"FrostQuest",2,CFrame.new(5668,28,-6484),"Snow Lurker [Lv. 1375]",CFrame.new(5628,57,-6618)},
[1425]={"ForgottenQuest",1,CFrame.new(-3054,236,-10147),"Sea Soldier [Lv. 1425]",CFrame.new(-3185,58,-9663)},
[1450]={"ForgottenQuest",2,CFrame.new(-3054,236,-10147),"Water Fighter [Lv. 1450]",CFrame.new(-3262,298,-10552)},
[1500]={"PiratePortQuest",1,CFrame.new(-289,43,5580),"Pirate Millionaire [Lv. 1500]",CFrame.new(-435,189,5551)},
[1525]={"PiratePortQuest",2,CFrame.new(-289,43,5580),"Pistol Billionaire [Lv. 1525]",CFrame.new(-236,217,6006)},
[1575]={"AmazonQuest",1,CFrame.new(5833,51,-1103),"Dragon Crew Warrior [Lv. 1575]",CFrame.new(6301,104,-1082)},
[1600]={"AmazonQuest",2,CFrame.new(5833,51,-1103),"Dragon Crew Archer [Lv. 1600]",CFrame.new(6831,441,446)},
[1625]={"AmazonQuest2",1,CFrame.new(5446,601,749),"Female Islander [Lv. 1625]",CFrame.new(5792,848,1084)},
[1650]={"AmazonQuest2",2,CFrame.new(5446,601,749),"Giant Islander [Lv. 1650]",CFrame.new(5009,664,-40)},
[1700]={"MarineTreeIsland",1,CFrame.new(2179,28,-6740),"Marine Commodore [Lv. 1700]",CFrame.new(2198,128,-7109)},
[1725]={"MarineTreeIsland",2,CFrame.new(2179,28,-6740),"Marine Rear Admiral [Lv. 1725]",CFrame.new(3294,385,-7048)},
[1775]={"DeepForestIsland3",1,CFrame.new(-10582,331,-8757),"Fishman Raider [Lv. 1775]",CFrame.new(-10553,521,-8176)},
[1800]={"DeepForestIsland3",2,CFrame.new(-10583,331,-8759),"Fishman Captain [Lv. 1800]",CFrame.new(-10789,427,-9131)},
[1825]={"DeepForestIsland",1,CFrame.new(-13232,332,-7626),"Forest Pirate [Lv. 1825]",CFrame.new(-13489,400,-7770)},
[1850]={"DeepForestIsland",2,CFrame.new(-13232,332,-7626),"Mythological Pirate [Lv. 1850]",CFrame.new(-13508,582,-6985)},
[1900]={"DeepForestIsland2",1,CFrame.new(-12682,390,-9902),"Jungle Pirate [Lv. 1900]",CFrame.new(-12267,459,-10277)},
[1925]={"DeepForestIsland2",2,CFrame.new(-12682,390,-9902),"Musketeer Pirate [Lv. 1925]",CFrame.new(-13291,520,-9904)},
[1975]={"HauntedQuest1",1,CFrame.new(-9480,142,5566),"Reborn Skeleton [Lv. 1975]",CFrame.new(-8817,191,6298)},
[2000]={"HauntedQuest1",2,CFrame.new(-9480,142,5566),"Living Zombie [Lv. 2000]",CFrame.new(-10125,183,6242)},
[2025]={"HauntedQuest2",1,CFrame.new(-9516,178,6078),"Demonic Soul [Lv. 2025]",CFrame.new(-9712,204,6193)},
[2050]={"HauntedQuest2",2,CFrame.new(-9516,178,6078),"Posessed Mummy [Lv. 2050]",CFrame.new(-9545,69,6339)},
[2075]={"NutsIslandQuest",1,CFrame.new(-2104,38,-10194),"Peanut Scout [Lv. 2075]",CFrame.new(-2098,192,-10248)},
[2100]={"NutsIslandQuest",2,CFrame.new(-2104,38,-10194),"Peanut President [Lv. 2100]",CFrame.new(-1876,192,-10542)},
[2125]={"IceCreamIslandQuest",1,CFrame.new(-820,65,-10965),"Ice Cream Chef [Lv. 2125]",CFrame.new(-821,208,-10990)},
[2150]={"IceCreamIslandQuest",2,CFrame.new(-819,67,-10967),"Ice Cream Commander [Lv. 2150]",CFrame.new(-610,208,-11253)},
[2200]={"CakeQuest1",1,CFrame.new(-2020,37,-12027),"Cookie Crafter [Lv. 2200]",CFrame.new(-2286,146,-12226)},
[2225]={"CakeQuest1",2,CFrame.new(-2020,37,-12027),"Cake Guard [Lv. 2225]",CFrame.new(-1817,209,-12288)},
[2250]={"CakeQuest2",1,CFrame.new(-1928,37,-12840),"Baking Staff [Lv. 2250]",CFrame.new(-1818,93,-12887)},
}
local function questFor(l)
    local best, d
    for min, v in next, Q do
        if l >= min and (not best or min > best) then best, d = min, v end
    end
    return d
end
local function findEnemy(name, origin)
    local e = workspace:FindFirstChild("Enemies"); if not e then return nil end
    local best, bd = nil, CONFIG.FARM_RADIUS
    for _, m in next, e:GetChildren() do
        if m.Name == name and m:FindFirstChild("HumanoidRootPart") then
            local h = m:FindFirstChildOfClass("Humanoid")
            if h and h.Health > 0 then
                local d = (m.HumanoidRootPart.Position - origin).Magnitude
                if d < bd then best, bd = m, d end
            end
        end
    end
    return best
end

local BOSSES = {
{"The Gorilla King",20,CFrame.new(-1088,40,-600)},{"Vice Admiral",130,CFrame.new(-5040,40,4300)},
{"Saber Expert",200,CFrame.new(-1420,60,-1050)},{"Warden",220,CFrame.new(5300,20,500)},
{"Stone",250,CFrame.new(-1600,12,-3000)},{"Magma Admiral",350,CFrame.new(-5400,20,8500)},
{"Fishman Lord",425,CFrame.new(61300,20,1500)},{"Wysper",500,CFrame.new(-4900,700,-2600)},
{"Thunder God",575,CFrame.new(-7900,5600,-1500)},{"Cyborg",675,CFrame.new(5300,40,4000)},
{"Rip_Indra",1000,CFrame.new(-5400,20,-5000)},{"Darkbeard",1000,CFrame.new(-2000,100,-3000)},
{"Cursed Captain",1325,CFrame.new(900,180,33400)},{"Greybeard",2000,CFrame.new(-9500,150,5500)},
{"Soul Reaper",2100,CFrame.new(-9500,150,6200)},{"Longma",2000,CFrame.new(-13000,350,-7600)},
{"Cake Queen",2250,CFrame.new(-1900,40,-12800)},{"Dough King",2300,CFrame.new(-2000,40,-12000)},
}
local FN = {"Rocket","Spin","Chop","Spring","Bomb","Smoke","Spike","Flame","Falcon","Ice","Sand","Dark","Diamond","Light","Rubber","Barrier","Ghost","Magma","Quake","Buddha","Love","Spider","Sound","Phoenix","Portal","Rumble","Paw","Gravity","Dough","Shadow","Venom","Control","Spirit","Dragon","Leopard","Kitsune","Yeti","Gas","Blizzard","Pain","T-Rex","Mammoth","Gear","Creation","Revive","Eagle"}
local FS = {}
for _, n in next, FN do FS[n] = true end
local function scanFruits()
    local o = {}
    local f = workspace:FindFirstChild("Fruits")
    if f then for _, v in next, f:GetChildren() do if v:IsA("Tool") or v:IsA("Model") then table.insert(o, v) end end end
    for _, c in next, workspace:GetChildren() do
        if FS[c.Name] and (c:IsA("Tool") or c:IsA("Model")) then table.insert(o, c) end
    end
    return o
end
local function scanChests()
    local o = {}
    local f = workspace:FindFirstChild("Chests")
    if f then for _, v in next, f:GetChildren() do table.insert(o, v) end end
    for _, c in next, workspace:GetChildren() do if c.Name == "Chest" and c:IsA("Model") then table.insert(o, c) end end
    return o
end

local function farmStep()
    local r, h = hrp(), humanoid()
    if not r or not h or h.Health <= 0 then return end
    local d = questFor(level()); if not d then return end
    local qn, ql, qg, en, ep = d[1], d[2], d[3], d[4], d[5]
    local mg = LP.PlayerGui:FindFirstChild("Main")
    local qf = mg and mg:FindFirstChild("Quest")
    if not (qf and qf.Visible) then
        if (qg.Position - r.Position).Magnitude > 14 then
            travelTo(qg, qn)
        else
            invoke("StartQuest", qn, ql); invoke("SetSpawnPoint"); task.wait(0.4)
        end
        return
    end
    local t = findEnemy(en, r.Position) or findEnemy(en, ep.Position)
    if t then
        equip(S.Weapon)
        local tr = t.HumanoidRootPart
        tr.Size = Vector3.new(5, 5, 5); tr.CanCollide = false
        travelTo(tr.CFrame * CFrame.new(0, 26, 0)); attack()
    else
        travelTo(ep, qn)
    end
end
task.spawn(function()
    while task.wait(0.05) do
        if not S.AutoFarm or S.Destroyed then continue end
        pcall(farmStep); task.wait(CONFIG.ATTACK_DELAY)
    end
end)
task.spawn(function()
    while task.wait(0.1) do
        if not S.AutoNearest or S.Destroyed then continue end
        pcall(function()
            local r, h = hrp(), humanoid()
            if not r or not h or h.Health <= 0 then return end
            local e = workspace:FindFirstChild("Enemies"); if not e then return end
            local best, bd = nil, CONFIG.FARM_RADIUS
            for _, m in next, e:GetChildren() do
                if m:FindFirstChild("HumanoidRootPart") then
                    local mh = m:FindFirstChildOfClass("Humanoid")
                    if mh and mh.Health > 0 and not m.Name:find("Boss") then
                        local d = (m.HumanoidRootPart.Position - r.Position).Magnitude
                        if d < bd then best, bd = m, d end
                    end
                end
            end
            if best then
                equip(S.Weapon)
                travelTo(best.HumanoidRootPart.CFrame * CFrame.new(0, 26, 0)); attack()
            end
        end)
    end
end)
task.spawn(function()
    while task.wait(CONFIG.ATTACK_DELAY) do
        if not S.KillAura or S.Destroyed then continue end
        pcall(function() if not hrp() then return end; equip(S.Weapon); attack() end)
    end
end)

local function hop()
    task.spawn(function()
        pcall(function()
            local raw = game:HttpGet("https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100")
            local data = HS:JSONDecode(raw)
            for _, s in next, data.data do
                if s.playing < s.maxPlayers and s.id ~= game.JobId then
                    TPS:TeleportToPlaceInstance(game.PlaceId, s.id, LP); return
                end
            end
        end)
    end)
end
local function findBoss(name)
    for _, fn in next, { "Enemies", "Bosses" } do
        local f = workspace:FindFirstChild(fn)
        if f then
            for _, m in next, f:GetChildren() do
                if m.Name == name and m:FindFirstChild("HumanoidRootPart") then
                    local h = m:FindFirstChildOfClass("Humanoid")
                    if h and h.Health > 0 then return m end
                end
            end
        end
    end
    return nil
end
task.spawn(function()
    local lh = 0
    while task.wait(0.4) do
        if not S.AutoBoss or S.Destroyed then continue end
        pcall(function()
            local r, h = hrp(), humanoid()
            if not r or not h or h.Health <= 0 then return end
            local l = level(); local tgt
            for _, b in next, BOSSES do
                if l + CONFIG.BOSS_LEVEL_GAP >= b[2] then
                    local f = findBoss(b[1]); if f then tgt = f; break end
                end
            end
            if tgt then
                equip(S.Weapon); travelTo(tgt.HumanoidRootPart.CFrame * CFrame.new(0, 26, 0)); attack()
            elseif CONFIG.HOP_ON_BOSS and (tick() - lh) > 12 then
                lh = tick(); notify("Boss nao achado - hop"); hop()
            end
        end)
    end
end)

local RNPC = CFrame.new(-6115, 19, -1825)
local RDOOR = CFrame.new(-6124, 21, -1860)
local function inRaid()
    local mg = LP.PlayerGui:FindFirstChild("Main")
    local r = mg and mg:FindFirstChild("Raid")
    return r and r.Visible
end
task.spawn(function()
    while task.wait(1) do
        if not S.AutoRaid or S.Destroyed then continue end
        pcall(function()
            local r, h = hrp(), humanoid()
            if not r or not h or h.Health <= 0 then return end
            if inRaid() then
                S.RaidStage = "fighting"
                local e = workspace:FindFirstChild("Enemies")
                local best, bd = nil, 5000
                if e then
                    for _, m in next, e:GetChildren() do
                        if m:FindFirstChild("HumanoidRootPart") then
                            local mh = m:FindFirstChildOfClass("Humanoid")
                            if mh and mh.Health > 0 then
                                local d = (m.HumanoidRootPart.Position - r.Position).Magnitude
                                if d < bd then best, bd = m, d end
                            end
                        end
                    end
                end
                if best then equip(S.Weapon); travelTo(best.HumanoidRootPart.CFrame * CFrame.new(0, 26, 0)); attack() end
                return
            end
            if S.RaidStage ~= "idle" then
                S.RaidStage = "idle"
                if not CONFIG.RAID_LOOP then S.AutoRaid = false; notify("Raid finalizada"); return end
            end
            S.RaidStage = "prep"
            if (RNPC.Position - r.Position).Magnitude > 20 then
                travelTo(RNPC)
            else
                invoke("RaidsNpc", "Select", CONFIG.RAID_FRUIT); task.wait(0.6)
                travelTo(RDOOR, nil, 400); task.wait(0.8)
                invoke("RaidsNpc", "Start"); task.wait(1.5)
                S.RaidStage = "started"
            end
        end)
    end
end)

task.spawn(function()
    while task.wait(0.7) do
        if not S.AutoFruit or S.Destroyed then continue end
        pcall(function()
            local r = hrp(); if not r then return end
            local best, bd = nil, 5000
            for _, f in next, scanFruits() do
                local p = f:FindFirstChild("Handle") or f:FindFirstChildWhichIsA("BasePart")
                if p then local d = (p.Position - r.Position).Magnitude; if d < bd then best, bd = f, d end end
            end
            if best then
                local p = best:FindFirstChild("Handle") or best:FindFirstChildWhichIsA("BasePart")
                if p then travelTo(CFrame.new(p.Position), nil, 900) end
            end
        end)
    end
end)
task.spawn(function()
    while task.wait(0.9) do
        if not S.AutoChest or S.Destroyed then continue end
        pcall(function()
            local r = hrp(); if not r then return end
            local best, bd = nil, 900
            for _, c in next, scanChests() do
                local p = c:FindFirstChildWhichIsA("BasePart")
                if p then local d = (p.Position - r.Position).Magnitude; if d < bd then best, bd = c, d end end
            end
            if best then local p = best:FindFirstChildWhichIsA("BasePart"); if p then travelTo(CFrame.new(p.Position)) end end
        end)
    end
end)

task.spawn(function()
    while task.wait(0.2) do
        if S.Destroyed then break end
        if S.GodMode then
            pcall(function()
                local h = humanoid()
                if h and h.Health > 0 then h.BreakJointsOnDeath = false; h.MaxHealth = math.huge; h.Health = math.huge end
            end)
        end
    end
end)
task.spawn(function()
    while task.wait(0.15) do
        if S.Destroyed then break end
        pcall(function()
            local h = humanoid(); if not h or S.Fly then return end
            if S.SpeedHack and (not CONFIG.COMBAT_CHECK or not inCombat()) then h.WalkSpeed = CONFIG.SPEED
            elseif h.WalkSpeed > 16 then h.WalkSpeed = 16 end
        end)
    end
end)
local keys = {}
UIS.InputBegan:Connect(function(i, g) if not g then keys[i.KeyCode] = true end end)
UIS.InputEnded:Connect(function(i) keys[i.KeyCode] = nil end)
local fconn, fbv, fbg
local function stopFly()
    if fconn then fconn:Disconnect(); fconn = nil end
    if fbv then fbv:Destroy(); fbv = nil end
    if fbg then fbg:Destroy(); fbg = nil end
    local h = humanoid(); if h then h.PlatformStand = false end
end
local function startFly()
    local r, h = hrp(), humanoid(); if not r or not h then return end
    stopFly()
    fbv = Instance.new("BodyVelocity"); fbv.MaxForce = Vector3.new(1e9, 1e9, 1e9); fbv.Velocity = Vector3.zero; fbv.Parent = r
    fbg = Instance.new("BodyGyro"); fbg.MaxTorque = Vector3.new(1e9, 1e9, 1e9); fbg.P = 6000; fbg.D = 600; fbg.Parent = r
    h.PlatformStand = true
    fconn = RunService.RenderStepped:Connect(function()
        if not fbv or not fbg then return end
        local cam = workspace.CurrentCamera
        local d = Vector3.zero
        if keys[Enum.KeyCode.W] then d = d + cam.CFrame.LookVector end
        if keys[Enum.KeyCode.S] then d = d - cam.CFrame.LookVector end
        if keys[Enum.KeyCode.A] then d = d - cam.CFrame.RightVector end
        if keys[Enum.KeyCode.D] then d = d + cam.CFrame.RightVector end
        if keys[Enum.KeyCode.Space] then d = d + Vector3.new(0, 1, 0) end
        if keys[Enum.KeyCode.LeftControl] then d = d - Vector3.new(0, 1, 0) end
        fbv.Velocity = d.Magnitude > 0 and (d.Unit * CONFIG.FLY_SPEED) or Vector3.zero
        fbg.CFrame = cam.CFrame
    end)
end
LP.CharacterAdded:Connect(function() stopFly(); S.Fly = false end)
task.spawn(function()
    local VU = game:GetService("VirtualUser")
    LP.Idled:Connect(function() if not S.AntiAfk then return end; VU:CaptureController(); VU:ClickButton2(Vector2.new()) end)
end)

local store = {}
local function espClear()
    for o, d in next, store do if d.h then d.h:Destroy() end; if d.b then d.b:Destroy() end end
    store = {}
end
local function partOf(m)
    if m:IsA("BasePart") then return m end
    return m:FindFirstChild("HumanoidRootPart") or m:FindFirstChildWhichIsA("BasePart")
end
local function espApply(o, col, txt)
    local host = o
    if not (o:IsA("Model") or o:IsA("BasePart")) then host = partOf(o) end
    if not host then return end
    local d = store[o]
    if not d then
        local h = Instance.new("Highlight")
        h.FillColor = col; h.OutlineColor = col; h.FillTransparency = 0.7; h.OutlineTransparency = 0
        h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; h.Parent = host
        local b = Instance.new("BillboardGui")
        b.Size = UDim2.fromOffset(160, 26); b.StudsOffset = Vector3.new(0, 3.4, 0); b.AlwaysOnTop = true; b.MaxDistance = 1200
        local l = Instance.new("TextLabel")
        l.Size = UDim2.fromScale(1, 1); l.BackgroundTransparency = 1; l.Font = Enum.Font.GothamBold
        l.TextSize = 12; l.TextColor3 = col; l.TextStrokeTransparency = 0.35; l.Text = txt; l.Parent = b
        b.Parent = host
        d = { h = h, b = b, l = l }; store[o] = d
    end
    d.l.Text = txt
end
task.spawn(function()
    while task.wait(0.35) do
        if S.Destroyed then break end
        if not (ESP.Players or ESP.Mobs or ESP.Fruits or ESP.Chests) then
            if next(store) then espClear() end
            continue
        end
        pcall(function()
            local r = hrp(); if not r then return end
            local seen = {}
            local function hd(o, c, t)
                local p = partOf(o); if not p then return end
                seen[o] = true
                if ESP.Dist then t = t .. " [" .. math.floor((p.Position - r.Position).Magnitude) .. "m]" end
                espApply(o, c, t)
            end
            if ESP.Players then
                for _, pl in next, P:GetPlayers() do
                    if pl ~= LP and pl.Character then hd(pl.Character, Color3.fromRGB(0, 190, 255), pl.Name) end
                end
            end
            if ESP.Mobs then
                local e = workspace:FindFirstChild("Enemies")
                if e then for _, m in next, e:GetChildren() do
                    local mh = m:FindFirstChildOfClass("Humanoid")
                    if mh and mh.Health > 0 then hd(m, Color3.fromRGB(255, 90, 90), m.Name) end
                end end
            end
            if ESP.Fruits then for _, f in next, scanFruits() do hd(f, Color3.fromRGB(255, 220, 0), f.Name) end end
            if ESP.Chests then for _, c in next, scanChests() do hd(c, Color3.fromRGB(120, 255, 120), "Chest") end end
            for o, d in next, store do
                if not seen[o] then
                    if d.h then d.h:Destroy() end
                    if d.b then d.b:Destroy() end
                    store[o] = nil
                end
            end
        end)
    end
end)

local gui, main, body, switchTab
local function buildGui()
    pcall(function() local o = CoreGui:FindFirstChild("VeniceHub"); if o then o:Destroy() end end)
    local A, BGc, C, T = Color3.fromRGB(0, 205, 170), Color3.fromRGB(18, 18, 22), Color3.fromRGB(32, 32, 38), Color3.fromRGB(232, 232, 236)
    local function n(cl, pr, pa)
        local o = Instance.new(cl)
        for k, v in next, pr do o[k] = v end
        if pa then o.Parent = pa end
        return o
    end
    gui = Instance.new("ScreenGui")
    gui.Name = "VeniceHub"; gui.ResetOnSpawn = false; gui.IgnoreGuiInset = true
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    local ok = pcall(function() gui.Parent = CoreGui end)
    if not ok or not gui.Parent then gui.Parent = LP:WaitForChild("PlayerGui") end
    main = n("Frame", { Size = UDim2.fromOffset(460, 400), Position = UDim2.new(0.5, -230, 0.5, -200), BackgroundColor3 = BGc, BorderSizePixel = 0 }, gui)
    n("UICorner", { CornerRadius = UDim.new(0, 10) }, main)
    n("UIStroke", { Color = A, Thickness = 1, Transparency = 0.55 }, main)
    local bar = n("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = Color3.fromRGB(26, 26, 32), BorderSizePixel = 0 }, main)
    n("UICorner", { CornerRadius = UDim.new(0, 10) }, bar)
    n("TextLabel", { Size = UDim2.new(0, 120, 1, 0), Position = UDim2.fromOffset(12, 0), BackgroundTransparency = 1, Font = Enum.Font.GothamBold, Text = "VENICE HUB", TextColor3 = A, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left }, bar)
    local stats = n("TextLabel", { Size = UDim2.new(0, 150, 1, 0), Position = UDim2.fromOffset(130, 0), BackgroundTransparency = 1, Font = Enum.Font.Gotham, Text = "", TextColor3 = Color3.fromRGB(140, 140, 150), TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, bar)
    local minB = n("TextButton", { Size = UDim2.fromOffset(28, 24), Position = UDim2.new(1, -62, 0, 5), BackgroundColor3 = C, Text = "—", Font = Enum.Font.GothamBold, TextColor3 = T, TextSize = 14, BorderSizePixel = 0 }, bar)
    n("UICorner", { CornerRadius = UDim.new(0, 5) }, minB)
    local clB = n("TextButton", { Size = UDim2.fromOffset(28, 24), Position = UDim2.new(1, -30, 0, 5), BackgroundColor3 = C, Text = "×", Font = Enum.Font.GothamBold, TextColor3 = T, TextSize = 16, BorderSizePixel = 0 }, bar)
    n("UICorner", { CornerRadius = UDim.new(0, 5) }, clB)
    local drag, ds, sp
    bar.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then drag, ds, sp = true, i.Position, main.Position end end)
    UIS.InputChanged:Connect(function(i) if drag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then local d = i.Position - ds; main.Position = UDim2.new(sp.X.Scale, sp.X.Offset + d.X, sp.Y.Scale, sp.Y.Offset + d.Y) end end)
    UIS.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then drag = false end end)
    body = n("Frame", { Size = UDim2.new(1, 0, 1, -34), Position = UDim2.fromOffset(0, 34), BackgroundTransparency = 1 }, main)
    local tb = n("Frame", { Size = UDim2.fromOffset(102, 1), Position = UDim2.fromOffset(8, 8), BackgroundColor3 = Color3.fromRGB(26, 26, 32), BorderSizePixel = 0 }, body)
    n("UICorner", { CornerRadius = UDim.new(0, 8) }, tb)
    n("UIListLayout", { Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder }, tb)
    n("UIPadding", { PaddingTop = UDim.new(0, 6), PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6) }, tb)
    local ct = n("Frame", { Size = UDim2.new(1, -118, 1, -16), Position = UDim2.fromOffset(110, 8), BackgroundTransparency = 1 }, body)
    local pages, tbs = {}, {}
    switchTab = function(nm)
        for k, p in next, pages do p.Visible = (k == nm) end
        for k, b in next, tbs do b.BackgroundColor3 = (k == nm) and A or C; b.TextColor3 = (k == nm) and Color3.new() or T end
    end
    local function addTab(nm)
        local b = n("TextButton", { Size = UDim2.new(1, 0, 0, 26), BackgroundColor3 = C, Text = nm, Font = Enum.Font.GothamSemibold, TextColor3 = T, TextSize = 11, BorderSizePixel = 0 }, tb)
        n("UICorner", { CornerRadius = UDim.new(0, 5) }, b)
        local p = n("ScrollingFrame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, ScrollBarImageColor3 = A, CanvasSize = UDim2.new(), Visible = false }, ct)
        n("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, p)
        pages[nm] = p; tbs[nm] = b
        b.MouseButton1Click:Connect(function() switchTab(nm) end)
    end
    local function addToggle(pg, tx, df, cb)
        local b = n("TextButton", { Size = UDim2.new(1, -4, 0, 30), BackgroundColor3 = C, Text = "", BorderSizePixel = 0 }, pg)
        n("UICorner", { CornerRadius = UDim.new(0, 6) }, b)
        local l = n("TextLabel", { Size = UDim2.new(1, -14, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Font = Enum.Font.GothamSemibold, Text = tx, TextColor3 = T, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left }, b)
        local st = df or false
        local function pt()
            b.BackgroundColor3 = st and A or C
            l.TextColor3 = st and Color3.new() or T
            l.Text = (st and "●  " or "○  ") .. tx
        end
        pt()
        b.MouseButton1Click:Connect(function() st = not st; pt(); pcall(cb, st) end)
    end
    local function addSlider(pg, tx, mn, mx, df, cb)
        local f = n("Frame", { Size = UDim2.new(1, -4, 0, 40), BackgroundColor3 = C, BorderSizePixel = 0 }, pg)
        n("UICorner", { CornerRadius = UDim.new(0, 6) }, f)
        local l = n("TextLabel", { Size = UDim2.new(1, -16, 0, 16), Position = UDim2.fromOffset(8, 2), BackgroundTransparency = 1, Font = Enum.Font.GothamSemibold, Text = tx .. ": " .. df, TextColor3 = T, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, f)
        local tr = n("Frame", { Size = UDim2.new(1, -16, 0, 5), Position = UDim2.new(0, 8, 0, 26), BackgroundColor3 = Color3.fromRGB(55, 55, 64), BorderSizePixel = 0 }, f)
        n("UICorner", { CornerRadius = UDim.new(0, 3) }, tr)
        local fl = n("Frame", { Size = UDim2.new((df - mn) / (mx - mn), 0, 1, 0), BackgroundColor3 = A, BorderSizePixel = 0 }, tr)
        n("UICorner", { CornerRadius = UDim.new(0, 3) }, fl)
        local hold = false
        local function set(v)
            v = math.clamp(v, mn, mx)
            fl.Size = UDim2.new((v - mn) / (mx - mn), 0, 1, 0)
            l.Text = tx .. ": " .. math.floor(v)
            pcall(cb, v)
        end
        tr.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then hold = true; set(mn + math.clamp((i.Position.X - tr.AbsolutePosition.X) / tr.AbsoluteSize.X, 0, 1) * (mx - mn)) end end)
        UIS.InputChanged:Connect(function(i) if hold and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then set(mn + math.clamp((i.Position.X - tr.AbsolutePosition.X) / tr.AbsoluteSize.X, 0, 1) * (mx - mn)) end end)
        UIS.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then hold = false end end)
    end
    local function addButton(pg, tx, cb)
        local b = n("TextButton", { Size = UDim2.new(1, -4, 0, 28), BackgroundColor3 = C, Text = tx, Font = Enum.Font.GothamSemibold, TextColor3 = T, TextSize = 12, BorderSizePixel = 0 }, pg)
        n("UICorner", { CornerRadius = UDim.new(0, 6) }, b)
        b.MouseButton1Click:Connect(function()
            b.BackgroundColor3 = A; b.TextColor3 = Color3.new()
            task.delay(0.15, function() b.BackgroundColor3 = C; b.TextColor3 = T end)
            pcall(cb)
        end)
    end
    local function addLabel(pg, tx)
        n("TextLabel", { Size = UDim2.new(1, -4, 0, 18), BackgroundTransparency = 1, Font = Enum.Font.GothamBold, Text = tx, TextColor3 = A, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, pg)
    end

    addTab("Farm"); addTab("Boss"); addTab("Player"); addTab("ESP"); addTab("TP"); addTab("Config")

    local fp = pages["Farm"]
    addLabel(fp, "AUTO FARM")
    addToggle(fp, "Auto Farm (nivel)", false, function(v) S.AutoFarm = v; if v then S.AutoNearest = false end; notify("Farm: " .. (v and "ON" or "OFF")) end)
    addToggle(fp, "Auto Farm (proximo)", false, function(v) S.AutoNearest = v; if v then S.AutoFarm = false end end)
    addToggle(fp, "Kill Aura", false, function(v) S.KillAura = v end)
    addToggle(fp, "Auto Frutas", false, function(v) S.AutoFruit = v end)
    addToggle(fp, "Auto Baus", false, function(v) S.AutoChest = v end)
    addSlider(fp, "Delay ataque", 0.05, 0.6, CONFIG.ATTACK_DELAY, function(v) CONFIG.ATTACK_DELAY = v end)
    addLabel(fp, "ARMA")
    local wl = n("ScrollingFrame", { Size = UDim2.new(1, -4, 0, 90), BackgroundColor3 = Color3.fromRGB(24, 24, 28), BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = UDim2.new() }, fp)
    n("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, wl)
    local function refresh()
        for _, c in next, wl:GetChildren() do if c:IsA("TextButton") then c:Destroy() end end
        local function sc(cn)
            if not cn then return end
            for _, t in next, cn:GetChildren() do
                if t:IsA("Tool") then
                    local b = n("TextButton", { Size = UDim2.new(1, 0, 0, 24), BackgroundColor3 = C, Text = t.Name, Font = Enum.Font.Gotham, TextColor3 = T, TextSize = 11, BorderSizePixel = 0 }, wl)
                    n("UICorner", { CornerRadius = UDim.new(0, 4) }, b)
                    b.MouseButton1Click:Connect(function() S.Weapon = t.Name; notify("Arma: " .. t.Name) end)
                end
            end
        end
        sc(LP:FindFirstChild("Backpack")); sc(LP.Character)
        wl.CanvasSize = UDim2.new(0, 0, 0, wl.UIListLayout.AbsoluteContentSize.Y + 8)
    end
    addButton(fp, "Atualizar armas", refresh)

    local bp = pages["Boss"]
    addLabel(bp, "AUTO BOSS")
    addToggle(bp, "Auto Boss", false, function(v) S.AutoBoss = v end)
    addToggle(bp, "Hop se nao achar", false, function(v) CONFIG.HOP_ON_BOSS = v end)
    addSlider(bp, "Tolerancia nivel", 0, 400, CONFIG.BOSS_LEVEL_GAP, function(v) CONFIG.BOSS_LEVEL_GAP = v end)
    addButton(bp, "Hop agora", hop)
    addLabel(bp, "AUTO RAID")
    local rf = n("TextBox", { Size = UDim2.new(1, -4, 0, 28), BackgroundColor3 = C, Text = CONFIG.RAID_FRUIT, Font = Enum.Font.Gotham, TextColor3 = T, TextSize = 12, BorderSizePixel = 0, PlaceholderText = "fruta do chip" }, bp)
    n("UICorner", { CornerRadius = UDim.new(0, 6) }, rf)
    rf.FocusLost:Connect(function() if rf.Text ~= "" then CONFIG.RAID_FRUIT = rf.Text; notify("Chip: " .. rf.Text) end end)
    addToggle(bp, "Auto Raid", false, function(v) S.AutoRaid = v; S.RaidStage = "idle" end)
    addToggle(bp, "Loop raid", false, function(v) CONFIG.RAID_LOOP = v end)
    addButton(bp, "Ir ao NPC de raid", function() travelTo(RNPC) end)

    local pp = pages["Player"]
    addLabel(pp, "MODIFICACOES")
    addToggle(pp, "God Mode", false, function(v) S.GodMode = v; local h = humanoid(); if h and not v then h.MaxHealth = 100 end; notify("God: " .. (v and "ON" or "OFF")) end)
    addToggle(pp, "Speed Hack", false, function(v) S.SpeedHack = v; notify("Speed: " .. (v and "ON" or "OFF")) end)
    addSlider(pp, "Velocidade", 20, 400, CONFIG.SPEED, function(v) CONFIG.SPEED = v end)
    addToggle(pp, "Fly (WASD+Space/Ctrl)", false, function(v) if v then S.Fly = true; startFly() else S.Fly = false; stopFly() end end)
    addSlider(pp, "Velocidade fly", 30, 400, CONFIG.FLY_SPEED, function(v) CONFIG.FLY_SPEED = v end)
    addLabel(pp, "DIVERSOS")
    addToggle(pp, "Checar combate", CONFIG.COMBAT_CHECK, function(v) CONFIG.COMBAT_CHECK = v end)
    addToggle(pp, "Anti-AFK", true, function(v) S.AntiAfk = v end)
    addButton(pp, "Resetar personagem", function() pcall(function() LP.Character:BreakJoints() end) end)

    local ep = pages["ESP"]
    addLabel(ep, "ESP")
    addToggle(ep, "Jogadores", false, function(v) ESP.Players = v end)
    addToggle(ep, "Mobs", false, function(v) ESP.Mobs = v end)
    addToggle(ep, "Frutas", false, function(v) ESP.Fruits = v end)
    addToggle(ep, "Baus", false, function(v) ESP.Chests = v end)
    addToggle(ep, "Distancia", true, function(v) ESP.Dist = v end)
    addButton(ep, "Limpar ESP", espClear)

    local tp = pages["TP"]
    local function grp(t, ls)
        addLabel(tp, t)
        for _, e in next, ls do addButton(tp, e[1], function() travelTo(CFrame.new(e[2])); notify("TP: " .. e[1]) end) end
    end
    grp("FIRST SEA", { { "Bandit", Vector3.new(1060, 16, 1547) }, { "Jungle", Vector3.new(-1601, 36, 153) }, { "Pirate", Vector3.new(-1140, 4, 3827) }, { "Desert", Vector3.new(896, 6, 4390) }, { "Snow", Vector3.new(1386, 87, -1298) }, { "Marine Fortress", Vector3.new(-5035, 28, 4324) }, { "Sky", Vector3.new(-4842, 717, -2623) }, { "Colosseum", Vector3.new(-1577, 7, -2984) }, { "Magma", Vector3.new(-5316, 12, 8517) }, { "Underwater", Vector3.new(61122, 18, 1569) }, { "Fountain", Vector3.new(5258, 38, 4050) } })
    grp("SECOND SEA", { { "Rose", Vector3.new(-424, 73, 1836) }, { "Green Zone", Vector3.new(635, 73, 917) }, { "Graveyard", Vector3.new(-5494, 48, -794) }, { "Snow Mountain", Vector3.new(607, 401, -5370) }, { "Ice Castle", Vector3.new(-6061, 15, -4902) }, { "Forgotten", Vector3.new(-3054, 236, -10147) } })
    grp("THIRD SEA", { { "Port Town", Vector3.new(-289, 43, 5580) }, { "Hydra", Vector3.new(5833, 51, -1103) }, { "Tiki", Vector3.new(5446, 601, 749) }, { "Castle", Vector3.new(2179, 28, -6740) }, { "Great Tree", Vector3.new(-13232, 332, -7626) }, { "Haunted", Vector3.new(-9480, 142, 5566) } })

    local cp = pages["Config"]
    addLabel(cp, "ACOES")
    addButton(cp, "Parar tudo", function()
        S.AutoFarm = false; S.AutoNearest = false; S.AutoBoss = false; S.AutoRaid = false
        S.KillAura = false; S.AutoFruit = false; S.AutoChest = false; S.SpeedHack = false; S.Fly = false; S.GodMode = false
        stopFly(); notify("Tudo desligado")
    end)
    addButton(cp, "Rejoin", function() pcall(function() TPS:Teleport(game.PlaceId, LP) end) end)
    addButton(cp, "Destruir", function() S.Destroyed = true; espClear(); pcall(function() gui:Destroy() end) end)

    local mini = false
    minB.MouseButton1Click:Connect(function()
        mini = not mini; body.Visible = not mini
        main:TweenSize(mini and UDim2.fromOffset(460, 34) or UDim2.fromOffset(460, 400), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.2, true)
    end)
    local fb
    clB.MouseButton1Click:Connect(function()
        main.Visible = false
        if not fb then
            fb = n("TextButton", { Size = UDim2.fromOffset(46, 46), Position = UDim2.new(0, 20, 0.5, 0), BackgroundColor3 = A, Text = "V", Font = Enum.Font.GothamBold, TextColor3 = Color3.new(), TextSize = 22, BorderSizePixel = 0 }, gui)
            n("UICorner", { CornerRadius = UDim.new(0, 23) }, fb)
            fb.MouseButton1Click:Connect(function() main.Visible = true; fb.Visible = false end)
        else
            fb.Visible = true
        end
    end)
    UIS.InputBegan:Connect(function(i, g)
        if g then return end
        if i.KeyCode == CONFIG.KEYBIND then main.Visible = not main.Visible; if fb then fb.Visible = false end end
    end)
    task.spawn(function()
        while task.wait(1) do
            if S.Destroyed then break end
            pcall(function()
                local f = ""
                pcall(function() f = LP.Data.Fruit.Value end)
                stats.Text = "Lv " .. level() .. (f ~= "" and (" | " .. f) or "")
            end)
        end
    end)
    switchTab("Farm")
    task.spawn(function() task.wait(1.5); pcall(refresh) end)
end

local okB, errB = pcall(buildGui)
if not okB then
    warn("[VH] GUI: " .. tostring(errB))
    pcall(function() SG:SetCore("SendNotification", { Title = "Venice Hub", Text = "Erro: " .. tostring(errB), Duration = 8 }) end)
else
    notify("Venice Hub pronto — " .. CONFIG.KEYBIND.Name)
end

while task.wait(1) do
    if S.Destroyed then break end
end
