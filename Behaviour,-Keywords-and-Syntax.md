**This page explains what FigmaSharp does to turn your Figma document into usable code/views. This behavior is best explained with examples, so for the purpose of this we'll use the Cocoa toolkit.**

**Spec version: 0.1**

## Behaviour

When converting layers to views, FigmaSharp will…

1. retain all positions, sizes, and constraints
1. convert text objects into labels
1. convert images into image views
1. convert components into type classes


### Components

Components will be converted into type classes that can be instantiated.


### Containers

Containers are objects that can hold other objects inside. In Figma, the standard containers are `groups` and `frames`. In FigmaSharp, some Figma `components` can also act as a container.


Here are some component based containers in the Cocoa toolkit:
```
🔹 Window
🔹 Sheet
🔹 Popover
```

Figma doesn't allow new objects to be placed inside instances of components. This is a problem if we want to design a window with content. So when FigmaSharp sees any of these container instance placed as the last item inside a group/frame, it will treat that group/frame as if it was the container component. Everything above the container instance will be treated as the container's content. For example:

```
- frame
    - layer
    - layer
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

## States

You'll find some components have groups inside them representing different states of a control. Hide all except the one you want the control to represent. For example, here's how to show a button in the Default state:

```
TODO
```


## Ignoring layers

You can tell FigmaSharp to leave out certain layers, groups, or pages. Comment out the layer by starting its name with `//` or `#` as if it were a line of code. This is useful when you have an "Experiments" or "Drafts" page in your document.

```
|
+---+ # group
|   |- // rectangle
|   |- text
|
```

```
|
+---+ group !ignore
|   |- rectangle
|   |- text
|
```

Appending `!ignore` will convert a container view without its content. This is useful for designers to reserve space for developers to place more complex views, because the empty container view will still have a size, position, and constraints.


## Variables

You can also give layers a name:

```
|
+---+ group !ignore "MyView"
|   |- rectangle
|   |- text
|
```

This names a view "MyView" so it can be referenced from code by that name. This can be handy to make sure designers and developers are always talking about the same thing.

When multiple groups have the same name FigmaSharp will assume that they are the same view with content that can be swapped out between them.


## Text

Position where you'd like text to be truncated with `…` if it gets too long (start, end, or middle):

```
|
|- text …start
|- text …end
|- text …middle
|
```

# Tooltips

The alt property can be used on most controls to set the tooltip on hover.

```
- img alt:"This is an alternative text or tooltip!"
```






FigmaSharp will automatically replace underlined text with clickable links.





## Scrolling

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

## Images

FigmaSharp will automatically download all images as resources. You can also treat the content of a group as if it was an image resource by prefixing `!image`.


It's possible to provide an identifier or name to an image or icon known to exist on a system (for example the standard icon theme). In this case the NSComputer icon is looked up for the same dimensions of the placeholder image:

```
|
|- image
|- image id:NSComputer
|
```

FigmaSharp will use the name of image layers as an ID to look up to correct image resource when running as native UI. It is up to the converter to decide how to look up the image.


## Accessibility

```
+---+ group !a11y-group a11y-label:"Play" a11y-help:"Here's what this does"
|   |- rectangle
|   |- text
|
```

Visual users often know that sets of controls go together due to their proximity on screen. However, you must explicitly define these relationships before accessibility clients can use them as well. For example, a view could adopt the `a11y-group` keyword, indicating that its contents should be treated as a group of controls. 

The `a11y-label` and `a11y-help` keywords can be used on most views to provide more information. These can later be used as tooltips or accessibility descriptions depending on the converter.

Every element that the user can interact with must have a meaningful value set for its `a11y-label` property. Ideally, this label is a single word that briefly describes the control. Add, Play, Delete, Search, Favorites, and Volume all make ideal labels.

Essentially, the `a11y-help` text acts like a tool tip. Use help text only when the results are not obvious from the control’s label. Just like the label, strive to make the help text as short as possible. Start with a capital letter. Begin with a verb and omit the subject. For example, use “Plays the song” not “This button plays the song.” Also, do not include a description of the action, gesture, view or control. Finally, always localize your help text.



TODO 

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