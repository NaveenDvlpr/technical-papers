## Box Model

Everything in CSS is a box. Box model is just an illustration how an element is displayed in an webpage. Every element has some content. Content is wrapped around with padding. Then the element is kept in a position with appropriate margins. Every element has an option to show the border as well.

![box_model illustration](../img/css/box_model.png)

### Margin
Positioning of the element in the page or in its parent is specified by margin. If the margin for top and left is zero, the top left corner of the element will align with top left corner of the parent element. Margin is more like how you're managing the space not about the content but about placement of the elements.

Ways to specify the margin
* margin-left
* margin-right
* margin-top
* margin-bottom
* margin: top right bottom left

### Padding
Padding is wrapping the content of the element with additional spaces. If the padding is zero then the element will occupy space for only content and border. Padding can give alignment to the content of an element within the element box. 

Ways to specify the margin
* padding-left
* padding-right
* padding-top
* padding-bottom
* padding: top right bottom left

### Border
Border is used to give an outline for an element. It specifies the boundary of an element. We can specify the thickness, type, and color of a border.

Ways to specify the margin
* border-left
* border-right
* border-top
* border-bottom
* border: top right bottom left

##### Border types
* solid
* dashed
* dotted
* double
* groove
* ridge
* inset
* outset

![border_types](../img/css/border_types.png)

### Outline
It is similar to border but it does not belong to the element's box model. The box model will not include the outline size. We can push the outline away from the box or inside the box by using the outline-offset property.


### Changing the box to circle
We specify the border-radius property as 50% of an element to change it to a circle.

## Position
Position property of an element specifies the positioning of an element in a web page. Using position we can achieve cool and design oriented layouts.

Types of positions:
* static(default value)
* relative
* absolute
* fixed
* sticky

### Static
Static positioning follows the document flow. It stacks the block level elements like a stack and inline elements like a queue. It is the default positioning of every element in a web page.

### Relative
Relative positioning is similar to static positioning. However, it allows the element to change its top, bottom, left, and right values. This property can overflow the item positioning with respect to the parent element. The elements are moved out from the document flow.


### Absolute
The document flow will remove the element and everything else is rendered. The positioning attribute values refer to a parent element which is not positioned to static. If not the element is positioned as per the root element.

### Fixed
Fixed position elements are fixed positioned in a web page. Fixed position elements move along with the scroll.

### Sticky
It is a mix of relative and fixed positions. When we scroll the element stays top of the page when it moves outside of its layout.

### References
[MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
[CSS Positions Video](https://www.youtube.com/watch?v=jx5jmI0UlXU)
