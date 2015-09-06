How does a ReTex program look and work?

- A interactive "environment" (a "command line shell")
- notion of a "workspace" (the catalogue of texts [source files] the system should consider right now) 

A classic layout:

```
catalogue: Y (99 files)         | output command description
file: X                         | 
________________________________|________________________________
                                |
                                |
              editor            |          output
                                |
________________________________|________________________________
$                          command line
_________________________________________________________________
```
- editor show file X, 
- catalogue is the root folder that contains all relevant files
- output shows result of last command
- command line to enter application commands such as
 - open file Z
 - list books about K
 - compose HTML (for edited source)