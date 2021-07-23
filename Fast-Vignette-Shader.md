## Fast Vignette
To use the fast vignette shader, you must first have a initialized float buffer that contains all of your multiplication values for each pixel.
<br/> Obviously, you will also need a color buffer to apply this vignette filter too.
```c#
GLTexture vignetteBuffer;
GLTexture colorBuffer;
```
Next up you will need the `xfcore.Performance` namespace:
```c#
using xfcore.Performance;
```
Finally, you can use the `GLFast` class:
```c#
GLFast.VignetteMultiply(colorBuffer, vignetteBuffer); 
```