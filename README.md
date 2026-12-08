# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 14-10-2026

## AIM: 

To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE: 

 1.  Launch Autodesk Fusion 360 and start a new design from the File menu
(or the New Design option on the start screen). Choose the Top view (XY
Plane) as the sketch plane, then click Create Sketch so the canvas
switches to a flat, top-down view.

<img width="396" height="390" alt="image" src="https://github.com/user-attachments/assets/dcbe4feb-ca02-423b-ac18-b9476de308ba" />

2. Using the Line tool, draw a horizontal reference line starting from the
sketch origin (centre point). Mark two points on this line and use Sketch
Dimension to fix the distance between them at exactly 56 mm. These two
points will locate the centres of the circular features at the ends of the base
plate, so check that both lie on the line and that the first point is anchored
to the origin.

3. With the Centre Diameter Circle tool, click on each of the two points and
draw a Ø36 mm circle (R18). Inside each one, draw a concentric Ø16 mm
circle by clicking the same centre point again. Then apply the required
dimensions using Sketch Dimension, confirming that each circle is fully
constrained (the sketch lines turn black).

4. Use the Line tool to connect the two Ø36 mm circles along their top and
bottom edges, starting at the top of the first circle and ending at the top of
the second, then repeating along the bottom. Apply a Tangent constraint at
all four end points so that each line meets its circle smoothly, with no
corner or kink at the joint.

<img width="477" height="383" alt="image" src="https://github.com/user-attachments/assets/92780385-ce76-4825-a038-7c5a0664af91" />

5. Use the Trim tool to remove the unwanted segments: the inner halves of
the two Ø36 mm circles and the reference line lying inside the profile.
Hover over each segment to preview what will be removed before clicking.
The result should be a closed, slot-shaped base outline containing two
Ø16 mm holes. Click Finish Sketch to exit the sketch environment.

<img width="487" height="282" alt="image" src="https://github.com/user-attachments/assets/a9237751-b4c6-4f10-9505-0ac26e121b88" />

6. Select the base profile (the region between the outer outline and the two
holes) and click Extrude. Enter an extrusion distance of 8 mm in the
Distance field, keep the direction upward, and click OK to create the 8 mm
thick base plate.

7. Select the top face of the base plate and click Create Sketch to start a new
sketch on it. Using the Rectangle tool, draw a 40 mm × 10 mm rectangle
for the vertical block. Use Sketch Dimension to position it 10 mm from the
edge of the base, and check that it is centred on the plate as shown in the
isometric drawing.

8. Click Finish Sketch, then select the rectangle and use Extrude to raise it
upward by 32 mm. Make sure the operation is set to Join so that the block
merges with the base plate into a single body.

<img width="442" height="482" alt="image" src="https://github.com/user-attachments/assets/1f984816-bf4e-4022-b3d1-67ce7f0dfd9c" />

9. Select the top face of the vertical block and start a new sketch on it.
Draw a Ø30 mm circle to its left, positioning the circle's centre 32 mm from the
rectangle. Use Sketch Dimension to specify both the diameter and the
centre distance so the sketch is fully defined.

10. Draw lines between the circle and the rectangle along the top and
bottom edges. Add Tangent constraints where the lines meet the circle,
then trim away the extra segments to close the profile. Click Finish Sketch,
then extrude the profile by 10 mm to create the horizontal arm and circular
boss.

<img width="470" height="341" alt="image" src="https://github.com/user-attachments/assets/57194d98-b5d0-4ec0-8e1f-945a9dc76818" />

11. Select the top face of the boss and create a sketch on it. Draw a Ø20 mm
circle concentric with the existing Ø30 mm circle by snapping to its centre
point. Finish the sketch, then use Extrude with the Cut operation and set
the extent to All (or a distance greater than the 10 mm thickness) so that a
clean through hole is formed.

12. Start a sketch on the side face of the vertical block. Draw a right-angled
triangle between the base plate and the block to define the supporting rib,
with one leg along the base plate and the other along the block. Finish the
sketch, set the rib thickness to 12 mm in the Extrude dialog and extrude
the profile to form the rib.

13. Inspect the model from several angles and verify the Ø16 mm and Ø20
mm holes, the 8 mm base thickness, the 32 mm block height, and the rib
position. Once everything matches the given isometric drawing, save the
finished model using the required file name.

14. Open the Drawing workspace and create an ISO-standard drawing.
Place the Front, Top, Side, and Isometric views, apply the required
dimensions, and review each view for correct alignment and completeness.
Finally, save the drawing.


## INPUT:

<img width="483" height="395" alt="image" src="https://github.com/user-attachments/assets/2ac83ed1-e574-4236-9c60-db34c68a8854" />

## OUTPUT:

<img width="640" height="482" alt="image" src="https://github.com/user-attachments/assets/f7ae2a3a-8819-48b8-87b9-6a16e11fe93b" />


<img width="625" height="443" alt="image" src="https://github.com/user-attachments/assets/2220657e-e326-4002-8f94-9d35a3ab912b" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


