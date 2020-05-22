# Toolkits

FigmaSharp uses Converter objects to translate Figma layers into views.

Create a base control converter class based on `NativeControlConverter` with helper methods to base other controls on:

```
class MyBaseConverter : NativeControlConverter {}
class MyControlConverter: MyBaseConverter {}
```


It's a good idea to keep a list of constant strings for your toolkit's  layer names:

```csharp
static class ComponentString
{
	public const string TITLE = "Title";
        ...

	// States
	public const string STATE_REGULAR = "State: Regular";
	public const string STATE_DISABLED = "State: Disabled";
        ...
}
```


# Controls

Create a list of names and native control types.

When FigmaSharps walks a document's node tree, a check is done on each converter's `CanConvert()` method whether it should be used to convert the current node.

```csharp
public override Type GetControlType(FigmaNode currentNode) => typeof(NSBox);

public override bool CanConvert(FigmaNode currentNode)
{
    currentNode.TryGetNativeControlType(out var value);

    return value == NativeControlType.Box ||
           value == NativeControlType.BoxCustom ||
           value == NativeControlType.Separator;
}
```

It' possible to use the same converter for different types of a Figma component.


```csharp
protected override IView OnConvertToView(FigmaNode currentNode, ProcessedNode parentNode, FigmaRendererService rendererService)
{
    var box = new NSBox();
    return new View(box);
}

```

```csharp
protected override StringBuilder OnConvertToCode(FigmaCodeNode currentNode, FigmaCodeNode parentNode, FigmaCodeRendererService rendererService)
{
    var code = new StringBuilder();
    return code;
}
```