G3 has a recommended limit of **1000 individual G3 parts maximum**, and this would account for both 240fps PCs and low-end phones.

This might seem a little choking, but G3 provides a way to increase this maximum

## Merging parts

There are two ways you can approach merging parts. If creating from model, just union parts together before converting.

If you are creating GUIs from scratch, or merging parts in runtime, you can use \
`g3.MergeParts(g3Part: g3.part, mergedParts: array of g3.part)`

This function merges any number of g3 parts to the first g3 part, turning 7 parts into 1 part, but locking all parts in place

**This has a MAJOR boost for G3's performance**. As most of G3's cost resides in the workspace:BulkMoveTo() that occurs every frame,
reducing the amount of individual parts it has to move removes the impact of all the parts it merged

### How to determine what to merge

A simple way to deduce what parts to merge is to see what parts have to move by themselves individually

Essentially, **if a part doesn't have to move individually, then its best to merge them**

<h2 align = "center"> Parts move separately, so its not worth merging </h2>
<p align = "center"> 
 <img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/mergingDontMerge.gif" height = "auto" width = "600"\>
</p>

<h2 align = "center"> Parts move together, so it IS worth merging </h2>
<p align = "center"> 
 <img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/mergingDoMerge.gif" height = "auto" width = "600"\>
</p>

### Limitations of merging

There is one thing you should know about merging, and that **it should be done one frame after you move the objects**

This is in no way an issue of merging, but rather of G3

As parts are only moved when the frame begins rendering, any merge you do before the frame starts will all crowd around one point

<h2 align = "center"> Parts haven't moved, and so they became crowded </h2>
<p align = "center"> 
 <img src = "https://github.com/user-attachments/assets/1e593f18-14c1-467e-ba00-978fe328d7c8" height = "auto" width = "600"\>
</p>

<h2 align = "center"> Parts have moved, so they merged correctly </h2>
<p align = "center"> 
 <img src = "https://github.com/user-attachments/assets/becb749d-96d7-41b2-99dd-e029e98844b2" height = "auto" width = "600"\>
</p>