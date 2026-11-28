File premissions using Numeric mode 

premission to a file and directory can also be assigned numeric 

--> chmod 4 4 4
          | | |
          | | -- other
          | ---- group
          ------ user

number   | permission type | symbol (rwx) | meaning |

0          no prem              - - -       no read , no wirte , no execute

1          execute only         - - x       can run/execute the file 

2          write only           - w -       can modify / write the file 

3          write and execute    - w x       can write and execute

4          read only            r - -       can read the file

5          read/execute         r - x       can read and execute 

6          read/write           r w -       can read and write

7          read/write/execute   r w x       full permission


There are 2 owners of a file or a directory 

--> user  & group

command to change file ownership

-->  chown & chgrp 

* chown changes the ownership of a file 
* chgrp change the group ownership of a file

recursive ownership change option ( cascade )

      
