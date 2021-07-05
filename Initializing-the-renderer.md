## Initialization
Unlike renderXF, there is no need to initialize anything, as XFDraw uses a static class called `GL`.

If you would like, you can always call `GL.Initialize();` to perform compatibility checks manually, however they should happen automatically whenever any `GL` method is used.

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






