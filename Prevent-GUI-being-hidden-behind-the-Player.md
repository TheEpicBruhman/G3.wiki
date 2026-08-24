## Capping the player's minimum zoom

The issue of your GUI hiding behind the Player can occur if the player zooms in close to first person

Due to this, G3 has a special way to handle this

You can set a custom property (Using [g3Gui:CustomProperty()](https://github.com/TheEpicBruhman/G3/wiki/General-methods-of-G3-objects#g3anycustompropertykey-string-value-nil-customcallback--g3any-g3any-oldvalue-nil-newvalue-any---)) with key "minZoom" to a G3 GUI (typically 0.5 - 128)\
Every frame, G3 searches through all ENABLED gui, and sets the minimum zoom to the largest one found (default 0.5)

This has an EXTREMELY small performance footprint, despite doing thousands of checks a second (If high fps / high # of GUIs)

If you wish to turn this functionality off, you can go into the G3 Config file (G3.G3 Config), and do `c.minZoom = false`