####Attribute Tolerance####
Defines the maximum number of attributes allowed on a single line. If the number of attributes exceeds this value, XAML Magic will break the attributes up across multiple lines. A value of less than 1 means always break up the attributes. 

*Default Value: 2*

![Attribute Tolerance Example](http://i.imgur.com/KfdreyM.png)

####Keep First Attribute On Same Line####
Defines whether the first line of attribute(s) should appear on the same line as the element's start tag.

*Default Value: false*

![Keep First Attribute On Same Line Example](http://i.imgur.com/pycblf6.png)

####Max attribute characters per line####
Defines the maximum character length (not including indentation characters) of attributes an element can have on each line after the start tag. A value of less than 1 means no limit.

*Default Value: 0*

####Max attributes per line####
Defines the maximum number of attributes an element can have on each line after the start tag if the number of attributes exceeds the attribute tolerance. A value of less than 1 means no limit.

*Default Value: 1*

####Elements with no line breaks between attributes####
Defines a list of elements whose attributes should not be broken across lines.

*Default Value: RadialGradientBrush, GradientStop, LinearGradientBrush, ScaleTransfom, SkewTransform, RotateTransform, TranslateTransform, Trigger, Setter*

####Put rule groups on separate lines####
Defines whether attributes belonging to different rule groups should be put on separate lines, while, if possible, keeping identical groups on the same line.

*Default Value: false*