Syslog is a tool for log collection and processing. On my lab environment, I have a server, log01, that runs rsyslog, and a web server client web01.

# Installation
Much like any other RedHat package, rsyslog can be installed by running `sudo yum install rsyslog`. To start and configure it to run at startup, run `sudo systemctl start rsyslog` and `sudo systemctl enable rsyslog` respectively.
# Initial Configuration
## Server
Before continuing, both TCP and UDP port 514 should be open. 
All of the configurations for rsyslog are in the `/etc/rsyslog.conf` file. To enable collection on the server over TCP and UDP, uncomment the lines just below `# Provides UDP syslog reception` and `# Provides TCP syslog reception`. Once this is done restart the entire server.
## Client
On the client no ports need to be opened.
To configure the client to send its logs to a particular server, create a file in `/etc/rsyslog.d/` that has the the line `user.notice @SERVERIP`. `user` specifies that we are configuring the target facility, `notice` is the priority of the logs, and `@` would specify UDP as opposed to `@@` which would send traffic over TCP. Once this line is in the configuration restart the rsyslog service.
# Testing functionality
Once rsyslog is installed on both client and server, run `logger -t test TESTMESSAGE` on the client. On the server, at the end of `/var/log/messages` file there should be a line with your test message, client host name, and time stamp.