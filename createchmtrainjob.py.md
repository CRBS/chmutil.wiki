[chm_singularity]: https://github.com/crbs/chm_singularity
[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell

**createchmtrainjob.py** is a tool that creates a script to run [CHM][chm_singularity] train job on a compute cluster such as [Comet][comet] and [Rocce][rocce]. 

![Shows createchmtrainjob overview graphic](images/createchmtrainjob.png)

**Example usage:**

```Bash
createchmtrainjob.py ./images ./labels ./run --chmbin /bin/chm.img \ 
 --cluster rocce
```

## Example usage on Rocce

#### Step 1 connect to Rocce

Open a terminal and connect to rocce via [ssh][ssh]. Replace **\<USER\>** with your **username**

```Bash
ssh <USER>@rocce.ucsd.edu
```

#### Step 2 Download training data

Replace **\<USER\>** with your **username**

```Bash
cd /data/<USER>
mkdir -p testtrain/images testtrain/labels
cd testtrain/images
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/traindata/images/x.000.png
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/traindata/images/x.001.png
cd ../labels
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/traindata/labels/x.000.png
wget https://raw.githubusercontent.com/wiki/CRBS/chmutil/images/traindata/labels/x.001.png
cd ..
```

If above is sucessful, running **tree** command as seen below should output the following:

```Bash
tree
.
|-- images
|   |-- x.000.png
|   `-- x.001.png
`-- labels
    |-- x.000.png
    `-- x.001.png
```

#### Step 3 Run createchmtrainjob.py to create chm train job script

```Bash
createchmtrainjob.py ./images ./labels ./run \
--chmbin <path to chm singularity image> \
--cluster rocce --maxmem 40 
```
If above command works then text similar to the following will be displayed:

```Bash
To submit run: cd /data/<USER>/testtrain/run; qsub /data/<USER>/testtrain/run/runtrain.rocce
```
In output above **\<USER\>** would be set to your **username**

#### Step 4 Check and wait for job completion

To see if job has finished run:

```Bash
qstat
```

If job is still running the output will look like this:

```Bash
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID 
-----------------------------------------------------------------------------------------------------------------
  12711 0.50500 chmtrainjo churas       r     06/13/2017 11:30:08 all.q@compute-0-22.local           1        
```

The column under **state** denotes if the job is queued to run **qw**, running **r** or if the job is not listed done.


