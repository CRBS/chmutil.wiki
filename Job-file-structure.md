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

##### [base.chm.tasks.list](base.chm.tasks.list)
* Main configuration file for CHM job. Created when **createchmjob.py** is run.

##### [batched.chm.tasks.list](batched.chm.tasks.list)