* **Empty files:** sudo truncate -s0 /var/log/btmp 
* **Total disk space:** df -h
* **Space recursively (one level, more readable):** sudo du -h --max-depth=1
* **List files ordered by size desc:** ls -al -S -1
* **Compression:** tar -czvf name-of-archive.tar.gz /path/to/directory-or-file
* **Expansion:** tar -xzvf archive.tar.gz
* **scp recursively:** $ scp -r foo your_username@remotehost.edu:/some/remote/directory/bar