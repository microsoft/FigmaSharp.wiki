# Types of controls

```
button
checkbox
radio
popupbutton
spinner
```

# Types of containers

```
view
window
dialog
sheet
popover
```

Containers can have extra properties set:

```
- view scroll-x scroll-y
    button
    label
```

This creates a view that will show scrollbars when it overflows vertically or horizontally.

```
- window close min max scroll-y
    button
    label
```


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
```
