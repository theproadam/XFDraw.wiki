## Using MSAA
Currently MSAA is broken, however this guide should show you how to use it once it is fixed. Note that you can still currently use MSAA (4x only, anything else will segfault instantly), however it is likely you will segfault the application (even in 4x) as no safety features have been added yet.

Before you begin, you will need to add the MSAA flag to your shader parser: `CompileOption.EnableMSAA`. This will apply the MSAA effect to the FIRST `out` (or maybe the first in/out field (I'm not sure)) of the shader.

Next, you will need the `MSAAData` class, and some `Vector2`'s to specify a sample pattern. The MSAA system only allows 2x, 4x or 8x MSAA support. The amount of vectors specifies the MSAA sample count.
```c#
//Create a sample pattern:
Vector2[] samplePattern = new Vector2[] 
{
      new Vector2(-0.75f, -0.25f), new Vector2(0.25f, -0.75f),
      new Vector2(0.75f, 0.25f), new Vector2(-0.25f, 0.75f)
};

//Create the msaaData
MSAAData msaaConfig = new MSAAData(framebuffer, samplePattern);

//Link msaa data
myShader.LinkMSAAConfig(MSAA);
```
Next up you need to copy over the colorBuffer into the msaa buffer or simply clear the msaa buffers:
```c#
void RenderFrame()
{
      //Clears each MSAA buffer
      MSAA.Clear(new Color4(255, 255, 255));
      
      //Or, simply copy the colorbuffer into each MSAA buffer
      MSAA.CopyOver();
      [...]
}
```
After that simply start drawing with your shader. Due to the split MSAA nature you will need to do all of your anti-aliased drawing in a batch, and then any non MSAA objects can be rendered afterwards.
```c#
void RenderFrame()
{
      [...]
      GL.Draw(myObject, myShader, depthBuffer, projMatrix, GLMode.Triangle);
      [...]
}
```
Afterwards you can merge the MSAA buffers into the colorbuffer:
```c#
void RenderFrame()
{
      [...]
      //Blend the MSAA buffers into the linked color buffer
      MSAA.Run();

      //Finally display the image
      GL.Blit(colorBuffer, formData);
}
