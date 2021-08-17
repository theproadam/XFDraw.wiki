## Initialization
Unlike renderXF, there is no need to initialize anything, as XFDraw uses a static class called `GL`.

#### Page is deprecated. Will be replaced soon.

It is recommended to call `GL.Initialize();` to perform compatibility checks and DLL importing during startup, instead of a less convenient time where the first `GL` method is called.

### Lets look at some of the methods offered by the `GL` class:

##### `GL.Blit(GLTexture Data, BlitData Destination)`
This method essentially blits a texture (which can be a framebuffer) onto a form provided in BlitData class.
<br/><br/>

##### `GL.Clear(GLTexture TargetBuffer, byte R, byte G, byte B)`
This method clears a selected texture (or framebuffer) with a specific color. It is very fast.
<br/><br/>

##### `GL.Clear(GLTexture TargetBuffer)`
This method clears a selected texture (or framebuffer) with zeroes.
<br/><br/>

##### `GL.Draw(Shader shader, GLTexture depthBuffer)`
This method draws an object linked via a shader, and compared its depth via a depth buffer.
<br/><br/>

##### `GL.Pass(Shader shader)`
This method executes a screenspace shader.






