CSS FUNDAMENTALS – NOTES

Subject: Cascading Style Sheets (CSS)
Level: Beginner
Purpose: Easy Learning & Revision

1. CSS Fundamentals
What is CSS?

CSS stands for Cascading Style Sheets.

CSS is used to style HTML elements. It controls the colors, fonts, sizes, spacing, and layout of a webpage.

Example:

css
h1 {
    color: blue;
    font-size: 30px;
}


This code makes the heading blue and sets its font size to 30px.

1.1 CSS Selectors

Definition: A CSS selector is used to select HTML elements that we want to style.

There are different types of selectors:

1. Element Selector

Selects HTML elements using their tag name.

css
p {
    color: red;
}


All paragraph elements will have red text.

2. Class Selector

Selects elements using their class name. It starts with a dot (.).

css
.heading {
    color: green;
}


All elements with class="heading" will have green text.

3. ID Selector

Selects an element using its unique ID. It starts with a hash (#).

css
#title {
    color: blue;
}


The element with id="title" will have blue text.

4. Universal Selector

Selects all HTML elements.

css
* {
    margin: 0;
    padding: 0;
}

5. Group Selector

Applies the same style to multiple elements.

css
h1, p, h2 {
    color: purple;
}

1.2 CSS Cascade

Definition: The CSS cascade decides which CSS rule will be applied when multiple rules target the same element.

CSS uses priority and specificity to decide which style wins.

Example:

css
p {
    color: red;
}

p {
    color: blue;
}


Output: The paragraph will be blue because the second rule comes later and has the same specificity.

Basic CSS Priority
!important – Overrides normal declarations.
Inline CSS – Has higher priority than normal selector rules.
ID Selector – Higher specificity than class and element selectors.
Class Selector – Higher specificity than element selectors.
Element Selector – Lower specificity.

Note: The cascade also considers origin, importance, specificity, and source order.

1.3 Basic CSS Properties

CSS properties are used to change the appearance of HTML elements.

Property	Use
color	Changes text color
background-color	Changes background color
font-size	Changes text size
font-family	Changes font style
font-weight	Changes text thickness
text-align	Aligns text
border	Adds a border
margin	Adds outside spacing
padding	Adds inside spacing
width	Sets element width
height	Sets element height

Example:

css
h1 {
    color: blue;
    background-color: lightgray;
    font-size: 32px;
    text-align: center;
}

1.4 CSS Styling Rules

Definition: CSS styling rules define how HTML elements should look.

A CSS rule has three main parts:

Selector – Selects the HTML element.
Property – Defines what to change.
Value – Defines how to change it.

Syntax:

css
selector {
    property: value;
}


Example:

css
p {
    color: red;
    font-size: 18px;
}


Here:

p = Selector
color = Property
red = Value
2. CSS Box Model
What is the CSS Box Model?

Definition: The CSS Box Model explains how every HTML element is displayed as a rectangular box on a webpage.

It contains four main parts:

Content
Padding
Border
Margin
2.1 Content

Definition: Content is the actual text, image, or other information inside an HTML element.

Example:

css
div {
    width: 200px;
    height: 100px;
}


Here, the content area has a width of 200px and a height of 100px.

2.2 Padding

Definition: Padding is the space between the content and the border.

It creates inner spacing inside an element.

Example:

css
div {
    padding: 20px;
}


This adds 20px of space inside the element, around its content.

2.3 Border

Definition: A border is the line around the padding and content of an element.

Example:

css
div {
    border: 2px solid black;
}


This adds a 2px solid black border.

2.4 Margin

Definition: Margin is the space outside an element's border.

It creates space between different elements.

Example:

css
div {
    margin: 20px;
}


This adds 20px of outside spacing around the element.

2.5 Box-Sizing Property

Definition: The box-sizing property controls how the total width and height of an element are calculated.

There are two main values:

1. content-box

This is the default value.

Width and height include only the content. Padding and border are added separately.

css
div {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    box-sizing: content-box;
}


Total width:

200 + 40 + 10 = 250px

2. border-box

Width and height include content, padding, and border.

css
div {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    box-sizing: border-box;
}


Total width: 200px

