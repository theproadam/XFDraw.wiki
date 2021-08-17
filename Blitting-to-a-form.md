## Blitting to a form
To blit a framebuffer to your form, you will first need to create a BlitData class which will contain the necessary handles to do so:
```c#
BlitData formData = new BlitData(myForm);
```

Next, you can call the `GL.Blit()` function with your blit data:
```c#
GL.Blit(colorBuffer, formData);
```

###### You can blit anything that is 32bpp.