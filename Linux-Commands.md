## Users, Groups, and File Ownerships
**Create user:** `useradd USERNAME`\
**Set password:** `passwd USERNAME`\
**Create group:** `groupadd GROUPNAME`\
**Add user to group:** `usermod -aG GROUPNAME USERNAME`\
**Change user ownership of file/directory:** `chown USERNAME PATH`\
**Change group ownership** `chgrp GROUPNAME PATH`

### Chmod
**Set permissions:** `chmod XYZ`, in which X is the owner's permissions, Y is the group's permissions, and Z is everybody else's permissions.

0 - No permissions\
1 - Execute\
2 - Write\
3 - Write/Execute\
4 - Read\
5 - Read/Execute\
6 - Read/Write\
7 - Read/Write/Execute


