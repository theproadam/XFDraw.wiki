## Creating a texture
To create a texture, it is the same as creating a framebuffer:
```c#
GLTexture myTexture = new GLTexture(1024, 1024, typeof(Color4));
```

If you would like to load a bitmap into the texture, you will first have to convert the bitmap into 32bpp bitmap. Here is some example code pulled from the `ObjectLoader` class in the ShadowMappingDemo:
```c#
public static GLTexture LoadTexture(string fileName)
{
        //Load bitmap from file
        Bitmap src = new Bitmap(fileName);
        //Create texture to hold the bitmap
        GLTexture texture = new GLTexture(src.Width, src.Height, typeof(Color4));

        //call the bitmap converter
        BitmapConvert(src, texture);
        return texture;
}

static void BitmapConvert(Bitmap src, GLTexture dest)
{
        //Convert the bitmap to 32bpp and flip it
        Bitmap bmp = new Bitmap(src);
        bmp.RotateFlip(RotateFlipType.RotateNoneFlipY);

        //Blit the bitmap into the texture
        GLExtra.BlitFromBitmap(bmp, dest, new Point(0, 0), new Rectangle(0, 0, dest.Width, dest.Height));
}
```