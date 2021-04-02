The CEF module (Chromium Embedded Framework) allows to render websites to texture as well as handling pointer and keyboard signals.
This is useful to create 2D UIs, either for HUD elements or on a geometry as part of the virtual scene.

The easiest method is to use a VR.Sprite as shown in the [Websockets.xml example](Websockets-example):
```
import VR

s = VR.Sprite('site')
s.webOpen('http://google.com', 1200, 1)
VR.find('Headlight').addChild(s)
```

The next step is to write your own UI as a website and open it on the sprite.
Add a new script and name it 'site'. Then replace the google URL with:

``s.webOpen('http://localhost:5500/site', 800, 1)``

Change the script type to website and write a minimal valid HTML to see it appear on the sprite.
On any change to your HTML code the site gets reloaded directly on the sprite.