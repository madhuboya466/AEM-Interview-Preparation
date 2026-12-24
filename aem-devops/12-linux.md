# 12 · Linux

**1. Have you worked with Linux?**
> Linux is part of my background, along with AEM and Java. In AEM as a Cloud Service, Adobe manages the servers, so I don't log in to them; I get the logs from Cloud Manager. On a self-hosted AEM server, I know how to check the logs, processes, disk, memory, ports and permissions.

## Basics

**2. What is Linux, and why is it used for servers?**
> Linux is an open-source operating system. It's stable, secure and easy to automate from the command line, so most servers and containers run on it. AEM and the Dispatcher's Apache web server also run on Linux.

**3. What are the important directories in Linux?**
> `/etc` has configuration files, `/var/log` has logs, `/home` has user folders, `/tmp` has temporary files, and `/opt` is often used for installed applications. AEM keeps its logs in its own folder, `crx-quickstart/logs`.

**4. What is the difference between a soft link and a hard link?**
> A soft link points to another file's path, so it breaks if that file is deleted. A hard link is another name for the same data, so the data stays until the last link is removed. In the Dispatcher configuration, the enabled farms are soft links to the available farms.

## Users and permissions

**5. Explain Linux file permissions.**
> Permissions are set for the owner, the group and others. Each one can have read, write and execute. In numbers, read is 4, write is 2 and execute is 1. So 755 means the owner can do everything, and everyone else can only read and execute.

**6. What is the difference between chmod and chown?**
> `chmod` changes the permissions of a file. `chown` changes its owner and group.

**7. You get "Permission denied". What do you check?**
> I run `whoami` to see which user I am, and `ls -l` to see the file's owner and permissions. I also check the parent folders, because I need execute permission to enter a folder. Then I give only the access that's needed. I don't use 777 as a quick fix.

**8. What are root and sudo?**
> Root is the administrator user with full access. `sudo` runs one command with root permission and records who ran it, so it's safer than logging in as root. AEM should run as its own user, not as root.

## Logs and searching

**9. How do you read logs in Linux?**
> `tail -f error.log` shows new lines live. `less` opens a big file so I can scroll and search. `grep` finds the lines I need, for example `grep -i error error.log`.

**10. How do you find an error in a very big log file?**
> I first get the exact time of the issue and the URL. Then I search with `grep` and show the lines after the match, for example `grep -A 20 "Exception" error.log`, so I can see the stack trace. For old compressed logs, I use `zgrep`.

**11. How do you count the 503 errors in an access log?**
> `grep -c " 503 " access.log` gives the count. To see which pages fail the most, I print the URL column with `awk`, then use `sort` and `uniq -c` to count each URL.

**12. What is the difference between grep, awk and sed?**
> `grep` finds lines, `awk` picks columns from a line, and `sed` replaces text.

**13. How do you find large or recently changed files?**
> With `find`. For example, `find . -size +1G` shows files bigger than 1 GB, and `find . -mtime -1` shows files changed in the last day.

**14. What do the pipe and redirect symbols do?**
> A pipe sends the output of one command into the next command. A single `>` writes the output to a file and replaces what was there. A double `>>` adds to the end of the file.

## Processes and services

**15. How do you check if AEM is running on a server?**
> I use `ps -ef | grep java` to see the process, and `ss -lntp` to see if it's listening on its port, usually 4502 for Author and 4503 for Publish. Then I call it with `curl -I` and check `error.log`.

**16. What is the difference between kill and kill -9?**
> `kill` asks the process to stop cleanly. `kill -9` stops it immediately, with no time to save anything. For AEM, I use `kill -9` only as a last option, because a sudden stop can damage the repository.

**17. What is systemctl?**
> It's the command to manage services. I use it to start, stop, restart and check the status of a service, for example `systemctl status httpd`. `systemctl enable` starts the service at boot, and `journalctl -u httpd` shows its logs.

**18. You changed the Apache or Dispatcher configuration. How do you apply it safely?**
> I test it first with `apachectl configtest`. If the syntax is OK, I use `systemctl reload httpd`, which applies the change without dropping active connections. Then I test the page with `curl -I`.

**19. What is a cron job?**
> A command that runs automatically on a schedule. `crontab -l` lists the jobs and `crontab -e` edits them. The five fields are minute, hour, day of month, month and day of week, so `0 2 * * *` means every day at 2 AM.

## CPU, memory and disk

**20. A server is slow. What do you check?**
> I check `uptime` for the load, `top` for the process using the most CPU or memory, `free -m` for memory, and `df -h` for disk space. That tells me if the problem is CPU, memory or disk. If the server looks fine, I check the AEM logs.

**21. What is load average?**
> It's the average number of processes running or waiting, over the last 1, 5 and 15 minutes. I compare it with the number of CPUs. A load of 8 on a server with 4 CPUs means processes are waiting.

**22. The disk is full. What do you do?**
> `df -h` shows which disk is full, and `du -sh *` shows which folder is using the space. It's often old logs or heap dumps. I check they're not needed, then compress or remove them. To prevent it, I set up log rotation and a disk alert. In AEM, the repository also grows, so revision cleanup must run regularly.

**23. You deleted a big log file, but the disk is still full. Why?**
> A running process still has the file open, so the space isn't released. `lsof | grep deleted` shows which process. Restarting that process frees the space. Next time, I'd empty the file with `truncate -s 0` instead of deleting it.

**24. The disk has free space, but you get "No space left on device". Why?**
> The disk may have run out of inodes. Every file uses one inode, so millions of small files can use them all, for example in a Dispatcher cache. `df -i` shows this.

**25. The AEM process stopped suddenly, with nothing in the AEM log. What do you check?**
> Linux may have killed it because the server ran out of memory. I check with `dmesg -T | grep -i "killed process"`. The fix is to add memory or reduce the Java heap, so everything fits on the server.

## Network and remote access

**26. How do you connect to a Linux server and copy files?**
> I connect with `ssh user@server`, using a key instead of a password. The private key stays on my machine, and the public key goes on the server. To copy files, I use `scp` or `rsync`.

**27. A website is not opening. How do you check it from Linux?**
> I go step by step. `dig` shows if the domain points to the right address. `nc -zv host 443` shows if the port is open. `curl -v` shows the certificate and the status code. That tells me if the problem is DNS, network, SSL or the application.

**28. What is the difference between "connection refused" and "connection timed out"?**
> Refused means I reached the server, but nothing is listening on that port. Timed out means there was no reply at all, usually because of a firewall or a wrong address.

**29. How do you find out if a problem is in the Dispatcher or in Publish?**
> I request the same page from both with `curl -I`. If Publish returns 200 but the Dispatcher returns 404, the problem is in the Dispatcher. I used the same idea for my uppercase `.JPG` issue: the image was on Publish, so the Dispatcher filter was blocking it.

## Shell scripts

**30. What is a shell script, and where would you use one with AEM?**
> A shell script is a file of commands that run in order. For AEM, I'd use one to clean up old logs or run a health check: call a page with `curl`, and send an alert if the status isn't 200. Each command returns an exit code, where 0 means success. Jenkins uses that code to decide if a step passed or failed.
