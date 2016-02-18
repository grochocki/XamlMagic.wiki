####Enable Attribute Reordering####
Defines whether attributes should be reordered. If false, attributes will not be reordered in any way.

*Default Value: true*

![Enable Attribute Reordering Example](http://i.imgur.com/wbGUlel.png)

####Attribute Ordering Rule Groups####
Defines attribute ordering rule groups. Each string element is one group. Use ',' as a delimiter between attributes. 'DOS' wildcards are allowed. XAML Magic will order attributes in groups from top to bottom, and within groups left to right.

*Default Value:*
```html
// Class definition group
"x:Class*",
// WPF Namespaces group
"xmlns, xmlns:x",
// Other namespace
"xmlns:*",
// Element key and name group
"x:Key, Key, x:Name, Name, x:Uid, Uid, Title",
// Attached layout group
"Grid.Row, Grid.RowSpan, Grid.Column, Grid.ColumnSpan, Canvas.Left, Canvas.Top, Canvas.Right, Canvas.Bottom",
// Core layout group
"Width, Height, MinWidth, MinHeight, MaxWidth, MaxHeight",
// Alignment layout group
"Margin, Padding, HorizontalAlignment, VerticalAlignment, HorizontalContentAlignment, VerticalContentAlignment, Panel.ZIndex",
// Visual styling group
"Style, Background, Foreground, Fill, BorderBrush, BorderThickness, Stroke, StrokeThickness, Opacity",
// Font property group
"FontFamily, FontSize, LineHeight, FontWeight, FontStyle, FontStretch",
// Unmatched
"*:*, *",
// Miscellaneous/Other attributes group
"PageSource, PageIndex, Offset, Color, TargetName, Property, Value, StartPoint, EndPoint",
// Blend-related group
"mc:Ignorable, d:IsDataSource, d:LayoutOverrides, d:IsStaticText"
```

####First Line Attributes (Pre-Release)####
Defines a list of attributes which should always appear on the same line as the element's start tag. [Attribute reordering](https://github.com/grochocki/XamlMagic/wiki/Attribute-Reordering/_edit#enable-attribute-reordering) must be enabled for this setting to take effect.

*Default Value: None*

![First Line Attributes Example](http://i.imgur.com/LrrydPs.png)

####Order Attributes by Name####
Defines whether attributes should be ordered by name if not determined by a rule.

*Default Value: true*

![Order Attributes by Name Example](http://i.imgur.com/d3z5sQW.png)