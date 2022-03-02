# Lab 8: Board Placement and Layout

## 1.0) Overview

In this lab, you will be continuing the work that you completed last
lab. You should have a schematic that passes design rule checks along
the packages assigned to each symbol. When you bring the components
into the layout editor, the tools should look like the following:

![pcbnew](images/pcb.PNG)

## 2.0) Board Outline 

You should create a round board outline that is 50mm in diameter. To
add this outline, create a graphical circle on the "Edge.Cuts"
layer. To get an exact 50mm circle, you should change the grid to a
coarse value such as 5mm and then look at the coodinates near the
bottom on the interface.

![boardoutline](images/board_outline.PNG)

You can look at your empty board on the 3D viewer that can be found in
the view->3D viewer menu.

![3Dview](images/3d_view.PNG)
    
## 3.0) Placement

The board is now ready to place. The following is a guide to placing
the different components. The light sensor and the decoupling
capacitors will go on the bottom side and everything else will go on
the top of the board.

### 3.1) Mounting Holes 

Place the mounting holes at points where the center of the holes are
5mm from the edge of the board. The holes should be at the N, E, S,
and W directions. This job will be easier if the grid is still set at
5 mm.

![holes](images/mounting_holes.PNG)

### 3.2 Board Power

Place the battery connector in the center of the
topside. Additionally, place the 4-pin power monitor board connector
and the jumper. You will need to edit the properties of the 4-pin
connector to rotate it to a position that is not 0,90,-90, or 180
which can be achieved with the "r" key. Other values can be entered by
accessing the properties menu by typing "e" when hovering over the
connector. Additionally, you will want to change the grid to something
finer than 5mm to place the connector.

![powerplacement](images/power_place.PNG)

![menu](images/edit_menu.PNG)

### 3.3 Processor Core, Debug Interface, and Oscillator

Add the processor core to the board and make sure that the decoupling
capactitors are directly under the processor. Recall that to flip a
part between the top and bottom or vice versa, use the "f" key.

Place the test points for the clocks (TP2 and TP11 near their source). 

As a side note, you will notice that some of the parts that were
placed earlier have moved in the following image. This is a natural
consequence of the placement process. As you get more parts on the
board, you will find that the airwires are shorter by moving or
rotating components.

You will also notice that the reference designators are not placed
properly yet. This is typically best to leave until the
end. Optimizing reference designator position should not be done until
the component placement and routing has been finalized.

![microcore](images/microcore.PNG)


### 3.4 UART Connector

You should add the UART connector along with the associated current
limiting resistors. You will need to rotate the connector using the
same technique that you used to rotate the power connector.

![uartconn](images/uart_conn.PNG)

### 3.5 Light Sensor