Recommended CSS Rule
css
* {
    box-sizing: border-box;
}


This makes element sizing easier to manage.

Box Model Summary
Part	Meaning
Content	Actual text or image
Padding	Space inside the border
Border	Line around the element
Margin	Space outside the border
3. CSS Width & Height
What are Width and Height?

Definition: Width and height are CSS properties used to control the size of HTML elements.

Width controls the horizontal size.
Height controls the vertical size.

Example:

css
div {
    width: 300px;
    height: 200px;
}


The element will have a width of 300px and a height of 200px.

3.1 Fixed Width and Height

Definition: Fixed width and height use specific values that do not automatically change according to the screen size.

Common units:

px (Pixels)
cm (Centimeters)
mm (Millimeters)

Example:

css
.box {
    width: 300px;
    height: 200px;
}


The box will have a fixed width of 300px and height of 200px.

3.2 Relative Width and Height

Definition: Relative units change their size according to another element or the viewport.

Common relative units:

Unit	Meaning
%	Relative to the containing block
em	Relative to the font size of the element's parent (for font-size)
rem	Relative to the root element's font size
vw	1% of viewport width
vh	1% of viewport height

Example:

css
.box {
    width: 80%;
    height: 50vh;
}

80% means 80% of the containing block's width.
50vh means 50% of the viewport height.
3.3 Min-Width and Max-Width

Definition: These properties control the minimum and maximum width of an element.

Min-Width

Sets the minimum width an element can have.

css
.box {
    min-width: 200px;
}


The element's width cannot become smaller than 200px.

Max-Width

Sets the maximum width an element can have.

css
.box {
    max-width: 600px;
}


The element's width cannot become larger than 600px.

3.4 Min-Height and Max-Height

Definition: These properties control the minimum and maximum height of an element.

Min-Height

Sets the minimum height of an element.

css
.box {
    min-height: 150px;
}


The element's height cannot become smaller than 150px.

Max-Height

Sets the maximum height of an element.

css
.box {
    max-height: 400px;
}


The element's height cannot become larger than 400px.

3.5 Viewport Units

Definition: Viewport units are CSS units that calculate sizes according to the browser window (viewport).

There are two commonly used viewport units:

1. VW (Viewport Width)

1vw = 1% of the viewport width.

css
.box {
    width: 50vw;
}


The element will take 50% of the viewport width.

2. VH (Viewport Height)

1vh = 1% of the viewport height.

css
.box {
    height: 50vh;
}


The element will take 50% of the viewport height.

4. Quick Revision
Topic	Important Point
CSS	Used to style HTML elements
Selector	Selects HTML elements
Cascade	Decides which CSS rule applies
Property	Defines what to style
Content	Actual element content
Padding	Space inside the border
Border	Line around an element
Margin	Space outside the border
Box-Sizing	Controls element size calculation
Width	Controls horizontal size
Height	Controls vertical size
Min-Width	Sets minimum width
Max-Width	Sets maximum width
Min-Height	Sets minimum height
Max-Height	Sets maximum height
VW	Viewport width unit
VH	Viewport height unit
5. Practice Example

Create a simple HTML box using the CSS concepts learned above.

HTML:

HTML
<!DOCTYPE html>
<html>
<head>
    <title>CSS Practice</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="box">
        <h1>Hello CSS!</h1>
        <p>Learning CSS is easy.</p>
    </div>

</body>
</html>


CSS (style.css):

css
* {
    box-sizing: border-box;
}

body {
    background-color: lightgray;
    font-family: Arial, sans-serif;
}

.box {
    width: 80%;
    max-width: 400px;
    min-height: 200px;
    margin: 50px auto;
    padding: 20px;
    border: 2px solid black;
    background-color: white;
    text-align: center;
}

h1 {
    color: blue;
    font-size: 28px;
}

p {
    color: gray;
    font-size: 16px;
}


What You Will Learn:

CSS selectors
CSS properties
CSS cascade
Box Model
Padding and margin
Border and box-sizing
Width and height
Min-height and max-width

END OF CSS FUNDAMENTALS NOTES

Keep Learning. Keep Practicing. Keep Growing! 🚀