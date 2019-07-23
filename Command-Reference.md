# Introduction
The CLI provides an industry-standard way of configuring various functions of the switch. This document provides a list of supported commands, with a general description of the command, its arguments, and caveats.

# Basic Configuration and Show

## Show System Status
This sub-section explains some set of sub-commands that are used to display the status of various parameters pertaining to the physical state of the network node.

### show system
Description goes here
* Usage: `show system`
* Example:
```
Example goes here
```
* Example:
```
Additional examples goes here
```

### show system clock
This command displays the current date and time configured on the system
* Usage: `show system clock`
* Example:
```
SONiC# show system clock
Mon Mar 25 20:25:16 UTC 2019
```
### show system memory
Description goes here
* Usage: `show system`
* Example:
```
Example goes here
```
* Example:
```
Additional examples goes here
```

### show system cpu
Description goes here
* Usage: `show system`
* Example:
```
Example goes here
```
* Example:
```
Additional examples goes here
```

### show system processes
Description goes here
* Usage: `show system`
* Example:
```
Example goes here
```
* Example:
```
Additional examples goes here
```

### show system services
Description goes here
* Usage: `show system`
* Example:
```
Example goes here
```
* Example:
```
Additional examples goes here
```

## Show platform status

### show platform syseeprom
Description here
* Usage: `show platform syseeprom`
* Example:
```
Example goes here
```

# ACL Configuration and Show
This section explains the various show commands and configuration commands available for users.
## ACL Show Commands
### show ip access-lists
Displays list of inbound/outbound ACL tables. If a table-name is given, 
* Usage: `show ip access-lists { in | out } [ACL-table-name]`
* Example:
```
Example goes here
```
* Example:
```
Additional example goes here etc.
```
* Additional notes:

### show ip access-group 
Description goes here
* Usage: `show ip access-group [ACL-table-name]`
* Example:
```
Example goes here
```
* Example:
```
Additional example goes here etc.
```
* Additional notes:

## ACL Configuration Commands
### ip access-list 
Configure an access-list table
* Usage: `Usage goes here`
* Example:
```
Example goes here
```
* Additional notes
### ACL rule configuration
Configure an ACL rule
* Usage: `seq <id> { permit | deny } [ tcp | udp ] [ src-prefix | any] { eq <src-port> } [ dst-prefix | any ] { eq <dst-port> } { dscp <value> } [ fin | syn | rst | psh | ack | urg ]
* Example:
``` 
Example goes here
```
* Additional example:
```
etc.
```
* Additional notes:




# Interface configuration and show