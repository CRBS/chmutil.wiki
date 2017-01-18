[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html

This page contains various tips and tricks one can use on [Gordon][gordon] cluster

### To exclude nodes

# THIS DOES NOT WORK

```Bash
#PBS -l host=!HOST1&!HOST2&!HOST3
```