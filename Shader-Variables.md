## Shader Variables
XFDraw has multiple shader variables, to help with indexing and some special effects

###### Warning: Some of these were not fully implemented. It is recommended to check if they work first!

| Variable Name | Type          | Description   |
| ------------- | ------------- | ------------- |
| gl_FragCoord  | vec3          | The x and y coordinate of the viewport | 
| gl_FragPos    | vec3          | The x, y and z camera space position   |
| gl_FragDepth  | float&        | Reference to the fragments depth buffer pixel  |
| gl_InstanceID | int           | The index of the triangle being rendered  |


## gl_FragCoord
`gl_FragCoord` gives the X and y position of the viewport. Remember that (0, 0) is bottom left for XFDraw. It is a `vec3` type, so its z value will be zero for screenspace shaders, however for regular shaders it's value will be `gl_FragCoord.z = farZ - trueDepth`.

Here is an example of it being used:
```c#
//fxaa shader
[...]

void main()
{
     [...]
     vec2 screenXY = vec2(gl_FragCoord);
     vec3 rgbNW = texture(src, screenXY + vec2(-1.0f, -1.0f)).xyz();
     vec3 rgbNE = texture(src, screenXY + vec2(1.0f, -1.0f)).xyz();
     [...]
}
```
## gl_FragPos
`gl_FragPos` gives the X and y position of the fragment in camera space. Its Z value will be the fragments actual depth value.

**WARNING: This mode is not accurate in mixed perspective and orthographic modes. For a accurate result, please just interpolate them via the vertex shader, like you would do with OpenGL**

## gl_FragDepth
This is a reference pointer to the depth value of the depthbuffer. It is wrapped automatically, so you can just treat it as a `float& gl_FragDepth`.

Example usage for a late depth test (Prevent flickering on long forward shader time):
```c#
[...]

void main()
{
     //perform long lightning calculation
     [...]
     if (gl_FragDepth <= gl_FragCoord.z){
          //fragment hasn't been overwritten, apply the data to the framebuffer:
          FragColor = ...;
     }
}
```
## gl_InstanceID
This is the triangle index, that is being rendered. This can be useful for things such as avoiding raycasts when implementing mouseclicks, as during a click you can just have a extra buffer which contains triangle indices and object numbers which can inform the program which object was clicked. This can also be used in STL files, where the normals are not interpolated, and can be stored in a separate buffer which has one normal per face, unlike interpolated normals which have 1 normal per vertex.

```c#
//CAD demo
out byte4 FragColor;
uniform sampler1D normalBuffer;
uniform mat3 cameraRotation;

void main()
{
     int triangleIndex = gl_instanceID;
     vec3 normal = texture<vec3>(normalBuffer, triangleIndex);

     //rotate normals so normals that are facing the camera are white.
     normal = (cameraRotation * normal) * 127.5f;

     FragColor = byte4(normal.x + 127.5f, normal.y + 127.5f, normal.z + 127.5f);
}

```
###### Note that some of these may or may not work depending on the mode (ie. Wireframe vs Triangle) and I dont think gl_InstanceID works for the vertex shader

