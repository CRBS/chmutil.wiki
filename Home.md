[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page
[chm_singularity]: https://github.com/crbs/chm_singularity
[chmutah]: https://www.sci.utah.edu/software/chm.html

**chmutil** is a set of command line tools to assist in training and running the supervised learning algoritm [Cascaded Hierarchical Model (CHM)][chmutah] via [CHM Singularity Image][chm_singularity] on a large set of input images on HPC resources such as ([Rocce][rocce], and [Comet][comet]).

\<todo: add graphic showing probability map generation output from chm\>

### Installation

Installation on Linux/mac is as easy as running this:

```Bash
pip install chmutil
```
Installation on clusters:

##### [Installing chmutil on Comet cluster](chmutil-on-comet-cluster)

##### [Installing chmutil on Rocce](chmutil-on-rocce-cluster)

### [Tutorials](Tutorials)

### Commands

##### [createchmjob.py](createchmjob.py)

##### [createchmimage.py](createchmimage.py)

##### [createprobmapoverlay.py](createprobmapoverlay.py)

##### [createtrainingmrcstack.py](createtrainingmrcstack.py) -- ALPHA implementation and may not work

##### [mergetiles.py](mergetiles.py)








