The TextureRenderer module is a stage, its sub graph is rendered to a texture.
One needs to set a camera and the texture dimensions.
The texture can be used in any material, for example on a HUD sprite attached to the user camera.

A typical setup looks like this:

```python
import VR

if hasattr(VR, 'scene'): VR.scene.destroy()
VR.scene = VR.Object('scene', 'light')
	
box = VR.Geometry('box')
box.setPrimitive('Box 1 1 1 1 1 1')
box.setColor('red')
VR.scene.addChild(box)
	
cam = VR.find('Default')

tr = VR.TextureRenderer()
tr.setup(cam, 300, 200, False)
tr.addLink(VR.find('light'))
VR.getRoot().addChild(tr)
tr.setActive(True)
	
sprite = VR.Sprite('web')
sprite.setFrom([1,0.5,-2])
cam.addChild(VR.sprite)
sprite.setMaterial(tr.getMaterial)
```