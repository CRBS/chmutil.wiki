[createtrainingmrcstack.py](createtrainingmrcstack.py) when run also generates what is known as a tile configuration file. This file contains the locations where the tiles were extracted from the parent images. 

Format of configuration file. Values in capital letters and in \<BLAH BLAH\> are labels described later:

```Bash
[DEFAULT]
imagedir = <PATH TO DIRECTORY WHERE IMAGES RESIDE>

[<IMAGE FILE NAME>]
<NUMBER IE 1> = <LEFT>,<UPPER>,<RIGHT>,<LOWER>
<NUMBER IE 2> = <LEFT>,<UPPER>,<RIGHT>,<LOWER>

[<ANOTHER IMAGE FILE NAME>]
<NUMBER IE 1> = <LEFT>,<UPPER>,<RIGHT>,<LOWER>
<NUMBER IE 2> = <LEFT>,<UPPER>,<RIGHT>,<LOWER>
```
