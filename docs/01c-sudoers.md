---
tags:
  - project
status: in-progress
date: 2026-12-06
---
## the goal : 
- `dev` can run **one exact command as root**, and nothing else. 
- The example is **restarting the SSH service**, which is a realistic task for a developer who shouldn't have full admin rights.
## Steps :
### 1- Find the exact path of the command : 
```shell 
command -v systemctl
```

- `command -v` prints the path of a command. 

```shell title:output
sysadmin@sysadmin-VirtualBox:~$ command -v systemctl 
/usr/bin/systemctl
sysadmin@sysadmin-VirtualBox:~$ 

```
 - that's give us the exact path of systemctl that we will use after .
### 2- Create the rule : 
```shell
sudo visudo -f /etc/sudoers.d/dev
```
- `visudo` is the safe way to edit a sudo rules , it check the syntax before saving . 
- `-f` edit an isolated file in `/etc/sudoers.d` instead of the main`/etc/sudoers` , that make it more easier for documentation or removing .
the we add this line 
```text
dev ALL=(root) /usr/bin/systemctl restart ssh
```
Reading it left to right:
- `dev` is the user the rule applies to.
- `ALL` means on any host (irrelevant on one machine, but required by the syntax).
- `(root)` is the user `dev` may act as.
- The rest is the exact command with its exact arguments. `systemctl restart ssh` is allowed, but `systemctl restart cron` or `systemctl stop ssh` are not.
### 3- Check syntax and permissions  :
```shell 
sudo visudo -c 
ls -l /etc/sudoers.d/dev 
```
- `visudo -c` checks all sudoers files and should say `parsed OK`.
- the file should be The `-r--r----- root root` (mode 0440) 
to change the file to mode 440 we use :
```shell 
sudo chmod 440 /etc/sudoers.d/dev 
```
now let's see what can dev do :
```shell
sysadmin@sysadmin-VirtualBox:~$ sudo -l -U dev
User dev may run the following commands on sysadmin-VirtualBox:
    (root) /usr/bin/systemctl restart ssh
sysadmin@sysadmin-VirtualBox:~$ 
```
- `sudo -l` lists the allowed commands, and `-U dev` asks about user `dev` without sort the commands .
### 4- Test as dev :

```sheel  title:Test-dev
dev@sysadmin-VirtualBox:~$ sudo systemctl restart ssh
[sudo: authenticate] Password:    
dev@sysadmin-VirtualBox:~$ sudo apt update
sudo: I'm sorry dev. I'm afraid I can't do that
dev@sysadmin-VirtualBox:~$ sudo systemctl stop ssh
sudo: I'm sorry dev. I'm afraid I can't do that
dev@sysadmin-VirtualBox:~$ sudo -i
sudo: I'm sorry dev. I'm afraid I can't do that
dev@sysadmin-VirtualBox:~$ exit
logout
Connection to 192.168.56.10 closed.
user@user:~$ 

```

### Logs from sysadmin session of dev :
```shell
sysadmin@sysadmin-VirtualBox:~$ sudo grep "dev" /var/log/auth.log | tail -n 10
[sudo: authenticate] Password:     
2026-12-06T20:10:34.805971+00:00 sysadmin-VirtualBox sudo: pam_unix(sudo:session): session opened for user root(uid=0) by dev(uid=1002)
2026-12-06T20:10:34.806161+00:00 sysadmin-VirtualBox sudo: dev : TTY=/dev/pts/1 ; PWD=/home/dev ; USER=root ; COMMAND=/usr/bin/systemctl restart ssh
2026-12-06T20:11:10.094854+00:00 sysadmin-VirtualBox sshd-session[44249]: Disconnected from user dev 192.168.56.1 port 55794
2026-12-06T20:11:10.095276+00:00 sysadmin-VirtualBox sshd-session[44099]: pam_unix(sshd:session): session closed for user dev
```

- The only sudo command that confirmed is `sudo systemctrl restart session` .
## Security notes :
- The admin have to give limited access to the sub users , by define the root commands allowed and note using the wildcards `*` . 
- always edit sudoers.d whit visudo .
- **Never allow tools that can open a shell**, such as `vim`, `less`, `find`, `awk`, `nano`, `python`, `man`, `tar` or `git`. They have built-in escapes to a root shell, so a "limited" rule becomes full root. Allow only plain commands with fixed arguments.
## What i learned :
The rule is split to 4 parts because each part do an important functionality :
- the user is the one who have he right to use the commands
- the host is the machine where u can use the commands : we used ALL in this example because it's only VM .
- the run-as give the right to run as : root , www-data ...
- the command lists the allowed commands . 

