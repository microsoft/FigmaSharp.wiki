# Toolkits


It's a good idea to keep a list of constant strings for layer names your toolkit uses:
```
static class ComponentString
{
	public const string TITLE = "Title";
        ...

	// Values
	public const string VALUE = "Value";
	public const string ITEMS = "Items";

	// States
	public const string STATE_REGULAR = "State: Regular";
	public const string STATE_DISABLED = "State: Disabled";
        ...
```

Create a base control converter class based on `NativeControlConverter` with helper methods to base other controls on:

```
class MyBaseConverter : NativeControlConverter {}
class MyControlConverter: MyBaseConverter {}
```


# Controls