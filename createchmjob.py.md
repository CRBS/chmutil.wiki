[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page
[chm_singularity]: https://github.com/crbs/chm_singularity
[chmutah]: https://www.sci.utah.edu/software/chm.html
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell
[matlab]: https://www.mathworks.com/

**createchmjob.py** is a tool that makes it easy to process a large stack of images through CHM using HPC resources such as [Comet][comet] and [Rocce][rocce].

**Example usage:**

```Bash
createchmjob.py ./images ./trainedmodel ./run --chmbin /bin/chm.img \
--cluster rocce
```
#### Graphic showing processing pipeline of createchmjob.py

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

##### [Job file structure](Job-file-structure)

## Example usage on Rocce

This example runs [CHM][chm_singularity] on [Rocce][rocce] using a pre-trained model.

#### Step 1 connect to Rocce

Open a terminal and connect to rocce via [ssh][ssh]. Replace **\<USER\>** with your **username**

```Bash
ssh <USER>@rocce.ucsd.edu
```

#### Step 2 Download trained model and image

```Bash
cd /data/<USER>
mkdir -p testchm/images
cd testchm
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/data/model.tar.gz
tar -zxf model.tar.gz
cd images
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/bubbles_gray.png
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/bubbles_gray2.png
cd ..

```

If above is successful, running **tree** command should output the following:

```Bash
tree

.
|-- images
|   |-- bubbles_gray.png
|   `-- bubbles_gray2.png
|-- model
|   |-- MODEL_level0_stage1.mat
|   |-- MODEL_level0_stage2.mat
|   |-- MODEL_level1_stage1.mat
|   |-- output_level0_stage1
|   |   |-- x.000.mat
|   |   `-- x.001.mat
|   |-- output_level0_stage2
|   |   |-- x.000.mat
|   |   `-- x.001.mat
|   |-- output_level1_stage1
|   |   |-- x.000.mat
|   |   `-- x.001.mat
|   `-- param.mat
`-- model.tar.gz
```

#### Step 3 Run createchmjob.py to create job

```Bash
cd /data/<USER>/testchm
createchmjob.py ./images/ ./model ./chmrun \
 --chmbin <path to chm singularity image> \
 --disablechmhisteq --cluster rocce
```

Should output something similar to the following:

```Bash
Run this to submit job
/home/<USER>/miniconda2/bin/checkchmjob.py "/data/<USER>/testchm/chmrun" --submit
```

#### Step 4 Run checkchmjob.py to create configuration to run phase one of job

#### Step 5 Submit job to cluster


#### Step 6 Check and wait for job completion (takes ~X to run)


#### Step 7 Run checkchmjob.py to check and create configuration to run phase two of job


#### Step 8 Check and wait for job completion (takes ~X to run)


#### Step 9 View results
