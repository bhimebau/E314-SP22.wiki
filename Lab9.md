# Lab 9: Enclosure Design 

## 1.0) Overview

This lab was originally tailored for you to use openSCAD. This is
still an acceptable solution. However, the tool that was demonstrated
in class was FreeCAD. It is also acceptable to use a different CAD
system.

In this lab, you will be designing an enclosure for your circuit board
using OpenSCAD. You will take your design all the way to the point of
being ready to 3D print the design. 

![finishedboard](images/v10_offset.PNG)
![2dlid](images/lid.PNG)

## 2.0) Installing OpenSCAD

OpenSCAD is available for many different platforms - [downloads
page](https://www.openscad.org/downloads.html). Perform the install
for your host operating system.

## 3.0) OpenSCAD References

You should work through the tutorial before attempting this lab. The
"Cheat Sheet" is helpful by providing reminders about commands. The
"Cheat Sheet" links to pages in the full set of documentation.

* [tutorial](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/First_Steps)
* [Cheat Sheet](https://www.openscad.org/cheatsheet/)
* [Full Documentation](http://www.openscad.org/documentation.html)

## 4.0) Design Constraints

Your mechanical design needs to do the following: 

* Prevent moisture from reaching the electronic components on your circuit board.
* Provide support for the circuit board to prevent it from shifting within the enclosure. 
* Provide a clear lid to allow light to make it to the sensor. 
* Provide easy access to the communication port. 

The enclosure approach that is suggested in this lab is the following: 
* 3D printed base for the enclosure
  * Standoffs to mount circuit board through mounting holes
  * O-Ring to seal lid - Consider the following 60mm
    [o-ring](https://www.amazon.com/gp/product/B000FN0ZNE/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). This
    o-ring is 3mm thick. To design a groove for this o-ring, you
    should use 60mm for the inner edge of the groove and 65mm for the
    outer edge. The depth should be half of the o-ring thickness or
    1.5mm.
  * Screws to mount the circuit board and the the lid. The same screw
    can be used for both. Consider using the following [screw with a
    hex drive button
    head](https://www.microfasteners.com/stp0206-2-x-3-8-button-head-hex-drive-sheet-metal-screws.html). This
    screw works well with a 1.9mm diameter hole that is 15mm deep.
  * Rubber plug to allow access to the 3 pin connector. Consider the
    following [20mm rubber plug](https://www.amazon.com/gp/product/B07QJ3ZCGF/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). This plug will fit into a 12.5mm hole
    that you can make in the bottom of your enclosure.
* Laser cut lid made of clear acrylic plastic. 

## 5.0) Design Thoughts

You designed your circuit board with most of the parts on the top
side. The light sensor is on the back side. The implication of this
choice is that the board will be mounted such that the light sensor
will be exposed to the clear lid.

Standoffs can be printed into the base to lift the board up off the
battery holder. Make sure that there will be enough room between the
light sensor and the lid. You should assume that the o-ring will be
fully compressed to the upper edge of the enclosure.

Make sure to determine the exact location of the center of the 3-pin
communication connector. This is the center of the middle pin on the
connector. You should then center the 12.5mm hole at this point in the
enclosure. This will allow a wire with a plug to be inserted to
communicate with the board.

## 6.0) What to turn in

You should create a folder named **Lab9** in your course repository with the
following documents. 

* (75 pts) Design files for the enclosure 
  * Submit a screen shot image of a 3D rendering of your enclosure.
* (25 pts) OpenSCAD design files for the lid
  * Submit a screen shot image of a 3D rendering of your lid.






 
