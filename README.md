# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Create a New Design and Initial Sketch

1.Open Autodesk Fusion 360 and create a new design
2.Select the XY plane and click Create Sketch
3.Draw the horizontal and vertical reference lines through the origin.
4.Select the Line and Circle tools to create the initial reference geometry.
5.Apply the required dimensions according to the given engineering drawing

<img width="1163" height="781" alt="Screenshot 2026-11-23 084647" src="https://github.com/user-attachments/assets/e29823a3-0ed1-477b-b52a-62f33d1b91ae" />

## Step 2: Create the Main Outer Profile

1.Draw a semicircular profile at the left end using the Arc tool.
2.Set the radius of the rounded portion to 16 mm (R16).
3.Connect the curved portion to a rectangular profile.
4.Set the main body dimensions according to the front view.
5.Apply the required 36 mm and 52 mm dimensions as indicated in the drawing.
6.use the Coincident constraint to connect the lines and arcs properly.
7.Finish the sketch after checking the outer boundary

<img width="650" height="697" alt="Screenshot 2026-11-24 200735" src="https://github.com/user-attachments/assets/3a492d54-811e-4860-aa6c-5eab0b4f9401" />

## Step 3: Extrude the Main Body

1.Select the completed outer profile.
2.Navigate to the Solid workspace.
3.Select Create Extrude.
4.Enter the overall body width of 40 mm as indicated in the right view
5.Select the appropriate extrusion direction.
6.Click 0K to generate the main 3D body.

## Step 4: Create the Circular Hole

1. Select the rounded end face of the main body.
2.Start a new sketch on the selected face
3.Draw a circle of 16 mm diameter @16).
4.Position the circle at the centre of the rounded end
5.Apply the required dimensional constraints
6.Finish the sketch and use Extrude Cut or the Hole command
7.Select Through All to create the circular hole.

<img width="697" height="460" alt="image" src="https://github.com/user-attachments/assets/6d26a3e0-c4df-46d8-bcc0-c9d670ea8394" />


## Step 5: Create the U-Shaped Slot

1.Select the top face of the main body.
2.Start a new sketch on the selected surface
3.Draw the internal rectangular slot profile.
4.Set the slot width to 18 mm
5.Maintain an 11 mm thickness for the upper and lower arms
6.Use the required 52 mm dimension to define the slot length.
7.Ensure that the slot profile is properly aligned with the main body.

## Step 6: Perform the Slot Cutting Operation

1.Select the completed slot profile.
2.Navigate to Create Extrude.
3.Choose the Cut operation
4.Set the cutting depth according to the drawing
5.Confirm the operation to create the U-shaped opening.
6.Inspect the slot to ensure that both arms are uniform
7.Verify that the end connecting portion remains intact

<img width="700" height="553" alt="image" src="https://github.com/user-attachments/assets/3f6500f0-ed0b-4b82-92ef-aec7744a842d" />

## Step 7: Create the Cylindrical Extension

1.Select the right-side face of the main body.
2.Start a new sketch on the selected face
3.Draw a circle Of 18 mm diameter @18).
4.Position the circle at the centre Of the side face.
5.Apply concentric or dimensional constraints as required
6.Finish the sketch and select the circular profile.
7.use the Extrude command to create the cylindrical extension
8.Set the extension length to 32 mm
9.Select Join and confirm the operation.

## Step 8: Apply Final Modifications

1. Inspect the complete model from different viewing angles.
2. Verify the circular hole and U-shaped slot.
3. Check the alignment of the cylindrical extension
4. Apply Fillet or Chamfer operations wherever required
5. Remove unwanted sketch geometry and check for modelling errors
6. Ensure that all features are properly connected

   <img width="480" height="755" alt="image" src="https://github.com/user-attachments/assets/d095bbbe-02f0-446b-bbc9-3457f3a4bbec" />

## Step 9: Generate the Engineering Drawing

1.Navigate to Design Drawing From Design.
2.Select the appropriate drawing sheet and units
3.Place the front view of the component.
4.Insert the top view to display the U-shaped slot.
5.Add the right-side view to represent the cylindrical extension
6.Adjust the scale and alignment of all views
7.Ensure that hidden lines and centre lines are displayed correctly.

## Step 10: Add Dimensions and Save the Final Design

1.use the Dimension tool to add the required linear dimensions
2.Add the m 6 circular hole dimension
3.Include the ø18 cylindrical extension dimension.
4.Mark the R16 rounded-end radius.
5.Add the 40 mm width, 32 mm extension length and 18 mm slot width
6.Include the remaining 11 mm, 36 mm and 52 mm dimensions
7.Check all draw'ing views for dimensional accuracy.
8.Save the final CAD model and engineering drawing.

<img width="705" height="672" alt="image" src="https://github.com/user-attachments/assets/e975251f-c86e-4207-acf8-f9cce4b0c3dc" />


## SKETCH:

<img width="712" height="438" alt="image" src="https://github.com/user-attachments/assets/4c754e03-a93d-475b-a4ba-a34eb9695942" />

## OUTPUT:

<img width="693" height="487" alt="image" src="https://github.com/user-attachments/assets/ef5bb87d-9c78-4d38-869f-509bd73b9191" />

## RESULT:
Thus, 3D model is created from orthographic projection.
