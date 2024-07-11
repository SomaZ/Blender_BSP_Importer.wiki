After installing and setting up the addon you can find the bsp importer under: File -> Import -> ID3 BSP (.bsp)
![import window](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/import_bsp.JPG?raw=true)

There are several options to change the import.

<ins>**Subdivisions**</ins> will tell the import how often patch meshes will be subdivided. This can't be changed after import. 

The <ins>**minumum lightmap atlas size**</ins> can be used to grow the atlas size. If the needed atlas size exceeds this value, the needed atlas size will be used. 

<ins>**Vertex lit unwrap**</ins> will change the lightmap uvs for all vertex lit surfaces. Primitive packing is prefered for baking lighting. If you plan to change vertex lit surface to lightmapped surfaces, use Diffuse UV Copy and pack the vertex lit surfaces afterwards.

The <ins>**import preset**</ins>s are build for different tasks:

Preview: Will import the map with the lighting that is stored in the bsp file. This is just for previewing purposes.
![preview preset](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/import_bsp_preview.JPG?raw=true)

Entity Editing: Will import the map like the preview preset, but will also import all bsp entities. This enables entity patching.
![entity editing preset](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/import_bsp_entity_editing.JPG?raw=true)

Rendering: This will import the map without precalculated lighting. This will try to import light sources. Use this preset for baking lighting.
![rendering preset](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/import_bsp_rendering.JPG?raw=true)

Brushes: This will import the brushes of the map. No particular usecase except for checking how things were made.
![brushes preset](https://github.com/SomaZ/Blender_BSP_Importer/blob/github_pages/pictures/import_bsp_brushes.JPG)

Shadow Brushes: This will import brushes with non transparent shaders. You can use this to minimize shadow leaking when baking lighting.

