---
title: Widget Settings
description: Let end users change widget colors, sizes and text from a built-in panel.
---

# Widget Settings

Widgets can declare a small schema of user-facing settings. When a schema is present, right-clicking the widget shows a **Settings…** entry that opens a built-in panel next to it. Values the user picks are applied to your elements directly, saved per widget ID, and restored on the next start — no script changes needed at runtime.

```javascript
import { widgetWindow } from "novadesk";
```

::: info Availability
Declared from the [Main script](/guides/script-types.html#main-script-the-brain) through the [`widgetWindow`](/api/modules/novadesk/widgetWindow) constructor or `win.setSettings()`.
:::

#### Table of Contents
[[toc]]

## Declaring Settings

Pass a `settings` array when creating the window:

```javascript
const win = new widgetWindow({
  id: "player-card",
  width: 320,
  height: 120,
  script: "player.ui.js",
  settings: [
    {
      id: "titleColor",
      label: "Title color",
      type: "color",
      default: "#E8E8EF",
      bind: { element: "title", property: "fontColor" }
    },
    {
      id: "titleSize",
      label: "Title size",
      type: "number",
      default: 16,
      min: 10,
      max: 48,
      bind: { element: "title", property: "fontSize" }
    },
    {
      id: "theme",
      label: "Theme",
      type: "select",
      default: "dark",
      options: ["dark", "light", "transparent"],
      bind: { element: "background", property: "color" }
    }
  ]
});
```

Each entry needs a unique `id` (that is the persistence key) and a `type`. `label` is optional and falls back to the `id`. `bind` tells the engine which element and property to write; entries without a `bind` are stored and reported to your script, but nothing is applied automatically.

You can replace the schema later with [`win.setSettings(config)`](/api/modules/novadesk/widgetWindow#user-settings), and read the current value with `win.getSetting(id)`.

## Tabs, Panel Title & About Info

When you pass a configuration object to `win.setSettings()`, you can organize settings across custom tabs, set a custom window title, hide the built-in Window tab, and populate the About tab with links:

```javascript
win.setSettings({
  title: "Player Settings",
  showWindowTab: true,
  about: {
    name: "Player Card",
    version: "1.2.0",
    description: "Compact desktop music controller.",
    support: {
      paypal: "https://paypal.me/example",
      patreon: "https://patreon.com/example"
    },
    social: {
      github: "https://github.com/example/player-card",
      discord: "https://discord.gg/example"
    }
  },
  tabs: [
    {
      label: "Appearance",
      icon: "\uE790",
      settings: [
        {
          id: "titleColor",
          label: "Title color",
          type: "color",
          default: "#E8E8EF",
          bind: { element: "title", property: "fontColor" }
        }
      ]
    }
  ]
});
```

The panel also includes two built-in tabs:
- **Window**: Lets users adjust `Position X`, `Position Y`, `Draggable`, `Click-through`, `Keep on screen`, `Snap edges`, `Z-position`, and `Opacity` directly. Set `showWindowTab: false` if you want to hide it.
- **About**: Displays the widget's name, version, description, and any `support` (`paypal`, `patreon`) or `social` (`youtube`, `tiktok`, `instagram`, `github`, `deviantart`, `discord`) links you provide.

## Setting Types

| Type | Control in the panel | Value format |
|---|---|---|
| `color` | Swatch opening the color picker popup | `"#RRGGBB"` |
| `number` | Input box (or bound Slider), committed on Enter or when focus leaves | plain decimal, clamped to `min`/`max` |
| `text` | Input box, same commit rules | the string as typed |
| `toggle` | Toggle switch pill (or bound ToggleSwitch/CheckBox) | `"true"` / `"false"` |
| `select` | Drop-down menu of `options` | one of the `options` strings |

## Bindable Properties

`bind.property` is case-insensitive. Supported values and the element kinds they apply to:

| Property | Element kind | Notes |
|---|---|---|
| `text` | Text | Replaces the string. |
| `fontColor`, `fontSize`, `fontFace` | Text | `fontSize` must be ≥ 1. |
| `image`, `path` | Image | Replaces the image source. |
| `x`, `y`, `width`, `height` | Any element | Negative sizes are clamped to 0. |
| `color` | Any element | Solid fill color. |
| `cornerRadius` | Shape / box elements | Solid-color radius. |
| `show` | Any element | `true` shows, `false` hides. |
| `checked` | ToggleSwitch / CheckBox | Flips the control; `"true"` / `"false"`. |
| `value` | Slider | Moves the thumb; decimal number, clamped to the setting's `min`/`max`. |
| `selected` | DropDown | Selects the option whose `value` matches; falls back to treating the string as an index. |

A `toggle` setting bound to a [toggleSwitch](/api/ui/ui-elements/add-toggle-switch) or a [checkBox](/api/ui/ui-elements/add-checkbox) (`bind: { element: "sw", property: "checked" }`) drives that real control instead of drawing the panel's generic pill, and clicking the control in the widget commits the setting. Bound settings only carry `"true"` / `"false"`, so an indeterminate check box commits as `"false"`.

A `number` setting bound to a [slider](/api/ui/ui-elements/add-slider) (`bind: { element: "vol", property: "value" }`) works the same way: the Settings panel shows the slider itself instead of a text input, and releasing the thumb (or a keyboard step) commits the value.

A `select` setting bound to a [drop-down](/api/ui/ui-elements/add-drop-down) (`bind: { element: "quality", property: "selected" }`) likewise shows the real control, and picking a row commits that option's `value`. A select setting with no bound drop-down keeps the panel's compact cycle button.

## Reacting to Changes

A `settingchange` event fires after the value is applied and saved, so scripts can handle anything the declarative binding cannot (rebuilding a gradient, refetching artwork):

```javascript
win.on("settingchange", (e) => {
  // e.widgetId, e.id, e.value
  if (e.id === "theme" && e.value === "transparent") {
    win.setOpacity(0.7);
  }
});
```

Read the value inside your own draw code with `win.getSetting("theme")` — it returns the canonical string (`"#RRGGBB"`, `"true"`, or a number), which is the schema default when nothing has been saved yet.

## Where Values Are Stored

Values live in the [settings file](/guides/settings-file) under the widget ID:

```json
{
  "widgets": {
    "player-card": {
      "settings": {
        "titleColor": "#FF8800",
        "titleSize": "22"
      }
    }
  }
}
```

They are written with the same debounced save used for window position. On the next start the values are re-applied over your script defaults after the UI script loads, and again on refresh. The **Reset to defaults** button at the bottom of the panel restores the schema `default` values and saves them.

## Limitations

- The widget needs a unique `id`. A widget created without an `id` (or with the default `"widget"`) logs a warning and shares one storage bucket with every other such widget.
- The panel closes when the target widget closes, and on script reload/refresh-all; reopen it from the context menu afterwards.
- The panel edits the widget it was opened from; open one panel per widget window.
