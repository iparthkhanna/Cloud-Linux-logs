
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
 
# 3 

Backgroud Jobs:

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ sleep 300 &
[1] 1818
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ jobs
[1]+  Running                 sleep 300 &
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ fg
sleep 300
^Z
[1]+  Stopped                 sleep 300
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ jobs
[1]+  Stopped                 sleep 300
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ bg
[1]+ sleep 300 &
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ jobs
[1]+  Running                 sleep 300 &
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ kill 1818
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$
[1]+  Terminated              sleep 300
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ jobs
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$


# 4

nohup -> it helps in keep the process running after the terminal logout

Normally a backgroud process started with & may receive a hangup signal as SIGHUP, when its terminal session closes.

But nohup makes the process ignore that hangup signal.


parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ nohup sleep 300 &
[1] 2063
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ nohup: ignoring input and appending output to 'nohup.out'
^C
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps aux | grep '[s]leep 300'
parthkh+    2063  0.0  0.0   3128  1792 pts/3    S    07:28   0:00 sleep 30
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ls -l nohup.out
-rw------- 1 parthkhanna parthkhanna 0 Dec 29 07:28 nohup.out
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ kill -15 2063
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$

