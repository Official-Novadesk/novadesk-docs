---
title: addSlider
description: Add a draggable slider element with a track and thumb.
---

# ui.addSlider()

Renders a track with a draggable thumb. Press anywhere on the track to jump the thumb to that position, then drag to scrub the value — `onInput` fires on every snapped change while dragging, and `onChange` commits once when the release (or a keyboard step) finishes. Supports horizontal and vertical orientation, and full control over track, fill and thumb colors. A focused slider also responds to the arrow keys (`Shift` for fine steps), `Home`/`End` and `PageUp`/`PageDown`. When bound to a widget setting, releasing the thumb persists the value automatically.

```javascript
ui.addSlider(options);
```

::: info
Also accepts all [General Element Options](/api/ui/ui-elements/general-options).
:::

#### Table of Contents
[[toc]]

## Quick Example

```javascript
ui.addSlider({
  id: "volume",
  x: 16, y: 16,
  width: 180, height: 24,
  value: 60, minValue: 0, maxValue: 100, step: 1,
  onChange: (e) => {
    console.log("Volume:", e.data); // "60"
  }
});
```

## Value Model

The value is always clamped into `[minValue, maxValue]` and snapped to the nearest multiple of `step` counted from `minValue`. Set `step: 0` for a continuous slider with no snapping.

::: tip Event payload
`onChange` and `onInput` receive an **event object**, not a bare string. The value arrives as a decimal **string** in `e.data` (also mirrored in `e.value`), so convert with `Number(e.data)` when you need arithmetic:

```javascript
onInput: (e) => paintVolume(Number(e.data));
```
:::

## Options

### Value & Range

<PropertyBox name="value" type="number" defaultValue="0">

Initial value. Clamped to the range and snapped to `step`.

```javascript
value: 42
```

</PropertyBox>

<PropertyBox name="minValue" type="number" defaultValue="0">

Lowest value.

```javascript
minValue: -10
```

</PropertyBox>

<PropertyBox name="maxValue" type="number" defaultValue="100">

Highest value. Must be greater than `minValue`.

```javascript
maxValue: 1000
```

</PropertyBox>

<PropertyBox name="step" type="number" defaultValue="1">

Snap increment, counted from `minValue`. `0` (or negative) makes the slider continuous.

```javascript
step: 5     // 0, 5, 10, ...
step: 0.1   // fine-grained
```

</PropertyBox>

<PropertyBox name="direction" type="string" defaultValue='"row"'>

Thumb travel axis: `"row"` for horizontal, `"column"` for vertical. The alias `orientation` accepts `"horizontal"` / `"vertical"` as well. A vertical slider fills bottom → top.

```javascript
direction: "column"
```

</PropertyBox>

<PropertyBox name="disabled" type="boolean" defaultValue="false">

When `true`, the slider ignores mouse and keyboard input and renders with the dimmed disabled colors. Programmatic changes (`setSliderValue`) still work.

```javascript
disabled: true
```

</PropertyBox>

### Track Styling

<PropertyBox name="trackThickness" type="number" defaultValue="4">

Short-axis thickness of the track in pixels.

```javascript
trackThickness: 6
```

</PropertyBox>

<PropertyBox name="trackBorderRadius" type="number" defaultValue="-1">

Track corner radius. A negative value (the default) uses half of `trackThickness` (fully rounded).

```javascript
trackBorderRadius: 2
```

</PropertyBox>

<PropertyBox name="trackColor" type="string" defaultValue='"#3F3F46"'>

Unfilled portion color. Supports hex (`#RRGGBB`), `rgb(r,g,b)`, and `rgba(r,g,b,a)` formats.

```javascript
trackColor: "#27272A"
```

</PropertyBox>

<PropertyBox name="fillColor" type="string" defaultValue='"#3B82F6"'>

Filled portion color (from `minValue` up to the thumb).

```javascript
fillColor: "#22C55E"
```

</PropertyBox>

<PropertyBox name="sliderOpacity" type="number" defaultValue="1.0">

Overall opacity of the whole slider, from `0.0` to `1.0`.

```javascript
sliderOpacity: 0.9
```

</PropertyBox>

### Thumb Styling

<PropertyBox name="thumbSize" type="number" defaultValue="0">

Thumb diameter in pixels. `0` (the default) picks an automatic size from the track thickness.

```javascript
thumbSize: 18
```

</PropertyBox>

<PropertyBox name="thumbColor" type="string" defaultValue='"#FFFFFF"'>

Thumb fill color.

```javascript
thumbColor: "#FAFAFA"
```

</PropertyBox>

<PropertyBox name="thumbBorderWidth" type="number" defaultValue="0">

Thumb outline width in pixels. `0` for no border.

```javascript
thumbBorderWidth: 2
```

</PropertyBox>

<PropertyBox name="thumbBorderColor" type="string" defaultValue='"#000000"'>

Thumb outline color (visible when `thumbBorderWidth > 0`).

```javascript
thumbBorderColor: "#3B82F6"
```

</PropertyBox>

<PropertyBox name="hoverThumbColor" type="string">

Thumb color while the pointer is over the slider. Unset by default (no hover recolor).

```javascript
hoverThumbColor: "#DBEAFE"
```

</PropertyBox>

<PropertyBox name="pressedThumbColor" type="string">

Thumb color while dragging. Unset by default.

```javascript
pressedThumbColor: "#93C5FD"
```

</PropertyBox>

### Disabled States

