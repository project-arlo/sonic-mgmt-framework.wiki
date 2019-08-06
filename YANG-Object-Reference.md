This information contains a list of currently supported YANG objects.

## [openconfig-system.yang](https://github.com/openconfig/public/blob/master/release/models/system/openconfig-system.yang)
Model for managing system-wide services and functions on network devices.

### Supported operations and container paths

* GET /openconfig-system:system/state
* GET /openconfig-system:system/memory
* GET /openconfig-system:system/cpus
* GET /openconfig-system:system/processes

## [openconfig-platform.yang](https://github.com/openconfig/public/blob/master/release/models/platform/openconfig-platform.yang)

Model for representing a system component inventory, which can include hardware or software elements arranged in an arbitrary structure.

### Supported operations and container paths

* GET /openconfig-platform:components/component

> **Note*: Currently it supports only system board EEPROM, to get system eeprom need to use "System Eeprom" as a key for the components key attribute. Bulk get request gets only system EEPROM info.

## [openconfig-interfaces.yang](https://github.com/openconfig/public/blob/master/release/models/interfaces/openconfig-interfaces.yang)

Model for managing network interfaces and subinterfaces.

### Supported operations and container paths

* GET/SET path1
* GET path2
* ...

## [openconfig-acl.yang](https://github.com/openconfig/public/blob/master/release/models/acl/openconfig-acl.yang)
Defines configuration and operational state data for network access control lists

### Supported operations and container paths

* GET /openconfig-acl:acl
* GET /openconfig-acl:acl/acl-sets/acl-set={name},{type}
* DELETE /openconfig-acl:acl/acl-sets/acl-set={name},{type}/acl-entries/acl-entry={sequence-id}
* DELETE /openconfig-acl:acl/acl-sets/acl-set={name},{type}
* SET /openconfig-acl:acl/acl-sets/acl-set={name},{type}/acl-entries/acl-entry 

## [openconfig-lldp.yang](https://github.com/openconfig/public/blob/master/release/models/lldp/openconfig-lldp.yang)

Defines configuration and operational state data for the LLDP protocol.

### Supported operations and container paths

* GET /openconfig-lldp:lldp/interfaces
* GET /openconfig-lldp:lldp/interfaces/interface={name}