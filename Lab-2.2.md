In this lab I installed a new box in my environment, mgmt01, used a new custom rsyslog configuration on log01, and implemented remote logging on fw01.
## Relevant pages:
* [[vyos]]
* [[SSH | https://github.com/Avery-Luther/tech-journal/wiki/SSH]]
* [[syslog]]
## Lab Summery and Reflection
I started the lab by connecting the mgmt01 server to the LAN network, adding a root user, changing passwords, and configuring IP settings. To get the LAN network connected to the WAN I also had to change settings in VYOS on fw01 to add a route to the WAN from LAN and DNS forwarding in the same way that I did for the DMZ. Once that was completed I also installed Chrome Remote Desktop for easy access from outside the cyber.local network.
Once that was complete I configured RSA authentication on log01 and web01. On log01 I used [[this configuration file|https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf]] to implement organization of remote logging. Then on web01 and fw01, I added remote logging of authentication events. Documentation is on the [[vyos]] and [[syslog]] pages.
