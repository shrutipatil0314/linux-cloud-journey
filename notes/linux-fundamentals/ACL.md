Access Control List(ACL) Basic Commands

1. ACL stands for Access Control List, an advanced permission mechanism in Linux.
2. Traditional Linux permissions are limited to just three categories: owner, group, and others.
3. ACLs allow administrators to set fine-grained permissions for specific users and groups.
4. Using ACLs, you can grant different levels of access (like read or write) to multiple users on the same
file while keeping default permissions intact.

Basic command 

1. Use the 'mount | grep acl' command to check if the current file system supports ACLs.
2. The 'getfacl' command displays the access control list for a specified file or directory.
3. Use 'setfacl -m' to grant or modify permissions for specific users or groups.
4. The '-x' flag with 'setfacl' removes specific ACL entries from a file.
5. Apply the '-d' flag to set default ACLs on a directory, which affects all newly created files within it.
