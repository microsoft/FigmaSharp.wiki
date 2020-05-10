## Project structure

``FigmaSharp``

Methods to talk to the figma.com REST API.

<br/>

``FigmaSharp.Models``

Data structures that represent the Figma file structure.

<br/>

``FigmaSharp.Services``

Convenience objects to interact with the Figma REST API.

<br/>

``FigmaSharp.Cocoa``

Converters that translate Figma layers into Cocoa drawn views.

<br/>

``FigmaSharp.NativeControls``
<br/>
``FigmaSharp.NativeControls.Cocoa``

Converters that translate special Figma library components into native Cocoa controls.

<br/>

## Design

- Create a new or update an existing Figma component library with the new control

<br/>

## Code

### Adding a new control

- Specify the name and add a control type enum
- Subclass a base control or container converter class
- Implement the CanConvert method
- Implement the conversion to views and code methods
- Add the converter class to the converters list