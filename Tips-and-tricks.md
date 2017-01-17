### Gordon

#### To exclude nodes

To exclude nodes on **Gordon** add this line to header section of **runjobs.gordon** after invoking **checkchmjob.py --submit**

```Bash
# PBS -l host=!HOST1&!HOST2&!HOST3
```

Example: To exclude gcn-13-77.sdsc.edu and gcn-4-28.sdsc.edu add this line:

```Bash
# PBS -l host=!gcn-13-77.sdsc.edu&!gcn-4-28.sdsc.edu
```