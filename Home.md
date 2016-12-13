[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html
[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page

**chmutil** is an application that when given a set of images and a trained CHM model, generates a set of jobs to run CHM on the input images. These jobs are suitable to run on HPC resources such as ([Gordon][gordon], [Rocce][rocce], and [Comet][comet]).

              CHM requires TWO phases of processing.

              In the FIRST phase CHM tasks are run which work on tiles of each
              image in the input. This is done to parallelize the processing
              as well as reduce the memory footprint of CHM which gets huge on
              tiles larger then 1000x1000. For example tiles of 500x500 easily
              use 4 to 6 gigabytes of ram. These tiles are stored on the
              filesystem under <outdir>/chmrun/tiles/<image.png> directories
              desribed below.

              In the SECOND phase merge tasks are run which combine the tiles
              into what are known as probability maps. Probability maps are
              simply greyscale 8-bit images (values 0-255)
              of the same size as in the input images where the intensity of
              the pixel correlates to the probability that it belongs to the
              feature trained for in the trained model. The probability maps
              are stored in <outdir>/chmrun/probmaps directory described
              below.




**Overview of how jobs are generated:**

![chmutil job overview](https://github.com/CRBS/chmutil/blob/master/images/chmutil.png)




