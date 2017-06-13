[chm_singularity]: https://github.com/crbs/chm_singularity

**createchmtrainjob.py** is a tool that creates a script to run [CHM][chm_singularity] train job on a compute cluster such as [Comet][comet] and [Rocce][rocce]. 

![Shows createchmtrainjob overview graphic](images/createchmtrainjob.png)

**Example usage:**

```Bash
createchmtrainjob.py ./images ./labels ./run --chmbin /bin/chm.img \ 
 --cluster rocce
```