## Creating a screenspace shaders
Creating a screenspace shader is very similar to regular shaders, with the exception of only having one file. To start simply create your screen space shader:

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
	
	
	color = Y;
}
