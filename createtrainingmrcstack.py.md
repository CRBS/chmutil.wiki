[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[imod]: http://bio3d.colorado.edu/imod/
[wget]: https://en.wikipedia.org/wiki/Wget
[newstack]: http://bio3d.colorado.edu/imod/doc/man/newstack.html
**createtrainingmrcstack.py IS AN ALPHA IMPLEMENTATION AND MAY NOT WORK**

**createtrainingmrcstack.py** creates an [MRC][mrc] file with help of [IMOD][imod] by extracting random tiles from a 
directory of images.


![Overview of what createtrainingmrcstack.py does](images/createtrainingmrcstackoverview.png)

### NOTE: createtrainingmrcstack.py requires [IMOD][imod] which are used to create the [MRC][mrc] file.

**Basic command:**

```Bash
createtrainingmrcstack.py <directory containing images> <# of random tiles to extract> <destination mrc file>
```

**Example usage:**

```Bash
createtrainingmrcstack.py ./myimages 5 ./traindata.mrc
```

**For help run:**

```Bash
createtrainingmrcstack.py --help
```

Examples below use the following image as input:

![image of bubbles against backdrop of sky](images/bubbles_gray.png)

How to download the above image using [wget][wget]:

```Bash
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/bubbles_gray.png
```

### Example usage no options

The following command will extract 2 random tiles of default size (512x512 pixels) from the **bubbles_gray.png** image under the **./images** directory. Those tiles will then be put into a [MRC][mrc] file using the [IMOD][imod] command [newstack][newstack]

**NOTE:** The command below assumes the **bubbles_gray.png** was put in the **images/** subdirectory

```Bash
createtrainingmrcstack.py ./images 2 result.mrc
```

If above command is successful, output similar to the following will be seen:

```Bash
THIS PROGRAM IS AN ALPHA IMPLEMENTATION AND MAY NOT WORK

 RO image file on unit   1 : 0000.tif     Size=        256 K

                    This is a TIFF file.

 Number of columns, rows, sections .....     512     512       1
 Map mode ..............................    0   (byte)                     
 Start cols, rows, sects, grid x,y,z ...    0     0     0     512    512      1
 Pixel spacing (Angstroms)..............   1.000      1.000      1.000    
 Cell angles ...........................   90.000   90.000   90.000
 Fast, medium, slow axes ...............    X    Y    Z
 Origin on x,y,z .......................    0.000       0.000       0.000    
 Minimum density .......................   0.0000                               
 Maximum density .......................   255.00                               
 Mean density ..........................   127.50                               
 tilt angles (original,current) ........   0.0   0.0   0.0   0.0   0.0   0.0
 Space group,# extra bytes,idtype,lens .        0        0        0        0

     0 Titles :


 NEW image file on unit   2 : /trainexample/result.mrc
 section   input min&max       output min&max  &  mean
     0      7.00    255.00      7.00    255.00     93.82

 RO image file on unit   1 : 0001.tif     Size=        256 K

                    This is a TIFF file.

 Number of columns, rows, sections .....     512     512       1
 Map mode ..............................    0   (byte)                     
 Start cols, rows, sects, grid x,y,z ...    0     0     0     512    512      1
 Pixel spacing (Angstroms)..............   1.000      1.000      1.000    
 Cell angles ...........................   90.000   90.000   90.000
 Fast, medium, slow axes ...............    X    Y    Z
 Origin on x,y,z .......................    0.000       0.000       0.000    
 Minimum density .......................   0.0000                               
 Maximum density .......................   255.00                               
 Mean density ..........................   127.50                               
 tilt angles (original,current) ........   0.0   0.0   0.0   0.0   0.0   0.0
 Space group,# extra bytes,idtype,lens .        0        0        0        0

     0 Titles :

     1     36.00    255.00     36.00    255.00     99.82
```



