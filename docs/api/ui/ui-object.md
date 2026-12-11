---
title: ui Object
description: UI object methods for creating and managing widget elements.
---

# ui Object

The `ui` object is available inside every UI script (`.ui.js`) as a local parameter. It is the primary interface for creating and managing all visual elements in a widget.

::: info Availability
`ui` is only available in UI scripts. It is injected as a local parameter at execution time and is accessible inside any callback that closes over it (such as `ipcRenderer.on(...)` handlers).

`setTimeout`, `setInterval`, `clearTimeout`, and `clearInterval` are not available in UI scripts. Schedule time-based work from the Main script and send data via `ipcMain.send()`.
:::

::: warning UI scripts must end with `.ui.js`
The engine only executes files whose name ends in `.ui.js` (e.g. `clock.ui.js`, `script.ui.js`). Any other extension is rejected with an error and the script is not run.
:::

#### Table of Contents
[[toc]]

## Batch Updates

Every `add*`, `setElementProperties`, and `removeElements*` call triggers a redraw by default. When adding or updating many elements at once, wrap the calls in `beginUpdate` / `endUpdate` to defer all redraws to a single pass.

<MethodBox
  name="ui.beginUpdate()"
  badge="ui"
  badgeType="ui"
>

Starts a batched update. All redraws triggered by subsequent `add*`, `setElementProperties`, and `removeElements` calls are suppressed until `ui.endUpdate()` is called.

Calls can be nested. Each `beginUpdate` must be paired with a matching `endUpdate`. The redraw fires when the outermost pair is closed.

<template #example>

```javascript
ui.beginUpdate();

ui.addText({ id: "title", text: "Loading...", x: 16, y: 14 });
ui.addBar({ id: "bar", value: 0, x: 16, y: 40, width: 260, height: 8 });
ui.addShape({ id: "bg", shapeType: "rectangle", x: 0, y: 0, width: 300, height: 200, fillColor: "rgb(20,20,20)" });

ui.endUpdate(); // All three elements rendered at once
```

</template>
</MethodBox>

<MethodBox
  name="ui.endUpdate()"
  badge="ui"
  badgeType="ui"
>

Ends a batched update and triggers a single redraw with all pending changes applied.

<template #example>

```javascript
ui.beginUpdate();
// ... add or update elements ...
ui.endUpdate();
```

</template>
</MethodBox>

## Adding Elements

All `add*` methods take a single options object. Passing no argument or a non-object throws a `TypeError`. Each method links to a dedicated page for the full list of available properties.

<MethodBox
  name="ui.addText(options)"
  badge="ui"
  badgeType="ui"
>

Creates a text element. See [addText Options](/api/ui/ui-elements/add-text) for all available properties.

<template #example>

