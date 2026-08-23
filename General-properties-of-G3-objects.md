# General properties of G3 objects

There has been a lot of prebaked features / properties to make using G3 easier. 

**Some are on gui only (g3Gui), some on parts only (g3Part), and some on both (g3Any)**

[Properties on all g3 objects](https://github.com/TheEpicBruhman/G3/wiki/General-properties-of-G3-objects#g3any)

[Properties only on g3Guis](https://github.com/TheEpicBruhman/G3/wiki/General-properties-of-G3-objects#g3gui)

[Properties only on g3Parts](https://github.com/TheEpicBruhman/G3/wiki/General-properties-of-G3-objects#g3part)

***

# g3Any

## g3Any.Position | g3Any.Offset | g3Any.Rotation | g3Gui.RotationCenter

Explained in [the previous page](https://github.com/TheEpicBruhman/G3/wiki/Move-and-Position-your-GUI)

## g3Any.Name: string

This differs from g3Any.[coreInstance].Name as it is also used as the prefix of all direct descendants of the g3Any

It is reccomended to use this over renaming the instance, as it is also easier to access

<img width="189" height="43" alt="image" src="https://github.com/user-attachments/assets/b824171b-066f-4d75-a142-af07113e3451" />

## g3Any.Parent: g3.gui | g3.MainFolder

Analogous to parenting the core instance, however it also updates all of its necessary information to the new parnet

Use over g3Any.[coreInstance].Parent

Parents can either be a g3 GUI, or G3's main folder (found in the CurrentCamera) if it is at the top of the hierarchy

## g3Any.Type: string

A simple read-only property that reflects the g3Any's type

Currently only two types: Basic and BasicGui

## g3Any.Enabled: boolean

Enables or disables the part being parented to the its proper parent or nil (renders in the workspace or not)

Disabling a GUI will also disable all of its children and parts (This does not reflect on their enabled properties, they stay the same as before)

#### Disabling a g3Gui

<img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/propertiesEnabled.gif" height = "auto" width = "400">

***

# g3Gui

## g3Gui.Children: array of g3Gui

Describes all the g3Gui parented to the g3Gui

## g3Gui.Parts: array of g3Part

Describes all of the g3Parts parented to the g3Gui

This functions as a list of parts that the specific g3Gui controls

***

# g3Part

## g3Part.Thickness: number

Determines the parts size in the Z axis. Think of this as the part's thickness

#### Setting Thickness to 3

<img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/propertiesThickness.gif" height = "auto" width = "400">

## g3Part.Size: Vector2 | UDim2

Defines the parts size in X and Y components. Think of this as the screen size

Just like g3Any.Position, this also has the option to be a UDim2

### Size as a Vector2

Determines absolute size regardless of offset

#### Setting Size to (3, 3)

<img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/propertiesSizeVector2.gif" height = "auto" width = "400">

### Size as a UDim2

Determines relative size (screen space) based on offset, and then adds the UDim2's offsets afterwards

Doesnt account for the part's thickness, so you have to account for it using `g3Part.Offset += g3Part.Thickness`

#### Setting Size to (0.5, 0, 0.5, 0) and part.Offset += part.Thickness

<img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/propertiesSizeUDim2.gif" height = "auto" width = "400">