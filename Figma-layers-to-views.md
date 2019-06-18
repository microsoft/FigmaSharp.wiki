*This page explains common behavior of all FigmaSharp converters.*

When converting layers to views, FigmaSharp will…

1. retain all positions, sizes, and constraints
1. convert groups and frames into container views
1. convert text objects into labels
1. convert images into image views


## Keywords and syntax

You can tell FigmaSharp to ignore certain layers or groups. Add the `!ignore` keyword like this:

```
|
+---+ group !ignore
|   |- rectangle
|   |- text
|
```

This will convert to a container view without content. This is useful for designers to reserve space for developers to place more complex views, because the empty container view will still have a size, position, and constraints. You can also give it a name:

```
|
+---+ group !empty "MyView"
|   |- rectangle
|   |- text
|
```

This names a view "MyView" so it can be referenced from code by that name. This can be handy to make sure designers and developers are always talking about the same thing.


### Scrolling

By default view don't scroll. Here's how to create a views with different scroll directions enabled:

```
|
+---+ group !scroll-x
|   |- rectangle
|   |- text
|
+---+ group !scroll-y
|   |- rectangle
|   |- text
|
+---+ group !scroll-xy
|   |- rectangle
|   |- text
|
```


### Images

FigmaSharp will use the name of image layers as an ID to look up to correct image resource when running as native UI. It is up to the converter to decide how to look up the image.

```
| 
+- image "MyImage" desc:"This is an alternative text or tooltip"
|
```

The `desc` keyword can be used on most views to provide more information. These can later be used as tooltips or accessibility descriptions depending on the converter.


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