---
tags:
  - project
date:
status: done
---
## GOAL :
Create a folder  where the **developers** group can collaborate :
- Files that created inside the folder belong to the `developres group` ([SGID](SUID%20,SGID%20and%20Stickey%20bit.md) ).
- Only the owner of the file can delete it (Sticky bit) .
- `intern` can read but not write .

## Steps :
### 1- Create the folder :
```shell 
sudo mkdir /srv/shared
sudo chown root:developrs # change the owner of the folder
sudo chmod 3775 /srv/shared 
```
- `/srv` is the standard place of data a sever shared .
- `chmod 3775` : 3 is for SGID (2) + Sticky bit (1) , then 775 for rwx for owner , rwx for group , r-x for others .

```shell title:check
sysadmin@sysadmin-VirtualBox:~$ ls -ld /srv/shared
drwxrwsr-t 2 root developers 4096 Dec  7 11:38 /srv/shared
sysadmin@sysadmin-VirtualBox:~$ 

```
-  the `s` stand for SGID and the `t` for Sticky bit . 

### 2 - Test each user :
#### dev : 
```shell 
dev@sysadmin-VirtualBox:/srv/shared$ umask # show the default premission mask
0002
dev@sysadmin-VirtualBox:/srv/shared$ echo "hello" > dev-file.txt
dev@sysadmin-VirtualBox:/srv/shared$ ls -l
total 4
-rw-rw-r-- 1 dev developers 6 Dec  7 12:00 dev-file.txt
dev@sysadmin-VirtualBox:/srv/shared$ 

```
- the file created successfully . 
#### admin 
```shell
admin@sysadmin-VirtualBox:/srv/shared$ echo "edit by admin" >> dev-file.txt 
-bash: dev-file.txt: Permission denied
admin@sysadmin-VirtualBox:/srv/shared$ 
admin@sysadmin-VirtualBox:/srv/shared$ sysctl fs.protected_regular
fs.protected_regular = 2
admin@sysadmin-VirtualBox:/srv/shared$ echo "edit by admin" | dd of=/srv/shared/dev-file.txt oflag=append conv=notrunc,nocreat
cat /srv/shared/dev-file.txt
0+1 records in
0+1 records out
14 bytes copied, 0.000739818 s, 14 kB/s
hello
edit by admin
admin@sysadmin-VirtualBox:/srv/shared$
```
**Note** :
- The admin couldn't change the dev-file , even tho he is in the developers group .
**Why that** :
-  the permissions  were correct : file `rw-rw-r--`, group `developers`, `admin` in the group (checked with `ls -l`, `id`, `getfacl`, `lsattr`).
- The blocks come from a kernel protection called `ps.protected_regular`
- `>>` open the file whit a `(O_CREAT)` flag thats creat the file if doesn't exist . 
- Using `dd ... conv=nocreat` We can do the same changes whitout call the `O_CREAT` flag .
**Why the kernel do that** :
- It prevents an attacker from pre-creating a file in a shared folder (like `/tmp`) so that a privileged program writes into it by mistake.
#### Intern :
```shell 
intern@sysadmin-VirtualBox:/srv/shared$ cat dev-file.txt 
hello
edit by admin
intern@sysadmin-VirtualBox:/srv/shared$ touch intern.txt
touch: cannot touch 'intern.txt': Permission denied
intern@sysadmin-VirtualBox:/srv/shared$ sudo -l
sudo: Sorry, user intern may not run sudo on sysadmin-VirtualBox.
intern@sysadmin-VirtualBox:/srv/shared$ 

```
- intern couldn't create a file or use sudo , but he can read the dev-file .

## What i learned :
- The kernel can stop some process because of security privileges 
- The permissions aren't the only thing that control the management of folders and files , but also the kernel




