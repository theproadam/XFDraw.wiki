## Fast Skybox

XFDraw uses per face parallelization, however when something that fills the entire screen needs to be drawn, it is critical to have per scanline parallelization.

Because of this XFDraw features a `DrawSkybox` function that allows you to quickly draw a skybox to the screen. Note that there is no depth check of anything, so you should call this first!

#### Example usage:
```c#
//Load a cubemap
GLCubemap skybox= [...];

//Create skybox transform matrix:
Matrix3x3 transformMatrix = Matrix3x3.RollMatrix(-cameraRotation.y) * Matrix3x3.PitchMatrix(-cameraRotation.z);

//Draw the cubemap:
GLFast.DrawSkybox(colorBuffer, skybox, transformMatrix);
```
