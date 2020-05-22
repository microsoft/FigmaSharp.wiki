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

```csharp
protected override IView OnConvertToView(FigmaNode currentNode, ProcessedNode parentNode, FigmaRendererService rendererService)
{
    return new View();
}

```

```csharp
protected override StringBuilder OnConvertToCode(FigmaCodeNode currentNode, FigmaCodeNode parentNode, FigmaCodeRendererService rendererService)
{
    var code = new StringBuilder();
    return code;
}
```