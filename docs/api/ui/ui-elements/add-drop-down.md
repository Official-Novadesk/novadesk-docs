---
title: addDropDown
description: Add a drop-down selector whose option list opens in its own window.
---

# ui.addDropDown()

Renders a bordered box showing the current choice and a chevron. Clicking it opens the option list as a **separate top-level window** — the same arrangement as the [color picker](/api/ui/ui-elements/add-color-picker) editor — where the user picks a row. The menu is always-on-top, follows the widget when it moves or resizes, flips above the box when there is no room below, and dismisses on an outside click or `Escape`.

```javascript
ui.addDropDown(options);
```

::: info
Also accepts all [General Element Options](/api/ui/ui-elements/general-options).
:::

#### Table of Contents
[[toc]]

## Quick Example

```javascript
ui.addDropDown({
  id: "quality",
  x: 16, y: 16,
  width: 180, height: 30,
  options: ["Low", "Balanced", "High"],
  selectedIndex: 1,
  onChange: (e) => {
    console.log("Quality:", e.data); // "Balanced"
  }
});
```

## Value Model

Selection is **index-based**. `selectedIndex` is the position in `options`, and `-1` means nothing is chosen — the box then shows `placeholder` dimmed. Each option carries a `label` (what the user reads) and a `value` (what `onChange` reports). Authoring an option as a plain string makes both fields equal.

Setting an index outside the list clamps it into `[-1, optionCount - 1]`; replacing `options` with a shorter list re-clamps the current selection, and clearing the list resets it to `-1`.

::: tip Event payload
Every callback receives an **event object**, not a bare string. The selected option's **value** arrives as a string in `e.data` (also mirrored in `e.value`), so convert with `Number(e.data)` when you need arithmetic:

```javascript
onChange: (e) => applyQuality(Number(e.data));
```
:::

## Options

### Choices

<PropertyBox name="options" type="array" defaultValue="[]">

The option list. Each entry is either a plain string (`label` and `value` become the same text) or an object `{ label, value }`. An object may use `text` in place of `label`; `value` falls back to the label when omitted. Entries that are neither a string nor an object are skipped. Passing an empty array clears the list.

```javascript
options: ["Small", "Medium", "Large"]

options: [
  { label: "Low",      value: "1"   },
  { label: "Balanced", value: "1.5" },
  { label: "High",     value: "2"   },
]
```

</PropertyBox>

<PropertyBox name="selectedIndex" type="number" defaultValue="-1">

Index of the initial selection. `-1` leaves the box empty so `placeholder` shows. Out-of-range values clamp.

```javascript
selectedIndex: 0
```

</PropertyBox>

<PropertyBox name="selectedValue" type="string">

Selects the first option whose `value` matches this string. Takes precedence over `selectedIndex` in the same call; a value that matches nothing leaves the selection untouched.

```javascript
selectedValue: "1.5"   // selects the "Balanced" row
```

</PropertyBox>

<PropertyBox name="placeholder" type="string" defaultValue='""'>

Text shown while nothing is selected, painted in `placeholderColor`.

```javascript
placeholder: "Choose a quality"
```

</PropertyBox>

### Box Styling

<PropertyBox name="backgroundColor" type="string" defaultValue='"rgb(45,45,54)"'>

Fill colour of the box. All colours accept hex (`#RRGGBB`), `rgb(r,g,b)` and `rgba(r,g,b,a)`.

```javascript
backgroundColor: "#2D2D36"
```

</PropertyBox>

<PropertyBox name="borderWidth" type="number" defaultValue="1">

Border thickness in pixels.

```javascript
borderWidth: 2
```

</PropertyBox>

<PropertyBox name="borderColor" type="string" defaultValue='"rgb(63,63,70)"'>

Idle border colour. See `hoverBorderColor` and `openBorderColor` for the other states.

```javascript
borderColor: "#3F3F46"
```

</PropertyBox>

<PropertyBox name="borderRadius" type="number" defaultValue="6">

Corner rounding radius in pixels.

```javascript
borderRadius: 8
```

</PropertyBox>

<PropertyBox name="opacity" type="number" defaultValue="1.0">

