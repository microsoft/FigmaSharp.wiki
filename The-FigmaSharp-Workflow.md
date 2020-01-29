# The design phase

Create a new Figma document and choose the [component library](Component-libraries) for the UI toolkit you want to use by going to **Layers panel → Assets tab → 📖 Team Library**. It's important to stick to the same version number of the library for now, so ignore any updates.

The libraries contain all the components that can be automatically translated to native UI controls by FigmaSharp. They also contain sets of commonly used font and colour styles. It's recommended to use these as much as possible to benefit from automatic theming and accessibility features.

It sounds obvious, but keep your documents tidy. Make sure the top level of each page consists solely of groups or frames and avoid any loose objects. If you need a place to experiment, create a separate page and prefix its name with `#` so FigmaSharp knows to ignore it.

Now it's time to start designing. Get familiar with FigmaSharp's basic [keywords and syntax](Keywords-and-syntax). There may also be some specific keywords for the UI toolkit ([Cocoa](Cocoa-Native-Controls) | [WPF]()) that you're using.


## As a designer, how do I…
* [convert Figma layers into native controls?](Figma-layers-to-native-controls)
  * […using Cocoa?]()

Download the FigmaSharpApp from the [Releases](https://github.com/netonjm/FigmaSharp/releases) page. Enter the Figma URL and Personal Access Token and see your design come alive. Make sure everything everything works how you like it. Resize windows to make sure all layout constraints work properly. If you need to make some changes in Figma, just press the Refresh button to see the updates instantly.

Once you're happy you should save a titled version in Figma's version history. In the Figma app, go to **File → Save to Version History** and enter a name.

Now you can hand over the Figma URL as well as the version title to the frontend developer (don't forget to give them access!).


# The implementation phase

## As a developer, how do I…
* [use a Figma document in my .NET project?](use-a-Figma-document-in-my-.NET-project?)
* [reference and find objects in a Figma document?](Reference-Figma-objects)
* [preview a Figma view?](Preview-Figma-document)

## As a contributor, how do I…
* [implement a component library for a toolkit?](Implement-component-library)
* [implement a view/control converter for a toolkit?](Implement-toolkit-converter)

# The iteration phase

In this phase the designer and developer need to work closely together.

- design updates
- library updates
- keep IDs
- keep variable names

- Keep marking important milestones in the Figma version history so the developer can work from a stable base. It's fine to keep working in the same Figma file during the iteration phase, but when your software product makes a release it's a good idea to duplicate and archive the Figma document (name it properly) so it can always be reproduced.

## Useful links

* [README](https://github.com/netonjm/FigmaSharp/blob/master/README.md)
* [API Documentation](https://netonjm.github.io/FigmaSharp/api/)
* [Figma Help: Using Instances of Components](https://help.figma.com/article/306-using-instances)
* [Figma Help: Applying Styles](https://help.figma.com/article/188-styles-applying-styles)