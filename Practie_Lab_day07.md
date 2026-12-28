
# Practical lab

# 1

Step 1. Start a process

Step 2. Find its PID

Step 3. Send SIGTERM

Check


parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ sleep 300 &
[1] 1493
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps aux | grep '[s]leep 300'
parthkh+    1493  0.0  0.0   3128  1792 pts/0    S    08:44   0:00 sleep 300
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ kill -15 1493
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -p 1493
    PID TTY          TIME CMD
[1]+  Terminated              sleep 300

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ sleep 300 &
[1] 1504
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ kill -9 1504
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -p 1504
    PID TTY          TIME CMD
[1]+  Killed                  sleep 300


# 2

process with nice values:

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ nice -n 10 sleep 300 &
[1] 1519
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -C sleep -o pid,ni,pri,
comm
    PID  NI PRI COMMAND
   1519  10   9 sleep
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ sudo renice 15 -p 1519
[sudo] password for parthkhanna:
1519 (process ID) old priority 10, new priority 15
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -o pid,ni,pri,comm -C sleep
    PID  NI PRI COMMAND
   1519  15   4 sleep
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ kill -15 1519
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -p 1519
    PID TTY          TIME CMD
[1]+  Terminated              nice -n 10 sleep 300
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$

- Nice values ranges from -20 to 19 

- priority value ranges from 0 to 39 

- Higher nice value = lower CPU priority (vice-versa)

Priority = 19 - Nice value (we use 19 because it's the higher possible nice value)

setting nice values in negative need "sudo"  = sudo renice -15 -p PID
 