Box opacity from `0.0` (fully transparent) to `1.0` (fully opaque). Also accepted as `dropdownOpacity`.

```javascript
opacity: 0.9
```

</PropertyBox>

<PropertyBox name="paddingLeft" type="number" defaultValue="10">

Space between the left edge and the label.

```javascript
paddingLeft: 12
```

</PropertyBox>

<PropertyBox name="paddingRight" type="number" defaultValue="10">

Space reserved on the right for the chevron.

```javascript
paddingRight: 12
```

</PropertyBox>

### Chevron

<PropertyBox name="chevronColor" type="string" defaultValue='"rgb(200,200,208)"'>

Colour of the down-pointing V.

```javascript
chevronColor: "#C8C8D0"
```

</PropertyBox>

<PropertyBox name="chevronSize" type="number" defaultValue="6">

Half-width of the V in pixels.

```javascript
chevronSize: 7
```

</PropertyBox>

<PropertyBox name="chevronGap" type="number" defaultValue="10">

Gap between the label and the chevron.

```javascript
chevronGap: 8
```

</PropertyBox>

### Text

<PropertyBox name="fontFace" type="string" defaultValue='"Segoe UI"'>

Font family for the label and the popup rows.

```javascript
fontFace: "Consolas"
```

</PropertyBox>

<PropertyBox name="fontSize" type="number" defaultValue="12">

Font size in pixels.

```javascript
fontSize: 13
```

</PropertyBox>

<PropertyBox name="fontWeight" type="number" defaultValue="400">

Font weight (`400` regular, `600` semibold, `700` bold).

```javascript
fontWeight: 600
```

</PropertyBox>

<PropertyBox name="fontColor" type="string" defaultValue='"rgb(228,228,231)"'>

Label colour while an option is selected.

```javascript
fontColor: "#E4E4E7"
```

</PropertyBox>

<PropertyBox name="placeholderColor" type="string" defaultValue='"rgb(140,140,150)"'>

Colour of the placeholder text.

```javascript
placeholderColor: "#8C8C96"
```

</PropertyBox>

<PropertyBox name="maxDisplayLength" type="number" defaultValue="0">

Character cap for the label in the box, ellipsised when exceeded. `0` (default) imposes no character limit and relies on the natural fit-to-width trim. Popup rows are always trimmed to the menu width.

```javascript
maxDisplayLength: 20
```

</PropertyBox>

### Interaction States

<PropertyBox name="disabled" type="boolean" defaultValue="false">

When `true`, the box ignores mouse and keyboard input and renders with the dimmed disabled colours. Programmatic changes (`setDropDownIndex`, `setDropDownValue`) still work, and `openDropDown` refuses to open the menu.

```javascript
disabled: true
```

</PropertyBox>

<PropertyBox name="hoverBorderColor" type="string" defaultValue='"rgb(90,90,104)"'>

Border colour while the pointer is over the box.

```javascript
hoverBorderColor: "#5A5A68"
```

</PropertyBox>

<PropertyBox name="openBorderColor" type="string" defaultValue='"rgb(59,130,246)"'>

Border colour while the menu is open.

```javascript
openBorderColor: "#3B82F6"
```

</PropertyBox>

<PropertyBox name="disabledBackgroundColor" type="string" defaultValue='"rgb(40,40,48)"'>

Box fill while disabled.

```javascript
disabledBackgroundColor: "#282830"
```

</PropertyBox>

<PropertyBox name="disabledBorderColor" type="string" defaultValue='"rgb(60,60,68)"'>

Border while disabled.

```javascript
disabledBorderColor: "#3C3C44"
```

</PropertyBox>

<PropertyBox name="disabledTextColor" type="string" defaultValue='"rgb(115,115,125)"'>

Label while disabled.

```javascript
disabledTextColor: "#73737D"
```

</PropertyBox>

### Menu Styling

<PropertyBox name="popupBackground" type="string" defaultValue='"rgb(36,36,44)"'>

Menu background colour.

```javascript
popupBackground: "#24242C"
```

</PropertyBox>

<PropertyBox name="popupBorderColor" type="string" defaultValue='"rgb(63,63,70)"'>

Menu border colour.

```javascript
popupBorderColor: "#3F3F46"
```

</PropertyBox>

