If your Figma document represents a User Interface design FigmaSharp provides converters to translate your UI into 
real controls.

## Converters

Converter | Component Library  | Version | Specification |
|:---|:----------|:--------|:--------------|
| Cocoa | [macOS Components](https://www.figma.com/file/QzEgq2772k2eeMF2sVNc3kEY/macOS-Components) | 0.1 | [Spec](Cocoa-Native-Controls) |
| WPF | [WPF Components]() | 0.1 | [Spec]() |

Components used from these libraries will be automatically translated to their native control.
*TODO: note about .fig file to import*

## Enable component libraries

In **Layers panel  →  Assets tab  →  📖 Team Library** enable the library you want to use.

<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/enable-library.png" width="511" /><br>

Now you can drag and drop components from the **Assets tab** into your document.

<img src="https://github.com/netonjm/FigmaSharp/blob/master/docs/wiki/img/library.png" width="426" /><br>

