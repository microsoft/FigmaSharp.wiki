
FigmaSharp uses a simple layer spec to turn Figma layers into real life working native controls (as code, UI files, or in memory). 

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

