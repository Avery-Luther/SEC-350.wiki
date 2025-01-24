# \*UNDER CONSTRUCTION \*
VYOS is an open source router OS that uses a shell that is very similar to Cisco's. It runs on fw01 in my environment.
# Commands
## Configure
`configure` will the put you into configuration mode on VYOS thus making it one of the most useful commands. Before any changes can be made to the running configuration, configure must be ran and your `$` will change into a `#`.
## Set
### Host-name
### Interfaces
### System
### Protocols
## Show
## Delete
## Commit
`commit` will apply any changes made in configure mode to the running configuration of the router. These changes will not persist after a restart to prevent a harmful configuration mistake from bricking your router.
## Save
`save` will allow the running configuration to persist on a restart.
## Exit
Much like the Bash command, running `exit` will take you out of configuration mode.