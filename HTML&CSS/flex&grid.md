# Flex Box - One Dimensional Layout Dictator
We can make a container(element) as a flex box by setting the display as flex. By default, the flex direction is row and if the children sizes are more than the parent's width. There will be overflow. Flex box has a default of no wrap.

**Parent container**
| segment1 | segement 2 | segment 3| unreserved | unreserved|
| --- | --- | --- | --- | --- | 
| child A| child B | child C| child D| child E|

### flex-direction
This property defines how the child elements are positioned in a row of column format. It only allows two ways as flex box is a linear layout dictator.

**Values**
* row

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| child A | child B | child C|
* row-reverse

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| child C| child B | child A|

* column

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| child A|  | |
| child B|  | |
| child C|  | |

* column-reverse

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| child C|  | |
| child B|  | |
| child A|  | |

### justify-content
Justify-content sets the alignment on the main axis. By default, the value is flex-start.

**Values**
* flex-start

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| child A | child B | |

* flex-end

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| | child A | child B|


* center

| segment1 | segement 2 | segment 3|
| --- | --- | --- |
| | child A | |

* space-around

|space | Child A| space | child B| space | child C| space |
| --- | --- | --- | --- | --- | --- | --- |
* space-evenly

Provides even spacing between elements and container borders.

* space-between

|Child A| space | child B| space | child C|
| --- | --- | --- | --- | --- |


### align-items
It is justify-content for cross-axis. We can align items vertically using align-items property.

### flex-wrap
When the child elements are overflowing we use the flex-wrap property to wrap the elements into the parent container. It is used with along align-content.

Values
* wrap
* no-wrap(default)
* wrap-reverse

### align-content
Align-content property is similar to align items. It comes in action when we use wrap and there are more than one row. When the child elements are in a single row there is no use for align-content.


### gap
Gap property used to provide gap between the child elements.
* column-gap
* row-gap

### align-self
This property is applicable for child elements of a flex box container. Align-self is used to algn the item individually overwriting the position set by the parent flex display.


### Order
This property is also applicable for child elements of a flex box container. It provides the order for positioning of the child elements. Default order value is 0. Positioning is provided from negative values to positive values.


# Grid - Two dimensional Layout Dictator
Grids are two dimensional containers. We can control the positioning of an element both horizontally and vertically. Grid is made of two types of lines(column lines and row lines). Column lines intersect row lines perpendicularly forming a board or grid. Grid is divided into cells. 

Grid structure  
| row_number | column1 | column2 | column3 | column_n|
| --- | --- | --- | --- | --- |
| row_1 |
| row_2 |
| row_3 |

### How to define a grid?
```CSS
    .container {
        display: grid;
        grid-template-rows: 100px repeat(4, 1fr);
        grid-template-columns: 2fr 3fr;
    }
```

### grid-template
* Use grid-template-rows to create rows of the grid
* Use grid-template-columns to create columns of the grid.
* Use grid-template to define both rows and columns

### How to define an element position in the grid?
```CSS
    .item-1 {
        grid-row-start: 2;
        grid-row-end: 5;
        grid-column-start: 1;
        grid-column-end: 3;
    }
```

* Use grid-row to define the rows the element spans to.
* Use grid-column to define the columns the element spans to.
* Use grid-area to define both grid-row and grid-column.

```CSS
    .item-1 {
        grid-area: row-start column-start row-end column-end;
    }
```

We can use `span` keyword to define the span of the rows or columns from the start or end.

We can use negative numbers to define the column or row values from the end. Using `grid-row: 1 / -1` spans the child element to span from the first row to the last row.

### z-index
The z-index property is used to specify the preference of display in layered elements. High z-index implies the element will be displayed top of all the layered elements.

### Implicit grid and Explicit grid
Explicit grid is the grid defined by the programmer. While implicit grid is defined by the CSS compiler when an item is added to grid which is completely filled.

* `grid-auto-rows` is used to specify the size of the rows on an implicit grid.
* `grid-auto-flow` is used to specify the flow(column or row) for an implicit grid.
* `grid-auto-rows` is used to specify the size of the columns on an implicit grid.

### Fraction(fr)
The  `fr` unit is used to represent the fractional unit of a column or row. We can mix `fr` units with other units as well.

### repeat(count, size)
The repeat is used to create multiple(count defined) rows or columns of particular size.

### grid-gap: \<row_gap_size> \<column_gap_size>
`grid-gap` is used to add gaps.


### grid-template-area
We can create grids without specifying the count of rows and columns. The property `grid-template-area` is used to define the grid by defining the sections of the grid with names.

```CSS
.container {
    display: grid;
    grid-template-areas: 
        'header header'
        'main aside'
        'footer footer';
}

.header {
    grid-area: header;
}

.main {
    grid-area: main;
}

.aside {
    grid-area: aside;
}

.footer {
    grid-area: footer;
}
```

### justify-items & align-items
These two properties are used to define the alignment of child elements within a cell. By default, they have stretch.
* stretch
* start
* center
* end

### justify-self & align-self
We can use this properties in the child element CSS to overwrite the alignment specified from `justify-items` and `align-items` properties.


### justify-content & align-content
These properties are used to align the content of the grid in both horizontal and vertical directions.

### auto-fit
The `auto-fit` keyword will makes the items auto fit creating a new row or column making it responsive.

### References
[MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
