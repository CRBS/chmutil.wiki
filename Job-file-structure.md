[configparser]: https://docs.python.org/3/library/configparser.html
This page shows the file and directory structure of a CHM job. 

Structure in a tree view with descriptions of files and directories below:

```Bash
.
|-- base.chm.tasks.list
|-- batched.chm.tasks.list
|-- base.merge.tasks.list
|-- batched.merge.tasks.list
|-- chmrun/
|   |-- mergestdout/
|   |-- overlaymaps/
|   |-- probmaps/
|   |-- stdout/
|   |-- tiles/
|   |   `-- DIRECTORY FOR EACH INPUT IMAGE/
|   `-- tmp/
|-- runjobs.CLUSTER
`-- runmerge.CLUSTER
```

##### base.chm.tasks.list
This is the main configuration file for CHM jobs. Since chmutil is a Python application [ConfigParser][configparser] is used for the configuration which follows this format:

```Bash
[DEFAULT]
KEY = VALUE

[SECTION]
KEY = VALUE
````

Described below are the common keys in the **DEFAULT** section:

* **chmutilversion** -- Outputs version of chmutil as obtained by **createchmjob.py --version**

* **jobdir** Full path to job directory. This path is prepended to relative paths for CHM jobs making it easy to move this whole job to another filesystem or directory path.

* **images** Full path to input images. This path is prepended to relative image paths for CHM jobs making adjustment easy.

* **chmbin** Full path to CHM singularity image 

* **model** Full path to CHM trained model directory

* **tilespertask** Number of tiles each CHM job should analyze. Each tile is defined by -t ROW,COL flag seen in the **[#]** jobs below. 


**Example:**
```Bash
[DEFAULT]
chmutilversion = 0.4.0
jobdir = /foo/tests/chmjob/comet
images = /foo/tests/chmjob/images
chmbin = /foo/tests/chmjob/chm.img
model = /foo/tests/chmjob/trainedmodel
tilespertask = 50
tilesize = 512x512
overlapsize = 0x0
disablehisteqimages = False
taskspernode = 16
cluster = comet

[1]
inputimage = histeqimage.png
args = -t 1,1 -t 1,2 -t 1,3 -t 1,4 -t 1,5 -t 1,6 -t 2,1 -t 2,2 -t 2,3 -t 2,4 -t 2,5 -t 2,6 -t 3,1 -t 3,2 -t 3,3 -t 3,4 -t 3,5 -t 3,6 -t 4,1 -t 4,2 -t 4,3 -t 4,4 -t 4,5 -t 4,6 -t 5,1 -t 5,2 -t 5,3 -t 5,4 -t 5,5 -t 5,6 -t 6,1 -t 6,2 -t 6,3 -t 6,4 -t 6,5 -t 6,6 -t 7,1 -t 7,2 -t 7,3 -t 7,4 -t 7,5 -t 7,6
outputimage = tiles/histeqimage.png/001.histeqimage.png

[2]
inputimage = 1.histeqimage.png
args = -t 1,1 -t 1,2 -t 1,3 -t 1,4 -t 1,5 -t 1,6 -t 2,1 -t 2,2 -t 2,3 -t 2,4 -t 2,5 -t 2,6 -t 3,1 -t 3,2 -t 3,3 -t 3,4 -t 3,5 -t 3,6 -t 4,1 -t 4,2 -t 4,3 -t 4,4 -t 4,5 -t 4,6 -t 5,1 -t 5,2 -t 5,3 -t 5,4 -t 5,5 -t 5,6 -t 6,1 -t 6,2 -t 6,3 -t 6,4 -t 6,5 -t 6,6 -t 7,1 -t 7,2 -t 7,3 -t 7,4 -t 7,5 -t 7,6
outputimage = tiles/1.histeqimage.png/001.1.histeqimage.png
```
