## Performance Box Blur
XFDraw includes a built in two pass 3x3 and 5x5 box blur pass that should take anywhere from 1.1ms for 3x3 blur and 2ms for the 5x5 blur. It is obviously faster than any custom written shader script, as it skips the edge pixels when blurring, thus saving boundary condition computation time.

###### WARNING: The blur feature requires a temporary buffer as it is a two pass algorithm.

## Base Example Usage
```c#
//ARGB Buffer
GLFast.BoxBlur3x3(outputBuffer, inputBuffer, tempBuffer);
GLFast.BoxBlur5x5(outputBuffer, inputBuffer, tempBuffer);

//Float Buffer
GLFast.BoxBlur3x3Float(outputBuffer, inputBuffer, tempBuffer);
GLFast.BoxBlur5x5Float(outputBuffer, inputBuffer, tempBuffer);
```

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

As always, no type checks are performed, so it is the users responsibility that the proper type method is used.