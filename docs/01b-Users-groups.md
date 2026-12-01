---
tags:
date: 2026-12-01
status: in-progress
---
## The design 
| Group                   | Members    | Purpose                            |
| ----------------------- | ---------- | ---------------------------------- |
| `developers`            | dev, admin | write access to the shared folder  |
| `interns`               | intern     | read-only users                    |
| `sudo` (already exists) | admin      | full administrator rights          |
## Create the users :
### Create the admin 
```shell 
sysadmin@sysadmin-VirtualBox:~$ sudo adduser admin 
[sudo: authenticate] Password:     
New password: 
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: 
passwd: password updated successfully
Changing the user information for admin
Enter the new value, or press ENTER for the default
        Full Name []: 
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] Y

```

### Create the dev and 
```shell
sudo adduser dev
sudo adduser intern 
```

**Check :**
```shell
sysadmin@sysadmin-VirtualBox:~$ getent passwd admin dev intern
admin:x:1001:1001:,,,:/home/admin:/bin/bash
dev:x:1002:1002:dev,,,:/home/dev:/bin/bash
intern:x:1003:1003:,,,:/home/intern:/bin/bash
```
- the 3 users does exit .

## Creat groups :
### Create developers :
```shell
sudo groupadd developers 
sudo groupadd interns
```

## Add users to the groups :
```shell
sudo usermod -aG developers dev
sudo usermod -aG developers admin 
sudo usermod -aG interns intern
sudo usremod -aG sudo admin
```

- `-a` for append the user , `-G` name the supplementary group .
- **Verify: **
```shell
id dev
id admin
id intern
getent group developers interns sudo
```

```shell title:output
sysadmin@sysadmin-VirtualBox:~$ id dev
uid=1002(dev) gid=1002(dev) groups=1002(dev),100(users),1004(developers)
sysadmin@sysadmin-VirtualBox:~$ id admin
uid=1001(admin) gid=1001(admin) groups=1001(admin),27(sudo),100(users),1004(developers)
sysadmin@sysadmin-VirtualBox:~$ id intern
uid=1003(intern) gid=1003(intern) groups=1003(intern),100(users),1005(interns)
sysadmin@sysadmin-VirtualBox:~$ getent group developers interns sudo
developers:x:1004:dev,admin
interns:x:1005:intern
sudo:x:27:sysadmin,admin
sysadmin@sysadmin-VirtualBox:~$ 
```

## Test login as dev :
```shell
ssh dev@192.168.56.10
```

```shell title:output
dev@sysadmin-VirtualBox:~$ whoami 
dev
dev@sysadmin-VirtualBox:~$ 
```

>[!tip] **What i learned ** :
>I learned that one machine (server)  can split  to several groups to put roles for every one of them 
