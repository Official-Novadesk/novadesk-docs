---
title: addCheckBox
description: Add an interactive check box element with a vector checkmark.
---

# ui.addCheckBox()

Renders a rounded square with a crisp vector checkmark. A left click toggles between checked and unchecked by itself — no JS callback required — then fires `onChange` and, when the check box is bound to a widget setting, commits the new value automatically. Set `triState: true` to include the indeterminate dash in the click cycle (`unchecked → checked → indeterminate`). State changes take effect immediately; there is no animation.

::: tip Adding a label
`addCheckBox` draws only the check box itself. Pair it with a `ui.addText()` element (for example inside a horizontal `layoutBox`) when you want a clickable text label next to it.
:::

```javascript
ui.addCheckBox(options);
```

::: info
Also accepts all [General Element Options](/api/ui/ui-elements/general-options).
:::

#### Table of Contents
[[toc]]

## Quick Example

```javascript
ui.addCheckBox({
  id: "agree",
  x: 16, y: 16,
  width: 18, height: 18,
  checked: false,
  onChange: (state) => {
    console.log("Agreed:", state); // "true", "false" or "indeterminate"
  }
});
```

Clicking anywhere on the box flips it. With `triState: true`, clicking a checked box shows the indeterminate dash instead, and clicking again clears it.

## Options

### State

<PropertyBox name="checked" type="boolean|string" defaultValue="false">

Initial state. Pass `true`/`false`, or the string `"indeterminate"` to start with the dash. When read back, `checked` is `true` for both checked and indeterminate.

```javascript
checked: true
checked: "indeterminate"
```

</PropertyBox>

<PropertyBox name="state" type="string" defaultValue='"unchecked"'>

Alternative to `checked`. One of `"unchecked"`, `"checked"`, or `"indeterminate"`.

```javascript
state: "indeterminate"
```

</PropertyBox>

<PropertyBox name="triState" type="boolean" defaultValue="false">

When `true`, clicking cycles `unchecked → checked → indeterminate → unchecked`. When `false` (the default), clicking only flips between checked and unchecked. Either way, the indeterminate state stays reachable programmatically via `checked: "indeterminate"` or `setCheckBoxChecked(id, "indeterminate")`.

```javascript
triState: true
```

</PropertyBox>

<PropertyBox name="disabled" type="boolean" defaultValue="false">

When `true`, the check box ignores clicks and renders with the dimmed disabled colors.

```javascript
disabled: true
```

</PropertyBox>

### Box Styling

<PropertyBox name="boxSize" type="number" defaultValue="0">

Explicit square side in pixels. `0` (the default) uses `min(width, height)` of the element bounds.

```javascript
boxSize: 20
```

</PropertyBox>

<PropertyBox name="borderRadius" type="number" defaultValue="3">

Box corner radius in pixels.

```javascript
borderRadius: 5
```

</PropertyBox>

<PropertyBox name="uncheckedBorderColor" type="string" defaultValue='"#71717A"'>

Box outline color while unchecked. Supports hex (`#RRGGBB`), `rgb(r,g,b)`, and `rgba(r,g,b,a)` formats.

```javascript
uncheckedBorderColor: "#A1A1AA"
```

</PropertyBox>

<PropertyBox name="uncheckedBorderWidth" type="number" defaultValue="1.5">

Box outline width in pixels. Set to `0` for no border.

```javascript
uncheckedBorderWidth: 2
```

</PropertyBox>

<PropertyBox name="checkedColor" type="string" defaultValue='"#3B82F6"'>

Box fill color while checked or indeterminate.

```javascript
checkedColor: "#22C55E"
```

</PropertyBox>

<PropertyBox name="boxOpacity" type="number" defaultValue="1.0">

Overall opacity of the box and mark, from `0.0` to `1.0`.

```javascript
boxOpacity: 0.9
```

</PropertyBox>

### Mark Styling

<PropertyBox name="checkColor" type="string" defaultValue='"#FFFFFF"'>

Checkmark / dash stroke color.

```javascript
checkColor: "#FAFAFA"
```

</PropertyBox>

<PropertyBox name="checkThickness" type="number" defaultValue="2">

Stroke width of the checkmark and dash, in pixels.

```javascript
checkThickness: 2.5
```

</PropertyBox>

### Disabled & Hover States

<PropertyBox name="disabledBoxColor" type="string" defaultValue='"#505058"'>

