---
tags:
status: draft
date:
---
## Goal :
- Use fail2ban me to protect against a  brute-force attack .

## Steps :
### 1- install 
```shell
sudo apt update && sudo apt install -y fail2ban
systemctl status fail2ban --no-pager
sudo fail2ban-client status
```

```shell title:output
sysadmin@sysadmin-VirtualBox:~$ systemctl status fail2ban --no-pager 
● fail2ban.service - Fail2Ban Service
     Loaded: loaded (/usr/lib/systemd/system/fail2ban.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-12 14:31:59 +00; 32s ago
 Invocation: 814441ae7a9441f791858273fb7f3ad0
       Docs: man:fail2ban(1)
   Main PID: 28477 (fail2ban-server)
      Tasks: 5 (limit: 1648)
     Memory: 116.4M (peak: 117.4M)
        CPU: 615ms
     CGroup: /system.slice/fail2ban.service
             └─28477 /usr/bin/python3 /usr/bin/fail2ban-server -xf start

Dec 12 14:31:59 sysadmin-VirtualBox systemd[1]: Started fail2ban.service…ce.
Dec 12 14:32:00 sysadmin-VirtualBox fail2ban-server[28477]: Server ready
Hint: Some lines were ellipsized, use -l to show in full.
sysadmin@sysadmin-VirtualBox:~$ sudo fail2ban-client status
Status
|- Number of jail:      1
`- Jail list:   sshd

```

### 2- Configure in `jail.local` 
We gonna create a file called jail.local , because updates write over jail.conf 
```shell
sudo nano /etc/fail2ban/jail.local
```
and we add :
```shell
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1
maxretry = 3 # numbers of tries 
findtime = 10m 
bantime  = 10m

[sshd]
enabled = true
backend = systemd
```
 - `ignoreip` is the white list of allowed IP address . the rest is mean that 3 failures within 10 min ban for 10 min . 
 - `backend = systemd` let fail2ban read the systemd journal .
```shell title:check
sysadmin@sysadmin-VirtualBox:/etc/fail2ban$ sudo systemctl restart fail2ban
sysadmin@sysadmin-VirtualBox:/etc/fail2ban$ sudo fail2ban-client status sshd
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|  `- Journal matches:  _SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
   `- Banned IP list:
sysadmin@sysadmin-VirtualBox:/etc/fail2ban$ 

```
- There are 0 faile , and 0 ban for now .
### 3- Test a real ban :
- Inside the Ubuntu virtual machine :
```shell
sudo tail -f /var/log/fail2ban.log
```
- `tail -f` follows a file live, and `Ctrl+C` stops it. 
Now in my host machine , I'm going to fail login .
```shell
ssh -o PubkeyAuthentication=no fakeuser@192.168.56.10
```
- the result is banning the IP address : 
![](fail2ban-log.png)

- check the new status :
```shell 
sysadmin@sysadmin-VirtualBox:~$ sudo fail2ban-client status sshd
[sudo: authenticate] Password:     
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     3
|  `- Journal matches:  _SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned: 0
   |- Total banned:     1
   `- Banned IP list:
sysadmin@sysadmin-VirtualBox:~$ 

```

### Conclusion :
- **Fail2ban** is  a security tool that used to protect against the brute-force attacks by monitoring authentication  logs and automatically banning IP addresses that exceed a configured number of failed login attempts.