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
```
And thats it!

### Creating buffers that are not 32bpp
To create a buffer that is not 32bpp, you can use the additional ByteStride param.
```c#
GLTexture myBuffer = new GLTexture(ViewportWidth, ViewportHeight, BytesPerPixel);
```
Alternatively you can use the type method:
```c#
GLTexture myBuffer = new GLTexture(1024, 768, typeof(MyStruct));
```