```javascript
ui.addText({
  id: "label",
  text: "Hello Novadesk",
  x: 16, y: 14,
  width: 260, height: 28,
  fontSize: 16,
  fontColor: "rgb(230,230,230)"
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addImage(options)"
  badge="ui"
  badgeType="ui"
>

Adds an image element. Supports local files, HTTP/HTTPS URLs, and 9-slice scaling. See [addImage Options](/api/ui/ui-elements/add-image).

<template #example>

```javascript
ui.addImage({
  id: "logo",
  path: "./assets/logo.png",
  x: 16, y: 16,
  width: 64, height: 64
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addShape(options)"
  badge="ui"
  badgeType="ui"
>

Adds a 2D vector shape. Supported shape types are `"rectangle"`, `"ellipse"`, `"line"`, `"arc"`, `"curve"`, and `"path"`. See [addShape Options](/api/ui/ui-elements/add-shape).

<template #example>

```javascript
ui.addShape({
  id: "card",
  shapeType: "rectangle",
  x: 16, y: 16,
  width: 260, height: 80,
  fillColor: "rgba(35,35,35,220)",
  strokeColor: "rgba(255,255,255,40)",
  strokeWidth: 1,
  radiusX: 10, radiusY: 10
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addButton(options)"
  badge="ui"
  badgeType="ui"
>

Adds an image-based button element with a click callback. See [addButton Options](/api/ui/ui-elements/add-button).

<template #example>

```javascript
ui.addButton({
  id: "close-btn",
  buttonImageName: "./assets/close.png",
  x: 360, y: 8,
  width: 24, height: 24,
  onLeftMouseUp: () => ipcRenderer.send("close")
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addInputBox(options)"
  badge="ui"
  badgeType="ui"
>

Creates an interactive text input field. See [addInputBox Options](/api/ui/ui-elements/add-input-box) for all available properties.

<template #example>

```javascript
ui.addInputBox({
  id: "search",
  placeholder: "Type to search...",
  x: 16, y: 50,
  width: 260, height: 36
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addBar(options)"
  badge="ui"
  badgeType="ui"
>

Adds a progress bar element. The `value` property accepts a normalized `0.0–1.0` range. See [addBar Options](/api/ui/ui-elements/add-bar).

<template #example>

```javascript
ui.addBar({
  id: "cpu-bar",
  x: 16, y: 60,
  width: 260, height: 8,
  value: 0.65,
  barColor: "rgb(0,180,255)",
  barCornerRadius: 4
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addRoundLine(options)"
  badge="ui"
  badgeType="ui"
>

Adds a rounded arc element for circular progress indicators. See [addRoundLine Options](/api/ui/ui-elements/add-round-line).

<template #example>

```javascript
ui.addRoundLine({
  id: "cpu-arc",
  x: 60, y: 60,
  width: 120, height: 120,
  value: 0.65,
  lineColor: "rgb(0,180,255)",
  lineColorBg: "rgba(255,255,255,0.1)",
  thickness: 8,
  startAngle: -135,
  totalAngle: 270,
  capType: "round"
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addLine(options)"
  badge="ui"
  badgeType="ui"
>

Adds a scrolling line graph supporting multiple overlaid data series. See [addLine Options](/api/ui/ui-elements/add-line).

<template #example>

```javascript
ui.addLine({
  id: "cpu-line",
  x: 16, y: 80,
  width: 260, height: 60,
  lineColor: "rgb(0,180,255)",
  rangeMin: 0, rangeMax: 100
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addAreaGraph(options)"
  badge="ui"
  badgeType="ui"
>

Adds a filled area graph element. See [addAreaGraph Options](/api/ui/ui-elements/add-area-graph).

<template #example>

```javascript
ui.addAreaGraph({
  id: "mem-area",
  x: 16, y: 80,
  width: 260, height: 60,
  lineColor: "rgb(0,255,136)",
  fillColor: "rgba(0,255,136,0.15)"
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addHistogram(options)"
  badge="ui"
  badgeType="ui"
>

Adds a bar-by-bar histogram supporting dual-channel data. See [addHistogram Options](/api/ui/ui-elements/add-histogram).

<template #example>

```javascript
ui.addHistogram({
  id: "spectrum",
  x: 16, y: 80,
  width: 260, height: 60,
  primaryColor: "rgb(0,255,136)"
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addBitmap(options)"
  badge="ui"
  badgeType="ui"
>

Adds a frame-based sprite sheet element for meters, digit displays, and sprite animations. See [addBitmap Options](/api/ui/ui-elements/add-bitmap).

<template #example>

```javascript
ui.addBitmap({
  id: "digits",
  bitmapImageName: "./assets/digits.png",
  bitmapFrames: 10,
  bitmapExtend: true,
  value: 42
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addRotator(options)"
  badge="ui"
  badgeType="ui"
>

Adds an image-based rotator element for gauge needles and dials. See [addRotator Options](/api/ui/ui-elements/add-rotator).

<template #example>

```javascript
ui.addRotator({
  id: "needle",
  rotatorImageName: "./assets/needle.png",
  value: 0.75,
  minValue: 0, maxValue: 1,
  startAngle: -135,
  rotationAngle: 270,
  offsetX: 10, offsetY: 90
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addLayoutBox(options)"
  badge="ui"
  badgeType="ui"
>

Adds a flex layout container that positions and clips child elements. The `id` property is required. See [addLayoutBox Options](/api/ui/ui-elements/add-layout-box).

Children are defined as plain objects with an `elementType` property set to the element type name (e.g. `"text"`, `"image"`, `"shape"`, `"bar"`, `"layoutbox"`). Nested layout boxes are supported.

::: tip
`ui.addLayoutBox` always triggers one redraw to finalize layout metadata even inside a `beginUpdate` / `endUpdate` block. This is expected behavior.
:::

<template #example>

```javascript
ui.addLayoutBox({
  id: "card",
  x: 16, y: 16,
  width: 260, height: 80,
  backgroundColor: "rgba(30,30,40,0.9)",
  borderRadius: 8,
  flexDirection: "column",
  gap: 8,
  padding: 12,
  children: [
    { elementType: "text", id: "title", text: "CPU", fontSize: 14, fontColor: "rgb(255,255,255)" },
    { elementType: "bar",  id: "bar",   value: 0.5, barColor: "rgb(0,180,255)", height: 6 }
  ]
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addCheckBox(options)"
  badge="ui"
  badgeType="ui"
>

Adds a check box control supporting two-state or tri-state (`"indeterminate"`) selection. See [addCheckBox Options](/api/ui/ui-elements/add-checkbox).

<template #example>

```javascript
ui.addCheckBox({
  id: "agree",
  x: 16, y: 16,
  checked: false,
  onChange: (state) => console.log("Checked:", state)
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addToggleSwitch(options)"
  badge="ui"
  badgeType="ui"
>

Adds a pill-shaped on/off toggle switch. See [addToggleSwitch Options](/api/ui/ui-elements/add-toggle-switch).

<template #example>

```javascript
ui.addToggleSwitch({
  id: "dark-mode",
  x: 16, y: 16,
  width: 48, height: 26,
  checked: true,
  onChange: (checked) => console.log("Switch:", checked)
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addSlider(options)"
  badge="ui"
  badgeType="ui"
>

Adds a horizontal or vertical slider with a draggable thumb. See [addSlider Options](/api/ui/ui-elements/add-slider).

<template #example>

```javascript
ui.addSlider({
  id: "volume",
  x: 16, y: 16,
  width: 180, height: 24,
  value: 60, minValue: 0, maxValue: 100
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addDropDown(options)"
  badge="ui"
  badgeType="ui"
>

Adds a drop-down selector whose option list opens in a floating popup window. See [addDropDown Options](/api/ui/ui-elements/add-drop-down).

<template #example>

```javascript
ui.addDropDown({
  id: "quality",
  x: 16, y: 16,
  width: 180, height: 30,
  options: ["Low", "Balanced", "High"],
  selectedIndex: 1
});
```

</template>
</MethodBox>

<MethodBox
  name="ui.addComboBox(options)"
  badge="ui"
  badgeType="ui"
>

Adds a combo box combining a text input field with a drop-down list of choices. See [addComboBox Options](/api/ui/ui-elements/add-combo-box).

<template #example>

```javascript
ui.addComboBox({
  id: "fruit",
  x: 16, y: 16,
  width: 220, height: 32,
  options: ["Apple", "Banana", "Cherry"],
  editable: true,
  filterOnType: true
});
```

</template>
</MethodBox>

## Updating Elements

<MethodBox
  name="ui.setElementProperties(id, props)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier.' },
    { name: 'props', type: 'object', description: 'Object of property keys and new values. Only the provided keys are updated.' }
  ]"
>

Updates one or more properties on an existing element. Only the properties included in `props` are changed — all other properties retain their current values.

If no element with the given `id` exists, the call is a silent no-op and returns `undefined`.

<template #example>

```javascript
ui.setElementProperties("label", {
  text: "CPU: 72%",
  fontColor: "rgb(0,180,255)"
});

// Also works for a single property
ui.setElementProperties("cpu-bar", { value: 0.72 });
```

</template>
</MethodBox>

<MethodBox
  name="ui.setElementProperty(id, key, value)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier.' },
    { name: 'key', type: 'string', description: 'Property name to update.' },
    { name: 'value', type: 'any', description: 'New value for the property.' }
  ]"
>

Updates a single property on an existing element. This is a convenience wrapper around `setElementProperties`.

::: tip Legacy form
`setElementProperty(id, optionsObject)` (two arguments, second is an object) is also accepted and behaves identically to `setElementProperties(id, optionsObject)`.
:::

<template #example>

```javascript
ui.setElementProperty("cpu-bar", "value", 0.75);
ui.setElementProperty("label", "fontColor", "rgb(255,0,0)");
```

</template>
</MethodBox>

<MethodBox
  name="ui.setElementPropertiesByGroup(group, props)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'group', type: 'string', description: 'Group name to target.' },
    { name: 'props', type: 'object', description: 'Properties to apply to every element in the group.' }
  ]"
>

Updates every element that shares the given `group` value with the same set of properties in one call. Also available as `ui.setElementPropertyByGroup(group, props)`.

<template #example>

```javascript
// Hide all elements tagged with group: "stats"
ui.setElementPropertiesByGroup("stats", { show: false });

// Update color of all label elements in a group
ui.setElementPropertiesByGroup("labels", { fontColor: "rgb(255,100,100)" });
```

</template>
</MethodBox>

<MethodBox
  name="ui.animate(options)"
  badge="ui"
  badgeType="ui"
>

Animates supported properties of an existing element. Calling `animate` on an element that is already animating replaces the running animation immediately.

Required properties: `id` and either `to` (for a simple transition) or `keyframes` (for keyframe animation). The two are mutually exclusive.

See [animate Options](/api/ui/animate) for the full property reference including all easing functions.

::: warning Throws on missing or invalid options
`animate` throws a `TypeError` if `id` is missing, if the element is not found, if `to` contains no supported properties, or if `keyframes` is malformed.
:::

<template #example>

```javascript
// Simple transition
ui.animate({
  id: "label",
  duration: 400,
  easing: "easeOutCubic",
  to: { x: 100, y: 50 }
});

// Keyframe animation
ui.animate({
  id: "dot",
  duration: 1000,
  easing: "linear",
  iterationCount: "infinite",
  keyframes: [
    { offset: 0,   x: 0 },
    { offset: 0.5, x: 200 },
    { offset: 1,   x: 0 }
  ]
});
```

</template>
</MethodBox>

## Querying Elements

<MethodBox
  name="ui.getElementProperty(id, propertyName)"
  badge="ui"
  badgeType="ui"
  returns="any"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier.' },
    { name: 'propertyName', type: 'string', description: 'Name of the property to read.' }
  ]"
>
<template #returns>The property value if found. Returns <code>null</code> if no element with that ID exists. Returns <code>undefined</code> if the element exists but the property name is not recognized for that element type.</template>

Reads a single property value from an existing element. Throws `TypeError` if fewer than two arguments are provided.

Properties readable on all element types include: `id`, `x`, `y`, `width`, `height`, `show`, `group`, `container`, `rotate`, `antiAlias`, `pixelHitTest`, `backgroundColor`, `backgroundColorRadius`, `bevelType`, `bevelWidth`, `bevelColor`, `bevelColor2`, `padding`, `transformMatrix`, `tooltipText`, and more.

Type-specific readable properties include `text`, `fontSize`, `fontColor`, `value`, `path`, `fillColor`, `strokeColor`, and others depending on element type.

<template #example>

```javascript
// Read text from an input box
const query = ui.getElementProperty("search", "text");
console.log("Search input:", query);

// Check if element is visible
const visible = ui.getElementProperty("panel", "show");

// Returns null if element doesn't exist
const result = ui.getElementProperty("nonexistent", "x");
// result === null
```

</template>
</MethodBox>

<MethodBox
  name="ui.isElementExist(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier to check.' }
  ]"
>
<template #returns><code>true</code> if an element with that ID exists, <code>false</code> otherwise.</template>

Checks whether an element with the given ID currently exists in the widget. Throws `TypeError` if no argument is provided.

<template #example>

```javascript
if (ui.isElementExist("cpu-bar")) {
  ui.setElementProperty("cpu-bar", "value", 0.5);
} else {
  ui.addBar({ id: "cpu-bar", x: 16, y: 60, width: 260, height: 8 });
}
```

</template>
</MethodBox>

## Removing Elements

<MethodBox
  name="ui.removeElementById(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'ID of the element to remove.' }
  ]"
>
<template #returns><code>true</code> if the element was found and removed, <code>false</code> if no element with that ID exists.</template>

Removes a single element by its ID. Safe to call with an ID that does not exist.

<template #example>

```javascript
const removed = ui.removeElementById("old-label");
if (!removed) {
  console.log("Element did not exist");
}
```

</template>
</MethodBox>

<MethodBox
  name="ui.removeElements(ids)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'ids', type: 'string or string array', optional: true, description: 'A single ID string, an array of ID strings, or omitted to remove all elements.' }
  ]"
>

Removes one or more elements. The behavior depends on what is passed:

| Argument | Behavior |
|---|---|
| No argument / `null` / `undefined` | Removes **all** elements from the widget |
| `string` | Removes the single element with that ID |
| `string[]` | Removes all elements whose IDs are in the array |

::: warning Calling with no argument clears the entire widget
`ui.removeElements()` with no argument removes every element. Use `ui.removeElementById()` when you intend to target a specific element.
:::

<template #example>

```javascript
// Remove specific elements
ui.removeElements(["img1", "text3"]);

// Remove a single element
ui.removeElements("label");

// Remove everything
ui.removeElements();
```

</template>
</MethodBox>

<MethodBox
  name="ui.removeElementsByGroup(group)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'group', type: 'string', description: 'Group name. All elements with this group value are removed.' }
  ]"
>

Removes all elements that share the given `group` value. Throws `TypeError` if no argument is provided.

<template #example>

```javascript
ui.removeElementsByGroup("stats");
```

</template>
</MethodBox>

## Scrolling

<MethodBox
  name="ui.scrollTo(id, position)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier.' },
    { name: 'position', type: 'object', description: 'Object with optional x and y properties specifying the scroll position.' }
  ]"
>

Scrolls an element to the specified position. Only works on elements with overflow enabled.

<template #example>

```javascript
// Scroll an element to position (0, 100)
ui.scrollTo("scrollable-panel", { x: 0, y: 100 });
```

</template>
</MethodBox>

<MethodBox
  name="ui.getScroll(id)"
  badge="ui"
  badgeType="ui"
  returns="object | null"
  :parameters="[
    { name: 'id', type: 'string', description: 'Element identifier.' }
  ]"
>
<template #returns>An object with scroll position info, or <code>null</code> if element not found.</template>

Returns scroll position information for an element.

**Return value properties:**

| Property | Type | Description |
|---|---|---|
| `scrollX` | `number` | Current horizontal scroll position |
| `scrollY` | `number` | Current vertical scroll position |
| `maxScrollX` | `number` | Maximum horizontal scroll position |
| `maxScrollY` | `number` | Maximum vertical scroll position |
| `contentWidth` | `number` | Total content width |
| `contentHeight` | `number` | Total content height |

<template #example>

```javascript
const scroll = ui.getScroll("scrollable-panel");
if (scroll) {
  console.log("Scroll Y:", scroll.scrollY, "/", scroll.maxScrollY);
}
```

</template>
</MethodBox>

## Window State and Bounds

<MethodBox
  name="ui.getSize()"
  badge="ui"
  badgeType="ui"
  returns="object"
>
<template #returns>An object with <code>width</code> and <code>height</code> in pixels.</template>

Returns the current dimensions of the widget window.

<template #example>

```javascript
const { width, height } = ui.getSize();
console.log("Widget size:", width, "x", height);
```

</template>
</MethodBox>

<MethodBox
  name="ui.getBounds()"
  badge="ui"
  badgeType="ui"
  returns="object"
>
<template #returns>An object with <code>x</code>, <code>y</code>, <code>width</code>, and <code>height</code> in pixels.</template>

Returns the current screen position and dimensions of the widget window.

<template #example>

```javascript
const bounds = ui.getBounds();
console.log("Widget bounds:", bounds.x, bounds.y, bounds.width, bounds.height);
```

</template>
</MethodBox>

<MethodBox
  name="ui.isMaximized()"
  badge="ui"
  badgeType="ui"
  returns="boolean"
>
<template #returns><code>true</code> if the widget window is currently maximized.</template>

Returns whether the widget window is maximized.

<template #example>

```javascript
if (ui.isMaximized()) {
  console.log("Widget window is maximized");
}
```

</template>
</MethodBox>

<MethodBox
  name="ui.isMinimized()"
  badge="ui"
  badgeType="ui"
  returns="boolean"
>
<template #returns><code>true</code> if the widget window is currently minimized.</template>

Returns whether the widget window is minimized.

<template #example>

```javascript
if (ui.isMinimized()) {
  console.log("Widget window is minimized");
}
```

</template>
</MethodBox>

## Color Picker

<MethodBox
  name="ui.openColorPicker(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Color picker element identifier.' }
  ]"
>

Opens the color picker popup for the specified color picker element.

<template #example>

```javascript
ui.openColorPicker("color-btn");
```

</template>
</MethodBox>

<MethodBox
  name="ui.closeColorPicker()"
  badge="ui"
  badgeType="ui"
>

Closes the currently open color picker popup.

<template #example>

```javascript
ui.closeColorPicker();
```

</template>
</MethodBox>

<MethodBox
  name="ui.isColorPickerOpen(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'Color picker element identifier.' }
  ]"
>
<template #returns><code>true</code> if the color picker popup is open.</template>

Checks whether the color picker popup is currently open.

<template #example>

```javascript
if (!ui.isColorPickerOpen("color-btn")) {
  ui.openColorPicker("color-btn");
}
```

</template>
</MethodBox>

<MethodBox
  name="ui.setColorPickerColor(id, color)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Color picker element identifier.' },
    { name: 'color', type: 'string', description: 'Color string in hex format (e.g. #FF0000) or rgb/rgba format.' }
  ]"
>

Sets the color of a color picker element.

<template #example>

```javascript
ui.setColorPickerColor("color-btn", "#FF5733");
ui.setColorPickerColor("color-btn", "rgb(0,180,255)");
```

</template>
</MethodBox>

<MethodBox
  name="ui.getColorPickerColor(id)"
  badge="ui"
  badgeType="ui"
  returns="string"
  :parameters="[
    { name: 'id', type: 'string', description: 'Color picker element identifier.' }
  ]"
>
<template #returns>Hex color string (e.g., "#FF0000").</template>

Returns the current color of a color picker element as a hex string.

<template #example>

```javascript
const color = ui.getColorPickerColor("color-btn");
console.log("Current color:", color);
```

</template>
</MethodBox>

<MethodBox
  name="ui.openColorPickerEyedropper(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Color picker element identifier.' }
  ]"
>

Opens the eyedropper tool for the specified color picker element. The eyedropper allows the user to pick a color from anywhere on the screen.

<template #example>

```javascript
ui.openColorPickerEyedropper("color-btn");
```

</template>
</MethodBox>

## Input Box

<MethodBox
  name="ui.focusInputBox(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Gives keyboard focus to an input box element.

<template #example>

```javascript
ui.focusInputBox("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.blurInputBox(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Removes keyboard focus from an input box element.

<template #example>

```javascript
ui.blurInputBox("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.isInputBoxFocused(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>
<template #returns><code>true</code> if the input box currently has keyboard focus.</template>

Checks whether an input box element has keyboard focus.

<template #example>

```javascript
if (ui.isInputBoxFocused("search")) {
  console.log("Search box is focused");
}
```

</template>
</MethodBox>

<MethodBox
  name="ui.setInputBoxText(id, text)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' },
    { name: 'text', type: 'string', description: 'Text to set.' }
  ]"
>

Sets the text content of an input box element.

<template #example>

```javascript
ui.setInputBoxText("search", "hello world");
```

</template>
</MethodBox>

<MethodBox
  name="ui.getInputBoxText(id)"
  badge="ui"
  badgeType="ui"
  returns="string"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>
<template #returns>The current text content of the input box.</template>

Returns the current text content of an input box element.

<template #example>

```javascript
const text = ui.getInputBoxText("search");
console.log("Input:", text);
```

</template>
</MethodBox>

<MethodBox
  name="ui.clearInputBox(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Clears all text from an input box element.

<template #example>

```javascript
ui.clearInputBox("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.selectInputBoxText(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Selects all text in an input box element.

<template #example>

```javascript
ui.selectInputBoxText("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.clearInputBoxSelection(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Clears the current text selection in an input box element.

<template #example>

```javascript
ui.clearInputBoxSelection("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.getInputBoxSelectedText(id)"
  badge="ui"
  badgeType="ui"
  returns="string"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>
<template #returns>The currently selected text.</template>

Returns the currently selected text in an input box element.

<template #example>

```javascript
const selected = ui.getInputBoxSelectedText("search");
console.log("Selected:", selected);
```

</template>
</MethodBox>

<MethodBox
  name="ui.replaceInputBoxSelection(id, text)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' },
    { name: 'text', type: 'string', description: 'Replacement text.' }
  ]"
>

Replaces the current text selection in an input box with the specified text.

<template #example>

```javascript
ui.replaceInputBoxSelection("search", "replacement");
```

</template>
</MethodBox>

<MethodBox
  name="ui.undoInputBox(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Undoes the last edit in an input box element.

<template #example>

```javascript
ui.undoInputBox("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.redoInputBox(id)"
  badge="ui"
  badgeType="ui"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>

Redoes the last undone edit in an input box element.

<template #example>

```javascript
ui.redoInputBox("search");
```

</template>
</MethodBox>

<MethodBox
  name="ui.canUndoInputBox(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>
<template #returns><code>true</code> if undo is available.</template>

Checks whether an undo operation is available for an input box element.

<template #example>

```javascript
if (ui.canUndoInputBox("search")) {
  ui.undoInputBox("search");
}
```

</template>
</MethodBox>

<MethodBox
  name="ui.canRedoInputBox(id)"
  badge="ui"
  badgeType="ui"
  returns="boolean"
  :parameters="[
    { name: 'id', type: 'string', description: 'Input box element identifier.' }
  ]"
>
<template #returns><code>true</code> if redo is available.</template>

Checks whether a redo operation is available for an input box element.

<template #example>

```javascript
if (ui.canRedoInputBox("search")) {
  ui.redoInputBox("search");
}
```

</template>
</MethodBox>

## Practical Examples

**Building an initial UI layout**

```javascript
ui.beginUpdate();

ui.addShape({
  id: "bg",
  shapeType: "rectangle",
  x: 0, y: 0, width: 300, height: 120,
  fillColor: "rgb(20,20,28)"
});

ui.addText({
  id: "title",
  text: "System Monitor",
  x: 16, y: 12,
  width: 268, height: 24,
  fontSize: 15,
  fontColor: "rgb(230,230,230)"
});

ui.addBar({
  id: "cpu-bar",
  x: 16, y: 48,
  width: 268, height: 8,
  value: 0,
  barColor: "rgb(0,180,255)",
  barCornerRadius: 4
});

ui.addText({
  id: "cpu-label",
  text: "CPU: 0%",
  x: 16, y: 64,
  width: 268, height: 20,
  fontSize: 12,
  fontColor: "rgba(200,200,200,180)"
});

ui.endUpdate();
```

**Updating elements from an IPC message**

```javascript
ipcRenderer.on("stats-update", (event, payload) => {
  ui.beginUpdate();
  ui.setElementProperties("cpu-bar",   { value: payload.cpu / 100 });
  ui.setElementProperties("cpu-label", { text: "CPU: " + payload.cpu + "%" });
  ui.endUpdate();
});
```

**Rebuilding a list on data change**

```javascript
ipcRenderer.on("list-update", (event, payload) => {
  ui.beginUpdate();
  ui.removeElementsByGroup("list-item");

  payload.items.forEach((item, i) => {
    ui.addText({
      id: "item-" + i,
      group: "list-item",
      text: item.label,
      x: 16,
      y: 40 + i * 28,
      width: 268, height: 24,
      fontSize: 13,
      fontColor: "rgb(200,200,200)"
    });
  });

  ui.endUpdate();
});
```

**Conditional element creation**

```javascript
function ensureElement(id) {
  if (!ui.isElementExist(id)) {
    ui.addText({ id, text: "", x: 16, y: 80, width: 268, height: 20, fontSize: 12, fontColor: "rgb(180,180,180)" });
  }
}

ensureElement("status-label");
ui.setElementProperty("status-label", "text", "Ready");
```
