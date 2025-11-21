# Kavo-Ui-Library-Document
# Load Library
```
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
```

# Window
```
local Window = Library.CreateLib("TITLE", "DarkTheme")
```
# Tabs
```
local Tab = Window:NewTab("TabName")
```
# Section
```
local Section = Tab:NewSection("Section Name")
```
# Labels
```
Section:NewLabel("LabelText")
```
# Button
```
Section:NewButton("ButtonText", "ButtonInfo", function()
    print("Clicked")
end)
```
# Toggle
```
Section:NewToggle("ToggleText", "ToggleInfo", function(state)
    if state then
        print("Toggle On")
    else
        print("Toggle Off")
    end
end)
```

# Sliders
```
Section:NewSlider("SliderText", "SliderInfo", 500, 0, function(s) -- 500 (MaxValue) | 0 (MinValue)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = s
end)
```
# TextBox
```
Section:NewTextBox("TextboxText", "TextboxInfo", function(txt)
	print(txt)
end)
```
# Keybind
```
Section:NewKeybind("KeybindText", "KeybindInfo", Enum.KeyCode.F, function()
	print("You just clicked the bind")
end)
```
# Toggle Ui
```
Section:NewKeybind("KeybindText", "KeybindInfo", Enum.KeyCode.F, function()
	Library:ToggleUI()
end)
```
# Dropdown
```
Section:NewDropdown("DropdownText", "DropdownInf", {"Option 1", "Option 2", "Option 3"}, function(currentOption)
    print(currentOption)
end)
```
# ColorPicker
```
Section:NewColorPicker("Color Text", "Color Info", Color3.fromRGB(0,0,0), function(color)
    print(color)
    -- Second argument is the default color
end)
```
