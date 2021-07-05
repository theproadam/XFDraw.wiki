## Copying bitmaps onto a buffer
For starters it is recommended to use a fixed size 32bpp bitmap, ideally a small one. Bitmaps are very slow and thus you should let XFDraw handle most of the performance related tasks:
```c#
Bitmap frameData = new Bitmap(400, 300);
```
Next up, use the `GLExtra.BlitIntoBitmap()` function to copy the colorBuffers contents into the bitmap:
```c#
GLExtra.BlitIntoBitmap(frameBuffer, frameData, new Point(0, 0), new Rectangle(0, frameBuffer.Height - 100, 400, 100));
```
###### The contents are copied to ensure nice and crisp text anti aliasing. Also it improves performance by not having to alpha compare and multiply.
Now you can now do anything with your bitmap:
```c#
using (Graphics g = Graphics.FromImage(frameData))
{
       g.DrawString("XFDraw v0.4.3", new Font("Consolas", 12), Brushes.White, new Rectangle(0, 0, 200, 200));
       g.DrawString("XF2  : " + LastFPS + " FPS", new Font("Consolas", 12), Brushes.White, new Rectangle(0, 20, 200, 200));
}
```
Lastly, it time to blit the bitmap back onto the framebuffer:
```c#
GLExtra.BlitFromBitmap(frameData, frameBuffer, new Point(0, frameBuffer.Height - 100), new Rectangle(0, 0, 400, 100));  
```
And thats finally it! XFDraw will handle the bitmap flipping manually.


