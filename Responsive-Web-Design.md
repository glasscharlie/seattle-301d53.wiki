**# Reponsive Web Design**

Building a website that is suitable for every device, or screen size.

**Responsive vs. Adaptive vs. Mobile**
-responsive means to react quickly and positively to change, while adaptive means easily be modified for a new purpose or situation
-Mobile means to build a separate website on a new domain for mobile users.
-the most popular technique lies within responsive web design
-Responsive web design is broken down into three components, flexible layouts, media queries, and flexible media.
  -flexible layouts is the practice of building the layout of a website with a flexible grid, capable of dynamically 
   resizing to any width. Flexible grids are built using relative length units, most commonly percentages or em units.
  -Flexible layouts do not advocate the use of fixed measurement units(pixels or inches) The viewport height and width 
   change from device to device. 

**Media Queries**
-Media queries were built as an extension to media types commonly found when targeting and including styles.
-Media queries provide the ability to specify different styles for individual browser and device circumstances
-There are different ways to use media queries, the @media rule inside of an existing style sheet, importing a new style sheet using the @import rule, or by linking to a separate style sheet from within the HTML document
-Each media query may include a media type followed by one or more expressions. Common media types: all, screen, print, tv, and braille

**Mobile First**
-The mobile first approach includes using styles targeted at smaller viewports as the default styles for a website, then use media queries to add styles as the viewport grows.

**Viewport Height & Width**
-Using the viewport meta tag with either the height or width values will define the height or width of the viewport respectively. Each value accepts either a positive integer or keyword. device-height, device-width

**viewport scale:** 
-To control how a website is scaled on a mobile device, and how users can continue to scale a website, use the minimum-scale, maximum-scale, initial-scale, and user-scalable properties.

**Combining Viewport Values**
-The viewport meta tag will accept individual values or multiple values, allowing multiple viewport properties to be set at once. Requires a comma between them.

**Flexible Media**
-As viewports change size, media doesn’t always follow suit. Images, videos, and other media need to be scalable. One quick way to make media scalable is by using the max-width property with a value of 100%.