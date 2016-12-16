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

* Main configuration file for CHM job. Created when **createchmjob.py** is run and contains CHM tasks to run.

##### [batched.chm.tasks.list](batched.chm.tasks.list)

* Batched CHM task configuration file. This defines how the CHM tasks in [base.chm.tasks.list](base.chm.tasks.list) are batched on individual compute nodes in the cluster. Created when **checkchmjob.py <jobdir> --submitted** is run.

##### [base.merge.tasks.list](base.merge.tasks.list)

* Configuration of merge tasks. Created when **createchmjob.py** is run.

##### [batched.merge.tasks.list](batched.merge.tasks.list)

* Batched merge task configuration file. This defines how the merge tasks in [base.merge.tasks.list](base.merge.tasks.list) are batched on individual compute nodes in the cluster. Created when **checkchmjob.py <jobdir> --submitted** is run.