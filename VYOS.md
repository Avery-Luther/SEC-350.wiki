VYOS is an open source router OS that uses a shell that is very similar to Cisco's. It runs on fw01 in my class lab environment. As I learn more about how to configure the firewall I will continue to update this doc as a reference for my future self.
# Commands
## Configure
`configure` will the put you into configuration mode on VYOS thus making it one of the most useful commands. Before any changes can be made to the running configuration, configure must be ran and your `$` will change into a `#`.
## Set
The `set` command is used for changing settings within the running configuration. 
### Interfaces
The `interfaces` option will, as it implies, change interface settings. For my environment all of the interfaces are over ethernet so I will use `set interfaces ethernet ethx` to change my configurations. To apply a static IP use `set interfaces ethernet ethx address IP/MASK`. If needed, DHCP can be applied by removing the previous address line, then running the same command using `dhcp` instead of an IP.
To set a description or note on each interface run `set interfaces ethernet ethx description DESCRIPTION`. In my environment this is used to delineate between the LAN, DMZ, and WAN.
### System
`system` will change common system settings. Running `set system host-name HOSTNAME` will change the host-name of the router. To change the DNS server run `set system name-server IP`. 
### Protocols
The `protocols` command is used to change routing protocol settings and assign static routes. In my first lab I used it to set a static route to the default gateway by running `set protocols static route 0.0.0.0/0 next-hop DEFAULT-GATEWAY`.
## Show
`show` will show configurations for the given setting. Example: to show all of the configurations for interfaces (IP,description, etc) run `show interfaces`. You do not need to be in configuration mode to run this command.
## Delete
`delete` is like the `set` command, only it will remove a setting from your configuration.
## Commit
`commit` will apply any changes made in configure mode to the running configuration of the router. These changes will not persist after a restart to prevent a harmful configuration mistake from bricking your router.
## Save
`save` will allow the running configuration to persist on a restart.
## Exit
Much like the Bash command, running `exit` will take you out of configuration mode.
# Common Tasks
## Setting IP Addresses
`set interfaces ethernet ethx address IPADDRESS`
## Default Route
`set protocols static route 0.0.0.0/0 next-hop IPADDRESS`
## NAT
![{4004D535-1715-475F-9400-3768F27B1CBD}](https://github.com/user-attachments/assets/2dcd0905-1898-4091-ae41-e5ad26942b59)
## DNS Forwarding
![{C06829A6-73A9-4703-BB92-0438C01E4B3E}](https://github.com/user-attachments/assets/25ca94e0-315a-46e2-b1e3-155a021ca971)
## Port Forwarding
Example port forwards:<br>
![image](https://github.com/user-attachments/assets/d8b8c572-ac21-4ec7-b31e-c164bab2e4f5)

## Hostname
`set system host-name HOSTNAME`
## Logging
To enable logging of authentication events run `set system syslog host IPOFLOGSERVER facility authpriv level info`.
## Enabling RIP
```
Set protocols rip interface ethx
set protocols rip network 172.16.50.0/29
```
## Updating Vyos
```
add system image latest
```
## Exporting Configurations
```
show configuration commands \| grep -v "syslog global\\|ntp\\|login\\|console\\|config\\|hw-id\\|loopback\\|conntrack" > FILENAME.txt
```
# Firewall Configuration
## Zone Policy
Setting up a firewall zone starts with naming and assining interfaces.
```
set zone-policy zone NAME interface ethx
```
Once a firewall is created, add it to a zone with
```
set zone-policy zone ZONENAME from ZONENAME firewall name FIREWALLNAME
```

## Firewalls
To create a firewall, start configuring it or stop at the firewall name. A first good config on all firewalls is defaulting to drop all connections unless otherwise specified.
```
set firewall name FIREWALLNAME default-action drop
```

After the firewall is created, rules can be assigned. Here is an example configuration with:

```
set firewall name FIREWALLNAME rule ## action accept
set firewall name FIREWALLNAME rule ## description "description"
... destination address 192.168.1.50
... destination port 80,443
... source address 192.168.2.0/24
... protocol tcp
```
Often times, like between a LAN and a WAN, you might want connections that have been established in one direction to be accepted back through the other way.
```
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable
```
#