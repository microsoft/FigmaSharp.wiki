*Make sure to read [how to turn Figma layers into views]() first to get a basic understanding about how FigmaSharp renders views. This page will build on top of that.*

| Document  | Version | Specification |
|:----------|:--------|:--------------|
| [FigmaSharp macOS Components](https://www.figma.com/file/QzEgq2772k2eeMF2sVNc3kEY/macOS-Components) | 0.1 | [Spec]() |

Components from the [macOS components]() document will be automatically translated to their native control. You can import this document to your organisation by adding [this .fig file]().

Enable the library in your document to use its components by going to the **Layers panel  →  Assets tab  →  📖 Team Library**:

<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/enable-library.png" width="511" /><br>
<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/library.png" width="426" /><br>

Now you can drag and drop components from the **Assets tab** into your document.


## Windows, Dialogs and Views

Cocoa has these special kinds of container views:

```
🔹 Window
🔹 Dialog
🔹 Popover
```

Figma doesn't allow other controls to be placed inside instances of components, so FigmaSharp will look for any of these components to be placed last in a group or frame. In that case anything above it will be treated as the contents. Like so:

```
- MyDesign
    - Layer 1
    - Layer 2
    🔹 Window
```

A `Properties` group inside a component shows customization options that can be set or toggled. Hide/show layers to disable/enable these properties an example for a `🔹 Window`:

```
🔹 Window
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

`🔹 Popover` has different component variations depending on the orientation of the balloon. Use the one you want depending on which side of the balloon you'd like to be anchored.


## Controls

Some controls have `Small` and `Large` variations. These work exactly the same as their standard counterparts.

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

`🔹 Radio` components placed in the same group will be treated as a group.


### Fields

```
🔹 Textfield
🔹 Multiline Textfield
🔹 Combo Box
```

### Indicators

```
🔹 Progress Bar
🔹 Progress Spinner
```

`🔹 Progress Bar` has a `👁 Indeterminate` layer to reflect that state.

## Styles

### Fonts

### Colours
For example, `SecondaryLabel` is turned into `NSColor.NSSecondaryLabelColor`, and `Green` becomes `NSColor.SystemGreen`.

## Text decoration and links

```
- label 1:https://www.microsoft.com/ 2:https://www.figma.com/
```

FigmaSharp will automatically replace underlined text with clickable links.