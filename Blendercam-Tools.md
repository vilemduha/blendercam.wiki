Blendercam has a number of curve operators that will modify selected curves to make them better suited to CAM operations. They can be found in the Tool Shelf Panel located on the left of the 3D view editor. The operators create new curves, in most cases, which can then be used in CAM operations.

* [View Tool Shelf](#view-tool-shelf)
* [View Blendercam Tools](#view-blendercam-tools)
* [Curve Boolean](#curve-boolean)
* [Intarsion](#intarsion)
* [Add Overcuts](#add-overcuts)
* [Add OvercutsB](#add-overcutsb)
* [Silhouette Offset](#silhouette-offset)
* [C-Remove Doubles](#c-remove-doubles)
* [Get pocket surfaces](#get-pocket-surfaces)

## View Tool Shelf
If the Tool Shelf is not visible on the left of the 3D view then use the short cut **T** or use the mouse to left button select the small **+** near the top left border of the 3D view.

![Tool Shelf view](https://cloud.githubusercontent.com/assets/648108/12375196/8568d218-bc8d-11e5-8729-56c322bc7065.png) 

## View Blendercam Tools
![tools](https://cloud.githubusercontent.com/assets/648108/12363662/68444b74-bba0-11e5-8ec9-2aaddbca3ed3.png)

* **1** - The 3D view editor must be in object mode.  Select the **Blender CAM** tab to view the **Curve CAM Tools** panel.
* **2** - Select the expansion arrow to see the tool buttons available.

## Curve Boolean
![Boolean](https://cloud.githubusercontent.com/assets/648108/12375526/ef6a969c-bc9c-11e5-8156-0f5364d8c87f.png)![Boolean difference](https://cloud.githubusercontent.com/assets/648108/12375547/bbb5ee86-bc9d-11e5-90ba-b0b40045cc6c.png)![Boolean Intersect](https://cloud.githubusercontent.com/assets/648108/12375548/be252718-bc9d-11e5-85ea-da4878ff0ef1.png)

Perform a Boolean operation on two or more curves. A new curve is created.  The Boolean operations that can be performed are:
  * Union - The result is a curve that forms a perimeter around the union(merger) of all curves selected
  * Difference - subtract the first selected curve(s) from the last(active) selected curve.
  * Intersect - resulting curve is the curve portion common to all selected curves

## Intarsion
![intarsion](https://cloud.githubusercontent.com/assets/648108/12375442/034da3ba-bc99-11e5-8248-f9604108f1a3.png)

Makes a new curve that is cuttable from both the inside and outside.  This is useful for [intarsia](https://en.wikipedia.org/wiki/Intarsia), inlays, and joints.  All sharp edges are rounded over using the cutter diameter. Works on mesh, text, and curve objects.

## Add Overcuts
![Add Overcuts](https://cloud.githubusercontent.com/assets/648108/12375365/318df7d8-bc95-11e5-953f-58e23f85c419.png)

Adds overcuts for slots/inserts and creates a new curve.  Works on text and curve objects.

Operator Options:
  * **diameter** - tool diameter to use for the overcut
  * **threshold** - the minimum angle that an overcut is applied. 
  * **Outer polygons** -
  * **Invert** - 

## Add OvercutsB
![Add OvercutsB](images/overcut_db.png)

An enhanced version of [Add Overcuts](#add-overcuts)

Add overcuts for slots/inserts/tabs and creates a new curve. Works on text and curve objects.  Three types of overcuts can be used: T-bone, Dog-bone, and opposite edge.

Operator Options:
* **Tool Diameter** -
* **Style**:
  * **T-Bone** -
  * **Dog-Bone/Corner Point** -
  * **Opposite Edge** -
* **Max inside angle** -
* **Include outer curve** -
* **Invert** - 
* **other edge** -

## Silhouette Offset
![Silhouette Offset](https://cloud.githubusercontent.com/assets/648108/12375482/ddd63e2e-bc9a-11e5-9409-9f9cddfe12a6.png)

This operator finds the silhouette of objects(meshes, text, curves just get converted) and offsets it and creates a new curve.

Operator Options:
  * **offset** - tool diameter to use for the offset

## C-Remove Doubles
Curve remove doubles - warning, removes beziers! Does not create a new curve but modifies the original.

This operator will convert the curve to a mesh, perform remove doubles on the mesh, and then convert it back to a curve.  This can be used to fix curves that are imported into Blender from other applications i.e. stl, dxf, that may have overlapping control points in the curve which can be a problem when calculating an operation.

## Get pocket surfaces
This operator will detect pockets in a mesh and extract them as curves.  The curves can then be used for pocket operations.

Operator Options:
  * **horizontal threshold** - if 1.0 then perfectly flat surface, if < 1.0 then allow surfaces not perfectly flat.
  * **z limit** - flat surfaces that are below the z limit are considered a pocket.

The way the detection works is each face in the mesh is checked to see if it is horizontal and facing up by checking the face normal.  There is an operator option called **horizontal threshold** that is used to determine if the face is horizontal.  A value closer to 1.0 means that the face normal must be almost vertical ie the face must be almost perfectly flat. A value closer to 0.0 means that the face does not have to be perfectly horizontal ie part of a curved surface.

Operator option **z limit** controls which horizontal surfaces are considered a pocket.  If the horizontal surface z location is below the z limit then the surface is considered a pocket. Setting z limit to 0.0 (default setting) should work for most situations if mesh top is at z=0.0.

