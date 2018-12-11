
FigmaSharp uses a simple layer spec to turn Figma layers into real life working native controls (as code, UI files, or in memory). 

# Types of controls

```
button
textfield
checkbox
radio
popupbutton
spinner
progressbar
separator-h
separator-y
```

# Types of containers

```
view
window
dialog
sheet
popover
```

As much as possible, FigmaSharp uses and infers properties from layers as they are Figma. There are also extra properties you can set within the layer names.


```
- view scroll-x scroll-y
    button
    label
```

This creates a view that will show scrollbars when it overflows vertically or horizontally.

```
- window close|min|max|resize
    button
    label
```

This creates a window with desired window buttons.

```
- img alt:"This is an alternative text or tooltip!"
```

The alt property can be used on most controls to set the tooltip on hover.


# Custom drawing

FigmaSharp can also draw custom controls. This is specially handy when you'd like to create a custom button.
Let's create an example "Skip" button.

```
- skip button
    - state:normal
        label
        bg
    - state:hover
        label
        bg
    - state:active
        label
        bg
```

# Text decoration

```
- label 0:https://www.microsoft.com/ 1:https://www.figma.com/
```

FigmaSharp will automatically replace underlined text with clickable links.

# Colours

FigmaSharp prefers named colours as much as possible. Use the system colour style library if you can, so your design always looks right in light, dark and high contrast modes. 

For example, `SecondaryLabel` is turned into `NSColor.NSSecondaryLabelColor`, and `Green` becomes `NSColor.SystemGreen`.


# Fonts

// TODO

# Accessibility

// TODO

# Localisation

// TODO



