
# Linux Day 3



------ This is last few topics of day 3 ------

# sort -> sorting the names and numbers

# names

- cat > names.txt << 'EOF'
Parth
Rahul
Parth
Amit
Zoya
EOF

- cmd 1 -> sort names.txt (it print names alphabetically)
- cmd 2 -> sort -r names.txt (it print in reverse alphabetical order)
- cmd 3 -> sort -u names.txt (it sort and remove the duplicate lines)

# numbers

- cat > numbers.txt << 'EOF'
100
20
5
300
50
EOF

- cmd 1 -> sort -n numbers.txt 

# use-> 

parthkhanna@PARTH:~$ sort -n numbers.txt
0
20
50
50
100
400

# uniq

- It is used to remove the repeated adjacent lines 

but in our names.txt duplicates are not in adjacent (same line) they are in diff. lines

So, "uniq names.txt" won't work

Instead use: sort names.txt | uniq

or 

sort -u names.txt


# uniq -c -> count the consecutive occurrences
# uniq -d -> display only duplicated adjacent lines
# uniq -u -> display only lines that occur once

eg: sort names.txt | uniq -c (how many times each name occured count it!!)

Use->

parthkhanna@PARTH:~$ sort names.txt | uniq -c
      1
      1 Amit
      1 Parth
      2 Rahul
      1 Zoya
parthkhanna@PARTH:~$


# Word Count ->

wc is word count cmd ->

parthkhanna@PARTH:~/linuxday4/logs$ wc app.log
  8  47 406 app.log
parthkhanna@PARTH:~/linuxday4/logs$
parthkhanna@PARTH:~/linuxday4/logs$ wc -l app.log
8 app.log
parthkhanna@PARTH:~/linuxday4/logs$ wc -w app.log
47 app.log
parthkhanna@PARTH:~/linuxday4/logs$ wc -c app.log
406 app.log
parthkhanna@PARTH:~/linuxday4/logs$ wc -m app.log
406 app.log
parthkhanna@PARTH:~/linuxday4/logs$

-l  = lines
-w = words
-c = bytes
-m = characters

# Pipes (|)

- pattern is  -> command 1 | command 2

its takes command 1 output and passes it as input to another command 

eg ->
 
cat app.log | grep "ERROR"

# Use ->

parthkhanna@PARTH:~/linuxday4/logs$ cat app.log | grep "ERROR"
2026-12-07 09:03:15 ERROR Database connection failed
2026-12-07 09:05:10 ERROR Database connection failed
parthkhanna@PARTH:~/linuxday4/logs$

grep "ERROR" app.log | wc -l

# Redirections

- " > " = write output overwrite existing file
	grep "ERROR" app.log > errors.txt

- " >> " = append output to existing file
	grep "WARNING" app.log >> errors.txt

- " < "  = take input from a file
	wc -l < app.log

- " 2> " = redirect errors to particular file
	ls /directory-name-that-does-not-exist 2> error.txt

- " 2>&1 " = it redirect the output and error both to particular file named.
	ls /home/same as above > output.txt 2>&1

Remember:
- 1 = standard output (stdout).
- 2 = standard error (stderr).
- 2>&1 = send stderr to wherever stdout is currently going.

imp: grep have -E (Regular Expression which allows | pipes or any other thing to be used as regex operator only)

grep -E "ERROR|WARNING" app.log | wc -l (This basically)
