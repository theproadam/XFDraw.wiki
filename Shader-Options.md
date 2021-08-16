## Shader options
XFDraw has a few shader options relating to texture modes and extra features:

```c#
Shader myShader = ...;

//Set Backface culling to on
myShader.ConfigureFaceCulling(GLCull.GL_BACK);

//Late wireframe
myShader.ConfigureLateWireframe(true, new Color4(255, 255, 255), myTexture);

//Wireframe offset
myShader.ConfigureWireframeOffset(-1.0f);
```

#### Texture filtering and wrapping modes
Using the `ConfigureTexture()` method you can choose between bilinear and nearest neighbour texture filter modes. You can also choose your edge wrapping modes:
```c#
GLTexture cobblestone = ...;

//Assign the sampler2D:
myShader.SetValue("myTexture", cobblestone );

//Set a border color
int bColor = Color.White.ToArgb();

//Configure the sampler2D:
myShader.ConfigureTexture("myTexture", TextureFiltering.GL_NEAREST, TextureWarp.GL_CLAMP_TO_BORDER, bColor);

//Another configuration option:
myShader.ConfigureTexture("myTexture", TextureFiltering.GL_LINEAR, TextureWarp.GL_REPEAT);

//Another configuration option:
myShader.ConfigureTexture("myTexture", TextureFiltering.GL_NEAREST, TextureWarp.GL_CLAMP_TO_EDGE);
```
###### You must first assign the sampler2D before assigning any properties!

Note that `GL_REPEAT` and `GL_LINEAR` is quite expensive computationally so it is recommended to keep it on `GL_NEAREST`. Note that `GL_CLAMP_TO_EDGE` and `GL_NEAREST` is the default value, so you don't need to `ConfigureTexture()` each texture!