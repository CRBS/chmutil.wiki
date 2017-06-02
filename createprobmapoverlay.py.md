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

### Example usage no options

The command below takes the images above and overlays them with default parameters. **createprobmapoverlay.py** by default uses blue for the overlay color and a threshold of 30% and a default opacity of 70.

```Bash
createprobmapoverlay.py corgi_small_grayonly.png corgi_small_probmap.png corgi_small_overlay.png
```

![corgi blue overlay](images/corgi_small_overlay.png)

### Example usage with opacity option

The command below takes the images above and overlays them with default parameters. **createprobmapoverlay.py** by default uses blue for the overlay color and a threshold of 30% and a default opacity of 70.

```Bash
createprobmapoverlay.py corgi_small_grayonly.png corgi_small_probmap.png corgi_small_overlay99.png --opacity 99
```

![corgi blue overlay](images/corgi_small_overlay99.png)