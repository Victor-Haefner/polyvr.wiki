To create an empty scene just click the first toolbar button, choose a place to save it and start authoring!

Go to the Scene tab and then on Scripting, there you can start scripting you application logic in Python.

### The init script

A new scene comes with a script called init which contains:

```python
def init():
    import VR

    if hasattr(VR, 'scene'): VR.scene.destroy()
    VR.scene = VR.Object('scene', 'light')
```

Appart from those two lines there is nothing special about this script.
To add or remove scripts use the small toolbar above the editor.

Back to the initial script.
The first line `import VR` is added to every new script, you can remove it if you want to.
The VR module contains the python bindings to every feature of PolyVR.
All available bindings are described in a documentation widget available through the toolbar ('?' icon).
The other two lines are quite useful for every application.
When executed, the lsat line creates an object called `scene`.
This object is not just a local variable, but it is added to the global VR context.
This allows other scripts to access it directly.
The line before checks if the VR modules already has an object called `scene` and destroys it if true.
This is a simple mechanism to fully reset and rebuild your scene, a typical init script.