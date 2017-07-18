There are multiple ways to install **chmutil** via the [pip](pip) command. **Options 1 and 2** install **chmutil** into the main Python installation. **Option 3** installs **chmutil** into directories under the current user's home directory.

**Open a terminal and choose one of the install options below:**

#### Option 1) Installation as **root**

This option requires the terminal to be logged in as **root** user.

```Bash
pip install chmutil
```

#### Option 2) Installation as **root** via **sudo**

This option requires the user to have **sudo** rights to become the **root** user.
 
```Bash
sudo pip install chmutil
```

#### Option 3) Installation without super user access

```Bash
pip install --user chmutil
```
If this option is used then the following must be added to the user's path:

```Bash
~/.local/bin
```
