[chmutil]: https://github.com/CRBS/chmutil
[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html
[modules]: http://modules.sourceforge.net/
[bash]: https://en.wikipedia.org/wiki/Bash_(Unix_shell)
This page describes steps to setup chmutil on **[Gordon][gordon]** cluster. It is assumed the reader already has an account on the **[Gordon][gordon]** and is able to ssh to the cluster.

### Setting up python on Gordon

#### Step 1) Load Python module

[Gordon][gordon] uses the [Environment Modules][modules] package to configure user environments. By default python is not loaded in a user's environment. 

To load Python for the current terminal run this:

```Bash
module load python/2.7.10
# if error is returned about modules not found remove
# the # on the next line and run that command and try again:
# source /etc/profile.d/modules.sh 
```

TO make the above change permanent for future shells do the following on [Gordon][gordon]:

For **[Bash][bash]** shell, append the above to **~/.bashrc** file like so:

```Bash
echo "module load python/2.7.10" >> ~/.bashrc
echo "module load singularity/2.1.2" >> ~/.bashrc
source ~/.bashrc
```

#### Step 3) Update **PATH** to include **~/.local/bin**

For **[Bash][bash]** shell, update PATH entry in **~/.bashrc** or do this:

```Bash
echo "export PATH=$PATH:~/.local/bin" >> ~/.bashrc
source ~/.bashrc
```

#### Step 3) Install [chmutil][chmutil]

**NOTE:** THIS IS NOT WORKING YET CAUSE chmutil is NOT in pypi at the moment.

```Bash
pip install --user chmutil
```

To test run this:

```Bash
createchmjob.py --version
```