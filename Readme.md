# About
A script to read a `.pdf` file with vector graphics and inject postscript code to specific coordinates, based on a indicator line in the `.pdf`.
The injected postscript can potentially be a code block, depicting a logo for example, rather than just a string which is used in this script.

The script also counts and prints how many inserts there has been. It is a measure to double check nothing has been missed by accident.

The application is set to surveil a folder and add the markings to an incoming `.pdf`, and output a new `.pdf` file with the added string or mark.

The use case for this application is for example to automate adding a marking to a large format print or a lot of small files, that needs the same type of mark.
The mark can potentially be a variable pulled from anything the python script can talk to, for example today's date.

The example below inserts a text and a graphic from an `.eps` file.

# Functionality
The code has at the moment hard coded what should be added on each layer. Therefore the layer "Mark1" Gets the specified text: "In Red" and the external .eps drawing is inserted in front of the text.

The line indicator on a mark "Mark1" layer in the pdf, should be placed beneath the graphics, or be colored in the same color so it is not seen above the desired graphics.

The added text/graphic that will be placed goes on top of everything else so no special care needed here.

## String injection
The `.pdf` should contain a line on a specific named layer, in this case we use the names `Mark1-Mark4`. 
The script searches for these specific layers and adds the string defined here:
```python
if mark_navn[i] == "Mark1":
			gs_command_temp.append(f"-sGet_Text{i}=In Red")
			y += 1
		elif mark_navn[i] == "Mark2":
			gs_command_temp.append(f"-sGet_Text{i}=In Yellow")
			y += 1
		elif mark_navn[i] == "Mark3":
			gs_command_temp.append(f"-sGet_Text{i}=In Blue")
			y += 1
		elif mark_navn[i] == "Mark4":
			gs_command_temp.append(f"-sGet_Text{i}=In Green")
			y += 1
```

## Mark Injection
In this script the marking injected to the `.pdf` is a post script graphic of a start in the `.eps`format.
This is injected directly in post script code:
```postscript
				%x y string stringwidth pop 2 div 25 add sub translate
				x 15 add y translate
				/showpage {{}} bind def
				90 rotate
				(mark.eps) run
```

## Rotation
Based on the direction of the line added to the graphic, a vector is calculated and the added string or marking is rotated in the given direction.
```python
if 135 > result_degree > 45:
				direction.append("down")
			elif 315 > result_degree > 225:
				direction.append("up")
			elif 225 > result_degree > 135:
				direction.append("left")
			else:
				direction.append("right")				
```

# Post script code
The post script codes defines a a function or procedure for each direction for both the insertion of a mark and a string.

**The `/mark`** procedure takes four arguments off the stack (x, y, string, and direct), places an external Encapsulated PostScript file (mark.eps), and rotates it depending on the direction specified.

**The `/center`** procedure takes the exact same four arguments (x, y, string, direct) and draws text offset by 25 points in the specified direction, oriented to match the graphic placed by /mark.

**The `/EndPage`** section is where python via Ghostscript inserts the calls to the above procedures, giving string variables and coordinates.

Ghostscript is the interpreter used to actually output a pdf with the info from our python script.

# Examples in and output
**Input example**, where the green graphics has been drawn and is a done .pdf vector graphics file, it could be anything and be more complicated.
![images](/Images/all_input.png)
Here we have, as you can see below, colored the lines where the text and logo insertion is gonna be placed. the Lines is on the right corresponding layers.
Normally They are to be colored the same as the above object, or to be put at the bottom of the object list, so the "color" is not seen.
As an example we have also rotated the lines to show it still works with the insertions.
![images]/Images/zoom_input.png)

**Output example**, where the program has run, it has added an .eps "star" from a sepperate file. It vould be a logo or a watermark that should always be added to a product.
![images](/Images/all_output.png)
It has also drawn a text on the line in the layer specified by the user. The size and Font of the text is hardcoded but can be changed, just remember to configure Ghostscript.
The text could be a time indicater which always changes, making the finished product much faster to produce (and more precise).
![images](/Images/zoom_output.png)

# Improvements
* A configuration file to define what to be inserted.
