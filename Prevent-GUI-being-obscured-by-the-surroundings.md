**This page uses G3's config, which can be found in the file G3.G3 Config**

The issue of GUI being obscured by the surroundings can happen if the GUI is overlapping / being occluded by a closer part in the workspace

**This can happen with unusual camera angles, and can obscure your GUI from the players point of view**

There are two ways to attack this problem

<details>

<summary> <h2> Relative Scaling </summary>

Relative scaling is found in the config

### c.relativeScaling: number, default: 1

Relative scaling determines the scaling of all G3 objects, similar to Pixels Per Stud on ScreenGui

This config goes from 0.01 to 10, where the smaller the value is, the closer it appears to the screen

**This is a universal scaling factor that affects the scaling of g3 points (Position, Offset, etc.) and sizing (Size, Thickness)**

This also supports models created from `g3.FromModel()`

#### Different relative scaling options (Benchmarked using g3.NewPartToGui())

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/9e573c35-a789-4978-a4db-ed5f914e55e3" />
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/45e0bbcf-9359-4f48-8e65-e98eb75fc4ee" />
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/476dc1cf-361d-4191-99df-48b9f8717967" />


</details>

<details>

<summary> <h2> Occlusion </summary>

Occlusion is a core feature in G3 that (typically) makes parts transparent when that part is occluding the GUI

There is quite a lot of config for this

### c.occlusion: boolean, default: false

Determines whether to turn on or off occlusion code

#### Default occlusion behavior looks like this (Flickering for a reason discussed in a minute)

<img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/occlusion.gif" height = "auto" width = "600">

### c.occlusionON | c.occlusionOFF: function, default: shown below

You can modify the occlusion function to include your own custom handling

Typically, they are set to this
<pre>--If you want custom occlusion behavior, you can use the following as a function run on each occluding part
c.occlusionON = function (part: BasePart)

	--Update the transparency of the object
	--You can modify this transparency value to whatever you want from 0 - 1
	<b> part.LocalTransparencyModifier = 0.6 </b>
end

c.occlusionOFF = function (part: BasePart)

	--Update the transparency of the object back to 0
	<b> part.LocalTransparencyModifier = 0 </b>
end
</pre>

### c.occlusionActors: int, default: 16

Internal config that determines amount of actors used on the occlusion actor script

Higher numbers may spread out performance more evenly, though too many could use up device resources

### c.occlusionSpeedDial: int between 1 and 4, default: 3

This config determines the accuracy that the occlusion script will use

**This has a HIGH performance impact, higher numbers provide substantial performance boosts**

Settings go as follows: \
1 = Entirely accurate\
2 = Mostly accurate, although skips out on specific part geometry\
3 = Somewhat accurate, only checks the bounding box of the each GUI\
4 = Fairly inaccurate, only checks the bounding box of only top-level GUI

As mentioned above in c.occlusion, the occlusion checking was flickering \
due to the speed dial defaulting to level 3, which carries some inaccuracy

<h1 align = "center"> Fully accurate but takes a lot of checks (Speed 1) </h1>

<p align = "center">
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/ccd6b164-ba66-44c0-b736-4831f7da7281" />
</p>


<h1 align = "center"> Less accurate but quicker checking (Speed 2) </h1>

<p align = "center">
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/da309360-da78-4825-91bb-b6b2bc264258" />
</p>


<h1 align = "center"> Quite inaccurate but MUCH quicker checking (Speed 3) </h1>

<p align = "center">
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/5a14b996-3b03-4d09-ae3b-6e23dc434b66" />
</p>

<h1 align = "center"> VERY inaccurate but near-INSTANT checking (Speed 4) </h1>

<p align = "center">
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/1c4893ad-04fb-4182-8788-249c0cb2ad06" />
</p>

</details>