# UI

A customizable Roblox UI library designed to make building clean, organized, and interactive script interfaces easier.

**Repository:** [Dayvinksthik/UI](https://github.com/Dayvinksthik/UI)

---

## Overview

UI is a Roblox interface library featuring a flexible window and tab system, customizable themes, interactive components, configuration management, and a bundled icon collection.

It provides a simple API for creating organized interfaces without manually building every UI element.

## Features

- **Window System** – Create customizable UI windows with loading subtitles and home sections.
- **Tab System** – Organize your interface into multiple tabs.
- **Groupboxes** – Arrange components into left and right sections.
- **Interactive Components**
  - Toggles
  - Sliders
  - Buttons
  - Dropdowns
  - Keybinds
  - Status Lists
- **Notification System** – Display informational and success notifications.
- **Confirmation Dialogs** – Create confirmation prompts for user actions.
- **Theme System** – Set and manage UI themes.
- **Configuration Manager** – Save and restore UI configurations.
- **Mobile Support** – Configurable mobile toggle button.
- **Custom Keybinds** – Change the key used to toggle the interface.
- **Bundled Icons** – Large collection of icon assets accessible through icon names.
- **Window Management** – Change toggle button platforms and unload the interface.

## Installation

Load the library directly from GitHub:

```lua
local url = "https://raw.githubusercontent.com/Dayvinksthik/UI/refs/heads/main/fip"
local source = game:HttpGet(url)
local library = loadstring(source)()
```

Your execution environment must support `game:HttpGet` and `loadstring`.

## Quick Start

```lua
local Library = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/Dayvinksthik/UI/refs/heads/main/fip"
))()

Library:SetDefaultTheme("Rose")

local Window = Library:CreateWindow({
    Name = "My Script",
    LoadingSubtitle = "v1.0",

    ToggleUIKeybind = "RightControl",

    ConfigurationSaving = {
        Enabled = true,
        FolderName = "MyScript",
        FileName = "config",
    },

    ToggleButton = {
        Platform = "Mobile",
    },

    Home = {
        Title = "Welcome!",
        Tier = "Free",
        Stats = { "Players", "Session", "FPS", "Ping" },
    },
})

local MainTab = Window:CreateTab({
    Name = "Main",
    Icon = "house",
})

local Group = MainTab:AddLeftGroupbox({
    Name = "Example",
    Icon = "toggle-left",
})

Group:CreateToggle({
    Name = "Enable Feature",
    CurrentValue = false,
    Flag = "EnableFeature",

    Callback = function(value)
        print("Enabled:", value)
    end,
})
```

## Available Components

### Toggle

```lua
Group:CreateToggle({
    Name = "My Toggle",
    CurrentValue = false,
    Flag = "MyToggle",

    Callback = function(value)
        print(value)
    end,
})
```

### Slider

```lua
Group:CreateSlider({
    Name = "My Slider",
    Range = { 0, 100 },
    Increment = 1,
    CurrentValue = 50,
    Flag = "MySlider",

    Callback = function(value)
        print(value)
    end,
})
```

### Button

```lua
Group:CreateButton({
    Name = "Click Me",

    Callback = function()
        Library:Notify({
            Title = "Notification",
            Content = "Button clicked!",
            Type = "Info",
            Duration = 3,
        })
    end,
})
```

### Dropdown

```lua
Group:CreateDropdown({
    Name = "Select Option",
    Options = {
        "Option 1",
        "Option 2",
        "Option 3",
    },
    CurrentOption = "Option 1",
    AllowNone = false,
    Flag = "MyDropdown",

    Callback = function(option)
        print(option)
    end,
})
```

For multiple selection:

```lua
Group:CreateDropdown({
    Name = "Multi Select",
    Options = { "Red", "Green", "Blue" },
    MultipleOptions = true,
    CurrentOption = {},
    Flag = "MultiDropdown",

    Callback = function(options)
        print(options)
    end,
})
```

### Keybind

```lua
Group:CreateKeybind({
    Name = "My Keybind",
    CurrentKeybind = "E",
    Flag = "MyKeybind",

    Callback = function()
        print("Key pressed!")
    end,

    OnChanged = function(key)
        print("New key:", key)
    end,
})
```

### Status List

```lua
Group:CreateStatusList({
    Name = "Player Status",
    MaxRows = 3,
    UpdateRate = 1,

    Update = function()
        return {
            { Text = "Players", Value = "10" },
            { Text = "FPS", Value = "60" },
            { Text = "Ping", Value = "40ms" },
        }
    end,
})
```

## Notifications

Display notifications using:

```lua
Library:Notify({
    Title = "My Script",
    Content = "Successfully loaded!",
    Type = "Success",
    Duration = 3,
})
```

## Confirmation Dialogs

```lua
Library:Confirm({
    Title = "Are you sure?",
    ConfirmText = "Confirm",

    Callback = function()
        print("Confirmed!")
    end,
})
```

## Themes

Set the default theme using:

```lua
Library:SetDefaultTheme("Rose")
```

## Configuration Manager

Add a configuration manager to a tab:

```lua
SettingsTab:CreateConfigManager({
    Name = "Configs",
    Side = "Left",
})
```

Restore automatically saved settings after creating your controls:

```lua
Window:LoadAutoload()
```

## Theme Manager

Add a theme manager:

```lua
SettingsTab:CreateThemeManager({
    Name = "Themes",
    Side = "Right",
})
```

## Window Controls

Change the UI toggle keybind:

```lua
Window:SetKeybind("RightControl")
```

Change the mobile toggle button platform:

```lua
Window:SetToggleButtonPlatform("Both")
```

Available platform values demonstrated in the example:

- `Mobile`
- `Both`

Unload the interface:

```lua
Window:Destroy()
```

## Icons

The library includes a bundled icon collection with Roblox asset IDs.

Icons can be referenced by their names:

```lua
local Tab = Window:CreateTab({
    Name = "Main",
    Icon = "house",
})
```

Example icon names:

- `house`
- `settings`
- `layers`
- `activity`
- `sliders-horizontal`
- `mouse-pointer-click`
- `keyboard`
- `monitor`
- `power`

The bundled icon collection is included in the `fip` file.

## Example

A complete implementation demonstrating the library's components and configuration is available here:

[View Example.lua](https://github.com/Dayvinksthik/UI/blob/main/Example.lua)

## Repository Structure

```text
UI/
├── Example.lua
├── fip
└── README.md
```

## Credits

- **Developer:** [Dayvinksthik](https://github.com/Dayvinksthik)
- **Icon Collection:** Bundled Steel Icons generated using Tree Hub CLI.

## License

No license has been specified in this repository. All rights and permissions should be clarified by the repository owner before redistribution or reuse.

---

**Made by Dayvinksthik.**

If you use this library in your project, consider giving the repository a ⭐ on GitHub.
