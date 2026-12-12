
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

umask determines which permission bits are removed when new files and directories are created.

Its a permission blocker.

- for files max permission is 666 that linux give now umask is (022) which will be subracted from 666.
    666 - 022 = 644 (owner = rw- ,group = r-- , others = r--)

- for directories max permission is 777 now subtract umask (022) 
    777 - 022 = 755 (owner = drwx, group = r-x, other= r-x)

You can change umask by cmd -> umask 077 or any number you want.

It only affect to newly created one not previous ones.

# Special Permissions - SUID, SGID and Sticky Bit

These are additional permission bits beyond ordinary rwx

# SUID - set user ID = number 4
  4 number = SUID (Set User ID) lets a normal user run an executable binary with the temporary privileges of the file's owner (usually root).
 
    what it basically do is ls -ld /usr/bin/passwd (you will get -rwsr-xr-x this s is SUID)
    what this s do it give root permissions to owner to change his pass. 

      eg-> for changing your own pass just write passwd and it will start process for chnaging current pass.
	 
	where as for other users you need to write sudo passwd username, you need to ask for root permission by adding sudo.

parthkhanna@PARTH:~/linux-ch$ chmod u+s demo.md
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -l demo.md
-rwSr--r-- 1 parthkhanna parthkhanna 0 Dec 12 06:29 demo.md

parthkhanna@PARTH:~/linux-ch$ chmod u+x demo.md
parthkhanna@PARTH:~/linux-ch$ ls -l demo.md
-rwsr--r-- 1 parthkhanna parthkhanna 0 Dec 12 06:29 demo.md

- First we saw capital S bcz this file doesn't had execute permissions then we added x (execute permission) (u+x) then it became small s.


# SGID = Set Group ID = number 2

When we create any file it auto belongs to the group of owner only but in this SGID is used for shared directories so that if any file created inside it will auto inherits the directory group only.
So, that it will be easy for everyone in that group to modify files especiialy used by devops.

Eg -> parthkhanna@PARTH:~/linux-ch$ mkdir shared-dir
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -ld shared-dir
drwxr-xr-x 2 parthkhanna parthkhanna 4096 Dec 12 06:37 shared-dir
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ chmod g+s shared-dir
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -ld shared-dir
drwxr-sr-x 2 parthkhanna parthkhanna 4096 Dec 12 06:37 shared-dir

- That how we do it!!

Now see Eg of Group names..

parthkhanna@PARTH:~/linux-ch$ sudo chgrp adm shared-dir
[sudo] password for parthkhanna:
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ ls -ld shared-dir
drwxr-xr-x 2 parthkhanna adm 4096 Dec 12 06:39 shared-dir

parthkhanna@PARTH:~/linux-ch$ chmod g+s shared-dir
parthkhanna@PARTH:~/linux-ch$ ls -ld shared-dir
drwxr-sr-x 2 parthkhanna adm 4096 Dec 12 06:39 shared-dir
parthkhanna@PARTH:~/linux-ch$
parthkhanna@PARTH:~/linux-ch$ touch shared-dir/checking.txt
parthkhanna@PARTH:~/linux-ch$ ls -ld shared-dir/checking.txt
-rw-r--r-- 1 parthkhanna adm 0 Dec 12 06:42 shared-dir/checking.txt

# Stick Bits = 1 number

On a shared writable directory, users generally can delete or rename only entries they own, or entries they have the relevant privileged access to.
Eg is /tmp

parthkhanna@PARTH:~$ ls -ld /tmp
drwxrwxrwt 9 root root 4096 Dec 12 06:42 /tmp

here the t indicates the sticky bit.


Linux Permissions Lab Notes: Sticky Bit, Owner, Group & Others


1. Creating Directory & Applying Sticky Bit (1777)

• Commands: mkdir shared-temp → chmod 1777 shared-temp
• Result: Permissions changed from drwxr-xr-x (755) to drwxrwxrwt (1777).
• What happened: Everyone (u, g, o) now has full read, write, and execute access to the folder, while the trailing t (Sticky Bit) protects files inside from being deleted by non-owners.

2. Creating a File as Owner (parthkhanna)

• Commands: cat > shared-temp/check.txt << 'EOF' ... EOF
• Result: File created with -rw-r--r-- (644), owned by parthkhanna:parthkhanna.
• What happened: Because of the default umask (0022), parthkhanna gets read/write (rw-), while group and others get read-only (r--).

