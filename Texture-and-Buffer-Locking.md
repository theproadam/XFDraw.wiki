## Locking buffers and textures
Sometimes is necessary to read and write to GLTexture or a GLBuffer. Since XFDraw is supports multithreaded rendering and has a advanced buffer locking system, special `LockPixels()` and `LockBuffer()` methods were added to improve reading and writing performance. Without these, any buffers would need to lock and unlock themselves while reading or writing any data.

#### Why?
Since XFDraw supports multithreaded rendering, this allows any buffer to be resized by another thread, which is not the rendering thread. So if you resize the framebuffer while it is being written to, you will segfault the application. To prevent this, XFDraw has internal buffer safety built in to support special non-critical (read and write, any # threads) and critical locks (resize, 1 thread).


#### Critical vs Non-Critical Locking
When you call the `Draw()` method, any buffers, textures and framebuffers will be Non-Critically locked. This essentially means that during a non-critical lock, the buffer can still be written to and read from. However, it cannot be resized. When the `Resize()` function is called, the buffers will be critically locked, and thus prevent any other thread from using it during that period. Obviously, if a critical lock is requested, it will have to wait until each queued non-critical lock is released.

