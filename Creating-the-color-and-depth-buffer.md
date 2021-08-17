## Creating buffers
To create a color and depth buffer, you will need to instanciate two `GLTexture` objects with the size of your viewport:
```c#
GLTexture colorBuffer = new GLTexture(ViewportWidth, ViewportHeight, typeof(Color4));
GLTexture depthBuffer = new GLTexture(ViewportWidth, ViewportHeight, typeof(float));
```

GLTexture uses `Marshal.AllocHGlobal()` so it is recommended to clear the buffers as they are not zeroed.
```c#
GL.Clear(colorBuffer);
GL.Clear(depthBuffer);

//OR
colorBuffer.Clear();
depthBuffer.Clear();
```
And thats it!

#### WARNING: XFDraw encodes depth buffers in `value = farClippingPlane - realDepth;`


### Creating buffers that are not 32bpp
You can also create buffers of custom sizes. Obviously it is recommended to use the base types:
```c#
GLTexture worldBuffer = new GLTexture(ViewportWidth, ViewportHeight, typeof(Vector3));
GLTexture zaxis_noise = new GLTexture(ViewportWidth, ViewportHeight, typeof(Vector2));
```

### Reading and writing to frame buffers
See the ![Buffer locking tutorial](https://github.com/theproadam/XFDraw/wiki/Texture-and-Buffer-Read-and-Writing) to see how to read and write to the buffers in c#.