<PropertyBox name="popupHoverColor" type="string" defaultValue='"rgb(52,52,64)"'>

Row highlight behind the hovered option.

```javascript
popupHoverColor: "#343440"
```

</PropertyBox>

<PropertyBox name="popupSelectedColor" type="string" defaultValue='"rgb(59,130,246)"'>

Highlight behind the keyboard cursor, and the default tick colour on the selected row.

```javascript
popupSelectedColor: "#3B82F6"
```

</PropertyBox>

<PropertyBox name="popupTextColor" type="string" defaultValue='"rgb(228,228,231)"'>

Row text colour.

```javascript
popupTextColor: "#E4E4E7"
```

</PropertyBox>

<PropertyBox name="popupCheckColor" type="string" defaultValue='"rgb(59,130,246)"'>

Tick drawn beside the selected row.

```javascript
popupCheckColor: "#3B82F6"
```

</PropertyBox>

<PropertyBox name="popupItemHeight" type="number" defaultValue="28">

Height of one row in pixels.

```javascript
popupItemHeight: 30
```

</PropertyBox>

<PropertyBox name="popupMaxVisibleItems" type="number" defaultValue="8">

Rows shown before the menu scrolls. Longer lists get a wheel, a draggable thumb and scroll-into-view on keyboard navigation.

```javascript
popupMaxVisibleItems: 6
```

</PropertyBox>

<PropertyBox name="popupPadding" type="number" defaultValue="4">

Inner padding around the row list.

```javascript
popupPadding: 6
```

</PropertyBox>

### Callbacks

<PropertyBox name="onChange" type="function">

Fired when the selection changes — a row clicked in the menu, a keyboard step on the closed box, or a programmatic set through `setDropDownIndex` / `setDropDownValue` / `setElementProperties`. Re-applying the current selection stays silent. Receives the selected option's **value** string in `e.data`.

```javascript
onChange: (e) => console.log(e.data)   // "1.5"
```

</PropertyBox>

<PropertyBox name="onOpen" type="function">

Fired when the menu opens. Receives the value that was selected at that moment (an empty string when nothing was).

```javascript
onOpen: (e) => console.log("Opened on", e.data)
```

</PropertyBox>

<PropertyBox name="onClose" type="function">

Fired when the menu closes after a commit or a dismissal. Not fired when the close follows a cancel. Receives the current value.

```javascript
onClose: () => console.log("Menu closed")
```

</PropertyBox>

<PropertyBox name="onCancel" type="function">

Fired when the user presses `Escape` in the menu. The selection reverts to whatever it was before the menu opened, so `onChange` does not fire. Receives the restored value.

```javascript
onCancel: (e) => console.log("Cancelled, still", e.data)
```

</PropertyBox>

## Reading and Updating at Runtime

### Read the selection

```javascript
const index = ui.getDropDownIndex("quality");       // 1
const value = ui.getDropDownValue("quality");       // "Balanced"
const label = ui.getDropDownLabel("quality");       // "Balanced"
const count = ui.getDropDownOptionCount("quality"); // 3

// The same facts through the generic getter
ui.getElementProperty("quality", "selectedIndex");
ui.getElementProperty("quality", "selectedValue");
ui.getElementProperty("quality", "selectedLabel");
ui.getElementProperty("quality", "optionCount");
ui.getElementProperty("quality", "options"); // [{ label, value }, ...]
```

An unselected drop-down reads back as index `-1` with empty `selectedValue` / `selectedLabel` strings. Unknown element ids return `undefined` (or `false` from the setters) rather than throwing.

### Select programmatically

```javascript
// By index — out-of-range indexes clamp instead of failing
ui.setDropDownIndex("quality", 2);

// By value — returns false and changes nothing when no option matches
ui.setDropDownValue("quality", "2");

// A number argument is treated as an index
ui.setDropDownValue("quality", 2);
```

Both fire `onChange` only when the index actually moved.

### Replace the option list

```javascript
ui.setElementProperties("quality", {
  options: [
    { label: "Low",      value: "1"   },
    { label: "Ultra",    value: "4"   },
  ],
  selectedIndex: 1,
});
```

