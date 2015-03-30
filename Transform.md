Virtual objects in 3D Space have a transformation, position and orientation, in space.
Most scenegraph objects inherit from 'Transform'.

Different ways to define the transformation:

0) OpenGL Matrix

    setMatrix( 
    [a,d,g,x,
     b,e,h,y,
     c,f,j,z,
     u,v,w,n] )

1) From, dir, up
* `setFrom( [x,y,z] )`
    * set the position
* `setDir( [x,y,z] )`
    * set the direction
* `setUp( [x,y,z] )`
    * set the up direction

2) From, at, up
* `setAt( [x,y,z] )`
    * set the point in space where the object looks at