Spec version: **0.1.1**

**Make sure to read [Keywords and Syntax](Keywords-and-Syntax) first to get a basic understanding about how FigmaSharp renders views. This page will build on top of that.**

<br/>

## Containers

Cocoa has these special kinds of container views:

```
🔹 Window
🔹 Panel
🔹 Sheet
🔹 Popover
🔹 TabView
🔹 Box
```

## Controls

```
🔹 Button
🔹 PopUpButton
🔹 PullDownButton
🔹 RadioButton
🔹 CheckBox
🔹 Switch
```
```
🔹 TextField
🔹 SearchField
🔹 ComboBox
🔹 Stepper
```
```
🔹 ProgressIndicator/Bar
🔹 ProgressIndicator/Bar/Indeterminate
🔹 ProgressIndicator/Circular
🔹 ProgressIndicator/Circular/Indeterminate
```
```
🔹 Slider/Horizontal
🔹 Slider/Vertical
🔹 Slider/Circular
```
```
🔹 TableView
🔹 ColorWell
```

<br/>

## Windows

A `Properties` group inside a component shows customization options that can be set or toggled. Hide/show layers to disable/enable these properties an example for a `🔹 Window`:

```
⬦ Window
    - Properties
        👁 close
        👁 min
        👁 max
        🏷 title
        👁 modal
        👁 resizable
        👁 centered
        👁 transparent
```

<br/>

### Alert

An `Alert` is a very common composition of controls.

```
|
+---+ Alert
|   |---- image "Icon"
|   |---- text "Message"
|   |---- text "Information"
|   |---+ "Accessories"
|   |---  ⬦ Checkbox "Suppression"
|   |---+ "Response Buttons"
|   |   |-  ⬦ Button
|   |   |-  ⬦ Button
|   |---  ⬦ Window
|
```

This is convenience group that gets translated into an [`Alert`](https://developer.apple.com/design/human-interface-guidelines/macos/windows-and-views/alerts/) with all its properties. Use `"Accessories"` to add your custom controls.

<br/>

### Popover

`🔹 Popover` has different component variations depending on the orientation of the balloon. Use the one you want depending on which side of the balloon you'd like to be anchored.

<br/>

## Controls

Some controls have `Small` and `Large` variations. These work exactly the same as their standard counterparts.

<br/>

### Buttons

```
🔹 Button
```

```
🔹 Pop Up Button
🔹 Pull Down Button
```

```
🔹 Checkbox
🔹 Radio
```

`🔹 Checkbox` and `🔹 Radio` have `👁 On` / `👁 Off` groups inside to set its default state.

`🔹 Radio` components placed in the same group modify the same option.

<br/>

### Fields

```
🔹 Textfield
🔹 Multiline Textfield
🔹 Combo Box
```

The `🏷 Placeholder` layer contains the placeholder text shown when no text is in the field.

<br/>

### Tables

```
🔹 Table
```

<br/>

### Indicators

```
🔹 Progress Bar
🔹 Progress Spinner
```

`🔹 Progress Bar` has a `👁 Indeterminate` layer to reflect that state.

<br/>

## Styles

### Fonts

```
🏷 Interactive Label/Standard
🏷 Interactive Label/Small
🏷 Interactive Label/Large
🏷 Non-interactive Label/Standard
🏷 Non-interactive Label/Small
```

<br/>

### Colours

Every colour you pick from the colour styles will be converted to a named colour value on macOS. For example, `Text/Label Secondary` is turned into `NSColor.NSSecondaryLabelColor`, and `System/Green` becomes `NSColor.SystemGreen`.

<br/>

## Text decoration and links

```
- label 1:https://www.microsoft.com/ 2:https://www.figma.com/
```

FigmaSharp will automatically replace underlined text with clickable links.