The light sensor will go on the back of the board. It is this side of
the board that will be exposed to the sky. You should look at the
[datasheet for the
tsl237](https://ams.com/documents/20143/36005/TSL237_DS000156_3-00.pdf)
to make sure that the rotation is correct on the part. Additionally,
the solder connections for the part should not be under the battery
connector. The leads should be used to extend the part to the center
of the board. The placement is not critical other than to make sure
that the leads are long enough to make it to the center of the board. 

It is easy to get confused on the orientation because you are working
on the back side of the board by looking through the board. It may be
helpful to use the 3D viewer to confirm that the part is oriented
correctly. Note that in the example, a small circle was created on the
B.SilkS layer (bottom silkscreen). This circle is used to mark the
ground pin on the sensor so that it is obvious in the 3D viewer.

![lsplaced](images/ls_placed.PNG)

![placed](images/placed_3d.PNG)

You will note that in the 3D view, some components will be rendered
with mechanical models and some will not. Not all packages have a 3d
model. It is possible to create models for all of the parts using a
tool such as FreeCAD. However, this is not required in our case.

## 4.0) Routing

From the placement, you should have noted the white rubber band like
wires connecting the compoents. These are called airwires. Airwires
represent the logical connections between parts of the system. The
process of routing involves replacing the airwires with copper traces.

### 4.1) Design Rules

One of the first items of business before starting to route is to set
the design rules for the board supplier that you intend to use. Many
of the vendors have similar rules. This being said you should always
confirm the rules before routing the board. 

For this class, we are going to design for OSH Park: [design
rules](https://docs.oshpark.com/design-tools/kicad/kicad-design-rules/). Follow
this setup guide to ensure that your design will be compatible with
the OSH Park service.

![designrules](images/design_rules.PNG)

### 4.2) Power and Ground Planes

This design will use only 2 layers. To reduce the impedance of the
connections to power and ground, copper fills will be assigned to
these nets.

![copperfill](images/copper_fill.PNG)

By click the fill button and then clicking at a point to the left and
above the board. You will see the following menu.

![fillassignment](images/fill_assignment.PNG)

Note that GND has been assigned to the F.Cu or the top copper layer. The choice of which layer to make power or ground is not always obvious. We will try to route the board with this this choice. We can change it later if necessary.

Draw a polygon that surrounds the board. Repeat the process for VDD on the bottom layer. 

![rawplanes](images/raw_planes.PNG)

The "b" command will recompute the planes. You can then make the
planes visible using the left side menu.

![planesvis](images/planes_vis.PNG)

Turn off the plane visibility for now. We will regenerate the planes
and view them periodically. This will allow us to see how the traces
that are being added are chopping up the plane.

### 4.3) Routing Traces 

Routing traces is typically the most time consuming part of the layout
process. You can start routing an airwire by hovering over the wire
and pressing "x". While routing you can press "v" to switch from the
top to bottom or vise versa using a via. If you are not routing, the
"v" key will allow you to start on the opposite side of the board.

For connections to one of the planes. You can typically just run a
wire away from the part and then connect it to the plane with a
via. You will notive that thru-hole parts like the light sensor will
already be connected to the ground plane through a spoked set of
traces called a thermal via. This is done to make it easier to solder. 

You will notice that while routing, the current number of unrouted
wires will be displayed. Your challenge is to get this number to 0.

![unroutes](images/unroutes.PNG)

The next step is for you to start routing traces until the board is
completely connected. You should periodically hit the "b" key to
regenerate the power and ground planes. The plane can become
fragmented which will cause unconnected islands of copper to
emerge. If you notice that the number of unconnects increases when the
planes are regenerated, this means that that part of the plane has
been cut off. To fix this issue, you can either try to find a way to
move traces to reconnect it or you can directly connect it to another
portion of the plane using vias and traces.

![boardrouted](images/board_routed.PNG)

### 4.4) Clean-Up Silkscreen 

You will want to make sure that the silkscreen letters are not
overlapping pads or hanging off the board. It is also desireable for
the silkscreen to not overlap vias. However, the letters will
typically be visible but wavy if they cross a via. You should open the
3D viewer to assist in tracking down problems with the silkscreen.

When you find an issue, you can select and then move the silkscreen
item.

![silkissue](images/silk_issues.PNG)


### 4.5) Design Rules Check

Click the little bug icon to run the design rules checker. 

![drc](images/drc.PNG)

When you click "Run DRC", the rules will be checked. If you have any
failures here, you should go back and reroute this section to get rid
of the error. Failure to correct errors here can lead to delays in
your board production or even production errors such as shorts/opens.

![drcresults](images/drc_results.PNG)

**Congratulations your board is complete! You would be ready to order** 

## 5.0) Ordering Process (Not Required to Order Board) 

Because of the unique issues with access to the IU Campus this spring,
you are not required to order your boards. However, this information
is provided to demonstrate the ease of purchasing the board from this
point.

Go to the [Osh Park site](https://oshpark.com/). Click on "Browse For
Files". Browse to the folder with your design and upload the
**kicad_pcb** file.

![oshweb](images/osh_web.PNG)

## 6.0) What to turn in

You should create a folder named **Lab8** in your course repository with the
following documents. 

* (85 pts) Completed Kicad PCB (All related Kicad Files) 
* (15 pts) Screen shot from the Osh Park website showing the cost of 3
  copies of your board.








 
