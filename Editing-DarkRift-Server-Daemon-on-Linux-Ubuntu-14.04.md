I have VPS on Digital Ocean and I would like to create a DarkRiftServer instance.

DarkRiftServer.exe (Free and Pro version) has an interactive console GUI with input and stdout. This creates some problem in linux server (without X Windows Server) where you can only start service or daemon. If you are in Windows you can start DarkRiftServer.exe and it is child of Explorer window process or CMD.exe windows process. 
So DarkRift remains as Service/Daemon. In Linux server is different, if you start DarkRiftServer.exe using Mono (refer to Mono docs for installing: http://www.mono-project.com/docs/getting-started/install/linux/):

`mono --server <absolute path>/DarkRiftServer.exe`

the server starts, but it is child of bash and ssh. When you logout ssh and bash will be killed and DarkRiftServer.exe too. So you have to create a Service/Daemon! But how?

Reading this page I modify the script to start DarkRiftServer.exe

http://blog.chudinov.net/demonisation-of-a-net-mono-application-on-linux/

The Daemon is working, but CPU goes to 100%. So there is a problem!
See the different CPU usage in the images.

![DarkRift1.png](https://bitbucket.org/repo/647946A/images/1928530832-DarkRift1.png)

![DarkRift2.png](https://bitbucket.org/repo/647946A/images/4072263443-DarkRift2.png)

So I create an Upstart script to solve the problem (see: http://blog.bobbyallen.me/2014/06/02/how-to-create-a-php-linux-daemon-service/). 
Put this script `darkriftserver.conf` in **_/etc/init_** directory:

    
     description "DarkRiftServer Daemon"
     author "Vytek"

     console output #Very important for DarkRiftServer GUI I/O
     start on startup
     stop on shutdown
     respawn
 
     script 
       mono-service -l:/tmp/DarkRiftServer.lock --debug <absolute path>/DarkRiftServer.exe 
     end script 

You should now be able to start, stop and view the status of your new DarkRiftServer Linux Daemon like so:

    status darkriftserver
    start darkriftserver
    stop darkriftserver

**WARNING**

This script is a stub. I will create a post close event to delete DarkRiftServer.lock. If you stop service and restart, but your lock file exists, the service will not starts! So delete lock file and then type start `darkriftserver`.
The `--debug` directive is very important to NOT redirect sdtin/sdtout. Without this config you will create CPU 100% saturation, so pay attention!

***


These is my actual configuration:

Mono Version:
Mono JIT compiler version 4.8.0 (Stable 4.8.0.520/8f6d0f6 Wed Mar 15 16:18:35 UTC 2017)
Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com
        TLS:           __thread
        SIGSEGV:       altstack
        Notifications: epoll
        Architecture:  amd64
        Disabled:      none
        Misc:          softdebug
        LLVM:          supported, not enabled.
        GC:            sgen

Linux server: 
Linux 3.13.0-57-generic #95-Ubuntu SMP Fri Jun 19 09:28:15 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux
***

For future release of Linux Ubuntu like 16.04 I think that I had to convert all script for systemd:
https://wiki.ubuntu.com/SystemdForUpstartUsers

**UPDATE:**

From Twitter:
https://twitter.com/Triffinne/status/881607086701989888

@vytek75
I found your DarkRift server Daemon page on github
Have you heard about Screen? Might be a simpler solution
https://www.howtoforge.com/linux_screen

The solution is good, but I prefer Upstart.
You can also use "tmux", see:
http://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/

**UPDATE FOR HAZELSERVER: **

Use this script in **/etc/init**:

```
#!shell

description "Hazel Server Daemon"
author "Enrico Speranza"

setuid root

start on startup
stop on shutdown
respawn
console output

env DIR=/root/mayaverse/server

script
 mono-service --no-daemon -l:/tmp/HazelServer.lock /root/mayaverse/server/HazelUDPTestSuperServer.exe | logger -t hazelserver
end script

```