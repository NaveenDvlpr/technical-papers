# CASCADING STYLESHEETS(CSS)
CSS allows us to add layout and design to our pages, and it allows us to share those styles from element to element and page to page.

Within CSS, all styles cascade from the top of a stylesheet to the bottom, allowing different styles to be added or overwritten as the stylesheet progresses. Cascading will also works with properties inside the individual selectors.

Specificity of a selector may disobey the cascading property.

### CSS Terms
##### Selectors
A selector designates exactly which elements within our HTML to target and apply styles to. We can use combination of quantifiers to select unique elements. It targets an attribute value like id, class, type of element etc.

```CSS
p {
   color: blue; 
}
```
This CSS will apply to all the paragraph elements in the web page.  
* Type selector --> div {}
* class selector --> .red {}
* ID selector --> #id {}

Type selector has less specificity than class selector. Class selector has less specificity than class selector.


### Combining Selectors
By combining selectors we can be more specific about which element or group of elements we would like to select.
**HTML**
```HTML
<div class="hotdog">
    <p>.....</p>
    <p>.....</p>
    <p class="mustard">.....</p>
</div>
```
**CSS**
```CSS
.hotdog p{
    background: brown;
}

.hotdog p.mustard {
    background: yellow;
}
```

*key selector* --> The selector farthest to the right, directly before the curly bracket. It identifies which elements the styles mentioned will apply to.
*prequalifier* --> The selector(s) before the key selector. 


### CSS Common values

##### colors
All color values within CSS are defined on an sRGB colour space.
* keywords
* RGB()
* Hexadecimal code
* HSL()

##### Lengths
Unit of measurement(font-size, width, etc).
1. Absolute length(fixed measurements)
    * pixels(1/96th of an inch)
2. Relative length(relative measurements)
    * percentage
    * em(font-size of the element of nearest parent element)
    * rem(relative em)


### Box Model
##### Display
How an element is getting displayed is provided by the display property.  
Values
* block
* inline
* inline-block
* none

**inline-block** gives an inline element the box properties like a block element.
**none** will hide the element from the page and also it's child elements.

According to the box model concept, every element on a page is a rectangular box and may have width, height, padding, borders and margins.


### em vs rem
**em** is used to specify the padding, margin, etc as per the element font-size. If em mentioned in font-size the element refers to its parent element. Unit em is good for modular scaling but can cause compounding effects.

**rem** is used to specify the padding, margin, etc relative to the root element(\<html>) font size. It provides consistent and predictable sizing.

Sample HTML
```HTML
<div class="a">
    a
    <div class="b">
        b
        <div class="c">
            c
            <div class="d">
                d
            </div>
        </div>
    </div>
</div>
```

CSS using repetitive em for inner children.
```CSS
.a {
    font-size: 2em;
}

.b {
    font-size: 2em;
}

.c {
    font-size: 2em;
}

.d {
    font-size: 2em;
}
```

Output:
![em_demo](../img/css/em_demo.png)

CSS using repetitive rem for inner children.
```CSS
.a {
    font-size: 2rem;
}

.b {
    font-size: 2rem;
}

.c {
    font-size: 2rem;
}

.d {
    font-size: 2rem;
}
```

Output:
![rem_demo](../img/css/rem_demo.png)

### References 
[MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
