### iconData - "Array of Icon Pathes"

This property is an array which can contain SVG pathes to be used as icons in your controls.

Using icons:

Icons can be initially set in the controlIconA and controlIconB propeties. They can be individually set in each control that uses them.

To use the icons provided in Livecode's library, use the following format: "builtin:ICONNAME" for example: "builtin:cogs"

Using iconData:

Example of setting two icons using just one level:
```
put tPath1 into tData["myprettyicons"]["exampleone"]
put tPath2 into tData["myprettyicons"]["exampletwo"]
set the iconData of widget "Uber-Controls" to tData
```

To use an icon from iconData:
`icondata:myprettyicons:exampleone`

Using icons from iconData can be used by specifying how many levels and then the family/category information.

An actual icon path can be specified in a control.