3. Testing Sticky Bit Protection as Another User (devuser01)

• Commands: su - devuser01 → cat check.txt / cat > check.txt / rm check.txt
• Results:
	• cat check.txt → Worked (file has r-- for others).
	• cat > check.txt → Permission denied (file lacks w permission for others, so devuser01 cannot overwrite its contents).
	• rm check.txt & rm -r shared-temp → Operation not permitted (even though shared-temp is 777, the Sticky Bit t stops devuser01 from deleting a file owned by parthkhanna).

4. Removing Sticky Bit (-t) & Locking Folder (700)

• Commands: chmod -t shared-temp → chmod 700 shared-temp
• Result: Permissions went from drwxrwxrwt (1777) → drwxrwxrwx (777) → drwx------ (700).
• Testing as devuser01: ls /home/parthkhanna/shared-temp returned Permission denied because 700 removes all permissions from both group and others.

5. Granting Group Access (770) — Why devuser01 Got In Again

• Command: chmod 770 shared-temp (drwxrwx---)
• Testing as devuser01: ls /home/parthkhanna/shared-temp worked and showed check.txt.
• Key takeaway: Even though others had ---, devuser01 is a member of the parthkhanna group, so Linux matched the group (g) permissions (rwx) and allowed access.

Cmd in Wsl: 

parthkhanna@PARTH:~$ mkdir shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ ls -ld shared-temp
drwxr-xr-x 2 parthkhanna parthkhanna 4096 Dec 12 07:04 shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ chmod 1777 shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ ls -ld shared-temp
drwxrwxrwt 2 parthkhanna parthkhanna 4096 Dec 12 07:04 shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ cat > shared-temp/check.txt << 'EOF'
> hey checking sticky bits.
> EOF
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ ls -ld shared-temp/check.txt
-rw-r--r-- 1 parthkhanna parthkhanna 26 Dec 12 07:07 shared-temp/check.txt
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ su - devuser01
Password:
devuser01@PARTH:~$
devuser01@PARTH:~$ ls -ld /home/parthkhanna/shared-temp
drwxrwxrwt 2 parthkhanna parthkhanna 4096 Dec 12 07:07 /home/parthkhanna/shared-temp
devuser01@PARTH:~$ ls -ld /home/parthkhanna/shared-temp/check.txt
-rw-r--r-- 1 parthkhanna parthkhanna 26 Dec 12 07:07 /home/parthkhanna/shared-temp/check.txt
devuser01@PARTH:~$
devuser01@PARTH:~$ rm -r /home/parthkhanna/shared-temp
rm: remove write-protected regular file '/home/parthkhanna/shared-temp/check.txt'? Yes
rm: cannot remove '/home/parthkhanna/shared-temp/check.txt': Operation not permitted
devuser01@PARTH:~$
devuser01@PARTH:~$ cat /home/parthkhanna/shared-temp/check.txt
hey checking sticky bits.
devuser01@PARTH:~$ cat > /home/parthkhanna/shared-temp/check.txt
-bash: /home/parthkhanna/shared-temp/check.txt: Permission denied
devuser01@PARTH:~$
devuser01@PARTH:~$ rm /home/parthkhanna/shared-temp/check.txt
rm: remove write-protected regular file '/home/parthkhanna/shared-temp/check.txt'? Yes
rm: cannot remove '/home/parthkhanna/shared-temp/check.txt': Operation not permitted
devuser01@PARTH:~$
devuser01@PARTH:~$ exit
logout
parthkhanna@PARTH:~$ chmod -t shared-temp
parthkhanna@PARTH:~$ ls -ld shared-temp
drwxrwxrwx 2 parthkhanna parthkhanna 4096 Dec 12 07:07 shared-temp
parthkhanna@PARTH:~$ chmod 700 shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ ls -ld shared-temp
drwx------ 2 parthkhanna parthkhanna 4096 Dec 12 07:07 shared-temp
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ su - devuser01
Password:
devuser01@PARTH:~$ ls -ld /home/parthkhanna/shared-temp
drwx------ 2 parthkhanna parthkhanna 4096 Dec 12 07:07 /home/parthkhanna/shared-temp
devuser01@PARTH:~$ ls /home/parthkhanna/shared-temp
ls: cannot open directory '/home/parthkhanna/shared-temp': Permission denied
devuser01@PARTH:~$
devuser01@PARTH:~$ exit
logout

-----------------------------------------------------------------------
