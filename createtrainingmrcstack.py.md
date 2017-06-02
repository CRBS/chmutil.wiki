[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[imod]: http://bio3d.colorado.edu/imod/

**createtrainingmrcstack.py IS AN ALPHA IMPLEMENTATION AND MAY NOT WORK**

**createtrainingmrcstack.py** creates an [MRC][mrc] file with help of [IMOD][imod] by extracting random tiles from a 
directory of images.


![Overview of what createtrainingmrcstack.py does](images/createtrainingmrcstackoverview.png)

### NOTE: createtrainingmrcstack.py requires [IMOD][imod] which are used to create the [MRC][mrc] file.


Example usage:

```Bash
createtrainingmrcstack.py ./myimages 5 ./traindata.mrc
```

For information on commands run with **--help** flag:

```Bash
createtrainingmrcstack.py --help
```

### Example data

The examples below utilize the following image as input:


