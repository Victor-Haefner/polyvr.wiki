# Mesh import

## COLLADA, VRML, OBJ, 3DS

PolyVR supports the import of static meshes with colors and textures.
* no kinematics
* no animations

### Tips
* Some tools like Blender (z up) have a different coordinate system as PolyVR (OpenGL convention, y up). Change the orientation of the imported node accordingly.
* Scaled transformations should be avoided. Blender: they may be applied to the mesh with Crlt+A (Object mode).
* Blender: do not use the new cycles renderer, textures defined with it will not get exported to COLLADA
* Blender: load a texture for UV mapping and use the same for the material, both are necessary for exporting the texture with COLLADA