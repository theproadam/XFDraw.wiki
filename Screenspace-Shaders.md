## Creating a screenspace shaders
Creating a screenspace shader is very similar to regular shaders, with the exception of only having one file. To start simply create your screen space shader: `vignette.glsl`:

```glsl
out byte4 color;
uniform vec2 viewportMod;

void main()
{
	float X = (gl_FragCoord.x * viewportMod.x) - 1.0f;
	float Y = (gl_FragCoord.y * viewportMod.y) - 1.0f;

	X = 1.0f - 0.5f * X * X;
	Y = X * (1.0f - 0.5f * Y * Y);

	byte4 beforeColor = color;
	beforeColor.R *= Y;
	beforeColor.G *= Y;
	beforeColor.B *= Y;

	color = beforeColor;
}
```

Here is a key difference: Screenspace shaders can take inputs and outputs, and output to multiple framebuffers at a time. If you are performing an effect that requires multiple buffers of the same size (ie. deferred rendering) this approach saves time as you wont have to look up any data using a sampler2D that is slowed down by bounds checks.
###### Note that `in` and `out` variables do not make much of a difference. They both are wrapped pointers.

## Compiling screenspace shaders
To compile these shaders, you will have to use the same approach as the regular shaders, but just one string less.

```c#
ShaderCompile sModule = ShaderParser.Parse("vignette.glsl", "vignette_pass", CompileOption.None);
Shader vignetteShader;

if (!sModule.Compile(out vignetteShader))
{
	throw new Exception("Failed to compile!");
}
```
