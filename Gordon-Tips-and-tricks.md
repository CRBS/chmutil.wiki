[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html

This page contains various tips and tricks one can use on [Gordon][gordon] cluster

### To exclude nodes

To exclude nodes on **Gordon** add this line to header section of **runjobs.gordon** after invoking **checkchmjob.py --submit**

```Bash
#PBS -l host=!HOST1&!HOST2&!HOST3
```

**Example:** To exclude **gcn-13-77.sdsc.edu** and **gcn-4-28.sdsc.edu** add this line:

```Bash
#PBS -l host=!gcn-13-77&!gcn-4-28
```
**NOTE:** To get this to work remove the **.sdsc.edu** from host name as shown in example above.