If your Figma design represents a user interface, FigmaSharp provides converters to translate your UI into 
real native controls. You can take advantage of this feature simply by using one of our standardised component libraries.

## Component libraries 

| Toolkit | Library  | Version | Download | Specification |
|:--------|:---------|:--------|:---------|:--------------|
| Cocoa | [macOS Components](https://www.figma.com/file/QzEgq2772k2eeMF2sVNc3kEY/macOS-Components) | 0.1 | [⬇ Download]() | [Spec](Cocoa-Native-Controls) |
| WPF   | [WPF Components]() | 0.1 | [⬇ Download]() | [Spec]() |

When you use the components from these libraries, FigmaSharp will automatically translate them to their native control equivalent (it will try to find the same version as its release). Follow the **Spec** links to read about the specific components and implementation details for each toolkit.


## Enabling a component library

*TODO: note about .fig file to import*

In **Layers panel  →  Assets tab  →  📖 Team Library** enable the library you want to use.

<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/enable-library.png" width="511" /><br>

### Components

Now you can drag and drop components from the **Assets tab** into your document:
<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/library.png" width="426" /><br>


## Styles

The component libraries also contain sets of commonly used font and colour styles. It's recommended to use these as much as possible to benefit from automatic theming and accessibility features.

<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/styles.png" width="511" /><br>