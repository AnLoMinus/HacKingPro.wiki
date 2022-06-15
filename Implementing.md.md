# 05 - Hassword Hacking
## Hydra Commands
```shell 
hydra -l user -P passlist.txt ftp://MACHINE_IP
```
### SSH
```shell
﻿hydra -l <username> -P <full path to pass> MACHINE_IP -t 4 ssh
```

