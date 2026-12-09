# HyperText Markup Language(HTML)

HTML gives structure of a webpage. Everything in HTML is an element with its own content, styling, and behaviour.

CSS is a presentation language. It defines the style of an element in the webpage. CSS is independent from HTML.

### HTML Terms
##### Elements
Elements are designators that define the structure and content of objects of a web page. Element is defined by the use of the greater than and less than symbols.  
**\<Element>**Content**\<\Element>**

Examples:
* Multilevel headings
* Paragraphs
* Lists
* Anchors
* Image and video elements

##### Tags
The use of <> creates a tag.
* opening tag \<element_name>
* closing tag <\element_name>
* \<opening_tag>**content**<\closing_tag>

##### Attributes
Attributes are properties used to provide additional information about an element. These are defined in the open tag.
Example:  
* id -> specifies the id of an element(which is a unique value)
* class -> classifies the element
* src -> source for embedded content
* href -> hyperlink reference to a linked resource.

##### Basic HTML document
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Title of the webpage.</title>
</head>
<body>
    <p>Body of the webpage.</p>
</body>
</html>
```

##### Properties
A property determines the styles that will be applied to that element. Property names are included in the curly braces of a selector.
We can specify the properties
* background
* color
* font-size
* font-family
* height
* width


##### Values
Values specifies the metric of a property. Width: 100px specifies the item width should be of 100px.
* pixels
* degree
* hex code
* RGB values
* numbers

### Semantics
Semantic code describes the value of content on a page, regardless of the style or appearance of that content. They enable computers, screen readers, search engines, and other devices to adequately read and understand the content on a web page.

##### \<div> and \<span>
These tags are for solely styling purpose. They are simply containers.

##### Headings
Heading are block-level elements, and they come in six different rankings.
```HTML
<h1>Heading Level 1</h1>
<h2>Heading Level 2</h2>
<h3>Heading Level 3</h3>
<h4>Heading Level 4</h4>
<h5>Heading Level 5</h5>
<h6>Heading Level 6</h6>
```

##### Paragraphs
Paragraphs are followed by headings. They specify about the topic in detail.
```HTML
<h3>Heading</h3>
<p>About or description of the topic.</p>
```

##### \<strong> and \<b>
These tags makes the text in them bold. However, strong is used to give higher semantic importance or to provide prominence for the text.

##### \<em> and \<i>
These tags makes the text in them italicize. However, em is used to give higher semantic importance or to provide prominence for the text.

##### Structural elements
* header
* main
* nave
* article
* aside
* footer
* section

These elements are block level elements and do not have any implied position or style.
 
**Header** element identifies the top of a page, article, section, or other segment of the page. It may include a heading, introductory text, and even navigation.  
**Navigation** The \<nav> element identifies a section of major navigational links on a page. The \<nav> should be reversed for primary navigation sections only.  
**Article** The \<article> element is used to identify a section of independent, self-contained content that may be independently distributed or reused.  
**Section** The \<section> element is used to identify a thematic grouping of content. It provides breaks and hierarchy for a page.  
**Aside** The \<aside> element holds content, such as sidebars, inserts, or brief explanations, that is tangentially related to the content surrounding it.  
**Footer** The \<footer> element identifies the closing or end of a page, article, section, or other segment of a page.

##### Hyperlinks \<a>
Hyperlink provides the ability to link from one web page or resource to other web page or resource. Hyperlinks are established using the anchor(\<a>) element.

Email me
```HTML
<a href="mailto:naveenmoyya01@gmail.com?subject='subject%20subject_information%20'&body='line1%0Aline2">
```
Open in a new established
```HTML
<a href="example.com" target="_blank">Example</a>
```
Internal navigation
```HTML
<a href="#id_of_the_section">
```

### References
[HTML&CSS - Shay Howe](https://learn.shayhowe.com/)
