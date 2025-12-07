local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local PathfindingService = game:GetService("PathfindingService")
local Workspace = game:GetService("Workspace")

local HIVE = Workspace:WaitForChild("Hive")
local BEE_FOLDER = Workspace:FindFirstChild("Bees") or Instance.new("Folder", Workspace)
BEE_FOLDER.Name = "Bees"

local BEE_SPEED = 12 -- studs/s
local BEE_LIFETIME = 600 -- Sekunden

-- Hilfsfunktion: sichere Leaderstats (z.B. Honey)
local function setupLeaderstats(player)
    if player:FindFirstChild("leaderstats") then return end
    local leaderstats = Instance.new("Folder")
    leaderstats.Name = "leaderstats"
    leaderstats.Parent = player

    local honey = Instance.new("IntValue")
    honey.Name = "Honey"
    honey.Value = 0
    honey.Parent = leaderstats
end

Players.PlayerAdded:Connect(function(p)
    setupLeaderstats(p)
end)

-- Erzeuge ein einfaches Bee Modell (neutrales) für Demo-Zwecke
local function createBeeModel(name)
    local bee = Instance.new("Model")
    bee.Name = name

    local body = Instance.new("Part")
    body.Size = Vector3.new(1,1,1)
    body.Shape = Enum.PartType.Ball
    body.Name = "Body"
    body.CanCollide = false
    body.Anchored = false
    body.Parent = bee

    local humanoid = Instance.new("Humanoid") -- damit es einfach per MoveTo oder Path bewegt werden kann
    humanoid.Parent = bee

    bee.PrimaryPart = body
    return bee
end

-- Finden einer zufälligen Blume mit Pollen > 0
local function pickFlower()
    local flowers = {}
    for _, f in pairs(Workspace:GetChildren()) do
        if f.Name == "Flower" and f:FindFirstChild("PollenAmount") and f.PollenAmount.Value > 0 then
            table.insert(flowers, f)
        end
    end
    if #flowers == 0 then return nil end
    return flowers[math.random(1,#flowers)]
end

-- Einfache Bewegung mit Pathfinding: bewegt Modell zu Ziel.Position
local function moveTo(model, targetPos)
    if not model.PrimaryPart then return false end
    local path = PathfindingService:CreatePath()
    path:ComputeAsync(model.PrimaryPart.Position, targetPos)
    if path.Status ~= Enum.PathStatus.Success then
        -- fallback: direkt bewegen mit Tween/MoveTo
        local ok, err = pcall(function() model:MoveTo(targetPos) end)
        return ok
    end

    local waypoints = path:GetWaypoints()
    for _, wp in ipairs(waypoints) do
        if not model.PrimaryPart or not model.Parent then return false end
        model:MoveTo(wp.Position)
        local reached = model.PrimaryPart.Position - wp.Position
        -- warte bis erreicht oder timeout
        local start = tick()
        while (model.PrimaryPart.Position - wp.Position).Magnitude > 2 do
            if tick() - start > 5 then break end
            RunService.Heartbeat:Wait()
        end
    end
    return true
end

-- Verhalten einer einzelnen Biene: Sammeln -> Zurück zur Hive -> abgeben -> wiederholen
local function beeBehavior(beeModel, ownerPlayer)
    local startTime = tick()
    while tick() - startTime < BEE_LIFETIME and beeModel.Parent do
        local flower = pickFlower()
        if not flower then
            -- keine Blumen mehr mit Pollen: kurze Pause, dann Ende
            wait(2)
            break
        end

        -- bewege zur Blume
        local ok = moveTo(beeModel, flower.PrimaryPart and flower.PrimaryPart.Position or flower.Position)
        if not ok then wait(1) end

        -- Sammeln (reduziere Pollen in Flower, Biene trägt z.B. 5 Einheiten)
        if flower:FindFirstChild("PollenAmount") then
            local take = math.min(5, flower.PollenAmount.Value)
            flower.PollenAmount.Value = flower.PollenAmount.Value - take
            -- kleine visuelle Pause
            wait(0.8)
            -- zurück zur Hive
            moveTo(beeModel, HIVE.PrimaryPart and HIVE.PrimaryPart.Position or HIVE.Position)
            -- abgeben: erhöhe Spieler Honey
            if ownerPlayer and ownerPlayer:FindFirstChild("leaderstats") and ownerPlayer.leaderstats:FindFirstChild("Honey") then
                ownerPlayer.leaderstats.Honey.Value = ownerPlayer.leaderstats.Honey.Value + take
            end
            wait(0.5)
        else
            wait(0.5)
        end
    end
    -- entferne Biene sauber
    if beeModel and beeModel.Parent then
        beeModel:Destroy()
    end
end

-- Spawn Funktion: erzeugt n Bienen für einen Spieler
local function spawnBeesForPlayer(player, n)
    for i=1,n do
        local b = createBeeModel(player.Name.."_Bee_"..i)
        b.Parent = BEE_FOLDER
        -- setze Position nahe Hive
        if HIVE.PrimaryPart then
            b:SetPrimaryPartCFrame(HIVE.PrimaryPart.CFrame * CFrame.new(math.random(-6,6), 2, math.random(-6,6)))
        else
            b:MoveTo(HIVE.Position + Vector3.new(math.random(-6,6), 2, math.random(-6,6)))
        end

        -- starte Verhalten als Task
        spawn(function()
            beeBehavior(b, player)
        end)
    end
end

-- Test: Wenn Spieler den Chat mit "/spawnbees" schreibt, spawne einige Bienen für sie (nur zum Testen)
Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(msg)
        local command, arg = msg:match("^(%S+)%s*(%d*)")
        if command == "/spawnbees" then
            local count = tonumber(arg) or 3
            spawnBeesForPlayer(player, math.clamp(count,1,20))
        end
    end)
end)
