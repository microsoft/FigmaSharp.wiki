Spec version: **0.1.1**

**Note: This page explains what FigmaSharp does to turn your Figma document into usable code/views. This behaviour is best explained with examples, so for the purpose of this we'll use the Cocoa toolkit.**

<br/>

## Conversion

When converting layers, FigmaSharp generally will try to retain all positions, sizes, and constraints. On top of that there's a small set of keywords and syntax to modify and tweak this behaviour.

FigmaSharp can convert Figma documents directly into views, or generate code. Converting directly to views is straightforward: what you see is what you get. So in this article we'll talk mainly about what FigmaSharp does to generate useful code.

<br/>

### Components

Components will be converted into type classes that can be instantiated.

```
❖ MyComponent
    - rectangle
    - text
```

This Figma component will convert to the following class that can be instantiated by the developer:

```
public class MyComponent : NSView
{
    NSView rectangle;
    NSTextField text;
}
```

<br/>

### Naming layers

Giving layers a name does two things: it marks the converted layer to be `public`, and it makes sure that the object can be referenced by a name. Use valid [C# variable names](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/identifier-names).

```
🔷 "MyNamedView"
    - "myRectangle"
    - text
```

```
public class MyNamedView : NSView
{
    public NSView myRectangle;
    NSTextField text;
}
```

<br/>

### Keywords

* [`#`](#skipping-layers) or [`//`](#skipping-layers)
* [`!placeholder`](#placeholder-layers)
* [`!container`](#containers), [`!content`](#containers)
* [`!options`](#specifying-options), [`!a11y`](#specifying-options)
* [`!image`](#Images-and-icons), [`!icon`](#images-and-icons), [!`theme`](#images-and-icons)

<br/>

### Skipping layers

You can tell FigmaSharp to leave out certain layers or pages. "Comment out" a layer or page by starting its name with `//` or `#` as if it were a line of code. This is useful when you have an "Experiments" or "Drafts" page in your document. Example:

```
- // group
    - layer 
    - layer
```

Adding `!placeholder` will convert a container without its content. Because the empty container keeps its geometry and properties, this is useful for designers to reserve space for developers to place more complex views that can not be expressed in Figma itself. For example:

```
- group "MyNamedView" !placeholder
    - rectangle
    - text
```

<br/>

### Containers

Containers are objects that can hold other objects inside. In Figma, the standard containers are `groups` and `frames`. In FigmaSharp, some Figma `🔹 components` can also act as a container.

Here are some component based containers in the Cocoa toolkit:
```
🔹 Window
🔹 Sheet
🔹 Popover
```

Figma doesn't allow new objects to be placed inside instances of components. This is a problem if we want to design a window with content. So when FigmaSharp sees a container `⬦ instance` placed as the last item inside a group/frame, it will treat that group/frame as if it was the container component. Everything above the container instance will be treated as the container's content. For example:

```
- frame
    - layer
    - layer
    ⬦ Window
```

Sometimes you want to create your own component that can act like a container. Add `!container` to the component name:

```
- 🔹 MyContainer !container
    - layer
    - layer
```

When you work with multiple instances of containers (and you give them the same name), FigmaSharp treats the layers of these containers as different pieces of content and provides convenient methods to easily swap them out.

```
- frame
    - layer
    - layer
    ⬦ MyContainer "SharedContainer"
```

<br/>

### Specifying options
`!options` is a special group that components can have. Hiding/unhiding layers or renaming text layers in this group affect how this component is converted to native. Which options are available depends on the toolkit used.

For example in a Cocoa window, you can toggle the visibility of window buttons and whether it's resizable and enter text for the window title.

```
- ⬦ Window
    - !options
        - close   👁
        - min     👁
        - max     👁
        - title    
        - resize  👁
```

<br/>

### Images and icons

FigmaSharp will automatically download all image layers as resources according to the layer's Export settings. If no export settings are defined the **@1x** and **@2x** values are assumed.

You can also treat the content of a group as if it was an image resource by prefixing `!image`. In this case you also need to provide a name:

```
- !image "myImage"
    - !theme:"Light"
    - !theme:"Dark"
    - !theme:"LightHC"
    - !theme:"DarkHC"
```

The `!theme` keyword lets you define different images for the dark/light and high contrast ("HC") themes.


It's possible to provide an identifier or name to an image or icon known to exist on a system (for example the standard icon theme). In this case the NSComputer icon is looked up for the same dimensions of the placeholder image:

```
- !icon "NSComputer"
```

FigmaSharp will use the name of the layer as an ID to look up to correct icon resource. It is up to the toolkit converter to decide how to look up the image. For example in Cocoa it's done by looking up the icon with `NSImage.ImageNamed("NSComputer")`.