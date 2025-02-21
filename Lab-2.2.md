In this lab I installed a new box in my environment, mgmt01, used a new custom rsyslog configuration on log01, and implemented remote logging on fw01.
## Relevant pages:
* [[vyos]]
* [[SSH | https://github.com/Avery-Luther/tech-journal/wiki/SSH]]
* [[syslog]]
## Lab Summery and Reflection
I started the lab by connecting the mgmt01 server to the LAN network, adding a root user, changing passwords, and configuring IP settings. To get the LAN network connected to the WAN I also had to change settings in VYOS on fw01 to add a route to the WAN from LAN and DNS forwarding in the same way that I did for the DMZ. Once that was completed I also installed Chrome Remote Desktop for easy access from outside the cyber.local network.<br>
Once that was complete I configured RSA authentication on log01 and web01. On log01 I used [[this configuration file|https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf]] to implement organization of remote logging. Then on web01 and fw01, I added remote logging of authentication events. Documentation is on the [[vyos]] and [[syslog]] pages.<br>
I didn't run into many issues with this lab that directly related with the goal. I had to install tree, however, the image used on the VM was so out of date that in order to install it I had to manually edit the repositories for yum. To do that I changed a few lines in `/etc/rum.repos.d/CentOS-Base.repo` to show `vault.centos.org` instead of `mirrorlist.centos.org` and `mirror.centos.org`. [[More details here. | Updating Yum Repos]]