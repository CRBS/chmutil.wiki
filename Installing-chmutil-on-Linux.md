There are multiple ways to install **chmutil** via the [pip](pip) command. **Options 1 and 2** install **chmutil** into the main Python installation. **Option 3** installs **chmutil** into directories under the current user's home directory.

**Open a terminal and choose one of the install options below:**

#### Option 1) Installation

As super user:

```Bash
pip install chmutil
```
or via **sudo**

```Bash
sudo pip install chmutil
```

or install into user's own directory (does not require super user privileges)

```Bash
pip install chmutil --user
```
If this option is used then the following must be added to the user's path:

```Bash
~/.local/bin
```