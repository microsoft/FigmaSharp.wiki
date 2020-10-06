# Index
* [Component libraries]()
* [Components]()
* [Groups]()
* [Color styles]()
* [Text styles]()

<br>

## Component libraries

| Toolkit                  | Component library                                                                                                                                                                               | Version | Font family                                  | Maintainer(s)                                                                |
|:-------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:---------------------------------------------|:-----------------------------------------------------------------------------|
| macOS Catalina           | [FigmaSharp Toolkit: macOS Catalina](https://www.figma.com/file/5SVdjJZQpzfhXjQLIyx2vr/FigmaSharp-Toolkit%3A-Cocoa-1.2.0?node-id=1941%3A4029&viewport=807%2C235%2C1.2146767377853394)           | 1.2.0   | [SF Pro](https://developer.apple.com/fonts/) | [@hbons](https://github.com/hbons/), [@vancura](https://github.com/vancura/) |
| macOS Big Sur **WIP**    | [FigmaSharp Toolkit: macOS Big Sur](https://www.figma.com/file/ChZCOXDbsXnyb0luM9mil5/FigmaSharp-Toolkit%3A-Cocoa-2.0.0-%5BDraft%5D?node-id=7%3A1788&viewport=-315%2C1572%2C1.1259030103683472) | 2.0.0   | [SF Pro](https://developer.apple.com/fonts/) | [@hbons](https://github.com/hbons/), [@vancura](https://github.com/vancura/) |

<br>

## Components

When a component is described as "accepting content" it means that it can be used together with the `!content` keyword to place other components inside of it.

Layer names inside components using _Sentence Case_ have functional meaning. Changes made to these layers will affect how the component is converted. Layer names using _lower case_ are decorative.

* [todo] Alert
* [Box]()
  * [Box/Custom]()
* [Button]()
  * [Button/Help]()
  * [Button/RoundRect]()
  * [Button/Symbol]()
* [CheckBox]()
* [ColorWell]()
* [ComboBox]()
* [todo] DisclosureView
* [Label]()
  * [Label/Group]()
  * [Label/Secondary]()
  * [Label/Header]()
* [Radio]()
* [PopUpButton]()
  * [PopUpButton/PullDown]()
* [ProgressIndicator]()
  * [ProgressIndicator/Bar]()
  * [ProgressIndicator/Circular]()
* Slider
  * [Slider/Circular]()
  * [Slider/Linear/Vertical]()
  * [Slider/Linear/Horizontal]()
* [SearchField]()
* [SegmentedControl]()
* Separator
  * [Separator/Horizontal]()
  * [Separator/Vertical]()
* [Stepper]()
* [Switch]()
* [TextField]()
* [TextView]()
* [todo] TableView
* [todo] TabView
* [Window]()
  * [todo] Window/Sheet
  * [todo] Window/Popover

<br>

### 🔷 Alert

[todo]

<br>

### 🔷 Box

This component can be used for grouping components or as decoration. The `Title` text layer can be changed or hidden.

**Resizable:** `horizontally` and `vertically`<br>
**Accepts content:** `Yes`

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

<br>

### 🔷 Box/Custom

This is the recommended component for drawing custom layouts. The `Fill` and `Stroke` values of the `bg` layer can be changed to a different color style or fixed color value.

Resizable: `horizontally` and `vertically`<br>
Accepts content: `Yes`

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`


<br>

### 🔷 Button

Set the button's state by unhiding the appropriate `State:` layer group. The `Title` text layer can be changed.

Resizable: `horizontally`<br>
Accepts content: `No`

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

<br>

### 🔷 Button/Help

Set the button's state by unhiding the appropriate `State:` layer group. The text layer of this button cannot be changed.

Resizable: `No`<br>
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 Button/RoundRect

See `🔷 Button`.

<br>

### 🔷 Button/Symbol

Use this component when you need a clickable icon. Change the `Symbol` text layer to a symbol from Apple's [SF Symbols](https://developer.apple.com/sf-symbols/) app. The font style and color style of this layer can also be changed.

Resizable: `horizontally` and `vertically`<br>
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 ColorWell

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:** The `Fill` of the `Value` layer can be changed to a different color style. This color style will be the default value for the ColorWell control.

<br>

### 🔷 ComboBox

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally`

Accepts content: `No`

**Notes:** The `Title` text layer can be changed.

<br>

### 🔷 DiscosureView

[todo]

<br>

### 🔷 Label

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:** The text style of the `Title` layer can be changed to a different text style. The `Title` layer may also be left empty or hidden.

<br>

### 🔷 Label/Group

See `🔷 Button`.

**Notes:** The color of the `Title` layer can be changed to a different color style or fixed color value. The font style of this of component is fixed.


<br>

### 🔷 Label/Header

See `🔷 Button/Group`.


<br>

### 🔷 Label/Secondary

See `🔷 Button`.

**Notes:** The font and color styles of this component are fixed.

<br>

### 🔷 PopUpButton

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 PopUpButton/PullDown

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 ProgressIndicator/Bar

The `Style: Determinate` or `Style: Indeterminate` can be unhidden to set the respective bar style.

Resizable: `horizontally`<br>
Accepts content: `No`

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

<br>

### 🔷 ProgressIndicator/Circular

The `Style: Determinate` or `Style: Indeterminate` can be unhidden to set the respective circle style.

Resizable: `horizontally` and `vertically`
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 Radio

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally`

Accepts content: `No`

**Notes:** Radios placed inside the same group will be considered related (only one of them can be selected at a time). The text style of the `Title` layer can be changed to a different text style. The `Title` layer may also be left empty or hidden.

<br>

### 🔷 Slider/Circular

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Slider/Linear/Vertical

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Slider/Linear/Horizontal

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 SearchField

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 SegmentedControl

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Separator/Horizontal

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Separator/Vertical

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Stepper

Resizable: `No`
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 Switch

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 TextField

`Title`, `Placeholder`, `Password`

Resizable: `horizontally`<br>
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 TextView

`Text`

Resizable: `horizontally` and `vertically`<br>
Accepts content: `No`

Introduced in macOS `10.10` and in FigmaSharp `1.0`


**Notes:**

<br>

### 🔷 TableView

[todo]

<br>

### 🔷 TabView

Introduced in macOS: `10.10` and in FigmaSharp: `1.0`

Resizable: `horizontally` and `vertically`

Accepts content: `No`

**Notes:**

<br>

### 🔷 Window

[close], [min], [max], [title], [resize]

Resizable: `horizontally` and `vertically`<br>
Accepts content: `Yes`

Introduced in macOS `10.10` and in FigmaSharp `1.0`

<br>

### 🔷 Window/Sheet

See `🔷 Window`.

<br>

### 🔷 Window/Popover

See `🔷 Window`.

<br>

## Groups

Groups or frames are converted to a [`View`](https://developer.apple.com/documentation/appkit/nsview).<br>
Groups or frames with an AutoLayout are converted to a [`StackView`](https://developer.apple.com/documentation/appkit/nsstackview).

<br>

## Color styles

Use the default set of named color styles to customize components that support it, such as [`🔷 Label`](), [`🔷 Box/Custom`](), and [`🔷 Button/Symbol`](). These color styles are converted to the `NSColor` with the same name. By keeping to the named color styles a layout benefits from automatic theming by macOS.

* `Black`, `White`

* `System/Red`, `System/Green`, `System/Blue`, `System/Orange`, `System/Yellow`, `System/Brown`, `System/Pink`, `System/Purple`, `System/Teal`, `System/Indigo`, `System/Gray`

* `Text/Text`, `Text/Label`, `Text/Label Secondary`, `Text/Label Tertiary`, `Text/Label Quaternary`, `Text/Link`, `Text/Placeholder`, `Text/Window Frame`, `Text/MenuItem Selected`, `Text/Control Alternate Selected`, `Text/Header`, `Text/Selected`, `Text/Selected Unemphasized`, `Text/Control`, `Text/Control Selected`, `Text/Control Disabled`

* `Chrome/Text BG`, `Chrome/Text Selected BG`,  `Chrome/Text Selected Unemphasized BG`, `Chrome/Window BG`, `Chrome/Under Page BG`, `Chrome/Control BG`, `Chrome/Content Selected BG`, `Chrome/Content Selected Unemphasized BG`, `Chrome/Content Alternating BG`, `Chrome/Control`, `Chrome/Control Selected`, `Chrome/Control Accent`

* `Misc/Keyboard Focus Indicator`, `Misc/Find Highlight`

* `Textfield/Background`, `Textfield/Stroke`

<br>

## Text styles

* Label
* Label Disabled
* Label Small
* Label Small Disabled
* Label Large
* Label/Group
* Label/Header
* Label/Link
* Label/Link Small

<br>