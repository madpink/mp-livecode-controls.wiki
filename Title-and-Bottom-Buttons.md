This section is universal to all controls. These properties can set to display a title at the top of the box and/or 1-3 buttons at the bottom of the box. The working area is automatically resized to exclude these areas.

### showTitle  "Show Title at Top"
* Boolean value, when true displays the title. 
* Default = true

### titleText  "Title Text"
* The text displayed in the title. 
* Default = "Settings"

### titleSize  "Title rect offset"
* Adds a buffer area to the top of the title from the edge. 
* Default = 2

### titleTextFont  "Title Font"
* Font to be used in the title. 
* Default = "Arial"

### titleTextSize  "Title font size"
* Size of the font used in the title. 
* Default = 23

### titleTextColor  "Title Color"
* Sets the color of the text in the title. 
* Default = "border"

### showBottomButtons  "Show Bottom Buttons"
* Boolean value, when true displays the bottom series of buttons. 
* Default = true

### bottomButtonTextSize  "Bottom Button Text Size"
* Sets the the size of the text on the bottom buttons. All the buttons will have the same text size. 
* Default = 13

### showButtons  "Bottom Buttons-Number"
* Specifies the number of buttons (1-3) to be displayed at the bottom of the panel. 
* Default = 2

To assign the text to be displayed on each of the three buttons:

### button1Text  "Bottom Button 1 Text" 
* Default = "OK"

### button2Text  "Bottom Button 2 Text" 
* Default = "Cancel"

### button3Text  "Bottom Button 3 Text" 
* Default = "Other"

### bottomButtonAlignment  "Bottom Button Alignment"
* Specifes the alignment of the buttons on the bottom. Options are left, center and right. This affects only the placement of the buttons, the text is always centered within the button. 
* Default = "Right"

### bottomButtonWidth  "Bottom Button Width"
* Sets the exact width of each button at the bottom. All buttons will be the same size. 
* Default = 60

### bottomButtonHeight  "Bottom Button Height"
* Sets the exact height of each button at the bottom. All buttons will be the same size. 
* Default = 30

### bottomButtonBuffer  "Bottom Button Buffer/Offset"
* Adds a buffer between the bottom row of buttons and the edge. 
* Default = 3

### bottomButtonBackColor  "Bottom Button Background Color"
* Sets the background fill color of the bottom buttons. All buttons will be the same color. 
* Default = "back"

### bottomButtonTextColor  "Bottom Button Text Color"
* Sets the text color of the bottom buttons. All buttons will be the same color. 
* Default = "fore"

When a bottom button is pressed, "buttonPressed" is posted with the corresponding number, so a script like this can be used in the widget:

```
on buttonPressed pNum
  if pNum is 1 then
    okayWasPressed
  else if pNum is 2 then
    cancelWasPressed
  end if
end buttonPressed
```