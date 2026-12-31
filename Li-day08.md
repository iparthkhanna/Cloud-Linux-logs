
# Services & Logs (systemd)

systemd is a system and service manager used by many linux distributions.
It is responsible for:
- Starting services during boot.
- Managing service states.
- Restarting services when configured to do so.
- Managing dependencies between services.
- Collecting system and service logs through the journal.

A service is commonly represented by a .service unit file.

Cmds->

parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -p 1 -o pid,comm,args
    PID COMMAND         COMMAND
      1 systemd         /usr/lib/systemd/systemd --system --deserialize=112
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ ps -C systemd -o pid,comm
,args
    PID COMMAND         COMMAND
      1 systemd         /usr/lib/systemd/systemd --system --deserialize=112
    532 systemd         /usr/lib/systemd/systemd --user
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ systemctl is-system-running
running
parthkhanna@PARTH:~/github-linux/Cloud-Linux-logs$ systemctl list-units --type=service --state=running
  UNIT                        LOAD   ACTIVE SUB     DESCRIPTION            >
  apache2.service             loaded active running The Apache HTTP Server
  console-getty.service       loaded active running Console Getty
  cron.service                loaded active running Regular background prog>
  dbus.service                loaded active running D-Bus System Message Bus
  getty@tty1.service          loaded active running Getty on tty1
  polkit.service              loaded active running Authorization Manager
  rsyslog.service             loaded active running System Logging Service
  systemd-journald.service    loaded active running Journal Service
  systemd-logind.service      loaded active running User Login Management
  systemd-resolved.service    loaded active running Network Name Resolution
  systemd-timesyncd.service   loaded active running Network Time Synchroniz>
  systemd-udevd.service       loaded active running Rule-based Manager for >
  unattended-upgrades.service loaded active running Unattended Upgrades Shu>
  user@1000.service           loaded active running User Manager for UID 10>

Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization >
        SUB    → The low-level unit activation state, values depend on unit>

14 loaded units listed.


# Apache service management:


Concept / Task	Command	What It Does
Service overview	sudo systemctl status apache2	Shows load state, boot status, active state, PID, tasks, and memory.
Boot check		systemctl is-enabled apache2	Prints whether the service starts automatically at boot.
Config reload		sudo systemctl reload apache2	Applies config changes without a full restart (if supported).
Recent logs		sudo journalctl -u apache2 -n 20 --no-pager	Prints the last 20 Apache log lines straight to stdout.
Live logs		sudo journalctl -u apache2 -f	Streams new Apache logs in real time (Ctrl + C to quit).

• Quick exam/interview rule: reload = keep connections, re-read config; restart = stop + start (brief downtime). Always check status + journalctl before restarting a broken service.
• Note on quotes in your snippet: Notice "-u", "-n", and "-f" in the pasted text—in normal bash you don't need quotes around short flags (-u apache2 -n 20, -f).


- Loaded: whether systemd found the service unit.
- enabled: whether it is configured to start automatically at boot.
- Active: whether it is currently running.
- Main PID: the main process ID.
- Memory: memory currently used by the service.


# start, stop, restart and enable:

stop apache2:
- sudo systemctl stop apache2

verify:
- systemctl status apache2

Start apache2 again:
- sudo systemctl start apache2

verify:
- systemctl is-active apache2
