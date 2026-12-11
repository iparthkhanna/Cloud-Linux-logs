
# Linux Day 5 -> Permission

Day 5 — Permissions & Special Bits
We'll follow your exact Day 11 syllabus:
1. Linux permissions: rwx, numeric permissions 755, 644, 600, 400 (including SSH key permissions).
2. Symbolic permissions: chmod u+x and related operations.
3. Default permissions: umask.
4. Special permissions: SUID, SGID and Sticky Bit.


Eg, parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ls -l
total 24
-rw-r--r-- 1 parthkhanna parthkhanna 4944 Dec  9 02:23 Li-day01.md
-rw-r--r-- 1 parthkhanna parthkhanna 2004 Dec  9 02:20 Li-day02.md
-rw-r--r-- 1 parthkhanna parthkhanna 2787 Dec 10 17:40 Li-day03.md
-rw-r--r-- 1 parthkhanna parthkhanna 4208 Dec 10 18:22 Li-day04.md
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$

# Permission is = -rw-r--r-- 

 -(hypen) means = regular file or it would have been shown (d) for dir.
 
 rw- = read write no execute permision to user bcz linux by default do that to newly created file.

 r-- = its read only for group no execute or write
 
 r-- = its for other users only read


# Numeric Permissions ->

 r is 4
 w is 2
 x is 1
 No permission (-) is 0

owner
rwx = 4+2+1 = 7
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4 (pvt files)
rw- = 4+2+0 = 6 (read only pvt files some ssh keys)

SSH pvt key commonly need restrictive permissions such as 600 or 400.

Eg. parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ touch file755 file644 file600 file400
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l
total 8
-rw-r--r-- 1 parthkhanna parthkhanna 41 Dec 11 03:53 app.log
-rw-r--r-- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file400
-rw-r--r-- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file600
-rw-r--r-- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file644
-rw-r--r-- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file755
-rw-r--r-- 1 parthkhanna parthkhanna 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ chmod 755 file755
parthkhanna@PARTH:~/linux-ch$ chmod 644 file644
parthkhanna@PARTH:~/linux-ch$ chmod 600 file600
parthkhanna@PARTH:~/linux-ch$ chmod 400 file400
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l
total 8
-rw-r--r-- 1 parthkhanna parthkhanna 41 Dec 11 03:53 app.log
-r-------- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file400
-rw------- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file600
-rw-r--r-- 1 parthkhanna parthkhanna  0 Dec 11 14:17 file644
-rwxr-xr-x 1 parthkhanna parthkhanna  0 Dec 11 14:17 file755
-rw-r--r-- 1 parthkhanna parthkhanna 19 Dec 10 18:07 ownership.txt
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ echo "hello checking permissions" > file400
-bash: file400: Permission denied
parthkhanna@PARTH:~/linux-ch$ cat file400
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ chmod 600 file400
parthkhanna@PARTH:~/linux-ch$ echo "hello checking permissions" > file400
parthkhanna@PARTH:~/linux-ch$ cat file400
hello checking permissions
parthkhanna@PARTH:~/linux-ch$

# Symbolic Permissions

u = owner
g = group
o = Others
a = All three categories
+ = add permission
- = remove permission
= is set permission

chmod u+x file.sh (user given write permission)

chmod g-w file.sh (remove group write permission)

chmod o-r file.sh (other will not have read permissions)

chmod a+r file.sh (all everyone have read permission)

chmod u=rw,g=r,o= file.sh (other will not have any permission to it)

# LAB

Practical example: making a script executable
Create a script:
echo '#!/bin/bash' > test.sh
echo 'echo "Linux permissions lab"' >> test.sh


Inspect it:
ls -l test.sh


Try executing it:
./test.sh


It will likely fail with Permission denied because it doesn't have execute permission.

Fix it:
chmod u+x test.sh
./test.sh


Now it should execute.


# umask - default permission

umask determines which permission bits are removed when new files and directories are created


