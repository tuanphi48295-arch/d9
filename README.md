-- Tạo ScreenGui (Thành phần chứa giao diện trên màn hình)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "GameMenuGui"
screenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false

-- Tạo Frame chính (Khung menu)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 250, 0, 180)
mainFrame.Position = UDim2.new(0.5, -125, 0.5, -90)
mainFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui

-- Tạo Góc bo tròn cho Frame
local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 8)
uiCorner.Parent = mainFrame

-- Tạo Tiêu đề của Menu
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "Title"
titleLabel.Size = UDim2.new(1, 0, 0, 30)
titleLabel.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
titleLabel.Text = "MENU HỢP LỆ (MÔ PHỎNG)"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.TextSize = 16
titleLabel.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 8)
titleCorner.Parent = titleLabel

-- Tạo Nút bấm mô phỏng Tính năng 1
local button1 = Instance.new("TextButton")
button1.Name = "FeatureButton1"
button1.Size = UDim2.new(0, 210, 0, 40)
button1.Position = UDim2.new(0, 20, 0, 50)
button1.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
button1.Text = "Hành động Mô phỏng 1"
button1.TextColor3 = Color3.fromRGB(255, 255, 255)
button1.Font = Enum.Font.SourceSans
button1.TextSize = 14
button1.Parent = mainFrame

-- Xử lý sự kiện khi bấm Nút 1
button1.MouseButton1Click:Connect(function()
    print("Nút mô phỏng 1 đã được nhấn trong game của bạn!")
    -- Tại đây bạn có thể thêm logic hợp lệ cho trò chơi của riêng mình
end)

-- Tạo Nút bấm mô phỏng Tính năng 2
local button2 = Instance.new("TextButton")
button2.Name = "FeatureButton2"
button2.Size = UDim2.new(0, 210, 0, 40)
button2.Position = UDim2.new(0, 20, 0, 105)
button2.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
button2.Text = "Hành động Mô phỏng 2"
button2.TextColor3 = Color3.fromRGB(255, 255, 255)
button2.Font = Enum.Font.SourceSans
button2.TextSize = 14
button2.Parent = mainFrame

-- Xử lý sự kiện khi bấm Nút 2
button2.MouseButton1Click:Connect(function()
    print("Nút mô phỏng 2 đã được nhấn trong game của bạn!")
    -- Tại đây bạn có thể thêm logic hợp lệ cho trò chơi của riêng mình
end)
# d9
d8d
