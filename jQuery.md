-jQuery is a lightweight JavaScript library.
-The purpose is to make it easier to use JavaScript on websites
-takes common tasks that require many lines of JavaScript code, and wraps them into methods that you can call with a single 
 line of code
-library includes features: HTML/DOM manipulation, CSS manipulation, HTML event methods, Effects and animations, AJAX and 
 Utilities
-reference it in the HTML using <script> tag
-tailor made for references HTML elements and performing actions on them
-Basic syntax is: $(selector).action() (A $ sign to access jQuery, selector to find HTML elements,
 jQuery action to be performed)

**get/set**
text() - Sets or returns the text content of selected elements
html() - Sets or returns the content of selected elements (including HTML markup)
val() - Sets or returns the value of form fields 

**Add**
append() - Inserts content at the end of the selected elements
prepend() - Inserts content at the beginning of the selected elements
after() - Inserts content after the selected elements
before() - Inserts content before the selected elements

**remove**
remove() - Removes the selected element (and its child elements)
empty() - Removes the child elements from the selected element

**Manipulate CSS**
addClass() - Adds one or more classes to the selected elements
removeClass() - Removes one or more classes from the selected elements
toggleClass() - Toggles between adding/removing classes from the selected elements
css() - Sets or returns the style attribute

**Dimensions**
width() -sets or returns the width of an element (excludes padding, border and margin).
height() -sets or returns the height of an element (excludes padding, border and margin).
innerWidth() -returns the width of an element (includes padding).
innerHeight() -returns the height of an element (includes padding)
outerWidth() -returns the width of an element (includes padding and border).
outerHeight() -returns the height of an element (includes padding and border)

**Traversing**
up the tree: parent(), parents(), parentsUntil()
down the tree: children(), find()
sideways: siblings(), next(), nextAll(), nextUntil(), prev(), prevAll(), prevUntil()