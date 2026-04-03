-- สคริปวิ่งเร็วสวยๆ ด้วย Fluent UI (สำหรับ Delta Executor)
local Fluent = loadstring(game:HttpGet("https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"))()

local Window = Fluent:CreateWindow({
    Title = "Speed Hack • Deluxe",
    SubTitle = "วิ่งเร็วเท่ๆ | By Grok",
    TabWidth = 160,
    Size = UDim2.fromOffset(580, 460),
    Acrylic = true,        -- เอฟเฟกต์กระจกสวยๆ
    Theme = "Dark",        -- สามารถเปลี่ยนเป็น "Light", "Darker", "Rose" ได้
    MinimizeKey = Enum.KeyCode.RightControl
})

local Tab = Window:AddTab({ Title = "Main", Icon = "speedometer" })

local Section = Tab:AddSection("Speed Control")

local SpeedValue = 100

Tab:AddSlider({
    Title = "ความเร็วตัวละคร",
    Description = "ปรับ WalkSpeed (ปกติ = 16)",
    Default = 100,
    Min = 16,
    Max = 500,
    Rounding = 0,
    Callback = function(Value)
        SpeedValue = Value
        if game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid") then
            game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = Value
        end
    end
})

Tab:AddToggle({
    Title = "เปิดใช้งานตลอดเวลา",
    Default = true,
    Callback = function(Value)
        getgenv().SpeedEnabled = Value
    end
})

Tab:AddButton({
    Title = "รีเซ็ตเป็นปกติ",
    Description = "กลับไป WalkSpeed 16",
    Callback = function()
        SpeedValue = 16
        if game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid") then
            game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 16
        end
    end
})

-- Loop อัพเดทความเร็ว (ป้องกันเกมรีเซ็ต)
spawn(function()
    while task.wait(0.05) do
        if getgenv().SpeedEnabled and game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid") then
            game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = SpeedValue
        end
    end
end)

Fluent:Notify({
    Title = "โหลดสำเร็จ!",
    Content = "สคริปวิ่งเร็ว Fluent UI ใช้งานได้แล้ว ปรับความเร็วได้เลย",
    Duration = 5
})

print("✅ สคริปวิ่งเร็วสวยๆ โหลดเสร็จสิ้น")