Box color used while `disabled` is `true`.

```javascript
disabledBoxColor: "#3A3A40"
```

</PropertyBox>

<PropertyBox name="disabledCheckColor" type="string" defaultValue='"#96969E"'>

Mark color used while `disabled` is `true`.

```javascript
disabledCheckColor: "#71717A"
```

</PropertyBox>

<PropertyBox name="hoverBorderColor" type="string">

Box outline color while the mouse is over the check box (only shown when unchecked). Unset by default.

```javascript
hoverBorderColor: "#60A5FA"
```

</PropertyBox>

### Callbacks

<PropertyBox name="onChange" type="function">

Fired after the user clicks the box (or `setCheckBoxChecked()` changes it). Receives `"true"`, `"false"`, or `"indeterminate"`.

```javascript
onChange: (state) => {
  console.log("Box is now", state);
}
```

</PropertyBox>

The check box also accepts every mouse callback from [General Element Options](/api/ui/ui-elements/general-options) (`onMouseOver`, `onMouseLeave`, tooltips, etc.). By default it shows the hand cursor while hovered; set `mouseEventCursorName` to override.

## Reading and Updating at Runtime

### Get current state

```javascript
const on = ui.getElementProperty("agree", "checked"); // true for checked AND indeterminate
const state = ui.getElementProperty("agree", "state"); // "unchecked" | "checked" | "indeterminate"
```

### Set state programmatically

```javascript
// Change the state; the mark appears instantly.
ui.setCheckBoxChecked("agree", true);

// Cycle unchecked -> checked -> indeterminate (requires triState: true)
ui.toggleCheckBox("agree");

// Read the state
const on = ui.getCheckBoxChecked("agree");
const state = ui.getCheckBoxState("agree");
```

The same via properties:

```javascript
ui.setElementProperties("agree", { checked: true });
ui.setElementProperties("agree", { checked: "indeterminate" });
```

### Update styling at runtime

```javascript
ui.setElementProperties("agree", {
  checkedColor: "#22C55E",
  checkThickness: 2.5
});
```

Other readable properties: `triState`, `boxSize`, `borderRadius`, `uncheckedBorderColor`, `uncheckedBorderWidth`, `checkedColor`, `boxOpacity`, `checkColor`, `checkThickness`, `disabled`, `disabledBoxColor`, `disabledCheckColor`, `hoverBorderColor`.

## Bind to Widget Settings

A `checkBox` can back a declared `toggle` setting directly. When the setting is bound to the box, clicking either one drives the other, and the value persists to `settings.json`:

```javascript
const settings = [
  {
    id: "autoStart",
    label: "Start with Windows",
    type: "toggle",
    default: "false",
    bind: { element: "agree", property: "checked" }
  }
];
```

Opening the built-in Settings panel then shows this very check box instead of the generic pill control. Bound settings only carry `"true"`/`"false"`, so an indeterminate box commits as `"false"`.

## Practical Examples

### Todo list with per-item checkboxes

```javascript
const items = ["Buy groceries", "Fix the bug", "Write the docs"];
items.forEach((label, i) => {
  const y = 16 + i * 28;
  ui.addCheckBox({
    id: "todo-" + i,
    x: 16, y,
    width: 18, height: 18,
    onChange: () => {
      const done = items.filter((_, idx) =>
        ui.getCheckBoxChecked("todo-" + idx)
      ).length;
      ui.setElementProperties("done-count", { text: `${done} / ${items.length}` });
    }
  });
  ui.addText({
    id: "todo-label-" + i,
    x: 42, y,
    text: label,
    fontSize: 13
  });
});
```

### Select-all box cycling through three states

```javascript
ui.addCheckBox({
  id: "select-all",
  x: 16, y: 16,
  checked: false,
  triState: true,
  onChange: (state) => {
    const on = state !== "false";
    ["row-1", "row-2", "row-3"].forEach((id) =>
      ui.setCheckBoxChecked(id, on && state === "true"));
  }
});
```

### Row of checkboxes in a layout box

```javascript
ui.addLayoutBox({
  id: "options-box",
  x: 12, y: 12,
  width: 220, height: 120,
  direction: "column",
  gap: 10,
  children: [
    { elementType: "checkbox", id: "opt-a", checked: true },
    { elementType: "checkbox", id: "opt-b" },
    { elementType: "checkbox", id: "opt-c", disabled: true }
  ]
});
```
