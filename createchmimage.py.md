[corgipixabay]: https://pixabay.com/photo-1600054/

**createchmimage.py** will convert an to grayscale, then optionally autocontrast, blur, and downsample the image saving it in png format.

By default only the conversion to grayscale is performed.

Please note, regardless of order of optional flags the perations are performed in this order:

1. Grayscale
2. Equalize
3. AutoContrast
4. GaussianBlur
5. Downsample

Examples below use the following [image from Pixabay][corgipixabay] as input:

![small corgi](images/corgi_small.png)


### Example invocation no options

Running with no options will convert image to grayscale and write it out as png file.

```Bash
createchmimage.py corgi_small.png corgi_small_grayonly.png
```

![small corgi](images/corgi_small_grayonly.png)

### Example with equalize option

Running with **--equalize** option

```Bash
createchmimage.py corgi_small.png corgi_small_equalize.png --equalize
```

![small corgi](images/corgi_small_equalize.png)

### Example with autocontrast option

Running with **--autocontrast** option

```Bash
createchmimage.py corgi_small.png corgi_small_autocon.png --autocontrast
```

![small corgi](images/corgi_small_autocon.png)


### Example with gaussianblur option

Running with **--gaussianblur** option

```Bash
createchmimage.py corgi_small.png corgi_small_blur.png --gaussianblur
```

![small corgi](images/corgi_small_blur.png)



