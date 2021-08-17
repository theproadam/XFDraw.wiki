## Shader Uniforms and Framebuffers
To assign the `out`, and `uniform` values of shaders. (or `in` values for screenspace shaders) you will need to use the `SetValue()` and `AssignBuffer()` methods given by the shader class. Each of these methods width/height checks, and ensures the type sizes are the same and keeps a reference, so it *should* be impossible to segfault the application. Note that each framebuffer must be the same width and height, and must have to be the same `typeof()` stride, as its out/in type.

## Assigning frame buffers
To assign a frame buffer just use the `AssignBuffer()` method. Here is the shader code and resultant shader frame buffer linking:<br/>
`basicFS.glsl`:
```glsl
out byte4 FragColor;
[...]
```
Inside your code:
```c#
//Any non 4 byte type will throw an exception
GLTexture colorBuffer = new GLTexture(width, height, typeof(Color4));
Shader basicShader = ...;

basicShader.AssignBuffer("FragColor", colorBuffer);
```
For non screenspace shaders you cannot assign 'in's.
## Assigning uniforms
To assign uniforms all you need to do is use the `SetValue()` method:<br/>
`teapotVS.glsl`:
```glsl
[...]
uniform vec3 cameraPos;
uniform mat3 cameraRot;
[...]
```
Inside your code:
```c#
Shader basicShader = ...;

Matrix3x3 rotationMatrix = CreateRotationMatrix();
Vector3 cameraPosition = GetCameraPosition();

basicShader.SetValue("cameraPos", cameraPosition);
basicShader.SetValue("cameraRot", rotationMatrix);
```
#### WARNING: No type checking is performed. If you `SetValue()` a uniform that is a float with a integer, those integer bytes will be treated as a float bytes! This is the same for `AssignBuffer()`. Only size checking is done!

## Assigning 1D textures, 2D texture, cubemaps and projection matrices
To assign texture types please see the [Sampling Texture and Buffers](https://github.com/theproadam/XFDraw/wiki/Sampling-Textures-&-Buffers) page.
<br/>To assign projection matrices, you will first have to set its width and height transforms, and then use SetValue():
```c#
//Create projection matrix for the shadow renderer
GLMatrix shadowProj = GLMatrix.Orthographic(100f, shadowMap.Width, shadowMap.Height);

//Assign the viewport size for transforms. (Only required if you plan on using SetValue())
shadowProj.SetViewportSize(shadowMap.Width, shadowMap.Height);

//Assign the uniform
lightShader.SetValue("shadowProj", shadowProj);
```
Example shader code representing `GLMatrix`:
```glsl
[...]
uniform GLMatrix shadowProj;

void main()
{
    [...]
    if (diff != 0){
        //Transform fragment position into shadow map coordinate
        vec3 uv = shadowProj * (shadowRot * (frag_pos - shadowCameraPos));
        float shadowDepth = shadowProj.farZ - texture<float>(shadowMap, uv);
        shadowResult = uv.z > src + shadowBias ? 0.0f : 1.0f;
    }
    [...]
}
```
###### Remember that GLMatrix is not a matrix. It just has special `operator*` overloads
## Custom Structs
XFDraw also supports custom structs.
You can use both OpenGL like methods, or you can create your own C# struct:

```c#
basicShader.SetValue("lightData.lightPosition", lightPosition);
basicShader.SetValue("lightData.lightColor", lightColor);
basicShader.SetValue("lightData.lightColor", lightDirection);
```
Or, you can declare a struct
```c#
struct myStruct
{
    public Vector3 lightPosition;
    public Vector3 lightColor;
    public Vector3 lightDirection;
}
```
And then directly use SetValue() with the struct.
```c#
myStruct structData = ...;
//And then directly set the value
basicShader.SetValue("lightData", structData);
```
###### Note: I have not used this feature in a while. I'm not sure if it even fully works.

