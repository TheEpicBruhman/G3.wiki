

G3 is a Roblox module intended to make 3D GUI a breeze

### It has 3 core datatypes

1. **g3Gui**

    This datatype functions as a container for parts, like ScreenGUIs\
    **Updating the position of a GUI moves all of the GUIs parts with it, but not any of its children GUI**

    Access its core instance (Model) using **myG3Gui.Model**

2. **g3Part**

    This datatype functions as a UI element as a part, like frames or labels

    You can retrieve any part easily by using `g3.FindFirstChild(source: array of g3.part, name: string)`\
    This searches through an array of g3Parts (Like g3Gui.Parts | _G.G3.allParts)\
    and spits out the first g3.part with the given name

    Access its core instance (BasePart) using **myG3Part.Part**
3. **g3Point**

    This datatype is used internally to determine where to move G3 objects. Consists of Position, Rotation, RotationCenter, and Offset

In the documentation, g3Any is referring to either of these 2 types

### To start creating a new 3D GUI, there are two main methods

<details>

<summary><h2> Creating from scratch </h2></summary>

You can create 3D GUI from scratch, and this works similarly to making new parts and models from Instance.new()\
**To start, you have to make the GUI** (The container for parts). This is quite simply done with `g3.NewGui(name: string)`\
<sub> All new G3 GUI starts off with default 3 offset </sub>

***

With that, you can either: 
1. Bind parts to the GUI (Attach a workspace part to the GUI) using `g3.BindPartToGui(g3Gui: g3.gui, part: BasePart)` 
2. Create new parts to the G3 GUI by using `g3.NewPartToGui(g3Gui: g3.gui, name: string)` 

<sub> All new G3 parts start off with default 1 offset </sub>

<h2 align = "center">Binding a part</h2>
<p align = "center">

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/23cda271-6cd3-476b-977a-c0d0ae4302d9" />

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/614aaf86-6bd6-43c4-ad83-72ab2c0e8449" />

</p>

<h2 align = "center">Creating a new part</h2>
<p align = "center">


  <img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/ebc4ffa5-4931-4d3f-8470-f8d1a8b27a88" />

</p>

<sub> New parts are created as 1x1x1 massless, clientside and noncolliding cubes </sub>

</details>

***

<details>

<summary> <h2>Creating from a pre-existing model</h2> </summary>

You can also create G3 GUI by converting a model into one. Creating GUI this way is a completely separate workflow than starting from scratch\
To convert a model into a 3D GUI, use `g3.FromModel(model: Model)`

<h2 align = "center"> Converting a model into a GUI </h2>

<p align = "center">

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/33c54fac-1202-4c4b-a23c-1d70411e64c4" />
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/5b2d1c73-e5c7-4a55-a491-353e30f05076" />

</p>

Converting models into GUI does come with intricacies.

1. All BaseParts have to parented to a model (Excluding the converting model itself)
    
	This is moreso to make using G3 simpler, as it would mean all parts would have a central command to control as a group (a model)

2. Models are converted from the "Back" point of view

	This is just a way to standardize model conversions into one absolute point of view, which makes G3 simpler


<h2 align = "center"> All parts have to be parented to a model </h2>

<p align = "center">

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/f3c56683-073e-4e74-a15c-c5738e49fbb4" />

</p>

<h2 align = "center"> Models are converted from the "Back" point of view  </h2>

<p align = "center">

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/1a8ccbc6-2d97-4013-a83c-17075c199bf0" />

</p>

</details>