---
title: addComboBox
description: Add an editable or selectable combo box combining text input with a drop-down option list.
---

# ui.addComboBox()

Creates a combo box that combines a text input field with a drop-down list of choices. Users can either type directly into the field or click the chevron button to pick from a floating option list. When `editable` is set to `false`, it behaves like a strict list-only selector.

```javascript
ui.addComboBox(options);
```

::: info
Also accepts all [General Element Options](/api/ui/ui-elements/general-options).
:::

#### Table of Contents
[[toc]]

## Quick Example

```javascript
ui.addComboBox({
  id: "fruit",
  x: 16, y: 16,
  width: 240, height: 32,
  placeholder: "Type or choose a fruit...",
  options: [
    { label: "Apple", value: "apple" },
    { label: "Banana", value: "banana" },
    { label: "Cherry", value: "cherry" }
  ],
  value: "apple",
  editable: true,
  filterOnType: true,
  onChange: (val) => {
    console.log("Committed value:", val);
  },
  onSelect: (val) => {
    console.log("Picked from list:", val);
  }
});
```

## Options

### Choices & Value

<PropertyBox name="options" type="array" defaultValue="[]">

List of choices shown in the popup. Each entry can be a plain string (used as both `label` and `value`) or an object `{ label, value }` (`text` is also accepted instead of `label`, and `value` falls back to `label` if omitted).

```javascript
options: ["Light", "Dark", "System"]

options: [
  { label: "Small", value: "sm" },
  { label: "Medium", value: "md" },
  { label: "Large", value: "lg" }
]
```

</PropertyBox>

<PropertyBox name="value" type="string">

Initial value. If it matches an option's `value`, that option is selected and its label is shown; otherwise it is placed directly into the text field.

```javascript
value: "md"
```

</PropertyBox>

<PropertyBox name="text" type="string" defaultValue='""'>

Initial text shown in the input field when `value` is not set.

```javascript
text: "Custom input"
```

</PropertyBox>

<PropertyBox name="selectedIndex" type="number" defaultValue="-1">

Initial selected option index (0-based). `-1` leaves no option selected so `placeholder` is shown. Ignored if `value` is provided.

```javascript
selectedIndex: 0
```

</PropertyBox>

<PropertyBox name="placeholder" type="string" defaultValue='""'>

Hint text displayed when the field is empty.

```javascript
placeholder: "Search or select..."
```

</PropertyBox>

### Behavior Flags

<PropertyBox name="editable" type="boolean" defaultValue="true">

When `true`, users can type freely into the box. Set to `false` to block typing and open the list whenever the box is clicked.

```javascript
editable: false
```

</PropertyBox>

<PropertyBox name="showChevron" type="boolean" defaultValue="true">

Shows or hides the drop-down chevron button on the side of the box.

```javascript
showChevron: true
```

</PropertyBox>

<PropertyBox name="openOnType" type="boolean" defaultValue="false">

Automatically opens the option list as soon as the user begins typing.

```javascript
openOnType: true
```

</PropertyBox>

<PropertyBox name="filterOnType" type="boolean" defaultValue="false">

Filters the popup list in real time to match what the user has typed.

```javascript
filterOnType: true
```

</PropertyBox>

<PropertyBox name="autoComplete" type="boolean" defaultValue="false">

Suggests the closest matching option while typing.

```javascript
autoComplete: true
```

</PropertyBox>

<PropertyBox name="disabled" type="boolean" defaultValue="false">

Disables user input and draws the control with its disabled colors.

```javascript
disabled: true
```

</PropertyBox>

<PropertyBox name="rightToLeft" type="boolean" defaultValue="false">

Mirrors the layout so the chevron appears on the left side and text aligns right-to-left.

```javascript
rightToLeft: true
```

</PropertyBox>

### Box & Chevron Styling

<PropertyBox name="backgroundColor" type="string" defaultValue='"rgb(45,45,54)"'>

Fill color of the combo box. Supports hex (`#RRGGBB`), `rgb()`, and `rgba()`.

</PropertyBox>

<PropertyBox name="borderWidth" type="number" defaultValue="1">

Border thickness in pixels.

</PropertyBox>

<PropertyBox name="borderColor" type="string" defaultValue='"rgb(63,63,70)"'>

Default border color.

</PropertyBox>

<PropertyBox name="borderRadius" type="number" defaultValue="6">

Corner radius in pixels.

</PropertyBox>

<PropertyBox name="paddingLeft" type="number" defaultValue="10">

Left inner padding in pixels.

</PropertyBox>

<PropertyBox name="paddingRight" type="number" defaultValue="6">

Right inner padding in pixels.

</PropertyBox>

<PropertyBox name="chevronColor" type="string" defaultValue='"rgb(200,200,208)"'>

Chevron arrow color.

</PropertyBox>

<PropertyBox name="chevronHoverColor" type="string" defaultValue='"rgb(255,255,255)"'>

Chevron color when the pointer hovers over the chevron button.

</PropertyBox>

<PropertyBox name="chevronSize" type="number" defaultValue="5">

Chevron arrow size in pixels.

</PropertyBox>

<PropertyBox name="chevronAreaWidth" type="number" defaultValue="26">

