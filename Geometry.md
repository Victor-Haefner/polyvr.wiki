The geometry is the basic component of 3D scenes, it defines all visual information.
The data is composed of multiple vector and integer lists, which are rendered by the graphics card on screen using a [Material](Material).
A geometry inherits from the [Transform](Transform) module a position and orientation in space, the geometric data is thus interpreted in the local coordinate system of the geometry.

Create a new scene and try out:

```
# Define a simple triangle
import VR

mat = VR.Material('myMaterial')
mat.setDiffuse([0,0,1])
mat.setLit(False)

geo = VR.Geometry('myTriangle')
geo.setPositions([[0,1,0], [-1,0,0], [1,0,0]])
geo.addTriangle()
geo.setMaterial(mat)
geo.setFrom([0,0,-2])
VR.find('light').addChild(geo)
```