# 🐧 linux

## where the logs live

| what | Debian / Ubuntu | RHEL / Fedora |
| --- | --- | --- |
| authentication (ssh, sudo) | `/var/log/auth.log` | `/var/log/secure` |
| system | `/var/log/syslog` | `/var/log/messages` |
| successful logins | `last` (reads `/var/log/wtmp`) | same |
| failed logins | `lastb` (reads `/var/log/btmp`) | same |
| systemd | `journalctl` | `journalctl` |

## investigating a server

```bash
# who is logged in now and who logged in last
w
last -a | head -20
sudo lastb -a | head -20

# ssh failures per IP (Debian/Ubuntu)
sudo grep "Failed password" /var/log/auth.log | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn | head

# ssh logs from systemd (the unit is "ssh" on Debian/Ubuntu and "sshd" on RHEL)
journalctl -u ssh --since "1 hour ago"

# open ports and which process is listening
sudo ss -tulpn

# established connections
ss -tnp state established

# process tree
ps auxf

# files changed in the last 24h in sensitive folders
sudo find /etc /usr/bin /usr/sbin -mtime -1 -type f 2>/dev/null

# persistence: scheduled tasks and services
sudo crontab -l; ls -la /etc/cron.*; cat /etc/crontab
systemctl list-timers --all
systemctl list-unit-files --state=enabled

# authorized ssh keys (did someone add one?)
cat ~/.ssh/authorized_keys
sudo find / -name authorized_keys 2>/dev/null

# accounts with a login shell and accounts with UID 0
grep -vE "nologin|false$" /etc/passwd
awk -F: '$3 == 0 {print $1}' /etc/passwd

# what this user can do with sudo
sudo -l
```

## permissions

```
-rwxr-x---  1 erik dev  script.sh
│└┬┘└┬┘└┬┘
│ │  │  └── others: nothing
│ │  └───── group: read and execute
│ └──────── owner: read, write and execute
└────────── type: - file, d directory, l link
```

`chmod 750 script.sh` gives the same result (r=4, w=2, x=1).

Files with SUID (`-rwsr-xr-x`) run with the owner's permissions. List them with `find / -perm -4000 -type f 2>/dev/null` and be suspicious of anything unusual.
