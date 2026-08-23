# Useful properties of G3 objects

There has been a lot of prebaked features / properties to make using G3 easier. 

**Some are on gui only (g3Gui), some on parts only (g3Part), and some on both (g3Any)**

# g3Any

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

Disabling a GUI will also disable all of its children and parts

# g3Gui

## g3Gui.Children: array of g3Gui

Describes all the g3Gui parented to the g3Gui