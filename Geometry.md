### Some notes about geometry calculations in CIMDraw

The CIMDraw diagram needs to handle basic drawing features for single line diagrams and therefore it must correctly represent the geometry of CIM objects in SVG. 
When a user opens a diagram in CIMDraw all the CIM objects are placed inside the SVG drawing according to the x and y coordinates defined in the diagram itself. As a side note, it is important to remember that the same CIM object can be placed in many different diagrams, each with different coordinates: therefore the x and y values are not a property of the CIM object alone, but of the tuple (CIM object, diagram).
In CIMDraw, the SVG drawing is located in the following position inside the HTML file
```css
html body cimdraw div.container-fluid div.row div#app-container.app-container.col-md-12 cimdiagram div.app-diagram svg
```
The following figure shows for example the calculations related to the resizing of a two-dimensional object, like a line or a busbar.

![transform.png](CIMDraw-transform.png) 