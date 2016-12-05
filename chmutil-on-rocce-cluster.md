[miniconda]: http://conda.pydata.org/miniconda.html
[chmutil]: https://github.com/CRBS/chmutil
This page describes steps to setup chmutil on rocce cluster. It is assumed the reader already has an account on the **rocce** and is able to ssh to the cluster.

### Setting up python on rocce

#### Step 1) Install [Miniconda][miniconda]

**chmutil** is built to be installed via **pip**. Unfortunately this is not setup on **rocce** so to get around it we will use [Miniconda][miniconda]

### [**Click here for Miniconda installation instructions**](Installing-Miniconda-on-rocce)

#### Step 2) Install [chmutil][chmutil]

**NOTE:** THIS IS NOT WORKING YET CAUSE chmutil is NOT in pypi at the moment.

```Bash
pip install chmutil
```

To test run this:

```Bash
createchmjob.py --version
```