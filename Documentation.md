This page contains documentation for each function that the module currently provides.

## PluginData

Users should modify this data to suit their needs.

### Name

> **This is required to be filled out to ensure your plugin functions normally.**

```
Name = "",
```

In the quotation marks, insert the name you want your plugin to be referred to as. DisableCoreGUIFunctions is used by default as an example.

### PluginDescription

```
PluginDescription = "",
```

Write a short description about what the plugin does in the quotation.

### Developer

> **This is required to be filled out to ensure your plugin functions normally.**

```
Developer = "",
```

In the quotation marks, write who developed the plugin. ExperiencersInternational is used by default as an example.

### Ver

> **This is required to be filled out to ensure your plugin functions normally.**

```
Ver = "",
```

In the quotation marks, type the version of your plugin.

### Build

```
Build = "",
```

The current build of your plugin.

### PluginLogo

> **This is required to be filled out to ensure your plugin functions normally.**

```
PluginLogo = "rbxassetid://[IMAGEID]"
```

The logo of your plugin in any applicable menus.

### StepikaCore

> **This can be safely ignored, this is the version of Stepika that will be reported on plugin bootup.**

```
StepikaCore = "v[VERSION]",
```

The version of the Stepika module.

## Aurora

Functions using the Aurora theming system.

### Stepika.AuroraCreateInitialScroll()

> **This is required to be inserted to ensure your plugin functions normally.**

```
Stepika.AuroraCreateInitialScroll()
```

Creates a frame and scrolling frame for your plugin. No additional data needed.

### Stepika.AuroraCreateCollapsibleMenu()

```
Stepika.AuroraCreateCollapsibleMenu([NAME], [INTERNALONEWORDNAME], [DARKMODEICON], [LIGHTMODEICON], [VISIBLEBYDEFAULT], [PARENT])
```

To create a collapsible menu, you need to fill out certain fields.

[NAME] is the title that the collapsible menu will have in the plugin. [INTERNALONEWORDNAME] is the name that will be used in the container with Closed/Open on the end. [DARKMODEICON] and [LIGHTMODEICON] are the icons next to the title depending on the theme. [VISIBLEBYDEFAULT] is whether the Closed or Open version will be open by default when a developer launches the plugin. [PARENT] is where the collapsible menu will be parented to, it should be the instance created from `Stepika.AuroraCreateInitialScroll()`.