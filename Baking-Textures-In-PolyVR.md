# Baking Texturen for PolyVR

Baking light information into a texture is useful if you want to represent light information that is not provided by the engine at runtime. 

In the following images you can see the comparison of the tutorial scene with and without consideration of the light information. This information is to be provided in the texture and made available in PolyVR.
(All images can bee viewed in original size by right clicking them and opening them in a new tab)

<img src="https://user-images.githubusercontent.com/38783758/120475777-15a62a00-c3aa-11eb-8392-98387eabb253.png" width="48%">
<img src="https://user-images.githubusercontent.com/38783758/120475848-2d7dae00-c3aa-11eb-99d7-ac25ddd52262.png" width="48%">

## Scene

The first step of this tutorial is a scene. It is important that each object has its own UV map. For a better representation of the light conditions i chose a room with an open wall and ceiling and placed three Suzannes in it. 

<img src="https://user-images.githubusercontent.com/38783758/120476221-9d8c3400-c3aa-11eb-8f62-10ede7393da1.png" width="48%">

## Materials and Textures

I assigned a seamless wood texture to the objects in the scene. Two Suzannes emit red and green light to have more representative light information. Weather the textures are generic, tiled or mapped is irrelevant to the baking process, but the final result will be a mapped texture. Accordingly, a larger texture can be used to achieve more precise results.
It is also important that every object that is supposed to have mapped light information has its own UV map and no overlapping areas. An unwrapped object with a mirror modifier for example will also mirror the light information.
One exception to this rule would be the emitting suzannes. A shadow cannot be cast to an object with emission shaders which makes them irrelevant for direct light baking.

<img src="https://user-images.githubusercontent.com/38783758/120476288-b1379a80-c3aa-11eb-9c78-a812beaf38e7.png" width="48%">

## Preparations

To start the baking process in blender, you need to select an image file. The baking information or final texture will be saved in this file. For baking the room texture the object needs to be selected. In the shaders editor you need to create a simple Image Texture Node without plugging it into any shader node. The image texture node can be used to create an image file with properties like aplha channel and size. Alternatively, the image file can be created in the image editor panel and then be selected in the image texture node.

Additionally, the render engine of this blender scene needs to be set to cycles for the baking process. If this is the case there will be a new category "baking" in the "render properties" panel. In the baking category there can be switched between different modes. Suitable for our purposes is the combined mode.

## Baking Of Combined Textures

To bake the information to an object there needs to be an image file selected. For this purpose, as previously mentioned, you create and select an image texture node in the shader editor. Blender will bake the information for every material into the selected image of this material. Assuming we had a chair with a wooden material for the legs and a fabric material for the cushion we would have to create an image texture node with an image file for both materials. The image file itself can be the same for every material as long as the UVs of cushion and legs are not overlapping each other.

If the image file is selected for all materials to be baked (in our case just the wood of the walls), the baking process can be started. In the combined mode of the baking panel there can be made adjustments to fit our needs. As we have no translucent materials in our scene we can untick this option for example without losing any information in our final result.

The baking can be started by pressing "Bake" will take several minutes up to hours, depending on the complexity of the scene. Time for a coffee :)

<img src="https://user-images.githubusercontent.com/38783758/120476344-c4e30100-c3aa-11eb-8393-66f24cf09db6.png" width="48%">
<img src="https://user-images.githubusercontent.com/38783758/120476383-d1675980-c3aa-11eb-8e6d-985d277a2e36.png" width="48%">
<img src="https://user-images.githubusercontent.com/38783758/120476419-db895800-c3aa-11eb-9121-6456c88972b3.png" width="48%">
<img src="https://user-images.githubusercontent.com/38783758/120476462-e80db080-c3aa-11eb-9daa-e24478f831c5.png" width="48%">

## Material Setup

If the final textures have been baked, it is important to save them manually. Depending on the preferences and settings, the images disappear when you close or restart Blender. If you want to see your final result in blender you can simply create a second material path with a new material output node. For this second path you can choose an Emission Shader and plug the texture in the color slot. Combined textures are designed to be used as emission textures. As all shadows are already baked into the texture there is no need to have any shadows cast on the object.

By clicking on the different Output Nodes you can switch between the shader paths.

<img src="https://user-images.githubusercontent.com/38783758/120475341-86991200-c3a9-11eb-8b4a-d8cda364b88d.png" width="48%">

## Export

Exporting the object as Collada files for PolyVR does not work for emission shaders yet. It is therefore necessary to create another material in which the new image texture is connected to a Principled BSDF colour slot before exporting the object.

##Author
Leonard Bausenwein, E-Mail: leonard.bausenwein@web.de, Github: https://github.com/CubBossa, 07.06.2021