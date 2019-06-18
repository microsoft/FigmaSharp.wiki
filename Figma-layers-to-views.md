
FigmaSharp uses a simple layer spec to turn Figma layers into real life working native controls (as code, UI files, or in memory). 

FigmaSharp will retain constraints, sizing, and positions.
Text objects are converted to labels (see Text Decoration and Links).


# Types of containers
Anything inside a Figma **group** or **frame** will be contained in its own view.


As much as possible, FigmaSharp uses and infers properties from layers as they are Figma (like styles, sizes, constraints). There are also extra properties you can set within the layer names.

A view can be left empty or its contents ignored. It is a way for designers to reserve space for developers to place whatever they want in code.

```
- view (ignore)
    label
```

```
- view "MyView"
    label
```

This names a view `MyView` so it can be referred from code by that name. This can be handy to make sure designers and developers are talking about the same thing.


```
- view scroll-xy
    button
    label
```

This creates a view that will show scrollbars when it overflows vertically or horizontally (shortcut for `scroll-x|scroll-y`).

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

# Text decoration and links

```
- label 1:https://www.microsoft.com/ 2:https://www.figma.com/
```

FigmaSharp will automatically replace underlined text with clickable links.

# Colours

FigmaSharp prefers named colours as much as possible. Use the system colour style library if you can, so your design always looks right in light, dark and high contrast modes. 


# Images

FigmaSharp will use the name of image layers as an ID to look up to correct image resource when running as native UI.


# Fonts

// TODO

# Accessibility

// TODO

# Localisation

// TODO

# Decorations

```
>
```

# Composite controls

// TODO. stuff only available in VSmac etc.