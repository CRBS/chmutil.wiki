[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[corgipixabay]: https://pixabay.com/photo-1600054/
[imageopsgrayscale]: http://pillow.readthedocs.io/en/4.1.x/reference/ImageOps.html#PIL.ImageOps.grayscale
[imageopsequalize]: http://pillow.readthedocs.io/en/4.1.x/reference/ImageOps.html#PIL.ImageOps.equalize
[imageopsautocontrast]: http://pillow.readthedocs.io/en/4.1.x/reference/ImageOps.html#PIL.ImageOps.autocontrast
[pillow]: https://python-pillow.org/

**createchmimage.py** will convert an image to grayscale, then optionally autocontrast, blur, and downsample the image saving it in [png][png] format.

By default only the conversion to grayscale is performed.

Please note, regardless of order of optional flags the operations are performed in this order utilizing the [Pillow library][pillow]:

1. Grayscale
2. Equalize
3. AutoContrast
4. GaussianBlur
5. Downsample

For more information invoke **createchmimage.py --help** on the command line.

Examples below use the following [image from Pixabay][corgipixabay] as input:

![small corgi](images/corgi_small.png)


### Example invocation no options

Running with no options will convert image to grayscale using [Pillow ImageOps.grayscale][imageopsgrayscale] and write the image out as [png][png] file.

```Bash
createchmimage.py corgi_small.png corgi_small_grayonly.png
```

![grayonly corgi](images/corgi_small_grayonly.png)

### Example with equalize option

Running with **--equalize** option will convert image to grayscale and then using [Pillow ImageOps.equalize][imageopsequalize] equalize the image before writing it out as a [png][png] file.

```Bash
createchmimage.py corgi_small.png corgi_small_equalize.png --equalize
```

![equalize corgi](images/corgi_small_equalize.png)

### Example with autocontrast option

Running with **--autocontrast** option will convert image to grayscale and then using [Pillow ImageOps.autocontrast][imageopsautocontrast] autocontrast the image before writing it out as a [png][png] file.

```Bash
createchmimage.py corgi_small.png corgi_small_autocon.png --autocontrast
```

![autocontrast corgi](images/corgi_small_autocon.png)


### Example with gaussianblur option

Running with **--gaussianblur** option

```Bash
createchmimage.py corgi_small.png corgi_small_blur.png --gaussianblur
```

![gaussian blur corgi](images/corgi_small_blur.png)

### Example with downsample option

Running with **--downsample 2** option

```Bash
createchmimage.py corgi_small.png corgi_smal_down2.png --downsample 2
```

![downsample by 2 corgi](images/corgi_small_down2.png)

Running with **--downsample 4** option

```Bash
createchmimage.py corgi_small.png corgi_smal_down4.png --downsample 4
```

![downsample by 4 corgi](images/corgi_small_down4.png)