<PropertyBox name="disabledTrackColor" type="string" defaultValue='"#505058"'>

Track (unfilled) color while `disabled`.

```javascript
disabledTrackColor: "#3A3A40"
```

</PropertyBox>

<PropertyBox name="disabledFillColor" type="string" defaultValue='"#505058"'>

Fill color while `disabled`.

```javascript
disabledFillColor: "#3A3A40"
```

</PropertyBox>

<PropertyBox name="disabledThumbColor" type="string" defaultValue='"#96969E"'>

Thumb color while `disabled`.

```javascript
disabledThumbColor: "#71717A"
```

</PropertyBox>

### Callbacks

<PropertyBox name="onInput" type="function">

Fired on every snapped value change while dragging (including the initial track-click jump). Receives the event object; the value is a decimal string in `e.data`.

```javascript
onInput: (e) => preview(Number(e.data))
```

</PropertyBox>

<PropertyBox name="onChange" type="function">

Fired when a drag ends with a different value, and after keyboard steps or programmatic changes (`setSliderValue`, `setElementProperties`) that change the value. Same event-object shape as `onInput`.

```javascript
onChange: (e) => save(Number(e.data))
```

</PropertyBox>

The slider also accepts every mouse callback from [General Element Options](/api/ui/ui-elements/general-options) (`onMouseOver`, `onMouseLeave`, tooltips, etc.). By default it shows the hand cursor while hovered; set `mouseEventCursorName` to override.

## Reading and Updating at Runtime

### Get current value

```javascript
const v = ui.getElementProperty("volume", "value"); // number
const min = ui.getElementProperty("volume", "minValue");
const max = ui.getElementProperty("volume", "maxValue");
const step = ui.getElementProperty("volume", "step");
const dir = ui.getElementProperty("volume", "direction"); // "row" | "column"
const held = ui.getElementProperty("volume", "dragging"); // boolean
```

### Set value programmatically

```javascript
// Jump the thumb to a new value (clamped and snapped)
ui.setSliderValue("volume", 80);

// Read the value
const v = ui.getSliderValue("volume"); // number
```

Values are clamped and snapped by the slider itself: `setSliderValue("volume", 500)` lands on `maxValue`, and with `step: 10, minValue: 5` a request of `33` snaps to `35`. Setting the current value fires no events.

The same via properties:

```javascript
ui.setElementProperties("volume", { value: 80 });
```

### Update styling at runtime

```javascript
ui.setElementProperties("volume", {
  fillColor: "#22C55E",
  step: 5
});
```

Other readable properties: `value`, `minValue`, `maxValue`, `step`, `direction` (alias `orientation`), `dragging`, `disabled`, `trackThickness`, `trackBorderRadius`, `trackColor`, `fillColor`, `sliderOpacity`, `thumbSize`, `thumbColor`, `thumbBorderWidth`, `thumbBorderColor`, `hoverThumbColor`, `pressedThumbColor`, `disabledTrackColor`, `disabledFillColor`, `disabledThumbColor`.

## Keyboard Interaction

Click (or tab focus is not required — a plain click focuses) a slider, then:

| Key | Action |
| --- | --- |
| `←` / `→` (horizontal), `↓` / `↑` (vertical) | −/+ one `step` |
| `Shift` + arrow | Fine step (`step / 10`) |
| `PageDown` / `PageUp` | ∓ ten steps |
| `Home` / `End` | Jump to `minValue` / `maxValue` |

Each key commit fires `onChange` (not `onInput`).

## Bind to Widget Settings

A `slider` can back a declared `number` setting directly. When the setting is bound to the slider, dragging either one drives the other, and releasing the thumb persists the value to `settings.json`:

```javascript
const settings = [
  {
    id: "opacity",
    label: "Window opacity",
    type: "number",
    default: "80",
    min: 0, max: 100,
    bind: { element: "volume", property: "value" }
  }
];
```

Opening the built-in Settings panel then shows this very slider instead of the generic text input.

## Practical Examples

### Horizontal volume bar

```javascript
ui.addSlider({
  id: "volume",
  x: 16, y: 40,
  width: 200, height: 24,
  minValue: 0, maxValue: 100, step: 1, value: 65,
  fillColor: "#22C55E",
  onInput: (e) => applyVolume(Number(e.data)),
  onChange: (e) => savePreference("volume", Number(e.data))
});
```

### Vertical brightness column

```javascript
ui.addSlider({
  id: "brightness",
  x: 240, y: 16,
  width: 24, height: 160,
  direction: "column",
  minValue: 0, maxValue: 100, step: 10, value: 50,
  onChange: (e) => setBrightness(Number(e.data))
});
```

### Stepped picker (snap labels)

```javascript
const SPEEDS = ["Slow", "Normal", "Fast"];
ui.addSlider({
  id: "speed",
  x: 16, y: 80,
  width: 180, height: 26,
  minValue: 0, maxValue: 2, step: 1, value: 1,
  onChange: (e) => {
    ui.setElementProperties("speed-label", { text: SPEEDS[Number(e.data)] });
  }
});
```

### Slider inside a layout box

```javascript
ui.addLayoutBox({
  id: "controls",
  x: 12, y: 12,
  width: 220, height: 60,
  direction: "column",
  gap: 8,
  children: [
    { elementType: "text", id: "lbl", text: "Zoom" },
    { elementType: "slider", id: "zoom", width: 200, height: 22,
      minValue: 25, maxValue: 400, step: 25, value: 100 }
  ]
});
```
