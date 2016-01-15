####Attribute Tolerance####
Defines the maximum number of attributes allowed on a single line. If the number of attributes exceeds this value, XAML Magic will break the attributes up across multiple lines. A value of less than 1 means always break up the attributes. 

*Default Value: 2*

![Attribute Tolerance Example](http://i.imgur.com/zRYEVEV.png)

####Keep First Attribute On Same Line####
Defines whether the first line of attribute(s) should appear on the same line as the element's start tag.

*Default Value: false*

![Keep First Attribute On Same Line Example](http://i.imgur.com/pycblf6.png)

####Max Attribute Characters Per Line####
Defines the maximum character length of attributes an element can have on each line after the start tag (not including indentation characters). A value of less than 1 means no limit. *Note: This setting only takes effect if [Max Attributes Per Line](#max-attributes-per-line) is greater than 1 and [Attribute Tolerance](#attribute-tolerance) is greater than 2.*

*Default Value: 0*

![Max Attribute Characters Per Line Example](http://i.imgur.com/nRIbRCV.png)

####Max Attributes Per Line####
Defines the maximum number of attributes an element can have on each line after the start tag if the number of attributes exceeds the [Attribute Tolerance](#attribute-tolerance). A value of less than 1 means no limit.

*Default Value: 1*

![Max Attributes Per Line Example](http://i.imgur.com/WRD1dEJ.png)

####Newline Exemption Elements####
Defines a list of elements whose attributes should not be broken across lines.

*Default Value: RadialGradientBrush, GradientStop, LinearGradientBrush, ScaleTransfom, SkewTransform, RotateTransform, TranslateTransform, Trigger, Setter*

![Newline Exemption Elements](http://i.imgur.com/zAxuabQ.png)

####Separate By Groups####
Defines whether attributes belonging to different rule groups should be put on separate lines, while, if possible, keeping attributes in the same group on the same line.

*Default Value: false*

![Separate By Groups Example](http://i.imgur.com/NokaBQ2.png)