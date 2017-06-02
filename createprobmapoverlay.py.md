[corgipixabay]: https://pixabay.com/photo-1600054/

Creates new image by overlaying a probability map, set to a user specified color, semi-transparently on top of a base image.


Example Usage:

```Bash
createprobmapoverlay.py baseimage.png probmap.png overlay.png
```

Examples below use the following [image from Pixabay][corgipixabay] as input converted to grayscale with [createchmimage.py](createchmimage.py):

![grayonly corgi](images/corgi_small_grayonly.png)

and this probability map image:

![corgi probmap](images/corgi_small_probmap.png)

### Example usage

```Bash
createprobmapoverlay.py corgi_small_grayonly.png corgi_small_probmap.png corgi_small_overlay.png
```

![corgi blue overlay](images/corgi_small_overlay.png)