The new list is committed before `selectedIndex` / `selectedValue` resolve, so both can be written in one call. Shrinking the list re-clamps the selection; `options: []` clears it.

### Open and close the menu

```javascript
ui.openDropDown("quality");
ui.closeDropDown();                 // closes whichever menu is open
const open = ui.isDropDownOpen("quality");

// Same controls through properties
ui.setElementProperties("quality", { isOpen: true });
ui.setElementProperties("quality", { isOpen: false });
```

Opening needs a live window in the foreground, so scripted opens behave like a click: the menu takes focus and dismisses on the next outside click.

### Update styling at runtime

```javascript
ui.setElementProperties("quality", {
  backgroundColor: "#202028",
  borderColor: "#4A4A55",
  borderRadius: 10,
  popupMaxVisibleItems: 10,
});
```

::: warning
`getElementProperty` exposes the box border under the shared names `borderColor` / `borderWidth` / `borderRadius` / `opacity`, but the state colours keep their own names (`hoverBorderColor`, `openBorderColor`, `disabledBorderColor`). The menu's hover, selection, text and tick rows likewise stay unique: `popupHoverColor`, `popupSelectedColor`, `popupTextColor`, `popupCheckColor`.
:::

## Keyboard Behaviour

With the box focused (click it once, or tab-equivalent focus through `mouseEventCursor`):

| Key | Effect |
| --- | --- |
| `Up` / `Down` | Move the selection by one and fire `onChange` |
| `Home` / `End` | Jump to the first / last option |
| `PageUp` / `PageDown` | Move by five options |
| `Enter` / `Space` / `Alt+Down` | Open the menu |
| `Escape` | Clear the focus |

Inside the open menu the same keys move the highlighted row (`PageUp`/`PageDown` scroll a page at a time), `Enter` commits, `Escape` cancels, and typing a letter jumps to the next row whose label starts with it. Left/right arrows are deliberately left alone so a slider underneath keeps its keyboard control.

## Practical Examples

### Quality selector driving another element

```javascript
ui.addDropDown({
  id: "quality",
  x: 16, y: 16,
  width: 180, height: 30,
  options: [
    { label: "Low",      value: "0.5" },
    { label: "Balanced", value: "1"   },
    { label: "High",     value: "1.5" },
  ],
  selectedValue: "1",
  onChange: (e) => {
    const scale = Number(e.data);
    ui.setElementProperties("renderScale", { value: scale * 100 });
  }
});

ui.addSlider({
  id: "renderScale",
  x: 16, y: 54,
  width: 180,
  minValue: 50, maxValue: 150, value: 100,
});
```

### Language picker with a placeholder

```javascript
ui.addDropDown({
  id: "language",
  x: 16, y: 16,
  width: 200, height: 32,
  options: ["English", "Español", "Français", "日本語", "Português"],
  placeholder: "Select a language",
  borderRadius: 8,
  borderWidth: 1,
  borderColor: "#3F3F46",
  hoverBorderColor: "#5A5A68",
  openBorderColor: "#3B82F6",
  onChange: (e) {
    ui.setElementProperty("languageLabel", "text", e.data);
  },
});
```

### Long list with a scrollable menu

```javascript
const months = [
  "January", "February", "March", "April", "May", "June",
  "July", "August", "September", "October", "November", "December",
];

ui.addDropDown({
  id: "month",
  x: 16, y: 16,
  width: 160, height: 30,
  options: months.map((name, i) => ({ label: name, value: String(i + 1) })),
  popupMaxVisibleItems: 6,   // wheel, thumb drag and scroll-into-view kick in
  popupItemHeight: 26,
  onChange: (e) => console.log("Month", e.data),
});
```

### Logging every menu interaction

```javascript
ui.addDropDown({
  id: "logged",
  x: 16, y: 16,
  width: 180, height: 30,
  options: ["Alpha", "Beta", "Gamma"],
  selectedIndex: 0,
  onOpen:   (e) => console.log("open   ", e.data),
  onChange: (e) => console.log("change ", e.data),
  onClose:  (e) => console.log("close  ", e.data),
  onCancel: (e) => console.log("cancel ", e.data),
});
```

Clicking away dismisses the menu without firing `onChange` — only a committed pick changes the value.
