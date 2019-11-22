# Linux commands
* **Empty files:** sudo truncate -s0 /var/log/btmp 
* **Total disk space:** df -h
* **Space recursively (one level, more readable):** sudo du -h --max-depth=1
* **List files ordered by size desc:** ls -al -S -1
* **Compression:** tar -czvf name-of-archive.tar.gz /path/to/directory-or-file
* **Expansion:** tar -xzvf archive.tar.gz
* **ONLY .GZ files expansion: gunzip file.gz
* **scp recursively:** $ scp -r foo your_username@remotehost.edu:/some/remote/directory/bar
* **add user**: sudo adduser username
* **add username to sudo group:** sudo usermod -aG sudo username
* **login as username:** su username
* **sudo come root:** sudo -i
* **whoami:** whoami
* **swap files:** in generale fare riferimento a questa [guida](https://linuxize.com/post/how-to-add-swap-space-on-ubuntu-18-04/)

# GIT

https://git-scm.com/docs/git-credential-cache  
https://stackoverflow.com/questions/14643308/git-force-user-and-password-prompt  
https://stackoverflow.com/questions/13198143/how-do-i-disable-gits-credential-helper-for-a-single-repository/13203623#13203623

## git reset origin to commit
https://www.christianengvall.se/git-reset-origin-master-to-commit/

## set credential cache for 20 seconds
This command let a credential cache live for 20 seconds. If git commands are issued within the timeout, then a new 20 seconds timeout is issued. The meaning is that any git command "refreshes" the timeouts.

git config --global credential.helper 'cache --timeout=20'

git reset --hard origin/master (sorta di force override)  
git remote prune origin --dry-run (indica quali eliminerebbe dei rami locali che non hanno più un remote, ma se il ramo era solo locale non lo elimina

## superare unrelated histories
git branch --set-upstream-to=origin/master master (setta master to master)
git pull --allow-unrelated-histories

# SSH
Per mantenere un keep alive, in ~/.ssh/config aggiungerele righe  
ServerAliveInterval 20  
ServerAliveCountMax 900  

# OSX find process using port
lsof -n -i4TCP:8100 | grep LISTEN

# TimeMachine logs
log show --predicate 'subsystem == "com.apple.TimeMachine"' --info --last 10m

# GREP su listing di file
vedi [https://stackoverflow.com/a/5914676/1723445](https://stackoverflow.com/a/5914676/1723445)

show files whose names contain LMN2011  
```find /somedir -type f -print | grep 'LMN2011'```

Then you can search their content (case insensitive):

```find /somedir -type f -print | grep -i 'LMN2011' | xargs grep -i 'LMN20113456'```

If the paths can contain spaces, you should use the "zero end" feature:

```find /somedir -type f -print0 | grep -iz 'LMN2011' | xargs -0 grep -i 'LMN20113456'```