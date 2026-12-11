---
title: addToggleSwitch
description: Add an interactive on/off toggle switch element.
---

# ui.addToggleSwitch()

Renders a pill-shaped switch with a sliding knob. A left click toggles the state by itself — no JS callback required — then fires `onChange` and, when the switch is bound to a widget setting, commits the new value automatically. State changes take effect immediately; the knob jumps straight to its resting position.

```javascript
ui.addToggleSwitch(options);
```

::: info
Also accepts all [General Element Options](/api/ui/ui-elements/general-options).
:::

#### Table of Contents
[[toc]]

## Quick Example

```javascript
ui.addToggleSwitch({
  id: "dark-mode",
  x: 16, y: 16,
  width: 48, height: 26,
  checked: false,
  onColor: "#3B82F6",
  offColor: "#3F3F46",
  onChange: (checked) => {
    console.log("Dark mode:", checked); // "true" or "false"
  }
});
```

Clicking anywhere on the switch flips it. The knob slides to the other side and `onChange` receives `"true"` or `"false"`.

## Options

### State

<PropertyBox name="checked" type="boolean" defaultValue="false">

Initial on/off state of the switch.

```javascript
checked: true
```

</PropertyBox>

<PropertyBox name="disabled" type="boolean" defaultValue="false">

When `true`, the switch ignores clicks and renders with the dimmed disabled colors.

```javascript
disabled: true
```

</PropertyBox>

### Track Styling

<PropertyBox name="onColor" type="string" defaultValue='"#3B82F6"'>

Track fill color while checked. Supports hex (`#RRGGBB`), `rgb(r,g,b)`, and `rgba(r,g,b,a)` formats.

```javascript
onColor: "#22C55E"
```

</PropertyBox>

<PropertyBox name="offColor" type="string" defaultValue='"#3F3F46"'>

Track fill color while unchecked.

```javascript
offColor: "#52525B"
```

</PropertyBox>

<PropertyBox name="borderWidth" type="number" defaultValue="0">

Track border width in pixels. Set to `0` for no border.

```javascript
borderWidth: 1
```

</PropertyBox>

<PropertyBox name="borderColor" type="string" defaultValue='"#000000"'>

Track border color.

```javascript
borderColor: "rgba(255, 255, 255, 0.2)"
```

</PropertyBox>

<PropertyBox name="borderRadius" type="number" defaultValue="-1">

Track corner radius in pixels. A negative value (the default) uses `height / 2`, producing the classic pill shape.

```javascript
borderRadius: 4
```

</PropertyBox>

<PropertyBox name="opacity" type="number" defaultValue="1.0">

Overall switch opacity from `0.0` (fully transparent) to `1.0` (fully opaque).

```javascript
opacity: 0.9
```

</PropertyBox>

### Knob Styling

<PropertyBox name="knobColor" type="string" defaultValue='"#FFFFFF"'>

Knob fill color.

```javascript
knobColor: "#FAFAFA"
```

</PropertyBox>

<PropertyBox name="knobSize" type="number" defaultValue="0">

Explicit knob diameter in pixels. `0` (the default) auto-sizes from the switch height minus `knobPadding`.

```javascript
knobSize: 20
```

</PropertyBox>

<PropertyBox name="knobPadding" type="number" defaultValue="2">

Gap between the knob and the track edge, in pixels.

```javascript
knobPadding: 3
```

</PropertyBox>

<PropertyBox name="knobBorderWidth" type="number" defaultValue="0">

Knob outline width in pixels.

```javascript
knobBorderWidth: 1
```

</PropertyBox>

<PropertyBox name="knobBorderColor" type="string" defaultValue='"#000000"'>

Knob outline color.

```javascript
knobBorderColor: "rgba(0, 0, 0, 0.15)"
```

</PropertyBox>

### Disabled & Hover States

<PropertyBox name="disabledTrackColor" type="string" defaultValue='"#505058"'>

Track color used while `disabled` is `true`.

```javascript
disabledTrackColor: "#3A3A40"
```

</PropertyBox>

