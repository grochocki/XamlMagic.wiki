####Reorder Visual State Manager####
Defines whether to reorder the visual state manager. When set to first or last, the visual state manager will be moved to the first or last child element in its parent, respectively, otherwise it will not be moved. Options: None (leave as is), First, Last.

*Default Value: Last*

![Reorder Visual State Manager Example](http://i.imgur.com/luzN6gm.png)

####Reorder Grid Panel Children####
Defines whether to reorder the children of a Grid by row/column. When true, children will be reordered in an ascending fashion by looking first at Grid.Row, then by Grid.Column.

*Default Value: false*

![Reorder Grid Panel Children Example](http://i.imgur.com/LpiVkMm.png)

####Reorder Canvas Panel Children####
Defines whether to reorder the children of a Canvas by left/top/right/bottom. When true, children will be reordered in an ascending fashion by first at Canvas.Left, then by Canvas.Top, Canvas.Right, and finally, Canvas.Bottom.

*Default Value: false*

![Reorder Canvas Panel Children Example](http://i.imgur.com/iR90Rsx.png)

####Reorder Setters####
Defines whether to reorder 'Setter' elements in style/trigger elements. When this is set, children will be reordered in an ascending fashion by looking at their Property and/or TargetName properties. Options: None (leave as is), Property, TargetName, TargetNameThenProperty.

*Default Value: None*