Clickable width of the chevron button area in pixels.

</PropertyBox>

<PropertyBox name="chevronGap" type="number" defaultValue="4">

Spacing between the text area and the chevron button in pixels.

</PropertyBox>

### Typography

<PropertyBox name="fontFace" type="string" defaultValue='"Segoe UI"'>

Font family used for both the input text and the popup list.

</PropertyBox>

<PropertyBox name="fontSize" type="number" defaultValue="13">

Font size in points.

</PropertyBox>

<PropertyBox name="fontWeight" type="number" defaultValue="400">

Font weight from `100` to `900`.

</PropertyBox>

<PropertyBox name="fontColor" type="string" defaultValue='"rgb(228,228,231)"'>

Input text color.

</PropertyBox>

<PropertyBox name="placeholderColor" type="string" defaultValue='"rgb(140,140,150)"'>

Placeholder text color.

</PropertyBox>

### Interaction States

<PropertyBox name="hoverBorderColor" type="string" defaultValue='"rgb(90,90,104)"'>

Border color while hovered.

</PropertyBox>

<PropertyBox name="openBorderColor" type="string" defaultValue='"rgb(59,130,246)"'>

Border color while the popup list is open.

</PropertyBox>

<PropertyBox name="borderFocusColor" type="string" defaultValue='"rgb(59,130,246)"'>

Border color while the text field has keyboard focus.

</PropertyBox>

<PropertyBox name="disabledBackgroundColor" type="string" defaultValue='"rgb(40,40,48)"'>

Background color when `disabled` is `true`.

</PropertyBox>

<PropertyBox name="disabledBorderColor" type="string" defaultValue='"rgb(60,60,68)"'>

Border color when `disabled` is `true`.

</PropertyBox>

<PropertyBox name="disabledTextColor" type="string" defaultValue='"rgb(115,115,125)"'>

Text color when `disabled` is `true`.

</PropertyBox>

### Popup List Styling

<PropertyBox name="popupBackground" type="string" defaultValue='"rgb(36,36,44)"'>

Background color of the floating option list.

</PropertyBox>

<PropertyBox name="popupBorderColor" type="string" defaultValue='"rgb(63,63,70)"'>

Border color of the popup window.

</PropertyBox>

<PropertyBox name="popupHoverColor" type="string" defaultValue='"rgb(52,52,64)"'>

Row highlight color under the mouse pointer.

</PropertyBox>

<PropertyBox name="popupSelectedColor" type="string" defaultValue='"rgb(59,130,246)"'>

Accent color for the currently selected row.

</PropertyBox>

<PropertyBox name="popupTextColor" type="string" defaultValue='"rgb(228,228,231)"'>

Text color for rows in the popup list.

</PropertyBox>

<PropertyBox name="popupItemHeight" type="number" defaultValue="28">

Height of each option row in pixels.

</PropertyBox>

<PropertyBox name="popupMaxVisibleItems" type="number" defaultValue="8">

Maximum number of rows shown before the popup scrolls.

</PropertyBox>

<PropertyBox name="popupPadding" type="number" defaultValue="4">

Inner padding around the popup list in pixels.

</PropertyBox>

<PropertyBox name="popupMinWidth" type="number" defaultValue="0">

Minimum width of the popup window in pixels. `0` matches the combo box width.

</PropertyBox>

### Callbacks

<PropertyBox name="onChange" type="function">

Fired when the value changes or is committed. Receives the selected/committed value string.

</PropertyBox>

<PropertyBox name="onSelect" type="function">

Fired when the user picks an item from the popup list. Receives the selected option's `value`.

</PropertyBox>

<PropertyBox name="onTextChange" type="function">

Fired on every text edit while typing or via `ui.setComboBoxText()`. Receives the current text string.

</PropertyBox>

<PropertyBox name="onEnter" type="function">

Fired when the user presses `Enter` inside the text field.

</PropertyBox>

<PropertyBox name="onOpen" type="function">

Fired when the popup list opens.

</PropertyBox>

<PropertyBox name="onClose" type="function">

Fired when the popup list closes.

</PropertyBox>

## Reading and Updating at Runtime

### Dedicated helper methods

```javascript
// Select by index or value
ui.setComboBoxIndex("fruit", 1);
ui.setComboBoxValue("fruit", "cherry");

// Read current selection
const idx = ui.getComboBoxIndex("fruit");
const val = ui.getComboBoxValue("fruit");

// Read or update raw text directly
ui.setComboBoxText("fruit", "Mango");
const text = ui.getComboBoxText("fruit");

// Control the popup list
ui.openComboBox("fruit");
const open = ui.isComboBoxOpen("fruit");
ui.closeComboBox();
```

### Via general element methods

You can also read properties with `ui.getElementProperty(id, prop)`:
`selectedIndex`, `selectedValue` (or `value`), `selectedLabel`, `text`, `optionCount`, `options`, `placeholder`, `editable`, `showChevron`, `openOnType`, `filterOnType`, `autoComplete`, `disabled`, `isOpen`, `focused`.

To update options or styling at runtime, use `ui.setElementProperties("fruit", { options: [...], disabled: false })`.
