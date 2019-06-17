https://www.figma.com/file/QzEgq2772k2eeMF2sVNc3kEY/macOS-Components
Unless dark theme components are explicitly used, the light theme will be assumed.
FigmaSharp will retain constraints, sizing, and positions.

# Windows and Dialogs

```
🔹 Window
🔹 Dialog
🔹 Popover
```

These are the fundamental container controls that can hold other controls. Since Figma doesn't allow for other controls to be placed inside instances, FigmaSharp will look for any of these components to be placed last in a group or frame. In that case anything above it will be treated as the contents. Like so:

```
- MyDesign
    - Content
    - More content
    🔹 Window
```

```
🔹 Window
    - Properties
        👁 close
        👁 min
        👁 max
        - title
        👁 modal
        👁 resizable
        👁 centered
        👁 transparent
```



`🔹 Popover` has different component variations depending on the orientation of the balloon. Use the one you want depending on which side of the balloon you'd like to be anchored.


# System Controls

Some controls have `Small` and `Large` variations. These work exactly the same as their standard counterparts.

## Buttons

```
🔹 Button
```

## Selections

```
🔹 Pop Up Button
🔹 Pull Down Button
🔹 Combo Box
```

```
🔹 Checkbox
🔹 Radio
```

`🔹 Checkbox` and `🔹 Radio` have `👁 On` / `👁 Off` groups inside to set its default state.

`🔹 Radio` components placed in the same group will be treated as a group.


## Text entries

```
🔹 Textfield
🔹 Multiline Textfield
```

## Progress indicators

```
🔹 Progress Bar
🔹 Progress Spinner
```

`🔹 Progress Bar` has a `👁 Indeterminate` layer to reflect that state.