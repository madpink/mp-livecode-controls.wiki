appData is a array which will store data, and is used for testing and debugging while editing the LXB file.

### Storage (still in progress):
appData will contain stored control sets, property sets and themes. This will allow a single widget to be used for multiple controls and allow for different color schemes.

### Testing/Debugging:
When making changes to the widget's extension file, appData can be used to save variable information at different stages in order to find problems.

To start a new debugging key use the "clearDebugInfo" command. This will create or empty a key in appData and specify that key for holding all the subsequent debug subkeys and values.
Example:

`clearDebugInfo("bbar_test")`

To add a subkey and value to appData:

`addDebugInfo("control1_text_width",mControlTextWidth)`

So this will be stored like this:

`appData["bbar_test"]["control1_text_width"]`

A rectangle can be stored using the rectToFlatLine handler:

`addDebugInfo("control1rect",rectToFlatLine(mControlRect))`

The result will look like this:

`top: 10, bot: 30, left: 15, right: 55, hgt: 20, wdt: 40`
