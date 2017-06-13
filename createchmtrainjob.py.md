[chm_singularity]: https://github.com/crbs/chm_singularity
[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page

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

#### Step 1 Download training data

```Bash
wget 

####