[Home](home) &#x21D2; [Color-filled Shapes](Color-filled-shapes)

## Color-filled Shapes

### Download

* [Color-Filled-Shapes.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Color-Filled-Shapes.rmdoc)

### Doodles

I want to describe my observations about what you can get the tablet to render as shapes.

I'll start with some notes and diagrams and after that, a general discussion.

(Click the image to see a larger version.)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p1.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p1.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p2.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p2.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p3.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p3.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p4.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p4.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p5.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p5.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p6.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p6.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p7.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p7.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p8.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p8.png)

[![Color-filled Shapes](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/color-filled-shapes-p9.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/color-filled-shapes-p9.png)

### Discussion

* I hope to inspire developers to enable the creation of color-filled shapes.

* I create these shapes by cobbling together low level function calls using the code in Drawj2d.

* I can imagine the author of Drawj2d adding this capability to the HCL language-based function calls.

* I can also imagine xovi extension developers creating new drawing tools, e.g., 

    * draw a circle
    * draw a semicircle
    * draw a diamond
    * draw a triangle
    * draw a rectangle
    * draw a parallelogram (a rectangle with right triangles at the ends)

* One could also imagine some "color-fill" capabilities for outline shapes--the ones you can already draw on the tablet, e.g.,

    * color fill a circle
    * color fill a rectangle
    * color fill a triangle

* Color filling other shapes should be possible, e.g., polygons can be divided into triangles from a common center(ish) point, and this can be color filled as triangles.

* I am not a mathematician, so I can't describe the challenges for color filling non-circular shapes with curved perimeters. I can vaguely imagine some method similar to the polygon-via-triangles method mentioned above, but with very narrow triangles (to give the appearance of a curved perimeter).

* However, every time I get excited about these techniques, I have to remember that these color-filled shapes are not rendered by PDF exports, though they are rendered fine on the tablet and as PNG exports.

* In closing, I want to remark on the following points:

    * a color-filled circle or semicircle is a single line with two points
    
    * a diamond or isosceles triangle is a single line with three points

    * any other triangle is two isosceles triangles and so is two lines with a total of six points

    * a rectangle is a single line with four points

  The point of this is to say that these shapes are small compared to almost anything else you draw on the tablet.  They take up very little space on disk even if the shape is as large as an entire notebook page.


