
# Linux Day 2

- Absolute Path: /home/parthkhanna/documents/reports.txt 
	It is basically typing out full path.

- Relative Path: In this "pwd" is /home/parthkhanna. So, directly type cd documents.

# Symbols:

- / = root dir
- . = current dir
- .. = parent dir
- ~ = current users home dir
- - = pwd 

Linux file system generally identify files using inodes, they store metadata of the file.

# mkdir

- mkdir -p ~/project/xyz/abc = it will create the sub directories.

# touch 

- touch notes.txt hello.txt  = creating empty file.

# writing in to an empty file

- echo "your text" > notes.txt

- cat > notes.txt (type your text and ctrl + D on a new line to save it)

- cat < notes.txt << 'EOF'

	you text
	EOF
Eg.

parthkhanna@PARTH:~$ cat < app.log << 'EOF'
> hey check check
> Hello
> EOF
hey check check
Hello
parthkhanna@PARTH:~$ cat > app.log << 'EOF'
> hey hello
> hello
> EOF
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ cat app.log
hey hello
hello
parthkhanna@PARTH:~$ 

# Copying the files:

- cp original-file.txt copied-version-name.txt

- copy directory with sub directories and files
	cp - r dir-name dir-copy-name
	   - i = interactve it will ask for Y/N
	   - v = verbose it will show progress
	   - p = it even copy permission of file, timestamp etc..

# remove (rm)

- rm -r dir-name
- -i , -v same as in copy files
- -rf = remove dir + force (rm -rf dir-name)

# move and renaming files:

- mv notes.txt /tmp/ -> move files to tmp

- mv notes.txt linux-notes.txt -> rename the files mv org-file renamed-file

# find

find ~(home dir or ~) -name "notes.txt"
find ~ -iname (case insensitive) "NOTES.txt"

find /var/log -name "*.log" (find all log files)

find ~ -type -d (find dirs)

find ~ -type f (find regular files) -size +10M


# locate is same as find but it search files through indexing in db

# viewing files dir + subdirectories

- ls -lahR 

- -l long listing
- -a hidden files
- -h human readable files
- -R recursive (until find the last sub dir it keep the cmd running.


