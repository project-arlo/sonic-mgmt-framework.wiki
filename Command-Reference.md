Table of Contents
=================
* [Introduction](#introduction)
* [Basic Configuration And Show](#basic-configuration-and-show)
* [ACL Configuration and Show](#acl-configuration-and-show)
* [Interface Configuration and Show](#interface-configuration-and-show)
* [LLDP show](#lldp-show)

# Introduction
The CLI provides an industry-standard way of configuring various functions of the switch. This document provides a list of supported commands, with a general description of the command, its arguments, and caveats.

## REST/gNMI
SONiC may also be configured and administered via a REST API and a gRPC Network Management Interface (gNMI) using the OpenConfig data model. Supported data models are documented in the [OpenConfig Object Reference](https://github.com/project-arlo/sonic-mgmt-framework/wiki/OpenConfig-Object-Reference).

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
* Usage: `show system memory`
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
* Usage: `show system cpu`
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
* Usage: `show system processes`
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
* Usage: `show system services`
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
* Usage: `show ip access-lists [ACL-table-name]`
* Example:
```
# show ip access-lists
ip access-list ACL1
     1 permit icmp 11.1.1.1/32 21.1.1.1/32 dscp 1
     2 deny tcp 11.1.1.2/32 eq 102 21.1.1.2/32 eq 202 fin dscp 2
     3 permit pim 11.1.1.3/32 21.1.1.3/32 dscp 3
     4 deny tcp 11.1.1.4/32 21.1.1.4/32 dscp 4
     5 permit tcp 11.1.1.5/32 21.1.1.5/32 dscp 5
ip access-list ACL2
     1 permit tcp 12.1.1.1/32 eq 101 22.1.1.1/32 eq 201 dscp 1
     2 permit tcp 12.1.1.2/32 eq 102 22.1.1.2/32 eq 202 dscp 2
ip access-list ACL3
     1 permit tcp 0.0.0.0/0 0.0.0.0/0 eq 24

```
* Example:
```
# show ip access-lists ACL2
ip access-list ACL2
     1 permit tcp 12.1.1.1/32 eq 101 22.1.1.1/32 eq 201 dscp 1
     2 permit tcp 12.1.1.2/32 eq 102 22.1.1.2/32 eq 202 dscp 2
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
* Usage: Creating IPv4 ACL table
* Example:
```
sonic# configure terminal
sonic(config)#
sonic(config)# ip access-list ACL4
Success
```
* Additional notes
### ACL rule configuration
Configure an ACL rule
* Usage: `seq <id> { permit | deny } [ tcp | udp ] [ src-prefix | any] { src-eq <src-port> } [ dst-prefix | any ] { dst-eq <dst-port> } { dscp <value> } { fin | syn | rst | psh | ack | urg }`
* Example:
``` 
sonic# configure terminal
sonic(config)#
sonic(config)# ip access-list ACL4
Success
sonic(config-ipv4-acl)# seq 1 permit tcp 4.4.4.4/24 5.5.5.5/24 fin ack dst-eq 100
Success

```
* Additional example:
```
sonic(config-ipv4-acl)# seq 1 permit tcp any any dst-eq 24
Success
```
* Additional notes:


# Interface configuration and show
## Interface Show Commands
### show interface status
Show a brief summary of the interfaces
* Usage: `show interface status`
* Example:
```
#show interface status
----------------------------------------------------------------
Port            Description     Admin    Oper    Speed    MTU
----------------------------------------------------------------
Ethernet4       -               up       down     0       9100
Ethernet8       Ethernet8       up       up       40G     9100
Ethernet12      Ethernet12      up       up       40G     9100
Ethernet16      -               up       down     40g     9100
Ethernet20      -               down     down     0       9100
Ethernet24      -               down     up       0       9100
```
* Additional notes:

### show interface
Display details about a specific interface.
* Usage: `show interface <interface-id>`
* Example:
```
#show interface Ethernet4
Ethernet4 is [up/down], line protocol is [up/down]
Hardware is Eth
    
Interface index is 12
Internet address is 2.2.2.2/24
Mode of IPv4 Address Assignment: MANUAL / not-set
IP MTU 1532 bytes
LineSpeed 40G, Auto-Negotiation off/on
Input statistics:
     0 packets, 0 octets
     0 Multicasts, 0 Broadcasts, 0 Unicasts
     0 error 0 discarded
Output statistics:
     0 packets, 0 octets
     0 Multicasts, 0 Broadcasts, 0 Unicasts
     0 error 0 discarded
```
* Additional notes:
** Counters are not supported in the initial release.

## Interface Configuration Commands
These commands configure parameters for a given physical interface.
### interface
This command specifies the interface to be configured and puts you into the INTERFACE configuration mode
* Usage: `interface <interface-id>`
* Example: 
```
SONiC(config)# interface Ethernet4
```

### shutdown
This commands activates or deactivates an interface
* Usage: `[no] shutdown`
* Example:
```
SONiC(config)# interface Ethernet4
SONiC(config-if)# no shutdown
```

### mtu
Configures the Maximum Transmission Unit size of the interface, in bytes.
* Usage:
* Example:
```
Example here
```

### description
Provides a text-based description of the interface
* Usage:
* Example:
```
Example here
```

### ip address
Configures the IPv4 address of the interface
* Usage:
* Example:
```
Example here
```

### ipv6 address
Configures the IPv6 address of the interface
* Usage:
* Example:
```
Example here
```

# LLDP show
