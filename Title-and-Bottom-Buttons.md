This section is universal to all controls. These properties can set to display a title at the top of the box and/or 1-3 buttons at the confirm of the box. The working area is automatically resized to exclude these areas.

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

### showConfirmButtons  "Show confirm Buttons"
* Boolean value, when true displays the confirm series of buttons.
* Default = true

### confirmButtonTextSize  "Confirm Button Text Size"
* Sets the the size of the text on the confirm buttons. All the buttons will have the same text size.
* Default = 13

### showButtons  "Confirm Buttons-Number"
* Specifies the number of buttons (1-3) to be displayed at the confirm of the panel.
* Default = 2

To assign the text to be displayed on each of the three buttons:

### button1Text  "Confirm Button 1 Text"
* Default = "OK"

### button2Text  "Confirm Button 2 Text"
* Default = "Cancel"

### button3Text  "Confirm Button 3 Text"
* Default = "Other"

### confirmButtonAlignment  "Confirm Button Alignment"
* Specifes the alignment of the buttons on the bottom. Options are left, center and right. This affects only the placement of the buttons, the text is always centered within the button.
* Default = "Right"

### confirmButtonWidth  "Confirm Button Width"
* Sets the exact width of each button at the bottom. All buttons will be the same size.
* Default = 60

### confirmButtonHeight  "Confirm Button Height"
* Sets the exact height of each button at the bottom. All buttons will be the same size.
* Default = 30

### confirmButtonBuffer  "Confirm Button Buffer/Offset"
* Adds a buffer between the confirm row of buttons and the edge.
* Default = 3

### confirmButtonBackColor  "Confirm Button Background Color"
* Sets the background fill color of the confirm buttons. All buttons will be the same color.
* Default = "back"

### confirmButtonTextColor  "Confirm Button Text Color"
* Sets the text color of the confirm buttons. All buttons will be the same color.
* Default = "fore"

When a confirm button is pressed, "buttonPressed" is posted with the corresponding number, so a script like this can be used in the widget:

```
on buttonPressed pNum
  if pNum is 1 then
    okayWasPressed
  else if pNum is 2 then
    cancelWasPressed
  end if
end buttonPressed
```
