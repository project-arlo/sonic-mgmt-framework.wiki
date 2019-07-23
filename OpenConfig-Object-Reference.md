This is a list of supported OpenConfig YANG objects that are currently supported.

# [openconfig-system.yang](https://github.com/openconfig/public/blob/master/release/models/system/openconfig-system.yang)
Model for managing system-wide services and functions on network devices.
## Supported operations and container paths
* GET system/config
* GET system/state
* GET system/clock
* GET system/memory
* GET system/cpus
* GET system/processes

# [openconfig-platform.yang](https://github.com/openconfig/public/blob/master/release/models/platform/openconfig-platform.yang)
Model for representing a system component inventory, which can include hardware or software elements arranged in an arbitrary structure.
## Supported operations and container paths
* GET components/component
** Note: Define what exactly is the supported component, like eeprom or something

# [openconfig-interfaces.yang](https://github.com/openconfig/public/blob/master/release/models/interfaces/openconfig-interfaces.yang)
Model for managing network interfaces and subinterfaces.
## Supported operations and container paths
* GET/SET path1
* GET path2
* etc.

# [openconfig-acl.yang](https://github.com/openconfig/public/blob/master/release/models/acl/openconfig-acl.yang)
Defines configuration and operational state data for network access control lists
## Supported operations and container paths
* path1
* path2
* etc.

# [openconfig-lldp.yang](https://github.com/openconfig/public/blob/master/release/models/lldp/openconfig-lldp.yang)
Defines configuration and operational state data for the LLDP protocol.
## Supported operations and container paths
* GET path1
* path2
* etc.
