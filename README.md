# IconTexture

A texture that draws an icon from a Theme resource.

<img src="./examples/icon_texture/screenshot.svg" alt="Example" width="100%">

> [!NOTE]
> All icons used in the example scene are sourced from the [Godot Engine repository](https://github.com/godotengine/godot/tree/master/editor/icons) and are subject to their respective licenses.

## Description

**IconTexture** draws an icon from a [**Theme**][theme] resource in the form of an [**AtlasTexture**][atlastexture], based on `icon_name` and `theme_type`. The icon to be drawn can be fetch from an individual theme, the project's default theme, or the editor's theme. It automatically redraws the texture whenever the icon property within its assigned theme is changed.

- [x] Ideal for projects that make extensive use of icons for UI components.
- [x] Includes an **icon selector** with filtering options for the Godot editor:

<p align="center"><img src="./examples/icon_texture/screenshot_2.svg" alt="Icon Selector" width="100%"></p>

## Documentation

Once the add-on is enabled in your project, all relevant information on how to use it can be accessed via <img src="https://github.com/godotengine/godot/raw/master/editor/icons/HelpSearch.svg" width="16px"> **Search Help**.

## Download

Get it from the [latest release][latest] page or from the [Godot Asset Store][page].

[![Asset Store Page](https://github.com/ninstar/gdProject/raw/refs/heads/main/.github/store.svg)][page]

> [!TIP]
> This add-on is also provided as part of a larger collection of Godot add-ons: [github.com/ninstar/**gdProject**](https://github.com/ninstar/gdProject)

[latest]: https://github.com/ninstar/Godot-IconTexture/releases/latest
[page]: https://store.godotengine.org/asset/ninstar/icon-texture
[atlastexture]: https://docs.godotengine.org/en/stable/classes/class_atlastexture.html
[theme]: https://docs.godotengine.org/en/stable/classes/class_theme.html
