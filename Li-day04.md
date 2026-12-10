
# Linux Day 4

- Covering Topics: Users & Groups: /etc/passwd, /etc/shadow, /etc/group, useradd, usermod, passwd, chown, chgrp, su, sudo, and editing /etc/sudoers safely with visudo.

# Users and Groups

Linux is a multiuser OS, multiple user can access the same server but every user should have seprate identity.

Linux identifies user by UID.


-  cat /etc/passwd -> shows the user account info.

- cat /etc/shadow -> it  stores the password  hashes and  password files

- cat /etc/group -> stores group info and  group membership

# to find the exact current user:

- cmd = grep "^$(whoami):" /etc/passwd

^ = caret regular expression that forces grep to match the exact name that is given by $(whoami) at the very beginning

$ = it tell bash to pause and first run the command inside the paranthesis

/etc/passwd = output is = parthkh:x:1112:1112::/home/parthkh:/bin/sh

			  username:password-info-stored-in-/etc/shadow:UID:Primary-GID:user description but its empty:home-dir:login-shell

# groups

- cat /etc/group = shows all the system groups.

- groups = this cmd tells the groups only the current user belongs to.


# creating and managing users

- create a user

- sudo useradd -m -s /bin/bash devuser01

sudo - means cmd run with root admin privilages

useradd - utility in linux that will add user

-m - creates a user home directory

-s /bin/bash - set the detaul cmd line for HTM as bash

-- id devuser01
-- grep "^devuser01" /etc/passwd
-- ls -ld /home/devuser01
-ld = check permission for directory

# set password
-- sudo passwd = set password for youself
-- sudo passwd username = set password for user


