# The FigmaSharp Workflow

> FigmaSharp – Create apps with Figma

To work with documents from [figma.com](https://www.figma.com/) you'll need to generate a **Personal Access Token**. Sign in to Figma and in the main menu, go to **Help and Account  →  Account Settings** and select **Create new token**. This will be your only chance to copy the token, so make sure you keep a copy in a secure place.

## The design phase

In **Figma**, create a new document and choose the [component library](Component-libraries) for the UI toolkit you want to use by going to **Layers panel → Assets tab → 📖 Team Library**. It's important to stick to the same version number of the library for now, so ignore any updates.

The libraries contain all the [components](https://help.figma.com/article/306-using-instances) that can be automatically translated to native UI controls by FigmaSharp. They also contain sets of commonly used font and colour [styles](https://help.figma.com/article/188-styles-applying-styles). It's recommended to use these as much as possible to benefit from automatic theming and accessibility features.

It sounds obvious, but keep your documents tidy. Make sure the top level of each page consists solely of groups or frames and avoid any loose objects. If you need a place to experiment, create a separate page and prefix its name with `#` so FigmaSharp knows to ignore it.

Now it's time to start designing. Get familiar with FigmaSharp's common [keywords and syntax](Keywords-and-syntax). There may also be some specific keywords and behaviours for the UI toolkit ([Cocoa](Cocoa-Native-Controls), [WPF]()) that you're using.

When you're ready, [download the FigmaSharpApp](https://github.com/netonjm/FigmaSharp/releases) for your OS. Open the app and enter the **Figma URL** and **Personal Access Token** and see your design come alive. Make sure everything everything works how you like it. Resize windows to make sure all layout constraints work properly. If you need to make some changes in Figma, just press the Refresh button to see the updates instantly.

Once you're happy you should save a titled version in Figma's version history so the frontend developer has a stable base to work from. In the **Figma** app, go to **File → Save to Version History** and enter a name.

Now you can hand over the **Figma URL** as well as the **version name** to the frontend developer (if that's not you, don't forget to give them access using the **Share** button).


## The implementation phase

These steps can be done with any editor, but there's a Visual Studio extension that automates the process.

Install [Visual Studio](https://visualstudio.microsoft.com/) and the [FigmaSharp extension](https://github.com/netonjm/FigmaSharp/releases) for your OS.

Go to **Visual Studio → Preferences → Projects → Figma** and enter your **Personal Access Token**. Now you're all set to add Figma documents to your project.

Create a new project or open an existing one. Go to **Project → Bundle Figma Document…** and enter the **Figma URL** and **version name** that you received from your designer. Press **Bundle**.

the Figma document will be bundled. UI files generated
Two files are added to the project, HelloXamlPage.xaml and the code-behind file HelloXamlPage.xaml.cs.
you'll see .designer files like most other ui projects These share the same partial class.
The `.designer.cs` file holds all generated UI, and the `.cs` file hooks up your UI logic.

- Start hooking up the UI using the code-behind files

Done. Review with your designer. :)


## The iteration phase

Since requirement always change, here's some things to keep in mind when making changes to the design and implementation.

In this phase the designer and developer need to work closely together.

- design updates
- library updates
- keep IDs
- keep variable names

- Keep marking important milestones in the Figma version history so the developer can work from a stable base. It's fine to keep working in the same Figma file during the iteration phase, but when your software product makes a release it's a good idea to duplicate and archive the Figma document (name it properly) so it can always be reproduced.

- Project -> Regenerate