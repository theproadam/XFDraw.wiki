## Performance Box Blur
XFDraw includes a built in two pass 3x3 and 5x5 box blur pass that should take anywhere from 1.1ms for 3x3 blur and 2ms for the 5x5 blur. It is obviously faster than any custom written shader script, as it skips the edge pixels when blurring.

###### WARNING: The blur feature requires a temporary buffer as it is a two pass algorithm.

### Example usage for a float buffer
```c#
GLTexture ssaoBuffer = ...;
GLTexture tempBuffer = ...;

//in this case ssaoBuffer occupies both the input and output buffer
GLFast.BoxBlur5x5Float(ssaoBuffer, ssaoBuffer, tempBuffer);
```

### Example usage for a color buffer
```c#
GLTexture dof_Buffer = ...;
GLTexture tempBuffer = ...;

//colorBuffer is the output buffer in this scenario
GLFast.BoxBlur3x3(colorBuffer, dof_buffer, tempBuffer);

```