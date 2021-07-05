## Reading Triangle and Pixel Counts of a scene
To read pixel and triangle counts of a scene you will need the `xfcore.Info` namespace:
```c#
using xfcore.Info;
```
Then using the `GLInfo` class you can enable triangle or pixel logging:
```c#
GLInfo.SetDrawableLogging(boolTriangle, boolPixel);
```
##### WARNING: Logging Pixel and Triangle Counts Worsens Performance. This should only be used for debugging purposes.
After rendering your scene you can read the resulting values from the same `GLInfo` class:
```c#
int Pixels = GLInfo.PixelCount;
int Tris = GLInfo.TriangleCount;
```