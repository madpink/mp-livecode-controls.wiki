Name: controlOutput
Type: Property
Syntax: get the controlOutput of <widget>

Summary: Output from Controls

Description:
Lists any output from controls. For example, lists values of all sliders.

Name: sendMessage
Type: Property
Syntax: set the sendMessage of <widget> to true
Syntax: get the sendMessage of <widget>

Summary: Allow messages to be posted

Description:
If set to true, the userAction message will be posted with user interaction.

Name: inputData
Type: Property
Syntax: set the inputData of <widget> to <string>
Syntax: get the inputData of <widget>

Summary: Data - Text for Configuration (EXPERIMENTAL)

Description:
Text based data which will be parsed into myData. This will completely overwrite myData, so make sure to include all data.
The format is:

controlNumber;;property;;values

Examples
1;;label;;This is control one
1;;value;;20
2;;label;;This is control two
