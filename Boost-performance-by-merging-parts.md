G3 has a reccomended limit of **1000 individual G3 parts maximum**, and this would account for both 240fps PCs and low-end phones.

This might seem a little choking, but G3 provides a way to increase this maximum

## Merging parts

There are two ways you can approach merging parts. If creating from model, just union parts together before converting.

If you are creating GUIs from scratch, or merging parts in runtime, you can use \
`g3.MergeParts(g3Part: g3.part, mergedParts: array of g3.part)`

This function merges any number of g3 parts to the first g3 part

**This has a MAJOR boost for G3's performance**. As most of G3's cost resides in the workspace:BulkMoveTo() that occurs every frame,
reducing the amount of individual parts it has to move removes the impact of all the parts it merged

### How to determine what to merge

A simple way to deduce what parts to merge is to see what parts have to move by themselves individually

Essentially, **if a part doesnt have to move individually, then its best to merge them**

<h2 align = "center"> Parts move seperately, so its not worth merging </h2>
<p align = "center"> 
 <img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/mergingDontMerge.gif" height = "auto" width = "600"\>
</p>

<h2 align = "center"> Parts move together, so it IS worth merging </h2>
<p align = "center"> 
 <img src = "https://github.com/TheEpicBruhman/G3-Gifs/blob/main/mergingDoMerge.gif" height = "auto" width = "600"\>
</p>