<PropertyBox name="disabledKnobColor" type="string" defaultValue='"#96969E"'>

Knob color used while `disabled` is `true`.

```javascript
disabledKnobColor: "#71717A"
```

</PropertyBox>

<PropertyBox name="hoverTrackColor" type="string">

Track color while the mouse is over the switch. Unset by default, which keeps the normal on/off colors on hover.

```javascript
hoverTrackColor: "#60A5FA"
```

</PropertyBox>

### Callbacks

<PropertyBox name="onChange" type="function">

Fired after the user clicks the switch (or `setToggleSwitchChecked()` changes it). Receives the new state as the string `"true"` or `"false"`.

```javascript
onChange: (checked) => {
  console.log("Switch is now", checked);
}
```

</PropertyBox>

The switch also accepts every mouse callback from [General Element Options](/api/ui/ui-elements/general-options) (`onMouseOver`, `onMouseLeave`, tooltips, etc.). By default it shows the hand cursor while hovered; set `mouseEventCursorName` to override.

## Reading and Updating at Runtime

### Get current state

```javascript
const on = ui.getElementProperty("dark-mode", "checked"); // true / false
// Aliases:
const same = ui.getElementProperty("dark-mode", "value");
const also = ui.getElementProperty("dark-mode", "isOn");
```

### Set state programmatically

```javascript
// Change the state; the knob jumps to its resting position.
ui.setToggleSwitchChecked("dark-mode", true);

// Flip whatever the current state is
ui.toggleToggleSwitch("dark-mode");

// Read the state
const on = ui.getToggleSwitchChecked("dark-mode");
```

The same via properties:

```javascript
ui.setElementProperties("dark-mode", { checked: true });
ui.setElementProperties("dark-mode", { checked: false });
```

### Update styling at runtime

```javascript
ui.setElementProperties("dark-mode", {
  onColor: "#22C55E",
  knobPadding: 3
});
```

Other readable properties: `onColor`, `offColor`, `knobColor`, `borderWidth`, `borderColor`, `borderRadius`, `knobBorderWidth`, `knobBorderColor`, `knobSize`, `knobPadding`, `opacity`, `disabled`, `disabledTrackColor`, `disabledKnobColor`, `hoverTrackColor`.

## Bind to Widget Settings

A `toggleSwitch` can back a declared `toggle` setting directly. When the setting is bound to the switch, clicking either one drives the other, and the value persists to `settings.json`:

```javascript
const settings = [
  {
    id: "darkMode",
    label: "Dark mode",
    type: "toggle",
    default: "false",
    bind: { element: "dark-mode", property: "checked" }
  }
];
```

Opening the built-in Settings panel then shows this very switch instead of the generic pill control.

## Practical Examples

### Switch with a status label

```javascript
ui.addText({
  id: "status-text",
  x: 72, y: 20,
  text: "Muted",
  fontSize: 13
});

ui.addToggleSwitch({
  id: "notifications",
  x: 16, y: 16,
  width: 48, height: 26,
  onColor: "#22C55E",
  offColor: "#52525B",
  onChange: (checked) => {
    ui.setElementProperties("status-text", {
      text: checked === "true" ? "Notifications enabled" : "Muted"
    });
  }
});
```

### Row of switches in a layout box

```javascript
ui.addLayoutBox({
  id: "options-box",
  x: 12, y: 12,
  width: 220, height: 120,
  direction: "column",
  gap: 10,
  children: [
    { elementType: "toggleSwitch", id: "opt-a", checked: true },
    { elementType: "toggleSwitch", id: "opt-b", checked: false },
    { elementType: "toggleSwitch", id: "opt-c", disabled: true }
  ]
});
```

### Locked switch driven by another control

```javascript
ui.addToggleSwitch({
  id: "auto-update",
  x: 16, y: 50,
  checked: true
});

// Later, when the option becomes unavailable:
ui.setElementProperties("auto-update", {
  disabled: true,
  disabledTrackColor: "#27272A",
  disabledKnobColor: "#52525B"
});
```
