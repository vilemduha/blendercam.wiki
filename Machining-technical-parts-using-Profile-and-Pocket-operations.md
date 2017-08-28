1. Convert model from CSG to mesh (in this example FreeCAD is used for conversion). Precision setting is very important for correct result.

![[images/tesselation.png|Tesselation with FreeCAD]]

2. Save mesh as PLY or STL.

3. Import mesh to Blender.

4. use and apply 'Egde Split' modifier.

![[images/edge_split.png|Edge Split modifier]]

5. Enter Edit Mode and select surface (in Face Select mode) that will be a curve source, and 'Separate' it. Use Select Linked (L shortcut) to select whole faces.

![[images/surfaces1.png|Separating selected surface]]

6. Repeat with other curve sources.

![[images/surfaces2.png|Separating selected surface]]

7. Use 'Set Origin to Geometry' on all separated surfaces.

![[images/origin.png|Set Origin to Geometry]]

8. Exit Edit Mode and select separated surfaces. Convert them to curves using 'Convert to' (Alt C).

![[images/curve.png|'Convert mesh to curve']]

9. Edit curves to separate holes from external contour.

![[images/separate.png|Separate holes from external contour]]

10. Add 'Profile/Pocket' operations for holes:

![[images/holes.png|Profile]]

for pads/pockets (some curves need to be modified in 'Edit Mode'):

![[images/pocket.png|Pocket]]

and for contour:

![[images/contour.png|Profile - contour]]

It's highly recommended to create roughing and finishing pass. For roughing pass add offset by altering cutter's diameter. For Profile operation, 'First Down' and 'Ramp In' options are recommended. 'First Down' helps avoid non-cutting moves and 'Ramp In' reduces cutter load by avoiding vertical plunge into material. For Pocket operation instead of 'Ramp In' try using 'Helix enter' option.


