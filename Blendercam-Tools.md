Blendercam has a number of curve operators that will modify curves to make them better suited to CAM operations. They can be found in the Tool Shelf Panel located on the left of the 3D view editor. 

* [View Tool Shelf](#view-tool-shelf)
* [View Blendercam Tools](#view-blendercam-tools)
* [Curve Boolean](#curve-boolean)
* [Intarsion](#intarsion)
* [Add Overcuts](#add-overcuts)
* [Silhouette Offset](#silhouette-offset)
* [C-Remove Doubles](#c-remove-doubles)

## View Tool Shelf
If the Tool Shelf is not visible on the left of the 3D view then use the short cut **T** or use the mouse to left button select the small **+** near the top left border of the 3D view.

![Tool Shelf view](https://cloud.githubusercontent.com/assets/648108/12375196/8568d218-bc8d-11e5-8729-56c322bc7065.png) 

## View Blendercam Tools
![tools](https://cloud.githubusercontent.com/assets/648108/12363662/68444b74-bba0-11e5-8ec9-2aaddbca3ed3.png)

* **1** - Select the **Blender CAM** tab to view the **Curve CAM Tools** panel.
* **2** - Select the expansion arrow to see the tool buttons available.

## Curve Boolean
Perform a Boolean operation on two curves.  The Boolean operations that can be performed are:
  * Union
  * Difference
  * Intersect

## Intarsion
Makes a curve cuttable from both the inside and outside.  This is useful for [intarsia](https://en.wikipedia.org/wiki/Intarsia), inlays, and joints.  All sharp edges are rounded over using the cutter diameter. Only works on curves.

## Add Overcuts
![Add Overcuts](https://cloud.githubusercontent.com/assets/648108/12375365/318df7d8-bc95-11e5-953f-58e23f85c419.png)

Adds overcuts for slots/inserts.
Operator Options:
  * **diameter** - tool diameter to use for the overcut
  * **threshold** - the minimum angle that an overcut is applied. 
  * **Outer polygons** -
  * **Invert** - 

## Silhouette Offset
This operator finds the silhouette of objects(meshes, curves just get converted) and offsets it.

## C-Remove Doubles
Curve remove doubles - warning, removes beziers!