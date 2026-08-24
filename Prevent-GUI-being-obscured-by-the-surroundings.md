The issue of GUI being obscured by the surroundings can happen if the GUI is overlapping / being occluded by a closer part in the workspace

**This can happen with unusual camera angles, and can obscure your GUI from the players point of view**

There are two ways to attack this problem

<details>

<summary> <h2> Relative Scaling </summary>

Relative scaling is a config option that determines the scaling of all G3 objects, similar to Pixels Per Stud on ScreenGui

This config goes from 0.01 to 10, where the smaller the value is, the closer it appears to the screen

This is a universal scaling factor that affects the scaling of g3 points (Position, Offset, etc.) and sizing (Size, Thickness)

This also supports models created from `g3.FromModel()`

#### Different relative scaling options (Benchmarked using <pre> g3.NewPartToGui() </pre>)

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/9e573c35-a789-4978-a4db-ed5f914e55e3" />
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/45e0bbcf-9359-4f48-8e65-e98eb75fc4ee" />
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/476dc1cf-361d-4191-99df-48b9f8717967" />


</details>

<details>

<summary> <h2> Occlusion </summary>


</details>