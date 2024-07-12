## Lighting overview
ID Tech 3 uses three different lighting techniques. Vertex colors, Lightmaps and a Lightgrid. Each of these techniques is used for different kind of surfaces. Theres two catergories of surfaces. Static and dynamic. Surfaces stored in the bsp files are considered static, even if they can be moved like doors or elevators. Players, NPCs and props like health pickups are dynamic surfaces. There are exceptions in some engines like in the Ravensoft fork (EF, SOF2, JO, JKA) with entities like misc_model_statics or misc_model_breakable. Those are also considered dynamic, even if used statically. All dynamic surfaces are lit via the lightgrid. The static surfaces are lit via vertex colors or lightmaps. Misc_models are converted on map compile to static surfaces. The static bsp surfaces are also categorized in different types. There's mainly planar surfaces, patch surfaces and triangle soups (mmmmh, yummi).
 
| Surface type | Subtype | Lighting type |
| ------------ | ------- | ------------- |
| Dynamic | | Lightgrid |
| Static | planar | Vertex color or lightmap |
| Static | patch | Vertex color or lightmap |
| Static | triangle | Vertex color (or lightmap in some custom engines)|

## The lightgrid
So what is a lightgrid? You can think of it like a 3d grid. It splits your bsp world into evenly spaced chunks. Every chunk stores a minimum light value, a maximum light value and a direction where the maximum light value is coming from. So it stores light for every point of your map. The resolution of this grid is quite small because of size constraints. Most engines default to a step size of 64 units for the x and y axis between the chunks and a step size of 128 units on the z axis. Lighting on a dynamic model will be computed based on the 8 surrounding chunks of the models origin. Some entities allow for shifting the lightgrid lookup point on the z-axis with the "zoffset" key. A "zoffset" value of 64 will move the lookup point 65 units above the models origin.
To use the lightgrid in id tech 3 shader files, use **rgbGen lightingDiffuse**

![lightgrid](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/lightgrid.jpg?raw=true)
_Lightgrid samples visualized as little spheres in Blender on mp/duel8 from Jedi Academy_

## Vertex colors
Vertex colors are just colored vertices. When rendering a model with vertex colors, the colors will be interpolated over the surface.
To use the vertex colors in id tech 3 shader files, use **rgbGen vertex** or **rgbGen exactVertex**. Consult the shader manual on usage.

![vertex colors](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/vertex_colors.jpg?raw=true)
_Vertex colors visualized in Blender on mp/duel8 from Jedi Academy_

## Lightmaps
Lightmaps are images. BSP surfaces that are lightmapped have additional texture coordinates for using the lightmaps like regular texures. Most id tech 3 engines default to lightmaps of 128x128 pixels. Multiple lightmaps can be stored in a bsp file, so surfaces also store an index to the lightmap that corresponds to the correct surface.
Lightmaps are images you can use with **map $lightmap** in the shader files.

![lightmaps](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/lightmaps.jpg?raw=true)
_Lightmaps visualized in Blender on mp/duel8 from Jedi Academy_