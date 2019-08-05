These controls are true and false indicators that can be used for settings. Mutiple checkboxes can be selected.

### myData configuration

  The follow are the subkeys that can be individually set for each control:
*   "label" - the text that will be displayed in the button
*   "selected" - boolean that determines of the switch has been selected; default = false
*   "iconunchecked" - icon that will be used to indicate that clicked is false; default = controlIconB
*   "iconchecked" - icon that will be used to indicate that clicked is true; default = controlIconA
*   "uncheckedicon" - color of the icon that is displayed when clicked is false; default = controlIconColor
*   "checkedicon" - color of the icon that is displayed when clicked is true; default = controlHiliteColor
*   "min" - lowest possible value for this control; default =  0
*   "min" - highest possible value for this control; default =  100
*   "value" - the current numeric value; default =  50
*   "step" - the amount incremented or decremented from the value; default =  5
*   "labelcolor" - color of the label text displayed; default = controlTextColor
*   "textsize" - font size for label text; default = controlTextSize
*   "textfont" - font for label text; default = controlTextFont

  Unless specified above, the value is set to "default"