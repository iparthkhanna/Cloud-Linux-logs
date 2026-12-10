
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

# usermod
It changes an existing user's account properties

- id devuser01 = it will give every info about the user pid, gid, groups he is in...

- sudo usermod -aG users devuser01

- -a = append, means make sure that user does not get out of other suplementry groups
- -G = specify supplementary group!!

Eg: 
parthkhanna@PARTH:/home$ sudo usermod -aG users devuser01
[sudo] password for parthkhanna:
parthkhanna@PARTH:/home$
parthkhanna@PARTH:/home$ id devuser01
uid=1113(devuser01) gid=1113(devuser01) groups=1113(devuser01),100(users),1000(parthkhanna)
parthkhanna@PARTH:/home$ groups devuser01
devuser01 : devuser01 users parthkhanna
parthkhanna@PARTH:/home$
parthkhanna@PARTH:/home$
parthkhanna@PARTH:/home$ su - devuser01
Password:
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.6.87.2-microsoft-standard-WSL2 x86_64)

# chown and chgrp

- First made one dir and file 
parthkhanna@PARTH:~$ mkdir -p linux-ch
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ cd linux-ch
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ echo "ownership practice" > ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l ownership.txt
-rw-r--r-- 1 parthkhanna parthkhanna 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$

Now, As per this file is owned by parthkhanna...

parthkhanna@PARTH:~/linux-ch$ sudo chown devuser01 ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l ownership.txt
-rw-r--r-- 1 devuser01 parthkhanna 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$

- sudo chown devuser01 ownership.txt

This will change the ownership..

# Now change group (chgrp)

- sudo chgrp users ownership.txt

parthkhanna@PARTH:~/linux-ch$ sudo chgrp users ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l ownership.txt
-rw-r--r-- 1 devuser01 users 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$

# change owner and group together:

sudp chown parthkhanna:parthkhanna ownership.txt
ls -l ownership.txt

parthkhanna@PARTH:~/linux-ch$ sudo chown parthkhanna:parthkhanna ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l ownership.txt
-rw-r--r-- 1 parthkhanna parthkhanna 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$


# sudo & visudo

- SUDO

whoami -> current user name

sudo whoami -> root


- visudo
It safely edits the sudoers configuration. It checks the syntax before saving helping, prevent config mistakes that could lock admin out of sudo access

sudo visudo -c =  this checks the existing sudoers config without changing it


