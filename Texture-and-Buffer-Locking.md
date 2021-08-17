## Locking buffers and textures
Sometimes it is necessary to read and write to GLTexture or a GLBuffer. Since XFDraw is supports multithreaded rendering and has a advanced buffer locking system, special `LockPixels()` and `LockBuffer()` methods were added to improve reading and writing performance. Without these, any buffers would need to lock and unlock themselves while reading or writing any data.

###### XFDraw performs range checks on both GLTextures and GLBuffers, and will throw an exception if an index is out of range!

#### Why?
Since XFDraw supports multithreaded rendering, this allows any buffer to be resized by another thread, which is not the rendering thread. So if you resize the framebuffer while it is being written to, you will segfault the application. To prevent this, XFDraw has internal buffer safety built in to support special non-critical (read and write, any # threads) and critical locks (resize, 1 thread).


#### Critical vs Non-Critical Locking
When you call the `Draw()` method, any buffers, textures and framebuffers will be Non-Critically locked. This essentially means that during a non-critical lock, the buffer can still be written to and read from. However, it cannot be resized. When the `Resize()` function is called, the buffers will be critically locked, and thus prevent any other thread from using it during that period. Obviously, if a critical lock is requested, it will have to wait until each queued non-critical lock is released.

### Locking a GLTexture
To lock a GLTexture and access its data, use the `LockPixels()` method along with its delegate:
```c#
GLTexture myTexture = new GLTexture(1024, 768, typeof(float));

myTexture.LockPixels(delegate(GLFloatBytes data) {
    for (int h = 0; h < myTexture.Height; h++)
    {
        for (int w = 0; w < myTexture.Width; w++)
        {
            float readData = data.GetPixel(w,h);
            data.SetPixel(w, h, readData);
        }
    }
});
```
To help improve performance, not generics were used or boxed objects. You will need to choose the correct delegate for you data:
##### Types of delegates
| Class Name    | Type Supported |
| ------------- | -------------  |
| GLBytes4      | int            |
| GLFloatBytes  | float          |
| GLBytes8      | Vector2        |
| GLBytes12     | Vector3        |

### Locking a GLBuffer
Since GLBuffer aren't likely to be big, XFDraw supports the standard indexers you would find on a array:
```c#
GLBuffer myBuffer = new GLBuffer(sizeof(float) * 3, 3);

myBuffer[0] = 10.0f;
myBuffer[1] = 20.0f;
myBuffer[2] = 30.0f;
```
However you can always lock it:
```c#
myBuffer.LockBuffer(delegate(GLBufferData data)
{
    data[0] = 10.0f;
    data[1] = 20.0f;
    data[2] = 30.0f;
    data[4] = 40.0f; //an exception will be thrown for out of range
});
