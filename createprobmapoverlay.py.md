[corgipixabay]: https://pixabay.com/photo-1600054/
[wget]: https://en.wikipedia.org/wiki/Wget
Creates new image by overlaying a probability map, set to a user specified color, semi-transparently on top of a base image.

**Example usage:**

```Bash
createprobmapoverlay.py baseimage.png probmap.png overlay.png
```

**For help run:**

```Bash
createprobmapoverlay.py --help
```

Examples below use the following [image from Pixabay][corgipixabay] as input converted to grayscale with [createchmimage.py](createchmimage.py):

![grayonly corgi](images/corgi_small_grayonly.png)

and some of the examples use this probability map image:

![corgi probmap](images/corgi_small_probmap.png)

How to download the above two images using [wget][wget]:

```Bash
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/corgi_small_grayonly.png
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/corgi_small_probmap.png
```

### Example usage no options

The command below takes the images above and overlays them with default parameters. **createprobmapoverlay.py** by default uses blue for the overlay color and a threshold of 30% and a default opacity of 70.

```Bash
createprobmapoverlay.py corgi_small_grayonly.png corgi_small_probmap.png \ 
corgi_small_overlay.png
```

![corgi blue overlay](images/corgi_small_overlay.png)

### Example usage with opacity option

The command below takes the images above and overlays them with added **--opacity** option set to 250. **--opacity** values can range between 0 and 255, where 0 means completely transparent and 255 is opaque. 

```Bash
createprobmapoverlay.py corgi_small_grayonly.png corgi_small_probmap.png \
 corgi_small_overlay250.png --opacity 250
```

![corgi blue overlay](images/corgi_small_overlay250.png)