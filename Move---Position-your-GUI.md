# Move / Position your GUI

After creating your GUI, the next most important thing to do is to position it the way you want

These are accomplished by **G3 Points** (g3.point), which are 3 to 4 core properties of the g3Any that determine how its rotated in space

<img width="937" height="456" alt="image" src="https://github.com/user-attachments/assets/2f056485-54c4-47eb-8221-6f566bf2783e" />

<details>

<summary> <h2> Offset (Number) </summary>

Offset determines the Z component of the g3Any. Think of this as a distance from the screen

</details>

<details>

<summary> <h2> Position (Vector2 / UDim2) </summary>

Position is the X and Y components of the g3Any. Think of this as a 2D position, as where it is on the screen

Due to this being somewhat analogous to 2D position, the Y component goes downwards

Parts are automatically positioned at the center of the screen as the starting point

<details>

<summary> <h3> Position as a Vector2 </summary>

This describes absolute position from the center of the screen. This means a position at (2, 0) remains at (2, 0) at offset 1 or offset 10

</details>

<details>

<summary> <h3> Position as a UDim2 </summary>

This works similarly to UDim2 scaling on 2D UI elements. Relative scaling takes place first, given the current screen offset, and then it adds the offsets from the position UDim2 after

</details>

</details>

<details>

<summary> <h2> Rotation (Vector3) </summary>

Rotation is analogous to workspace rotation on g3Parts, but differs for g3Gui

Rotation acting on g3Gui acts as a PivotTo, rotating all of its parts about its RotationCenter (Default 0, 0, 0, or at the center of the gui)

</details>

<details>

<summary> <h2> RotationCenter (Vector3) </summary>

RotationCenter is only on g3Gui, and works like a model's pivot. It works as a relative shift from the GUIs center, and is only used to determine where the rotation is rotating about

</details>