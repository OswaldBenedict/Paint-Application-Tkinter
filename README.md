# Paint-Application-Tkinter

# Requirements Completed:
# 1. Bigger Brush Range
   I adjusted the brush range from 30 to 100
   
   ![Slider](Screenshots/Slider.png)
   
   to change the brush range from 30 to 100, i just change the value of to= variable into 100

# 2. Filled shapes
   I added a filled shape checkbox (fill_var) which controls whether the shapes are filled with a color and has preview_fill() and image_fill() helpers which returns the fill color for the canvas preview and saved image
   ![Filled Shape](Screenshots/fill_shapes.png)
   
   ![fill Helper](Screenshots/fill_shapes_helper1.png)
   ![Fill Helper](Screenshots/fill_shapes_helper2.png)

# 3. Extra Shape Tool (star)
   I added a star shape tool which draws a 5-point star inside the box you drag. The star_points() calculates the corners to make the star
   ![Star Shape](Screenshots/Star_shape.png)
   
   I also added a star shape on the preview_shape_drawing(event) function
   ![Star Tool](Screenshots/Star_tool.png)
   

# 4. Confirm before clearing:
   I added a confirmation dialogue box to check if the user wants to clear the canvas or not. Yes clears the canvas and No leaves the drawing as is.
   I just added a message box inside the clear_canvas
     
   ![Clear canvas](Screenshots/Clear_canvas.png)

# 5. Quick Colors
   I added 6 quick color buttons on which it changes the current drawing color immediately without having to select in the change color button.
      ![Quick Colors](Screenshots/Quick_Color2.png)
      ![Quick Color](Screenshots/Quick_Color.png)

   I also added a set_quick_color() function so that the current drawing color is immediately replaced when a quick color is clicked
   
   ![Set Quick Color](Screenshots/Set_Quick_Color.png)

# UI Design
   ![UI Design](UI_Design.png)
