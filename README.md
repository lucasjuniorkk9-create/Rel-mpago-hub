-- [[ CONFIGURAÇÃO RELÂMPAGO HUB ]] --
local NomeHub = "Relâmpago hub"
local LogoRelampago = "rbxassetid://1494345271646224486"
local SomTrovao = "rbxassetid://9118828560"

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local CoreGui = game:GetService("CoreGui")

-- ⚡ EFEITO DE TROVÃO OTIMIZADO
task.spawn(function()
    local sound = Instance.new("Sound")
    sound.SoundId = SomTrovao
    sound.Volume = 2
    sound.Parent = workspace
    
    local gui = Instance.new("ScreenGui")
    gui.Name = "FlashRelampago"
    gui.ResetOnSpawn = false
    gui.Parent = player:WaitForChild("PlayerGui")

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1,0,1,0)
    frame.BackgroundColor3 = Color3.new(1,1,1)
    frame.BackgroundTransparency = 1
    frame.Parent = gui

    task.wait(1)
    sound:Play()

    -- Flash mais suave (não trava)
    for i = 1, 2 do
        frame.BackgroundTransparency = 0.3
        task.wait(0.08)
        frame.BackgroundTransparency = 1
        task.wait(0.08)
    end

    task.wait(0.3)
    gui:Destroy()
    sound:Destroy()
end)

-- 🔁 TROCA NOME / LOGO (MAIS LEVE)
task.spawn(function()
    while task.wait(0.5) do -- menos pesado
        for _, v in ipairs(CoreGui:GetDescendants()) do
            
            if v:IsA("TextLabel") then
                if v.Text and (v.Text:find("LongHiHi") or v.Text:find("Hub")) then
                    v.Text = NomeHub
                    v.TextColor3 = Color3.fromRGB(255, 255, 0)
                end
            end
            
            if v:IsA("ImageLabel") then
                local name = v.Name:lower()
                if name:find("logo") or name:find("loading") or name:find("icon") then
                    v.Image = LogoRelampago
                end
            end
            
            if v.Name then
                local n = v.Name:lower()
                if n:find("info") or n:find("information") then
                    v:Destroy()
                end
            end
        end
    end
end)

-- ⏳ ESPERA CARREGAR MELHOR
repeat task.wait() until game:IsLoaded()
task.wait(1)

-- 🚀 CARREGA HUB COM PROTEÇÃO
local ok, err = pcall(function()
    loadstring(game:HttpGet("https://raw.githubusercontent.com/longhihilonghihi-hub/Devs-LongHiHiV2/refs/heads/main/MainV2.txt"))()
end)

if not ok then
    warn("Erro ao carregar o hub:", err)
end

-- 🔔 NOTIFICAÇÃO
pcall(function()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Relâmpago hub",
        Text = "⚡ Carregado com sucesso!",
        Icon = LogoRelampago,
        Duration = 4
    })
end)
