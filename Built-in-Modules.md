## Control - Generic / Core Execution Components
### Subcommands

* agent.halt - stops running agent
* agent.listmod - lists available modules to push to agent
* agent.list - lists active agents
* agent.metadata - lists metadata for agent
* agent.netconfig - edits some default config options for beacon timing on the fly
* agent.purge - purges agent from the database
* agent.pushmod - pushes an extension module to the agent
* agent.sessionize - forces beacon to static interval allowing for snappier response to commands
* enum.roots - enumerate directory tree roots on the device (can be used for identifying drives in windows)
* enum.directories - enumerate directory tree to specified depth
* exec.command - execute non-interactive command
* exec.shell - emulates interactive shell (safe to exit at will)
* file.pull - pulls file from the agent to the campaign warehouse (located under svc/campaign/<campaign_name>/warehouse)
* file.push - pushes file from the campaign docroot (located under svc/campaign/<campaign_name>/docroot)
* file.stage - pushes file from local directory to the campaign docroot for file.push
* file.sync - pulls file from the campaign warehouse to local directory


## Windows - Windows Post Exploitation
### Subcommands

* asynckeystate.logger - starts User32.GetAsyncKeyState keylogger in background
* wmi.autorun - lists configured autoruns
* wmi.environment - lists environment variables
* wmi.hotfix - lists installed hotfixes
* wmi.installed - lists installed programs
* wmi.process - lists running processes
* wmi.service - lists installed services
* wmi.share - lists configured shares
* wmi.user - lists local user accounts

## Posix - Linux Post Exploitation
### Subcommands

* system.groups - lists local groups
* system.netstat - lists active connections
* system.sudoers - lists members of sudoers group
* system.sensitive - searches for dangerous permissions on sensitive files
* system.users - lists local users
