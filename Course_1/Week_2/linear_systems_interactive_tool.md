# Interactive Tool: Graphical Representation of Linear Systems with 3 variables

This is an ungraded interactive tool to develop your understanding of the material. You can change the values to visualize any linear system with 3 variables. Use the mouse controls to rotate the plot or zoom in/out.

## Your task: Interact with the graph system above to complete the following:

### Select "Number of Solutions" equals One:

Take a look at the system of equations and the graph. Do all 3 planes on the graph intersect? Click and hold on the graph system and move your mouse around to rotate the graph and observe the intersection of all three planes.

### Select "Number of Solutions" equals None.

How would you describe the intersections of planes, compared to what you saw in the previous case?

Can you find any point where all three planes intersect? How about for pairs of planes?

### Select "Number of Solutions" equals Infinite and select "line" from the dropdown menu.

Rotate the graph to get a feeling of how the planes need to be oriented and positioned to achieve this case.

Change the value after the "==" in one of the equations. This should just move the plane, but not rotate it. How does the number of solutions change? is this similar to any of the cases you have seen before?

### Select "Number of Solutions" equals Infinite and select "plane" from the dropdown menu.

Now you only see one plane. Why do you think that is? Think of how you can achieve two planes overlapping, then you can extend this thinking to three planes.

Check the equations. Do you notice any similarities among them?

### Select "Number of Solutions" equals Infinite and select "all space" from the dropdown menu.

What do you see now?

Look at the equations. What do they describe? (Think of what x, what y or what z could solve any of these equations)

Great job!! Now play around with the plugin as much as you like. You can change the equations as you like. Try to find different cases outlined above by editing the equations.


```
Create a single-file HTML page (with embedded CSS and JavaScript) that visualizes systems of 3 linear equations in 3 variables as planes in 3D space.

Requirements:

- Use Three.js (load from CDN) for the 3D rendering.
- Display three planes corresponding to equations of the form:
  a1*x + b1*y + c1*z = d1
  a2*x + b2*y + c2*z = d2
  a3*x + b3*y + c3*z = d3

- Provide editable number inputs for all 12 coefficients (a1,b1,c1,d1, ...).
- Color the planes distinctly (e.g. orange, blue, green) with partial transparency so intersections are visible.
- Allow orbit controls: mouse drag to rotate, scroll to zoom.
- Compute and display the solution type:
  - Unique solution (one point)
  - Infinite solutions (line or plane)
  - No solution
- When there is a unique solution, show the intersection point as a marker and display its coordinates.
- When there are infinite solutions along a line, show the line of intersection.
- Include a "Reset" button that restores a default example system.
- Add a simple grid and axes (x, y, z) for reference.
- Make the UI clean and educational: show the current equations clearly and briefly explain what the user is seeing.

Optional nice-to-haves:
- Preset buttons for common cases (unique solution, parallel planes, coincident planes, etc.).
- Parametric solution display when there are free variables.

Output a complete, self-contained index.html file that works when opened in a modern browser.

```



These are interactive browser tools for visualizing systems of 3 linear equations as planes in 3D:

3D Linear Algebra Visualizer (best match)
[meiqimichelle.github.io/linear-systems-visualizer](https://meiqimichelle.github.io/linear-systems-visualizer/)

Editable coefficients for three planes (ax + by + cz = d)
Mouse rotate + scroll zoom
Built with Three.js
Source: [GitHub](https://github.com/meiqimichelle/linear-systems-visualizer)
Linear System 3D Visualizer (Streamlit + Plotly)
[linear-system-3d-visualizer-by-rudra.streamlit.app](https://linear-system-3d-visualizer-by-rudra.streamlit.app/)

Supports both 2-variable (lines) and 3-variable (planes) systems
Shows solution type (unique / infinite / none)
Source: [GitHub](https://github.com/Rudra-G-23/Linear-System-3D-Visualizer)
Systems of 3×3 Equations interactive applet (classic)
[intmath.com/matrices-determinants/systems-equations-interactive.php](http://intmath.com/matrices-determinants/systems-equations-interactive.php)

Toggle individual planes on/off
Drag to rotate, zoom with mouse wheel
Includes several pre-set example systems
GeoGebra 3D Calculator
[geogebra.org/3d](https://www.geogebra.org/3d)

Extremely flexible: you can define planes with equations, points, or normal vectors and explore intersections freely.


