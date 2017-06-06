[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page
[chm_singularity]: https://github.com/crbs/chm_singularity
[chmutah]: https://www.sci.utah.edu/software/chm.html

**chmutil** is a set of command line tools to assist in training and running the supervised learning algoritm [Cascaded Hierarchical Model (CHM)][chmutah] via [CHM Singularity Image][chm_singularity] on a large set of input images on HPC resources such as ([Rocce][rocce], and [Comet][comet]).

**Overview of running CHM:**

```Bash
createchmjob.py ./images ./labels ./trainedmodel ./run --chmbin /bin/chm.img \
--cluster rocce
```

![chmutil job overview](https://github.com/CRBS/chmutil/blob/master/images/chmutil.png)


CHM requires **TWO** phases of processing. In the **FIRST** phase CHM tasks are run which analyze sets of tiles on the input images. This is done to parallelize the processing
as well as reduce the memory footprint of CHM which gets huge on
tiles larger then 1,000x1,000. For example, tiles of 500x500 easily
use 4 to 6 gigabytes of ram. These tiles are stored on the
filesystem under **<jobdir>/chmrun/tiles/<image.png>** directories.

In the SECOND phase, merge tasks are run which combine the tiles
into what are known as probability maps. Probability maps are
simply greyscale 8-bit images (values 0-255)
of the same size as in the input images where the intensity of
the pixel correlates to the probability that it belongs to the
feature trained for in the trained model. The probability maps
are stored in **<jobdir>/chmrun/probmaps** directory.

### Installation on clusters

##### [Installing chmutil on Comet cluster](chmutil-on-comet-cluster)

##### [Installing chmutil on Rocce](chmutil-on-rocce-cluster)

### Commands

##### [createchmimage.py](createchmimage.py)

##### [createprobmapoverlay.py](createprobmapoverlay.py)

##### [createtrainingmrcstack.py](createtrainingmrcstack.py) -- ALPHA implementation and may not work

##### [mergetiles.py](mergetiles.py)

### Structure of job

##### [Job file structure](Job-file-structure)

### [Tips and Tricks](tips-and-tricks)








