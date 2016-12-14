Configuration file that defines how CHM tasks are batched on compute nodes.

```Bash
[#]
taskids = COMMA DELIMITED LIST OF TASK IDS
```

The value inside **[\#]** is a number that corresponds to a CHM task (ie 1, 2, 3, etc..) in [base.chm.tasks.list](base.chm.tasks.list) 


**Example:**

```Bash
[1]
taskids = 12,13,14,15

[2]
taskids = 16,17,18,19
```

