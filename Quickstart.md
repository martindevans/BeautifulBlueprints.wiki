Layouts in BeautifulBlueprints are defined in [YAML](http://yaml.org/). YAML is a superset of the better known [JSON](http://json.org/) format, so your layouts can be written as (almost) JSON. A layout is formed from elements, some elements contain children which fit entirely within the space of the parent element. To define an element type YAML tagging is used, before the object is defined you must specify the type with one of the known tags. For example:

    !TagType { Property: Value }

All elements (except for the root "layout" element) have a common set of properties:

 - **Name** (string) The name of this element
 - **MinWidth** (number) The minimum width this element may be
 - **PreferredWidth** (number) The width this element "prefers" to be (given no other constraints)
 - **MaxWidth** (number) The maximum width this element may be
 - **MinHeight** (number) The minimum height this element may be
 - **PreferredHeight** (number) The height this element "prefers" to be (given no other constraints)
 - **MaxHeight** (number) The maximum height this element may be

## !Layout

The root is always a *Layout* element. This defines metadata about the element as well as containing a single root element.

##### Properties

 - **Tags** (object) is an object mapping from key to value. This defines tags which can be used to filter this layout from a set of other layouts (see subsections).
 - **Root** (object) is the root element of the layout

## !AspectRatio

An element which maintains a specific aspect ratio as it is resized. Aspect ratio is width / height.

##### Properties

 - **Ratio** (number) is the target aspect ratio to maintain
 - **MinRatio** (number, optional) is the minimum ratio to allow
 - **MaxRatio** (number, optional) is the maximum ratio to allow
 - **HorizontalAlignment** (string "Left"|"Right"|"Center", optional) is where the aspect ratio should position itself horizontally if there is slack space to the sides
 - **VerticalAlignment** (string "Top"|"Bottom"|"Center", optional) is where the aspect ratio should position itself vertical if there is slack space to the top or bottom
 - **Children** (array, optional) is an array of child items. There may only be one child item in an AspectRatio element.

## !Fallback

Layouts can *fail* if they cannot satisfy all of their specified constraints. The fallback has a list of layouts and tries them in order until one of them succeeds.

##### Properties

 - **Children** (array, optional) is an array of child items which will be tried (in order, first to last). The first layout which does not fail (i.e. can satisfy all constraints) will be used.

## !Fit

Fits multiple copies of a child element into itself. Fit element can be set to maximise or minimise the number of copies to fit, it will operate based on the Min/Max extents of the child.

 - **Children** (array, optional) is an array of (at most) a single child element to duplicate multiple times into the space.
 - **Orientation** (string Orientation, optional) defines which direction the items are being fit into.
 - **MinimizeRepeats** (bool, optional) defines if the fit should try to fit as *few* copies of the child as possible.
 - **AllowZeroRepeats** (bool, optional) defines if zero repeats are allowed. If set to false the fit element will *fail* if it cannot fit at least one child element.

## !Grid

Fits child elements into a grid structure. Children are placed into grid cells (one per cell) from left to right, top to bottom.

##### Properties

 - **Rows* (array GridRow) is an array of rows in this grid.
 - **Columns (array GridColumn) is an array of columns in this grid.
 - **Children** (array, optional) is an array of child items to fit into this grid

##### GridRow
A grid row defines a single row in a grid. It has two properties:

 - **Size** (number) the size value for this grid row (meaning is dependent upon the mode of this row)
 - **Mode** (string, SizeMode) the sizing mode of this grid row.

##### GridColumn
A grid column defines a single column in a grid. It has two properties:

 - **Size** (number) the size value for this grid column (meaning is dependent upon the mode of this column)
 - **Mode** (string, SizeMode) the sizing mode of this grid column.

##### SizeMode
The algorithm to use when resizing this grid row/column.

 - **Fixed** This grid element has a fixed size (interpret *Size* property as fixed size)
 - **Percentage** This grid element takes a fixed percentage of the total space available (interpret *Size* property as a percentage value)
 - **Auto** This grid element will automatically resize itself to contain child elements (ignore *Size*)
 - **Grow** This grid element will automatically grow to consume "spare" space (interpret *Size* as weighting of space space to take, relative to other *Grow* elements)

## !Margin
Places a margin around a single child element.

##### Properties

 - **Left** (object MarginSize, optional) The margin to the left of the child element
 - **Right** (object MarginSize, optional) The margin to the right of the child element
 - **Top** (object MarginSize, optional) The margin to the top of the child element
 - **Bottom** (object MarginSize, optional) The margin to the bottom of the child element
 - **Children** (array, optional) is an array of (at most) a single child element to fit in the middle of this element.

##### MarginSize

 - **Min** (number, optional) The minimum size of this margin
 - **Prefer** (number, optional) The preferred size of this margin
 - **Max** (number, optional) The maximum size of this margin

## !Overlap
Places all children into exactly the same space within itself.

##### Properties

 - **Children** (array, optional) an array of child elements to place within this element.

## !Path
Draws an SVG path within itself. Coordinates of the path are relative to the bounds of this element such that (-1,-1) indicates the *bottom left* and (1,1) indicates the *top right*. The underlying surface being drawn onto is *3D* so the path defines a 2D shape which is extruded or embossed on the surface.

##### Properties

 - **Path** (string) An [SVG path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) to draw within this element.
 - **Additive** (bool) Defines if this shape is added or subtracted from the geometry.
 - **Thickness** (number) How thick this shape is. Relative to the surface being drawn on, so 1 indicates the thickness of the surface from front to back.
 - **StartDepth** (number) The depth at which to begin applying this shape. Relative to surface being drawn on, so 0 indicates the front and 1 indicates the back of the surface.
 - **Brush** (string) The material to use for this brush.

## !Repeat
Repeats a single child element a fixed number of times.

##### Properties

 - **Orientation** (string, "Vertical" | "Horizontal") Defines along which axis the repeats will be laid out along.
 - **Repeats** (number) The number of elements to repeat.
 - **Children** (array, optional) is an array of (at most) a single child element to repeat within this element.

## !Space
An empty space. This can be useful when developing a new layout and a placeholder is needed to fill some space. Also useful to fill up an "empty" grid cell.

## !Subsection
Finds another layout and place it inside itself.

##### Properties

 - **Parameters** (object) Set of Key:Value pairs which must be contained within the metadata of the other layout.