
# Linux -> Day 7 

# Topics to be covered in this:

- Processes & System Monitoring: ps aux, top / htop, kill / kill -9 (SIGTERM vs. SIGKILL), nice/renice, background jobs (&, nohup, bg, fg), free -h, uptime, vmstat, iostat.

- Services & Logs (systemd): systemctl start/stop/restart/reload/enable/status, and inspecting boot/service failures with journalctl -u <service> -xe.

- Package Management: apt (Ubuntu/Debian—most common on Azure) and dnf/yum (RHEL/CentOS).

# Process & System Monitoring :

- Process is an instance of a running program
eg: python3 app.py 
Now, linux creates a process to run that python program.

# Attribute:

PID - Process ID
PPID - Parent Process ID
USER - User running process
%CPU - CPU Usage
%MEM - Memory Usage
STAT - Process state
COMMAND - Executed Command

- Program - it is an executable file stored on a disk
- Process - running instance of that program in memory

executing same program multiple times creating multiple processes.

- ps aux - it is for viewing running processes
ps - process status.

a - show processes associated with terminals for all users.
u - user-oriented output format.
x - include processes without a controlling terminal.

- OUTPUT

USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.2  0.3  21808 12084 ?        Ss   07:28   0:05 /sbin/ini
root           2  0.0  0.0   3120  2048 ?        Sl   07:28   0:00 /init

Column	Meaning
PID	Process ID
%CPU	CPU utilisation
%MEM	Memory utilisation
VSZ	Virtual memory size
RSS	Resident memory currently in RAM
TTY	Controlling terminal
STAT	Process state
START	Start time
COMMAND	Process command

# Process State - STAT


- Primary Process States (First Letter)

Code	Meaning
R	Running or runnable — actively using the CPU or waiting in the run queue
S	Interruptible sleep — idle, waiting for an event (network, timer, user input)
D	Uninterruptible sleep — waiting on hardware/disk I/O; cannot be interrupted by signals
I	Idle kernel thread — kernel worker thread that is idle (not counted in load average)
T	Stopped by job control — paused via Ctrl+Z or a SIGSTOP signal
t	Stopped by debugger — halted during tracing (e.g., strace or gdb)
Z	Zombie (defunct) — terminated, waiting for its parent process to read its exit status
X	Dead — completely terminated (should never appear in ps output)

- Z - Zombie process = it is a process that has exited, but its parent has not collected its exit status using a wait operation, not consuming CPU like a running process and killing it won't help.

- Second Letter

Modifier	Meaning
<	High-priority process (negative nice value)
N	Low-priority process (positive nice value)
L	Pages locked in memory (used for real-time tasks or sensitive data like keys)
s	Session leader (top-level parent of a login or daemon session)
l	Multi-threaded (lowercase L — process uses multiple threads/CLONE_THREAD)
+	Foreground process group (attached to and controlling the active terminal)

# Find specific process:

- ps aux | grep python ->

o/p:
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps aux | grep python
root         392  0.0  0.5 107040 22528 ?        Ssl  07:28   0:00 /usr/binpython3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
parthkh+     983  0.0  0.0   4092  1920 pts/0    S+   08:11   0:00 grep --color=auto python

# Finding user specific processes:

- ps -u parthkhanna ->

O/P:
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -u parthkhanna
    PID TTY          TIME CMD
    503 pts/0    00:00:00 bash
    556 ?        00:00:00 systemd
    557 ?        00:00:00 (sd-pam)

# process tree

- ps auxf -> it tell about the parent their direct child and continued child

- Parent -> No identation
- Direct child -> \
- Continuation in child -> |

O/P:
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps auxf
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.2  0.3  21808 12084 ?        Ss   07:28   0:05 /sbin/ini
root           2  0.0  0.0   3120  2048 ?        Sl   07:28   0:00 /init
root           8  0.0  0.0   3120  1792 ?        Sl   07:28   0:00  \_ plan9
root         501  0.0  0.0   3128   896 ?        Ss   07:28   0:00  \_ /init
root         502  0.0  0.0   3144  1160 ?        S    07:28   0:00  |   \_ /
parthkh+     503  0.0  0.1   6308  5120 pts/0    Ss   07:28   0:00  |      -


# TOP and HTOP 

- it is for live process monitoring

unlike ps which gives a snapshot, top continuosly refreshes process and system info.

eg -> 

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ top

Tasks:  29 total,   1 running,  28 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.
MiB Mem :   3751.2 total,   3238.3 free,    408.4 used,    179.3 buff/cache
MiB Swap:   1024.0 total,   1024.0 free,      0.0 used.   3342.8 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+
    392 root      20   0  107040  22528  13312 S   0.0   0.6   0:00.43
     50 root      19  -1   66824  16676  15780 S   0.0   0.4   0:02.44
    166 systemd+  20   0   21336  12544  10624 S   0.0   0.3   0:00.62
      1 root      20   0   21808  12084   9012 S   0.0   0.3   0:05.93
    556 parthkh+  20   0   20332  11264   9216 S   0.0   0.3   0:00.47
    258 root      20   0   17976   8192   7424 S   0.0   0.2   0:00.39
    167 systemd+  20   0   91032   7552   6784 S   0.0   0.2   0:00.77
    102 root      20   0   25276   6272   4864 S   0.0   0.2   0:04.10
   1094 parthkh+  20   0    9300   5632   3456 R   0.0   0.1   0:00.08

It is dynamic keep on updating in real time.

- Some important keys to be used inside top:

Key	Action
P	Sort by CPU usage
M	Sort by memory usage
k	Send a signal to a process
r	Change process priority
1	Show individual CPU cores
q	Exit

# htop

- htop has same working as top it also shows the dynamic process monitoring.
- just few differences in that htop output is more interactive, ease of understanding and allow mouse use in that.

- htop add on colors to the output.

# kill and kill -9

- In this the linux sends signals to proesses to request or force actions.

- 2 important signals:

SIGTERM   No. 15    Request graceful termination

SIGKILL   No. 9     Force immediate termination


A. KILL PID (by default kill is gracefull termination number (15))

KILL PID - sends SIGTERM signals

B. KILL -9 - Force Termination

KILL -9 PID -> this sends SIGKILL signals 

Using this immediately cleans up the unsaved data.


# Order

- KILL PID (kill gracefully sends sigterm number 15)

- ps -p PID (verfiy the status of pid)

- KILL -9 PID (if process remains and you have valid reason sends sigkill number 9)


KILL -l 

- It list all the signals names and numbers your shell can send with kill

You can also check the signals name like -> KILL -l 15 , KILL -l 9 etc...

It is vice versa Name to number and number to name


Signal	Number	What it does
SIGHUP	1	Hangup / reload config (often triggers a clean exit if ignored)
SIGINT	2	Interrupt—same as pressing Ctrl+C
SIGKILL	9	Force-kill immediately; the process cannot catch or ignore it
SIGTERM	15	Polite shutdown request (the default when you run kill PID)
SIGSTOP	19	Pause the process in memory until resumed
SIGCONT	18	Resume a paused process


