
There has been a lot of prebaked methods to make using G3 easier. 

**Some are on gui only (g3Gui), some on parts only (g3Part), and some on both (g3Any)**

[Methods on all g3 objects](https://github.com/TheEpicBruhman/G3/wiki/General-methods-of-G3-objects#g3any)

[Methods only on g3Guis](https://github.com/TheEpicBruhman/G3/wiki/General-methods-of-G3-objects#g3gui)

[Methods only on g3Parts](https://github.com/TheEpicBruhman/G3/wiki/General-methods-of-G3-objects#g3part)

***

# g3Any

## g3Any:CustomProperty(key: string, value: ~nil, customCallback: (g3Any: g3.any, oldValue: ~nil, newValue: any) -> ()?)

Used as a constructor to add custom properties to the specific g3Any

Mostly an internal function, although you may find some use in it

Optionally define a custom callback when that value changes. On callback, passes the object, the old value, and the new value\
This callback happens before the actual value is changed

***

# g3Gui

***

# g3Part