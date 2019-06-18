*This page explains shared behavior of FigmaSharp converters.*

When converting layers to views, FigmaSharp…

1. will retain all positions, sizes, and constraints
1. will turn groups and frames into container views
1. will turn text objects into labels
1. will turn images into image views


## Keywords and syntax

You can tell FigmaSharp to ignore certain layers or groups. Add the `!ignore` keyword like this:

```
|
+---+ view !ignore
|   |- rectangle
|   |- text
|
```

This will convert to a container view without content. This is useful for designers to reserve space for developers to place more complex views, because the empty container view will still have a size, position, and constraints. You can also give it a name:

```
|
+---+ view !empty "MyView"
|   |- rectangle
|   |- text
|
```

This names a view "MyView" so it can be referenced from code by that name. This can be handy to make sure designers and developers are always talking about the same thing.


### Scrolling

```
- view scroll-xy
    - rectangle
    - text
```

This creates a view that will show scrollbars when it overflows vertically or horizontally (shortcut for `scroll-x|scroll-y`).



### Images

FigmaSharp will use the name of image layers as an ID to look up to correct image resource when running as native UI.

```
- img alt:"This is an alternative text or tooltip!"
```

The alt property can be used on most controls to set the tooltip on hover.


## Custom drawing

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

## Styles

### Fonts

### Colours

FigmaSharp prefers named colours as much as possible. Use the system colour style library if you can, so your design always looks right in light, dark and high contrast modes. 


## Images
